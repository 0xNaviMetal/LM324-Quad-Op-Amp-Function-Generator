# LM324 Quad Op-Amp Function Generator

A low-cost, hardware-based analog signal generator capable of producing Square, Triangle, and Sine waveforms simultaneously using a single LM324 Quad Operational Amplifier IC.

---
<img src="ASSETS/1.png" width="400" alt="">
## 📌 Features & Specifications

* **Core IC:** LM324 Quad Op-Amp
* **Output Waveforms:** Square Wave, Triangle Wave, Sine Wave (approximate)
* **Power Supply:** Dual supply (**±5V** to **±15V**)
* **Frequency Tuning:** On-board **100 kΩ** potentiometer

---
<img src="ASSETS/3.jpg" width="400" alt="">
## 🛠 Circuit Architecture & Working Principle

The circuit operates in three cascaded processing stages utilizing three of the four operational amplifiers inside the LM324 IC:

```text
┌─────────────────────────┐      ┌─────────────────────────┐      ┌─────────────────────────┐
│        STAGE 1          │      │        STAGE 2          │      │        STAGE 3          │
│ Square Wave Generator   ├─────►│ Triangle Wave Integrator├─────►│   Sine Wave Integrator  │
│ (Relaxation Oscillator) │      │  (Inverting Integrator) │      │  (Low-Pass Shaping)     │
└────────────┬────────────┘      └────────────┬────────────┘      └────────────┬────────────┘
             ▼                                ▼                                ▼
    [ Square Wave Out ]              [ Triangle Wave Out ]              [ Sine Wave Out ]
```
<img src="ASSETS/5.png" width="400" alt="">
### Stage 1: Square Wave Generator (Relaxation Oscillator)
* **Op-Amp Pins:** 1 (Output), 2 (Inverting Input), 3 (Non-Inverting Input)
* **Mechanism:** Configured as a Schmitt trigger relaxation oscillator. The non-inverting input provides positive feedback to set upper and lower threshold levels, while the inverting input charges/discharges a **1 µF** capacitor.

### Stage 2: Triangle Wave Generator (Inverting Integrator)
* **Op-Amp Pins:** 7 (Output), 6 (Inverting Input), 5 (Non-Inverting Input)
* **Mechanism:** Integrates the constant voltage levels of the square wave output from Stage 1. Integrating a constant step voltage yields a linear voltage ramp, converting the square wave into a clean triangular wave.
* **Component Values:** **10 kΩ** input resistor, **33 nF** feedback capacitor, and a **100 kΩ** resistor in parallel for DC bias stability.

### Stage 3: Sine Wave Integrator & Shaper
* **Op-Amp Pins:** 8 (Output), 9 (Inverting Input), 10 (Non-Inverting Input)
* **Mechanism:** Acts as a secondary integrator / active low-pass filter stage. It attenuates the higher-order odd harmonics present in the triangle wave, rounding off the sharp triangular peaks to produce a smooth, continuous sinusoidal approximation.
* **Component Values:** **100 kΩ** input resistor, **10 nF** capacitor, and **220 kΩ** feedback resistor.

---
<img src="ASSETS/4.jfif" width="400" alt="">
## 🎛 Role of the Potentiometer

The **100 kΩ** potentiometer in Stage 1 serves as the **Frequency Control Adjustment**:

$$\tau = R_{\text{pot}} \cdot C_1$$

* **How it works:** It varies the resistance in the charging/discharging loop of the Stage 1 relaxation oscillator capacitor (**1 µF**).
* **Effect:**
  * **Decreasing resistance** lowers the $RC$ time constant $\tau$, causing the capacitor to charge/discharge faster, which increases the output frequency.
  * **Increasing resistance** lengthens $\tau$, which decreases the output frequency.

Because Stage 2 and Stage 3 are driven directly by Stage 1, adjusting this potentiometer changes the frequency across all three output waveforms simultaneously.

---

## 📷 Hardware Implementation
<img src="ASSETS/2.jpg" width="400" alt="">
The circuit is built on a standard **50 × 70 mm** perfboard/prototyping board with female headers broken out for input power and waveform output connections.

---

## 📄 License

This project is open-source and available under the MIT License.
