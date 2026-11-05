# Context
This article will explain the difference between fixed-point and floating-point math in embedded systems. It will cover why performing real-time signal processing with floating-point operations can be significantly slow on microcontrollers lacking a hardware Floating-Point Unit (FPU). It will then demonstrate how mapping measured sensor data and filter coefficients into fixed-point representations such as Q15 allow execution using single-cycle integer ALU operations allowing for much faster performance while keeping high accuracy on results. 

# Introduction
Digital Signal Processing (DSP) is central to embedded engineering, powering real-time sensor filtering, audio analysis, motor control, and orientation tracking. But one thing that stays similar between all these systems is that they all require algorithms with continuous mathematical computations composing of additions, subtractions, multiplications, and divisions executing at high sample rates. In a desktop computing environment, developers rely on 32-bit or 64-bit IEEE 754 floating-point arithmetic. High performance processors execute these floating-point instructions in hardware withing a few clock cycles. 

In energy and cost-constrained embedded systems, silicon resources are limited. Adding a floating-point hardware increases die area, design complexity, static leakage, and dynamic power consumption. Therefore many 32-bit embedded cores such as the ARM Cortex-M0, Cortex-M3, and baseline RISC-V RV32IMC architectures (like the ESP32 C-Series & H-Series) omit a hardware Floating-Point Unit (FPU).

Due to this exclusion of a FPU on many resource-constrained microcontrollers when software written decimal floating-point data types require the arithmetic to be rely on software emulation. While this is compliant with IEEE standards, software emulation degrades the execution speed and introduces unwanted latency. Therefore to achieve low latency real-time performance on resource-constrained microcontrollers, developers can create fixed-point arithmetic code letting them map fractional numbers onto native integer hardware execution units.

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

<img width="750" height="304" alt="image" src="https://github.com/user-attachments/assets/8140d4e8-21f2-4ad1-a82f-9a2093b24bdb" />

# Fixed-Point Foundations and the Q-Format

The Q_m.n Notation:
The Q-fixed point notation allows you to separate your bits into integer bits and fractional bits. 

The first bit will be the sign bit while m will be the amount of integer bits followed by the n being the amount of fractional bits. 

The radix point would be the implicit marker that separates the integer part from the fractional part. The integer part being to the left while the fractional part being to the right. 

Going from the right of the radix point the bits will be representing 2^-1, 2^-2, 2^-3, 2^-4
Going from the left of the radix point the bits will be representing 2^0, 2^1, 2^2, 2^3. With the leftmost integer bit representing the sign bit. 

So if we are looking at the commonly used Q15 form also known as Q_1.15 form we can see that there is 1 integer bit and 15 fractinoal bits but the one integer bit also acts as the sign bit. Giving us a range of [-1 , 0.999999].

<img width="505" height="301" alt="image" src="https://github.com/user-attachments/assets/ad0c702e-9e33-4b4b-8303-8240fc67a4f7" />

# Arithmetic Mechanics in Q15

When doing fixed-point operations onto integer ALU hardware instructions:
For addition and subtraction the binary radix point remains at bit postion 15 so A + B where they are both Q15 numbers will result in (A+B) and still in the Q15 format. Therefore the instruction stays being just an addtion. 

For multiplication it will be nearly be the same where you can still multiply A x B but then will shift the offset to be at 2^30. So we need to right shift by 15 so that we get it back into the Q15 form. Therefore the multiplication instruction becomes a multiplication followed by an arithmetic right shift. 

Seeing how the addition and multiplication in Fixed-Point is much faster that floating-point we can use that to our advantage to reduce execution time for incoming sensor data that needs to be filtered or changed in some way. 

# Practical Implementation 1st-Order Infinite Impulse Response (IIR) Filter:
An example to see the difference in the code for floating-Point and fixed-point in a IIR low pass filter:
y[n] = alpha * x[n] + (1 - alpha) * y[n-1]

Floating-Point Implementation in C [Emulated on Integer Cores]

```c
float iir_filter_float(float x, float y_prev, float alpha) {
    float term1 = alpha * x;
    float term2 = (1.0f - alpha) * y_prev;
    return term1 + term2;
}
```

Fixed-Point W15 Implementation in C [Native Integer Math]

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


# Performance Comparison and Trade-Offs

Sources:
https://developer.arm.com/documentation/dui0497/a/the-cortex-m0-instruction-set
https://ieeexplore.ieee.org/document/30711
https://arm-software.github.io/CMSIS_5/DSP/html/index.html
