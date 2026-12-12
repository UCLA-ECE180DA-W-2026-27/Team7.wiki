# Introduction
Digital Signal Processing (DSP) is central to embedded engineering, powering real-time sensor filtering, audio analysis, motor control, and orientation tracking. Across all of these applications, algorithms must execute continuous mathematical operations—such as additions, subtractions, multiplications, and divisions—at high sampling rates. In desktop computing environments, developers typically rely on 32-bit or 64-bit IEEE 754 floating-point arithmetic, which high-performance processors execute directly in hardware within a few clock cycles [1].

In energy- and cost-constrained embedded systems, however, silicon resources are tightly limited. Integrating dedicated floating-point hardware increases die area, design complexity, static leakage, and dynamic power consumption. Consequently, many widely deployed 32-bit embedded cores—such as the ARM Cortex-M0, Cortex-M3, and baseline RISC-V RV32IMC architectures (including the ESP32-C and ESP32-H series)—omit a hardware Floating-Point Unit (FPU) [2].

Because these resource-constrained microcontrollers lack an FPU, standard decimal floating-point operations in C/C++ must rely on **software emulation** [3]. While software emulation preserves IEEE 754 compliance, it degrades execution throughput and introduces variable latency. This article explains why software-emulated floating-point arithmetic is slow on integer-only microcontrollers and demonstrates how mapping measured sensor data and filter coefficients into fixed-point representations (such as $Q_{15}$) enables execution on a single-cycle integer arithmetic logic unit (ALU), achieving low-latency real-time performance while maintaining high numerical accuracy.

<!-- Replace the line below with your uploaded flowchart image -->
![Execution Flowchart](YOUR_FLOWCHART_IMAGE_URL_HERE)

*Fig. 1. Architectural execution paths for floating-point operations on microcontrollers with and without a hardware FPU.*

---

# How Floating-Point Software Emulation Works
As illustrated in Fig. 1, microcontrollers lacking an FPU cannot natively execute floating-point assembly instructions. When compiling C/C++ code containing a standard floating-point operation such as:

```c
float filtered_output = raw_sample * 0.75f;
```

the compiler toolchain replaces the hardware multiplication with a branch call to a runtime helper library (such as `__aeabi_fmul` in the ARM Embedded Application Binary Interface) [3]. Inside this runtime routine, the microcontroller executes the IEEE 754 single-precision specification entirely through integer bitwise operations and integer arithmetic [1], [3]:

1. **Field Decomposition:** The 32-bit word is unpacked using logical shift right (`LSR`, which shifts bits rightward while filling vacated upper bits with zeros) and bitwise `AND` masks into its three IEEE 754 fields (shown in Fig. 2) [1]:
   * **Bit 31:** Sign bit ($S$)
   * **Bits [30:23]:** 8-bit Biased Exponent ($E$)
   * **Bits [22:0]:** 23-bit Fractional Mantissa ($M$)
2. **Corner-Case Evaluation:** Conditional branches check for special IEEE 754 conditions, including signed zero, positive or negative infinity, Not-a-Number (NaN), and subnormal numbers (extremely small values near zero whose exponent field is all zeros, requiring leading-zero handling rather than an implicit leading `1`) [1].
3. **Integer Computation:**
   * The output sign is computed via bitwise XOR: $S_{\text{result}} = S_a \oplus S_b$.
   * Exponents are summed and un-biased: $E_{\text{result}} = E_a + E_b - 127$.
   * The two 24-bit significands are multiplied using integer multiplication instructions, generating an intermediate 48-bit product across register pairs.
4. **Normalization and Rounding:** Leading zeros are counted, and the 48-bit product is shifted to normalize the significand while adjusting the exponent accordingly. IEEE 754 rounding rules (such as round-to-nearest, ties-to-even) are then applied [1].
5. **Word Packing:** The updated sign, exponent, and mantissa fields are shifted and combined into a final 32-bit integer register before returning from the subroutine.

<img width="750" height="304" alt="IEEE 754 single-precision bit layout" src="https://github.com/user-attachments/assets/8140d4e8-21f2-4ad1-a82f-9a2093b24bdb" />

*Fig. 2. IEEE 754 single-precision 32-bit floating-point format, adapted from [4].*

---

# Fixed-Point Foundations and the Q-Format

## The $Q_{m.n}$ Notation
Fixed-point representation avoids software emulation overhead by interpreting standard two's complement integers as fractional numbers [5]. In the $Q_{m.n}$ notation, a signed binary word is partitioned into $m$ integer bits and $n$ fractional bits separated by an implicit radix point (the binary equivalent of a decimal point) [5]. Bits to the left of the radix point carry non-negative integer weights ($2^0, 2^1, 2^2, \dots$), whereas bits to the right carry negative fractional weights ($2^{-1}, 2^{-2}, 2^{-3}, \dots$).

