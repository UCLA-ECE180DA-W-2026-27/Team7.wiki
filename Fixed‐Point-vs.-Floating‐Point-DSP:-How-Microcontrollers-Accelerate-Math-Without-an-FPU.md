# Introduction
Digital Signal Processing (DSP) is central to embedded engineering, powering real-time sensor filtering, audio analysis, motor control, and orientation tracking. One thing that stays similar across all of these systems is that they require algorithms with continuous mathematical computations, including additions, subtractions, multiplications, and divisions, executing at high sample rates. In a desktop computing environment, developers rely on 32-bit or 64-bit IEEE 754 floating-point arithmetic, and high-performance processors execute these instructions in hardware within a few clock cycles [1].

In energy- and cost-constrained embedded systems, silicon resources are limited. Adding floating-point hardware increases die area, design complexity, static leakage, and dynamic power consumption. Therefore, many 32-bit embedded cores such as the ARM Cortex-M0, Cortex-M3, and baseline RISC-V RV32IMC architectures (including the ESP32-C and ESP32-H series) omit a hardware Floating-Point Unit (FPU) [2].

Because these resource-constrained microcontrollers do not have an FPU, standard decimal floating-point data types in software must rely on **software emulation** [3]. While software emulation is compliant with IEEE standards, it degrades execution speed and introduces unwanted latency. This article explains why performing real-time signal processing with floating-point operations is slow on microcontrollers without an FPU, and it shows how mapping measured sensor data and filter coefficients into fixed-point representations such as $Q_{15}$ lets developers execute math using single-cycle integer arithmetic logic unit (ALU) operations while keeping high accuracy on results.

<!-- Replace the line below with your uploaded flowchart image -->
![Execution Flowchart](YOUR_FLOWCHART_IMAGE_URL_HERE)

```mermaid
flowchart TD
    A[Incoming Sensor / Audio Sample] --> B{Does Target MCU Have a Hardware FPU?}
    B -- No --> C["Software Emulation<br/>• Calls runtime helper (__aeabi_fmul)<br/>• 40 to 120 clock cycles per op<br/>• Variable execution latency"]
    B -- Yes --> D["Hardware FPU Execution<br/>• Native instruction (VMUL.F32)<br/>• 1 to 3 clock cycles per op<br/>• Single-cycle deterministic"]
```
<img width="302" height="522" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/55426619-14b9-4ba6-9c3b-0d1c513dee10" />

*Fig. 1. Architectural execution paths for floating-point operations on microcontrollers with and without an FPU.*

*Fig. 1. Architectural execution paths for floating-point operations on microcontrollers with and without an FPU.*

---

# How Floating-Point Software Emulation Works
As shown in Fig. 1, microcontrollers lacking an FPU cannot natively execute floating-point assembly instructions. When compiling C/C++ code containing a standard operation such as:

```c
float filtered_output = raw_sample * 0.75f;
```

the toolchain replaces the multiplication with a branch call to a compiler runtime helper library, such as `__aeabi_fmul` on ARM processors [3]. Inside this runtime routine, the microcontroller executes the IEEE 754 single-precision specification entirely through integer bitwise operations and arithmetic [1], [3]:

1. **Field Decomposition:** The 32-bit word is unpacked using logical shift right (`LSR`, which shifts bits to the right and fills empty upper bits with zeros) and bitwise `AND` masks into its three components shown in Fig. 2 [1]:
   * **Bit 31:** Sign bit ($S$)
   * **Bits [30:23]:** 8-bit Biased Exponent ($E$)
   * **Bits [22:0]:** 23-bit Fractional Mantissa ($M$)
2. **Corner-Case Evaluation:** Conditional branching evaluates special conditions, including signed zero, positive or negative infinity, Not-a-Number (NaN), and subnormal numbers (very small numbers close to zero where the exponent bits are all zeros, requiring extra leading-zero shifts instead of an implicit leading `1`) [1].
3. **Integer Computation:**
   * The new sign is determined via bitwise XOR: $S_{\text{result}} = S_a \oplus S_b$.
   * Exponents are summed and un-biased: $E_{\text{result}} = E_a + E_b - 127$.
   * The two 24-bit significands are multiplied using 32-bit integer multiplication instructions, generating an intermediate 48-bit product across register pairs.
4. **Normalization and Rounding:** Leading zeros are counted, and the 48-bit product is shifted to normalize the significand while adjusting the exponent accordingly. Rounding rules (round-to-nearest, ties-to-even) are then applied [1].
5. **Word Packing:** The updated sign, exponent, and mantissa are shifted and combined into a final 32-bit integer register before returning execution.

<img width="750" height="304" alt="IEEE 754 single-precision bit layout" src="https://github.com/user-attachments/assets/8140d4e8-21f2-4ad1-a82f-9a2093b24bdb" />

