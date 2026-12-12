## Contents
1. [Introduction](#introduction)
2. [Background: Downconversion and the Mixer](#background-downconversion-and-the-mixer)
3. [The Image Problem](#the-image-problem)
4. [Why Analog Filtering Falls Short](#why-analog-filtering-falls-short)
5. [The Image-Rejection Mixer](#the-image-rejection-mixer)
6. [How Zero-IF Avoids the Image](#how-zero-if-avoids-the-image)
7. [Zero-IF Impairments](#zero-if-impairments)
8. [How Digital Signal Processing Corrects the Hardware](#how-digital-signal-processing-corrects-the-hardware)
9. [Conclusion](#conclusion)
10. [References](#references)

## Introduction

Nearly every radio receiver must translate the signal it receives down to a frequency low enough to filter, amplify, and digitize. This translation, called downconversion, has a built-in flaw: a second, unwanted input frequency called the *image* lands directly on top of the desired signal. This article explains why image frequencies appear in receivers, how designers traditionally remove them, and why the zero-IF receiver is both an attractive and a difficult solution. After reading it, you should be able to locate the image for a given frequency plan, compare the main image-rejection approaches and their costs, and name the hardware impairments that a zero-IF receiver relies on digital signal processing to correct.

## Background: Downconversion and the Mixer

In traditional topologies such as the superheterodyne receiver, a mixer downconverts a received signal from radio frequency (RF, the frequency at which the signal travels over the air) to a lower intermediate frequency (IF) [1]. The mixer multiplies the received signal by a sinusoid generated inside the receiver, called the local oscillator (LO). The LO is usually produced by a synthesizer, a phase-locked loop circuit that generates a stable, tunable frequency. The principle of downconversion is elementary because it rests on a simple trigonometric identity:

$$\cos(A)\cos(B) = \tfrac{1}{2}\cos(A+B) + \tfrac{1}{2}\cos(A-B)$$

When the RF signal and the LO are multiplied together, the mixer therefore produces products at two frequencies: one at RF + LO and the other at |RF − LO|. The sum product is easily removed with a low-pass filter, and the difference product becomes the IF.

Figure 1 shows a concrete example. A desired signal at 100 MHz is mixed with a 110 MHz LO. The difference product lands at |100 − 110| = 10 MHz, which is the IF, and the sum product at 210 MHz is filtered away.

<p align="center">
<img width="600" alt="RF and IF spectra for a 100 MHz RF signal mixed with a 110 MHz LO" src="https://github.com/user-attachments/assets/ffb5d347-3450-4330-87e2-0a3289ac29e7" />
</p>

*Figure 1. RF and IF spectra for a 100 MHz RF signal mixed with a 110 MHz LO, producing a 10 MHz IF.*

## The Image Problem

The example in Figure 1 hides a problem. Because the mixer responds only to the *difference* between its input and the LO, a signal at 120 MHz produces exactly the same output: |120 − 110| = 10 MHz. This second input frequency is the image. The image is a natural consequence of the multiplication identity that is central to the mixer's functionality, and it always lies 2·IF away from the desired RF, on the opposite side of the LO:

$$f_{image} = f_{RF} \pm 2f_{IF}$$

In the example, the image sits at 100 + 2(10) = 120 MHz. Spectral content from both the image and the desired RF lands in the same band at IF, with one of the two spectrally inverted (flipped in frequency). Once the two overlap, no later filter can separate them, so any signal power at the image frequency must be attenuated *before* the mixer. Traditionally, this is done with analog filtering.

## Why Analog Filtering Falls Short

Pre-mixer filtering immediately presents a challenge for two kinds of receivers. The first is receivers with a low IF, which is often required because analog-to-digital converters (ADCs) have limited sampling rates. The second is wideband receivers.

The difficulty for low IF comes from the Q-factor of analog filters. Q-factor is the ratio of a filter's center frequency to its bandwidth, so a higher Q means a sharper filter. Practical filters are limited in the Q they can achieve. Because the image always lies 2·IF away from the desired RF, a high RF combined with a low IF makes the image nearly inseparable from the RF in the analog domain. Removing it then becomes very difficult and eventually impossible.

Consider the 10 MHz IF from Figure 1 again. At an RF of 100 MHz, the image is 20 MHz away, a 20% offset that a simple filter can reject. At an RF of 6 GHz, the image is still only 20 MHz away, which is now a 0.33% offset. Rejecting it would require a filter with a Q in the hundreds to thousands. That is far beyond what compact LC or printed-circuit filters can achieve.

Wideband receivers face a second difficulty: the image moves every time the receiver retunes. They therefore need a suboctave pre-select filterbank. This is a bank of switched filters placed ahead of the mixer, each covering less than an octave (its upper edge is below twice its lower edge). The bank is large, lossy, and expensive. Raising the IF moves the image farther away, but it requires faster ADCs or a second conversion stage, which adds yet more hardware.

## The Image-Rejection Mixer

Because of these limits, many modern wideband receivers remove the image with methods that do not rely on analog filtering. One compelling architecture is the image-rejection mixer, also known as the Hartley architecture [1]. It relies on a second identity:

$$\cos(A)\sin(B) = \tfrac{1}{2}\sin(A+B) - \tfrac{1}{2}\sin(A-B)$$

The RF is split into two paths and fed into two separate mixers. One mixer is driven by the LO directly, and the other is driven by a copy of the LO shifted by 90°. Because of the sign difference between the two identities, the desired signal and the image come out of the two mixers with opposite relative phase. Shifting one mixer's output by a further 90° and then summing the two paths therefore adds the desired signal and cancels the image, as shown in Figure 2.

```mermaid
flowchart LR
    RFIN(["RF input"]) --> SPL["3 dB splitter"]
    SPL --> M1(("Mixer 1"))
    SPL --> M2(("Mixer 2"))
    LOSRC(["LO synthesizer"]) --> HYB["90° hybrid"]
    HYB -- "cos(ωt)" --> M1
    HYB -- "sin(ωt)" --> M2
    M1 --> LPF1["Low-pass filter"]
    M2 --> LPF2["Low-pass filter"]
    LPF2 --> PS["90° phase shift"]
    LPF1 --> SUM(("Σ"))
    PS --> SUM
    SUM --> OUT(["IF output (image cancelled)"])
```

*Figure 2. Block diagram of the Hartley image-rejection mixer, after [1].*

In practice, the cancellation is only as good as the match between the two paths. For small gain error ε and phase error θ (in radians), the image-rejection ratio (IRR) is approximately [1]:

$$\text{IRR} \approx \frac{4}{\epsilon^2 + \theta^2}$$

A 1% gain mismatch combined with a 1° phase mismatch gives an IRR of only about 40 dB. As a result, uncalibrated analog image-rejection mixers are typically limited to 30–40 dB of image rejection.

This performance also comes at a significant cost. The size, weight, power, and cost (SWaP-C) of the downconversion stage roughly doubles. A single mixer is replaced by the following components:

- a 3 dB splitter, a passive circuit (usually transmission-line based) that divides the input power equally between two outputs [4];
- a second mixer;
- a 90° hybrid, a four-port passive coupler whose two outputs are equal in amplitude but 90° apart in phase, used to generate the quadrature LO [4];
- a second 90° phase shifter at IF;
- a summing block.

In SWaP-C-constrained designs, there is therefore strong motivation to find an alternative architecture. It should achieve deep image rejection without bulky filterbanks or quadrature image-rejection mixing.

## How Zero-IF Avoids the Image

This is where the zero-IF architecture earns its keep. In a zero-IF receiver, also called a direct-conversion or homodyne receiver, the mixer is fed an LO at the same frequency as the desired RF, so RF − LO = 0. Since the image always lies 2·IF from the RF, it now lies 2·0 = 0 Hz away. The image and the desired signal occupy the same band, so there is no separate image frequency to filter. The idea is not new: homodyne reception dates back to the early days of radio. It became practical on a wide scale only once integrated circuits made matched I/Q paths cheap, and it is now standard in cellular handsets and software-defined radios [2], [3].

The image does not vanish entirely, however. With the LO at the center of the signal's band, the upper and lower halves of the signal's spectrum fold onto each other at 0 Hz, so each half is effectively the other's image. A single real mixer cannot separate them. The zero-IF receiver therefore uses a quadrature pair of mixers driven by a 0° and a 90° LO, producing an in-phase (I) output and a quadrature (Q) output, as shown in Figure 3. Together, I and Q form a complex signal that keeps positive and negative frequencies distinct.

In other words, zero-IF still uses the quadrature trick of the image-rejection mixer. The difference is where the paths are combined: the I and Q outputs are digitized directly and recombined in software, instead of by an analog phase shifter and summer. What zero-IF eliminates is the image-reject filter, the IF filter (often a bulky surface-acoustic-wave filter), the IF phase shifter, and, in multi-stage designs, entire conversion stages. The remaining baseband filters are simple low-pass filters that can be integrated on chip. This is why a complete zero-IF transceiver fits on a single integrated circuit [3].

```mermaid
flowchart LR
    ANT(["Antenna"]) --> LNA["LNA"]
    LNA --> SPL["Splitter"]
    SPL --> MI(("Mixer I"))
    SPL --> MQ(("Mixer Q"))
    LOSRC(["LO at f_RF"]) --> HYB["90° hybrid"]
    HYB -- "0°" --> MI
    HYB -- "90°" --> MQ
    MI --> BBI["Baseband LPF + amp"] --> ADCI["ADC (I)"]
    MQ --> BBQ["Baseband LPF + amp"] --> ADCQ["ADC (Q)"]
    ADCI --> DSP["DSP: DC removal, I/Q correction"]
    ADCQ --> DSP
    LOSRC -.->|"LO leakage"| ANT
```

*Figure 3. Simplified zero-IF receiver. The dashed line shows the LO leakage path responsible for DC offset and LO radiation.*

## Zero-IF Impairments

While this architecture sounds like a perfect solution to the image-rejection problem in theory, downconverting directly to DC introduces significant analog shortcomings. These shortcomings degrade the receiver's performance from the ideal case [2], [3]. They are summarized in Table 1 and described below.

*Table 1. Major zero-IF impairments and their typical mitigations.*

| Impairment | Cause | Effect | Typical mitigation |
|---|---|---|---|
| DC offset | LO leakage mixing with itself | Saturates baseband amplifiers and wastes ADC range | Analog DC correction plus digital DC estimation and subtraction |
| Flicker (1/f) noise | Low-frequency transistor noise | Raises the noise floor at the center of the signal | Larger devices, passive mixers, unused DC subcarrier |
| I/Q imbalance | Gain and phase mismatch between I and Q paths | Residual image and distorted constellation | Digital estimation and correction of gain and phase |
| Second-order intermodulation (IP2) | Even-order nonlinearity | Strong out-of-band signals land at baseband | Differential circuits and IP2 calibration |
| LO leakage and radiation | Poor reverse isolation | Interference to nearby receivers and DC offset | LNA isolation, shielding, and layout; cannot be fixed digitally |

### DC Offset from LO Self-Mixing

First and foremost, downconverting directly to DC introduces a significant DC offset into the system. Because the LO runs at the exact same frequency as the incoming RF, any LO signal leaking into the input path mixes with itself. This self-mixing generates a large DC voltage that can saturate the baseband amplifiers and blind the ADCs.

The scale of the problem is easy to see with typical numbers. With a 0 dBm LO and 60 dB of isolation, the leaked LO arrives at −60 dBm. A weak desired signal near sensitivity might be −100 dBm, so the leakage is about 40 dB stronger than the signal itself [1]. The offset cannot simply be filtered out with a high-pass filter, because the desired signal also has content at DC.

### Flicker (1/f) Noise

Placing the center of the downconverted signal at 0 Hz also subjects it to flicker noise. Flicker noise is a low-frequency noise produced by transistors, and its power density rises as 1/f toward DC [1]. It therefore corrupts the center of the received signal. Narrowband signals suffer most, because a large fraction of their bandwidth lies near DC.

### I/Q Imbalance

To extract data at 0 Hz, the receiver must split the signal into precisely matched I and Q analog paths. Any small mismatch between the two paths causes I/Q imbalance. Common sources include differences in trace length, differences in amplifier gain, and an LO phase shift that is not exactly 90°.

I/Q imbalance has two visible effects. First, it leaves a residual image, which follows the same IRR expression given for the image-rejection mixer. Second, it distorts the data constellation, which is the plot of received symbols on the I–Q plane that the demodulator uses to decide which bits were sent. The roughly 40 dB IRR from 1% and 1° of mismatch can limit the performance of dense modulation schemes such as 256-QAM.

### Second-Order Intermodulation (IP2)

The architecture is also highly vulnerable to second-order intermodulation distortion. Any even-order nonlinearity in the front end effectively squares its input. As a result, two strong out-of-band signals, or one amplitude-modulated blocker, generate a low-frequency product that lands directly on the baseband signal [2].

In a superheterodyne receiver, this product falls near DC and is far from the IF, so it is filtered away. In a zero-IF receiver, the baseband *is* DC, so the product overlaps the signal. Receivers are rated by their second-order intercept point (IP2), where a higher IP2 means better immunity to this effect.

### LO Leakage and Radiation

Because the LO sits inside the receive band, the front-end filter cannot block it. LO energy can therefore leak backward through the low-noise amplifier (LNA) and radiate out of the receiving antenna. This radiation interferes with nearby receivers and can violate regulatory emission limits [2]. The same leakage path is also the source of the DC offset described above.

## How Digital Signal Processing Corrects the Hardware

Ultimately, a zero-IF receiver is a highly flawed analog circuit. It functions well only because modern digital signal processors are fast enough to continuously estimate and subtract its hardware errors in real time.

**DC offset removal.** The receiver first applies a coarse analog correction, typically a small digital-to-analog converter that injects an opposing offset, to keep the ADCs out of saturation. It then estimates the remaining DC by averaging the I and Q samples over time and subtracts that estimate. This is equivalent to a very narrow digital notch at 0 Hz. Many standards also help by leaving the center frequency empty. For example, Wi-Fi's orthogonal frequency-division multiplexing (OFDM) signals carry no data on the DC subcarrier [6].

**I/Q imbalance calibration.** The receiver models its I/Q imbalance as a gain error ε and a phase error θ:

$$I_r = I, \qquad Q_r = (1+\epsilon)\left(Q\cos\theta + I\sin\theta\right)$$

A well-behaved received signal has I and Q components of equal power that are uncorrelated. Any measured difference from this condition therefore reveals the error directly:

$$(1+\epsilon)^2 = \frac{E[Q_r^2]}{E[I_r^2]}, \qquad \sin\theta = \frac{E[I_r Q_r]}{\sqrt{E[I_r^2]\,E[Q_r^2]}}$$

Once ε and θ are estimated, the processor inverts the model to recover the true Q:

$$Q = \frac{Q_r/(1+\epsilon) - I\sin\theta}{\cos\theta}$$

Because these estimates are updated continuously, the correction tracks drift with temperature and frequency. Digital calibration like this can push image rejection well beyond the 30–40 dB that analog matching alone achieves.

**A real example.** The Analog Devices AD9361 is a 70 MHz–6 GHz zero-IF transceiver used in popular software-defined radios such as the Ettus USRP B200/B210 and the ADALM-PLUTO. It runs RF and baseband DC-offset calibrations at power-up and continuous quadrature tracking calibration during operation, applying exactly the corrections described above [5]. IP2 errors are handled similarly in many chips, by digitally trimming the mixer balance. LO radiation is the one impairment that no amount of processing can undo: it must be controlled with LNA reverse isolation, shielding, and careful layout.

## Conclusion

The image is an unavoidable consequence of mixing: any mixer responds equally to signals 2·IF above and below its desired RF. Analog filtering removes the image only when the IF is large relative to the RF and the tuning range is narrow. The image-rejection mixer cancels the image without filtering, but it roughly doubles the downconversion hardware and is limited by path matching. The zero-IF receiver sets the IF to zero, so the image becomes the signal's own mirror, which I/Q mixing separates. This eliminates the image and IF filters and allows the entire receiver to be integrated on one chip. The price is a set of impairments: DC offset, flicker noise, I/Q imbalance, second-order intermodulation, and LO radiation. All of them except LO radiation are corrected largely in the digital domain. Zero-IF is therefore best understood as a trade: it exchanges analog hardware complexity for digital processing, a trade that has made it the dominant architecture in modern integrated radios.

## References

[1] B. Razavi, *RF Microelectronics*, 2nd ed. Upper Saddle River, NJ, USA: Prentice Hall, 2012.

[2] B. Razavi, "Design considerations for direct-conversion receivers," *IEEE Trans. Circuits Syst. II, Analog Digit. Signal Process.*, vol. 44, no. 6, pp. 428–435, Jun. 1997.

[3] A. A. Abidi, "Direct-conversion radio transceivers for digital communications," *IEEE J. Solid-State Circuits*, vol. 30, no. 12, pp. 1399–1410, Dec. 1995.

[4] D. M. Pozar, *Microwave Engineering*, 4th ed. Hoboken, NJ, USA: Wiley, 2012.

[5] Analog Devices, "AD9361 Reference Manual," UG-570, 2014.

[6] *IEEE Standard for Information Technology—Telecommunications and Information Exchange Between Systems—Local and Metropolitan Area Networks—Specific Requirements—Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*, IEEE Std 802.11-2020, 2021.