In a signed 16-bit word, the widely used $Q_{15}$ format (also written as $Q_{1.15}$) allocates $1$ integer bit and $15$ fractional bits, as shown in Fig. 3. In two's complement representation, that single integer bit ($b_{15}$) also serves as the sign bit with a negative weight of $-2^0 = -1$:

$$\text{Value} = -b_{15} + \sum_{i=1}^{15} b_{15-i} \cdot 2^{-i}$$

This bit layout maps real numbers across the range $[-1.0, 1.0 - 2^{-15}]$ (approximately $[-1.0, 0.999969]$) onto standard 16-bit signed integers spanning $[-32768, 32767]$ [5].

<img width="505" height="301" alt="Q15 fixed-point bit weights" src="https://github.com/user-attachments/assets/ad0c702e-9e33-4b4b-8303-8240fc67a4f7" />

*Fig. 3. Bit weights and radix point placement for a signed 16-bit $Q_{15}$ fixed-point integer, adapted from [5].*

## Arithmetic Mechanics in $Q_{15}$
Because $Q_{15}$ values are stored as standard integers, arithmetic operations map directly onto native integer ALU instructions [5]:

* **Addition and Subtraction:** Because the implicit radix point sits at the same bit position for both operands, adding or subtracting two $Q_{15}$ numbers requires only a single native integer `ADD` or `SUB` instruction:
  $$A_{Q15} + B_{Q15} = (A + B)_{Q15}$$
* **Multiplication:** Multiplying two $Q_{15}$ integers squares the $2^{15}$ scaling factor ($2^{15} \times 2^{15} = 2^{30}$), producing an intermediate $Q_{2.30}$ product inside a 32-bit register. To restore the radix point to $Q_{15}$ alignment, the 32-bit product is shifted right by 15 bits:
  $$\text{Result}_{Q15} = (A_{Q15} \times B_{Q15}) \gg 15$$
  On an integer core, this executes as a 32-bit integer multiplication followed by a single arithmetic shift right (`ASR`) [2], [5].

---

# Practical Implementation: 1st-Order Infinite Impulse Response (IIR) Filter
To compare both approaches in practice, consider a 1st-order Infinite Impulse Response (IIR) low-pass filter:

$$y[n] = \alpha \cdot x[n] + (1 - \alpha) \cdot y[n-1]$$

Each filter update requires one subtraction, two multiplications, and one addition.

## Floating-Point Implementation in C (Emulated on Integer Cores)
```c
// Triggers runtime calls to __aeabi_fsub, __aeabi_fmul, and __aeabi_fadd on Cortex-M0
float iir_filter_float(float x, float y_prev, float alpha) {
    float term1 = alpha * x;
    float term2 = (1.0f - alpha) * y_prev;
    return term1 + term2;
}
```

## Fixed-Point $Q_{15}$ Implementation in C (Native Integer Math)
```c
#include <stdint.h>

#define Q15_ONE 32767

// Fast fixed-point Q15 multiplication using 32-bit intermediate promotion
static inline int16_t q15_mul(int16_t a, int16_t b) {
    int32_t intermediate = (int32_t)a * (int32_t)b;
    return (int16_t)(intermediate >> 15);
}

// Fixed-point IIR filter executing natively on the integer ALU
int16_t iir_filter_q15(int16_t x, int16_t y_prev, int16_t alpha_q15) {
    int16_t one_minus_alpha = Q15_ONE - alpha_q15;
    int16_t term1 = q15_mul(alpha_q15, x);
    int16_t term2 = q15_mul(one_minus_alpha, y_prev);
    return term1 + term2;
}
```

In embedded sensor pipelines, raw analog-to-digital converter (ADC) or inertial measurement unit (IMU) readings are already output as signed integers. For example, a 16-bit accelerometer configured for a $\pm 2g$ full-scale range outputs raw counts from $-32768$ to $+32767$, which already correspond directly to normalized $Q_{15}$ values in $[-1.0, 1.0)$ without requiring runtime floating-point conversion.

---

# Performance Comparison and Trade-Offs

## Execution Speed and Resource Comparison
On an ARM Cortex-M0 core, native 32-bit integer addition (`ADD`), subtraction (`SUB`), multiplication (`MULS`), and arithmetic shift right (`ASRS`) each execute in **1 clock cycle** [2]. By contrast, ARM's software floating-point runtime routines (`__aeabi_fadd`, `__aeabi_fsub`, and `__aeabi_fmul`) require roughly **35 to 70 clock cycles** per operation due to bit-unpacking, normalization, and conditional branch checks [3].