*Fig. 2. IEEE 754 single-precision 32-bit floating-point format, adapted from [4].*

Because every multiplication has to go through bit unpacking, branch checks, and normalization loops, software emulation takes roughly 40 to 120 clock cycles per operation instead of a single hardware cycle [3].

---

# Fixed-Point Foundations and the Q-Format

## The $Q_{m.n}$ Notation
The Q fixed-point notation allows integers to represent fractional values by separating bits into integer bits and fractional bits [5]. In $Q_{m.n}$ notation, $m$ is the number of integer bits and $n$ is the number of fractional bits [5].

The radix point is the implicit marker that separates the integer part from the fractional part, with the integer part on the left and the fractional part on the right [5]. Going to the right of the radix point, the bits represent $2^{-1}, 2^{-2}, 2^{-3}, 2^{-4}$, and so on. Going to the left of the radix point, the bits represent $2^0, 2^1, 2^2, 2^3$, with the leftmost bit acting as the sign bit in two's complement form [5].

Looking at the commonly used $Q_{15}$ format, also known as $Q_{1.15}$, there is 1 integer bit and 15 fractional bits, as shown in Fig. 3. Because the 1 integer bit ($b_{15}$) also acts as the two's complement sign bit with a negative weight of $-2^0 = -1$, the real value is calculated as:

$$\text{Value} = -b_{15} + \sum_{i=1}^{15} b_{15-i} \cdot 2^{-i}$$

This layout gives a range of $[-1.0, 1.0 - 2^{-15}]$, or approximately $[-1.0, 0.999969]$, stored inside a standard signed 16-bit integer from $-32768$ to $32767$ [5].

<img width="497" height="295" alt="image" src="https://github.com/user-attachments/assets/b2fb693f-e4bf-46aa-a964-15a0e85645ba" />

*Fig. 3. Bit weights and radix point placement for a signed 16-bit $Q_{15}$ fixed-point integer, adapted from [5].*

## Arithmetic Mechanics in $Q_{15}$
When running fixed-point operations on native integer ALU hardware instructions:

* **Addition and Subtraction:** The binary radix point remains at bit position 15 for both inputs, so adding two $Q_{15}$ numbers $A$ and $B$ produces $(A + B)$ still in $Q_{15}$ format [5], [6]. Therefore, addition and subtraction stay as single native integer `ADD` and `SUB` instructions [2], [6].
* **Multiplication:** Multiplying $A \times B$ squares the scaling factor ($2^{15} \times 2^{15} = 2^{30}$), which shifts the binary point to $Q_{2.30}$ inside a 32-bit register [6]. To bring the result back into $Q_{15}$ form, the 32-bit product is right-shifted by 15 bits:
  $$\text{Result}_{Q15} = (A_{Q15} \times B_{Q15}) \gg 15$$
  Because of this, multiplication becomes a 32-bit integer multiplication followed by an arithmetic right shift (`ASR`) [2], [6].

Because addition and multiplication in fixed-point take only 1 to 2 cycles instead of a full software emulation subroutine, embedded systems can process incoming sensor data much faster.

---

# Practical Implementation: 1st-Order Infinite Impulse Response (IIR) Filter
The C code below shows the difference between floating-point and $Q_{15}$ fixed-point implementations for a 1st-order Infinite Impulse Response (IIR) low-pass filter:

$$y[n] = \alpha \cdot x[n] + (1 - \alpha) \cdot y[n-1]$$

Each pass through this filter requires 1 subtraction, 2 multiplications, and 1 addition.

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

// Fast fixed-point Q15 multiplication
static inline int16_t q15_mul(int16_t a, int16_t b) {
    int32_t intermediate = (int32_t)a * (int32_t)b;
    return (int16_t)(intermediate >> 15);
}

