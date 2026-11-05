# Context
This article will explain the difference between fixed-point and floating-point math in embedded systems. It will cover why performing real-time signal processing with floating-point operations can be significantly slow on microcontrollers lacking a hardware Floating-Point Unit (FPU). It will then demonstrate how mapping measured sensor data and filter coefficients into fixed-point representations such as Q15 allow execution using single-cycle integer ALU operations allowing for much faster performance while keeping high accuracy on results. 

# Introduction
Digital Signal Processing (DSP) is central to embedded engineering, powering real-time sensor filtering, audio analysis, motor control, and orientation tracking. But one thing that stays similar between all these XXXXXXXXXX is that they all require algorithms with continuous mathematical computations composing of additions, subtractions, multiplications, and divisions executing at high sample rates. In a desktop computing environment, developers rely on 32-bit or 64-bit IEEE 754 floating-point arithmetic. High performance processors execute these floating-point instructions in hardware withing a few clock cycles. 

In energy and cost-constrained embedded systems, silicon resources are limited. Adding a floating-point hardware increases die area, design complexity, static leakage, and dynamic power consumption. Therefore many 32-bit embedded cores such as the ARM Cortex-M0, Cortex-M3, and baseline RISC-V RV32IMC architectures (like the ESP32 C-Series & H-Series) omit a hardware Floating-Point Unit (FPU).

Due to this exclusion of a FPU on many resource-constrained microcontrollers when software written decimal floating-point data types require the arithmetic to be rely on software emulation. While this is compliant with IEEE standards, software emulation degrades the execution speed and introduces non-deterministic latency. Therefore to achieve deterministic, real-time performance on resource-constrained microcontrollers, develops utilize fixed-point arithmetic letting them map fractional numbers onto native integer hardware execution units.

### (Here I will include a flowchart)

# How Floating-Pont Software Emulation Works
Microcontrollers lacking an FPU cannot natively execute floating-point assembly instructions. When compiling C/C++ code containing a standard operation such as:

`float filtered_output = raw_sample * 0.75f;`

The toolchain replaces the multiplication with a branch call toa compiler runtime helper library. Then inside the runtime routine, the microcontroller executes the IEEE 754 single-precision specification entirely through integer bitwise operation and arithmetic:

1. Field Decomposition: The 32-bit word is unpacked using logical bit-shifts (LSR) and masks (AND) into its three components:
* Bit 31: Sign bit (S)
* Bits [30:23]: 8=bit Biased Exponent (E)
* Bits [22:0]: 23-bit Fractional Mantissa (M)
2. Corner-Case Evaluation: Conditional branching evaluates special conditions: signed zero, positive/negative infinity, Not-a-Number (NaN), and subnormal/denormal numbers.
3. Integer Computation:
* The new sign is dtermined via bitwise XOR: S_result = S_a XOR S_b
* Exponents are summed and un-biased: E_result = E_a + E_b - 127
* The two 24-bit significands are multiplied using 32-bit integer multiplication instructions, generating an intermediate 48-bit product across register pairs.
4. Normalization and Rounding: Leading zeroes are counted. the 48-bit product is shifted to normalize the significand, adjusting the exponent accordingly. Rounding rules (round-to-nearest, ties-to-even) are applied. 
5. Word Packing: the updated sign, exponent, and mantissa are shifted and combined into a final 32-bit register before returning execution.

### (here I will include a photo of the floating point arithmetic representation)