Applying those instruction counts to the 1st-order IIR filter (1 subtraction, 2 multiplications, and 1 addition) highlights the performance gap summarized in Table I:

* **Software-Emulated Float (Cortex-M0):** $1\text{ sub} + 2\text{ muls} + 1\text{ add} \approx 35 + 2(65) + 35 \approx \mathbf{200\text{ clock cycles}}$ per sample (plus load/store overhead), alongside roughly 3–5 KB of Flash memory consumed by the linked soft-float library routines [3].
* **$Q_{15}$ Fixed-Point (Cortex-M0):** $1\text{ sub} + 2(\text{mul} + \text{shift}) + 1\text{ add} = 1 + 2(2) + 1 = \mathbf{6\text{ ALU operation cycles}}$ per sample—more than an order of magnitude faster—with zero math-library Flash overhead [2], [5].

| Operation / Metric | Cortex-M0 (Soft-Float Emulation) [3] | Cortex-M0 ($Q_{15}$ Fixed-Point) [2], [5] | Cortex-M4F (Hardware FPU) [5] |
| :--- | :--- | :--- | :--- |
| **Add / Subtract** | ~35 cycles | 1 cycle (`ADD` / `SUB`) | 1 cycle (`VADD.F32`) |
| **Multiply** | ~65 cycles | 2 cycles (`MULS` + `ASRS`) | 1 cycle (`VMUL.F32`) |
| **1st-Order IIR Filter (Math Ops)** | ~200 cycles | ~6 cycles | ~4 cycles |
| **Flash Library Overhead** | ~3–5 KB (`libgcc` / AEABI) | 0 KB | 0 KB |
| **Execution Timing** | Variable (data-dependent branches) | Deterministic (constant cycles) | Deterministic (constant cycles) |

*Table I. Instruction cycle count and memory footprint comparison across integer-only and FPU-enabled ARM Cortex-M architectures [2], [3], [5].*

## Limitations of Fixed-Point Arithmetic
While fixed-point arithmetic provides substantial speedups on integer-only cores, it introduces key numerical trade-offs that developers must manage:

1. **Quantization Error and Truncation Loss:** A 16-bit $Q_{15}$ format has a fixed step resolution of $2^{-15} \approx 3.05 \times 10^{-5}$. Right-shifting the 32-bit product (`intermediate >> 15`) truncates the lowest 15 fractional bits, introducing quantization noise. For very small input signals or recursive IIR filters with poles close to the unit circle, repeated truncation can cause deadband effects or limit-cycle oscillations [5].
2. **Restricted Dynamic Range and Overflow:** Unlike IEEE 754 floating-point numbers—which dynamically shift their radix point using an 8-bit exponent to represent magnitudes from roughly $10^{-38}$ to $10^{38}$ [1]—$Q_{15}$ values are strictly bounded to $[-1.0, 0.999969]$. If an intermediate sum exceeds $+32767$ or drops below $-32768$, standard two's complement arithmetic wraps around and inverts the sign of the signal. Avoiding overflow requires careful coefficient scaling or explicit saturation clamping (such as ARM's `__SSAT` intrinsic) [5].

---

# Conclusion
On microcontrollers without a hardware FPU, relying on standard floating-point data types forces the processor into multi-cycle software emulation routines that limit real-time DSP sample rates. By mapping sensor inputs and filter coefficients into $Q_{15}$ fixed-point integers, developers can execute digital filters using single-cycle native integer multiplication and bit-shift instructions. Although fixed-point designs require careful management of quantization precision and overflow bounds, they deliver deterministic, low-latency signal processing on low-cost, low-power hardware.

---

# References
[1] IEEE Computer Society, "IEEE Standard for Floating-Point Arithmetic," *IEEE Std 754-2019*, Jul. 2019. [Online]. Available: https://ieeexplore.ieee.org/document/8766229

[2] ARM Limited, "Cortex-M0 Devices Generic User Guide," *ARM DUI 0497A*, Issue B, 2009. [Online]. Available: https://developer.arm.com/documentation/dui0497/latest/

[3] ARM Limited, "Run-time ABI for the Arm Architecture (AEABI)," *ARM IHI 0043*, 2021. [Online]. Available: https://github.com/ARM-software/abi-aa

[4] [Author/Website Name for Fig. 2 Image], "[Page Title for Fig. 2 Image]." [Online]. Available: [URL where Fig. 2 image was obtained]

[5] ARM Limited, "CMSIS-DSP: Software Library for Cortex Microcontrollers," *ARM Software Documentation*, 2022. [Online]. Available: https://arm-software.github.io/CMSIS_5/DSP/html/index.html