// Fixed-point IIR filter running on native integer ALU
int16_t iir_filter_q15(int16_t x, int16_t y_prev, int16_t alpha_q15) {
    int16_t one_minus_alpha = Q15_ONE - alpha_q15;
    int16_t term1 = q15_mul(alpha_q15, x);
    int16_t term2 = q15_mul(one_minus_alpha, y_prev);
    return term1 + term2;
}
```

In sensor applications, raw values from an inertial measurement unit (IMU) or analog-to-digital converter (ADC) already arrive as signed integers. For instance, a 16-bit accelerometer set to a $\pm 2g$ full-scale range outputs integer counts from $-32768$ to $+32767$, which already correspond directly to normalized $Q_{15}$ fractions between $-1.0$ and $1.0$ without needing any floating-point conversion.

---

# Performance Comparison and Trade-Offs

## Speed and Resource Comparison
On an ARM Cortex-M0 core, native 32-bit integer addition (`ADD`), subtraction (`SUB`), multiplication (`MULS`), and arithmetic shift right (`ASRS`) each execute in 1 clock cycle [2]. On the other hand, ARM's software floating-point helper routines (`__aeabi_fadd`, `__aeabi_fsub`, and `__aeabi_fmul`) take roughly 35 to 70 clock cycles per operation [3].

Applying these cycle counts to the 1st-order IIR filter above (1 subtraction, 2 multiplications, and 1 addition) shows the difference summarized in Table I:

* **Software-Emulated Float (Cortex-M0):** $1\text{ sub} + 2\text{ muls} + 1\text{ add} \approx 35 + 2(65) + 35 \approx 200\text{ clock cycles}$ per sample, plus around 3 to 5 KB of Flash memory used by the linked soft-float library routines [3].
* **$Q_{15}$ Fixed-Point (Cortex-M0):** $1\text{ sub} + 2(\text{mul} + \text{shift}) + 1\text{ add} = 1 + 2(2) + 1 = 6\text{ ALU operation cycles}$ per sample, with zero math-library Flash overhead [2], [6].

| Operation / Metric | Cortex-M0 (Soft-Float Emulation) [3] | Cortex-M0 ($Q_{15}$ Fixed-Point) [2], [6] | Cortex-M4F (Hardware FPU) [6] |
| :--- | :--- | :--- | :--- |
| **Add / Subtract** | ~35 cycles | 1 cycle (`ADD` / `SUB`) | 1 cycle (`VADD.F32`) |
| **Multiply** | ~65 cycles | 2 cycles (`MULS` + `ASRS`) | 1 cycle (`VMUL.F32`) |
| **1st-Order IIR Filter (Math Ops)** | ~200 cycles | ~6 cycles | ~4 cycles |
| **Flash Library Overhead** | ~3–5 KB (`libgcc` / AEABI) | 0 KB | 0 KB |
| **Execution Timing** | Variable (data-dependent branches) | Constant (deterministic) | Constant (deterministic) |

*Table I. Instruction cycle count and memory footprint comparison across integer-only and FPU-enabled ARM Cortex-M cores [2], [3], [6].*

## Limitations of Fixed-Point Math
Even though fixed-point math runs much faster on microcontrollers without an FPU, it comes with trade-offs that developers have to account for:

1. **Quantization Error and Truncation Loss:** A 16-bit $Q_{15}$ number has a minimum step resolution of $2^{-15} \approx 3.05 \times 10^{-5}$. When the 32-bit multiplication product is shifted right by 15 bits (`intermediate >> 15`), the lowest 15 fractional bits are truncated. This truncation introduces slight quantization noise and can cause small steady-state errors when filtering very low-amplitude signals [6].
2. **Overflow and Limited Dynamic Range:** Unlike IEEE 754 floating-point numbers, which adjust their exponent to cover a huge range from roughly $10^{-38}$ to $10^{38}$ [1], $Q_{15}$ values are locked to $[-1.0, 0.999969]$. If an intermediate sum goes above $+32767$ or drops below $-32768$, two's complement arithmetic wraps around and flips the sign of the signal. To avoid overflow, filter coefficients must be scaled carefully or clamped using saturation logic such as ARM's `__SSAT` intrinsic [6].

---

# Conclusion
On microcontrollers without a hardware FPU, using standard floating-point math forces the CPU to run multi-cycle software emulation routines that slow down real-time signal processing. Converting sensor readings and filter coefficients into $Q_{15}$ fixed-point integers lets the processor run digital filters using single-cycle native integer multiplication and bit-shift instructions. While fixed-point arithmetic requires careful scaling to prevent overflow and manage quantization loss, it enables fast, deterministic DSP on low-cost, low-power embedded hardware.

---

# References
[1] IEEE Computer Society, "IEEE Standard for Floating-Point Arithmetic," *IEEE Std 754-2019*, Jul. 2019. [Online]. Available: https://ieeexplore.ieee.org/document/8766229

[2] ARM Limited, "Cortex-M0 Devices Generic User Guide," *ARM DUI 0497A*, Issue B, 2009. [Online]. Available: https://developer.arm.com/documentation/dui0497/latest/

[3] ARM Limited, "Run-time ABI for the Arm Architecture (AEABI)," *ARM IHI 0043*, 2021. [Online]. Available: https://github.com/ARM-software/abi-aa

[4] GeeksforGeeks, "IEEE Standard 754 Floating Point Numbers." [Online]. Available: https://www.geeksforgeeks.org/computer-organization-architecture/ieee-standard-754-floating-point-numbers/

[5] TheDataBus, "Fixed-Point Representation." [Online]. Available: https://thedatabus.in/fixed-point/#why-do-we-need-a-number-representation-system

[6] ARM Limited, "CMSIS-DSP: Software Library for Cortex Microcontrollers," *ARM Software Documentation*, 2022. [Online]. Available: https://arm-software.github.io/CMSIS_5/DSP/html/index.html