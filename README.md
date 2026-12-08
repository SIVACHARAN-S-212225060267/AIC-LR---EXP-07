# 7.-Design-and-Implement-Sine-wave-Generator-RC-Phase-shift-Wein-bridge-Oscillator-using-Op-amp

**Name:** Sivacharan S  |  **Register No.:** 212225060267  |  **Course:** 19EC537 – Analog Integrated Circuits

## AIM
To construct an RC phase shift oscillator and a Wien bridge oscillator to generate a sine wave using an op-amp.

## APPARATUS REQUIRED
| S.No | Name of the Apparatus | Range | Quantity |
|---|---|---|---|
| 1 | Function Generator | 3 MHz | 1 |
| 2 | DSO | 30 MHz | 1 |
| 3 | Dual RPS | (0–30) V | 1 |
| 4 | Op-amp | µA741 | 1 |
| 5 | Bread Board | – | 1 |
| 6 | Resistors | 1K, 3.3K, 1.5K, 33K, 15K, 1MΩ | 2 |
| 7 | Capacitor | 0.1 µF | 3 |
| 8 | Connecting wires and probes | As required | – |

## THEORY
**RC PHASE SHIFT OSCILLATOR:** The RC phase shift oscillator produces a total phase shift of 360° in two parts. Each RC pair in the feedback network produces a 60° phase shift, and with three pairs the network gives 180°. The feedback is applied to the inverting terminal of the op-amp, which produces another 180°, giving a total of 360°. The frequency of oscillation is fo = 1 / (2π√6 RC). If an inverting amplifier is used, the gain must be at least 29 to ensure sustained oscillations.

**WIEN BRIDGE OSCILLATOR:** A bridge circuit with series and parallel RC combinations is used to achieve the required phase shift of 0°. When the bridge is balanced, the phase shift of 0° is achieved and the feedback signal is connected to the positive terminal of the op-amp. The op-amp therefore acts as a non-inverting amplifier and the feedback network does not provide any phase shift. The frequency of oscillation is fo = 1 / (2πRC).

## DESIGN
**RC phase shift oscillator:** fo = 1 / (2π√6 RC), Rf ≥ 29 R1.
Take C = 0.1 µF and fo ≈ 200 Hz. Then R = 1 / (2π√6 fo C) = 3.3 kΩ. Choose R = 3.3 kΩ.
To prevent loading, R1 > 10 R, so R1 = 10 R = 33 kΩ. Rf = 29 R1 ≈ 1 MΩ.

**Wien bridge oscillator:** Select fo = 1 kHz, fo = 1 / (2πRC). Gain A = 1 + (Rf / R1) = 3, so Rf = 2 R1.
Assume C = 0.1 µF. Then R = 1 / (2π × 1 × 10³ × 0.1 × 10⁻⁶) = 1.59 kΩ.
Assume R1 = 10 R = 15 kΩ, then Rf = 2 R1 = 30 kΩ.

## PROCEDURE
1. Connect the circuit as shown in the figure with the design values.
2. Observe the output waveform using a DSO. To obtain a sine wave, adjust Rf.
3. Measure the output wave frequency and amplitude.

---

# LAB RECORD PAGES

## AIM AND APPARATUS
![Aim and apparatus](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-07/main/page-01.jpg)

## RC PHASE SHIFT OSCILLATOR – CIRCUIT DIAGRAM, MODEL GRAPH AND TABULATION
![RC phase shift – circuit, model graph, tabulation](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-07/main/page-02.jpg)

## RC PHASE SHIFT OSCILLATOR – GRAPH
![RC phase shift graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-07/main/page-03.jpg)

## WIEN BRIDGE OSCILLATOR – CIRCUIT DIAGRAM, MODEL GRAPH AND TABULATION
![Wien bridge – circuit, model graph, tabulation](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-07/main/page-04.jpg)

## RESULT
![Result](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-07/main/page-05.jpg)

Thus the RC phase shift and Wien bridge oscillators were designed and tested using op-amp IC 741.
