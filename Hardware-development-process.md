# HARDWARE TESTING PROCESS
-Thomas Shaw
## Overview

**Purpose:** Verify the hardware in stages, from individual components through to the full signal chain, so faults can be traced to a single block.

**Test order:**
1. Component values before soldering
2. Incremental assembly, testing each block before the next is soldered
3. Power stage (7 V, 5 V, 3.3 V rails) under different loads
4. Microcontroller operation
5. OLED display
6. Signal conditioning (voltage gain, filter phase)

**Equipment:**

| Equipment | Use |
|---|---|
| Portable multimeter | Component values (approximate) |
| AC source | System power (12.8 Vrms and 13.9 Vrms tested) |
| Oscilloscope | Rail voltages, signal waveforms, pin toggling |
| Load resistors (100 Ω, 17 Ω) | Medium and heavy load tests |

# Values Tested Before Soldering

Measured with a portable multimeter, so readings are approximate.

### Measurement stage (source, shunt, voltage divider)

| Item Name (Altium) | Theoretical value | Portable multimeter reading (inaccurate) |
|---|---|---|
| R6, R7 (shunt) | 1 Ω | 1.3 Ω raw, 1.0 Ω after subtracting lead resistance |
| R4 | 270 kΩ | 269.6 kΩ |
| R8 | 15 kΩ | 14.9 kΩ |

- **Shunt resistors:** the multimeter read 0.3 Ω with its probes shorted together, from probe lead and contact resistance. Subtracting this gives 1.3 − 0.3 = **1.0 Ω**. For low resistances this offset is a large part of the reading, so it must be subtracted
- **Divider ratio:** 14.9 / (269.6 + 14.9) = 0.05237, vs 0.05263 designed (−0.5%). This would give a slightly lower voltage channel gain, within the accuracy budget and correctable in calibration

### Signal conditioning (op-amp stages)

| Item Name (Altium) | Theoretical value | Portable multimeter reading (inaccurate) |
|---|---|---|
| R19, R23 | 100 kΩ | 99.8, 99.6 (kΩ) |
| R22 | 68 kΩ | 67.8 kΩ |
| R20 | 82 kΩ | 82.3 kΩ |
| R9, R10 | 10 kΩ | 9.99, 10.0 (kΩ) |
| R11, R12 | 33 kΩ | 33.01, 33.03 (kΩ) |
| D7, D9, D10, D11 (3.3 V Zener) | Forward ~0.7 V, reverse breakdown ~3.3 V | Forward 0.7 V, reverse 2.4 V |

- **Gain resistor matching:** the current amplifier ratios R11/R9 = 3.304 and R12/R10 = 3.303 match to within 0.03%. The voltage amplifier ratios R19/R20 = 1.213 and R23/(R22 + R_th) ≈ 1.218 match to within ~0.4%. Both give good common-mode rejection
- **Zener reverse reading:** 2.4 V is below the 3.3 V rating because the multimeter's diode test current (~1 mA) is much smaller than the Zener's datasheet test current (typically 5 mA). Low-voltage Zeners have a soft knee, so they start conducting below V_Z at low current. The reading confirms the Zeners are not shorted or open

### Filters

| Item Name (Altium) | Theoretical value | Portable multimeter reading (inaccurate) |
|---|---|---|
| C9, C10 | 330 pF | Below meter resolution |
| C14, C16 | 100 pF | Below meter resolution |
| R13, R21 | 1 kΩ | 0.999, 0.999 (kΩ) |
| C11, C30 | 10 nF | ~13 nF, ~13 nF |

- The portable multimeter cannot resolve capacitances in the pF range. These values were verified by the filter phase test instead
- **C11, C30:** read ~30% high. The same meter reads 100 nF parts ~4 nF low, so on small values a fixed offset (e.g. probe and range capacitance) becomes a large percentage. Both read the same, so even if the true value were 13 nF, both RC filters would shift equally (fc ≈ 12.2 kHz, ~2.3° at 500 Hz). The phase between the voltage and current channels would stay matched

### Offset (Vref) generation

| Item Name (Altium) | Theoretical value | Portable multimeter reading (inaccurate) |
|---|---|---|
| R25, R26 | 10 kΩ | 9.99, 9.99 (kΩ) |
| C15, C17 | 100 nF | See decoupling note |
| C33 | — | Not fitted |

- R25 and R26 are matched, so Vref = 3.3 × 9.99 / (9.99 + 9.99) = exactly half the 3.3 V rail (1.65 V)

### Zero crossing

| Item Name (Altium) | Theoretical value | Portable multimeter reading (inaccurate) |
|---|---|---|
| R16 | 10 kΩ | 10.01 kΩ |
| R17 | 390 kΩ | 390.2 kΩ |
| C13 | — | Not fitted |

- Measured ratio R16/R17 = 0.02565, giving a hysteresis band of ~106 mV, the same as designed

### Peak detection

| Item Name (Altium) | Theoretical value | Portable multimeter reading (inaccurate) |
|---|---|---|
| R27 | 22 kΩ | 22.3 kΩ |
| C18 | 4.7 µF | 5.2 µF |
| D5 (SS34) | Vf < 0.5 V, reverse OL | Not recorded (same part as CR2: Vf = 0.268 V, reverse OL) |

- Measured τ = 22.3k × 5.2µ = 116 ms (vs 103 ms designed). This reduces droop slightly, but the peak detector is not used for measurement

### 7V from buck

| Item Name (Altium) | Theoretical value | Portable multimeter reading (inaccurate) |
|---|---|---|
| CR1 (1N4007) | Vf < 1.1 V, reverse OL | Vf = 0.59 V, reverse OL |
| R2, R3, R18 | 4.7 Ω | 4.8, 4.8, 4.7 (Ω) |
| C1 | 2.2 nF | 2 nF |
| C3, C6 | 100 nF | 96.0, 96.4 (nF) |
| C4, C32, C5 | 220 µF | 222.6, 221, 222 (µF) |
| C2 | 100 µF | 101.1 µF |
| D2 (M7) | Vf < 1.1 V, reverse OL | Vf = 0.625 V, reverse OL |
| CR2 (SS34) | Vf < 0.5 V, reverse OL | Vf = 0.268 V, reverse OL |
| R1 (top) | 4.7 kΩ | 4.7 kΩ |
| R5 (bottom) | 1 kΩ | 1 kΩ |
| L1 | 47 µH | DCR ≈ 0 Ω (continuity check only, multimeter cannot measure inductance) |

- The diode forward voltages are lower than the datasheet values because the multimeter's diode test uses a very small current (~1 mA). Datasheet values are specified at much higher currents
- R2, R3, R18 readings (4.7–4.8 Ω) include the same ~0.3 Ω lead offset as the shunt measurement, so the true values are slightly below 4.7 Ω

### 5V, 3.3V lines

| Item Name (Altium) | Theoretical value | Portable multimeter reading (inaccurate) |
|---|---|---|
| C19, C20, C34, C35 | 47 µF | 52.2, 51.6, 52.4, 52.8 (µF) |

### MCU support

| Item Name (Altium) | Theoretical value | Portable multimeter reading (inaccurate) |
|---|---|---|
| C21, C22 | 22 pF | Below meter resolution |
| R24 | 470 Ω | 472 Ω |
| D4 (LED) | Vf ≈ 2.0 V | Not recorded |
| R14, R15 | — | Not fitted |

- C21, C22 were verified by functional testing: the crystal oscillates and the MCU runs (LED flash and pin toggle tests)

### Decoupling / pull-up

| Item Name (Altium) | Theoretical value | Portable multimeter reading (inaccurate) |
|---|---|---|
| Decoupling caps (all) | 100 nF | 95.4, 96.4, 97.2, 95.1... (nF) |
| R28 (reset pull-up) | 10 kΩ | 9.99, 9.99 (kΩ) |

**Note:** all 100 nF capacitors read consistently around 4 nF under their nominal value (95–97 nF). Because the offset is the same across every part, it is most likely a systematic error in the portable multimeter's capacitance range, not a fault in the capacitors.

### Not testable with a multimeter

| Item Name (Altium) | Verified by |
|---|---|
| U1 (LM2596), V1, V2 (LM1117) | Power stage testing |
| U4, U5, U8 (TLC082) | Signal conditioning testing |
| U2 (ATmega328PB), Y1 | Microcontroller testing |
| U7 (TXS0108E) | Not yet tested |

# Assembly Stages

The board was assembled and tested incrementally. Each block was powered and checked before the next was soldered, so any fault could be traced to the most recently added section. The order follows the signal and power flow: each stage only depends on stages already verified.

| Stage | Block | Depends on |
|---|---|---|
| 1 | 7 V buck converter | AC source |
| 2 | 5 V and 3.3 V regulators | 7 V rail |
| 3 | Offset (Vref) generation | 3.3 V rail |
| 4 | ATmega328PB and support circuitry | 5 V rail |
| 5 | Voltage divider and shunts | AC source |
| 6 | Op-amp amplifiers | 5 V rail, Vref, divider and shunts |
| 7 | Output RC filters | Op-amp outputs |
| 8 | Active filter capacitors | Op-amp amplifiers |
| 9 | Zero crossing and peak detection | Filtered Vvm and Vim |
| 10 | TXS0108E level shifter | 5 V and 3.3 V rails, MCU |

## Stage 1: 7 V buck converter

**Soldered:** rectifier (CR1), current limiting resistors (R2, R3, R18), bulk capacitors (C2, C32, C4), LM2596 buck converter, feedback (R1, R5, C1), inductor (L1), catch diode (CR2), output capacitors (C5, C6), reverse-polarity diode (D2), power LED (R24, D4)

**Tested before continuing:**
- 7 V present on TP5 and power LED lit
- 7 V rail smooth at 12.8 Vrms and 13.9 Vrms, under no load, 100 Ω and 17 Ω (see Power Stage Testing)

## Stage 2: 5 V and 3.3 V regulators

> **[PHOTO: PCB aft
<img width="3024" height="4032" alt="IMG_0916" src="https://github.com/user-attachments/assets/a2638595-f7b4-43c7-bd1c-ee2fe50ededa" />
er buck, 5 V and 3.3 V regulators]**

**Soldered:** LM1117-5.0 (V1), LM1117-3.3 (V2), input and output capacitors (C19, C20, C34, C35)

**Tested before continuing:**
- 5 V rail under light, 100 Ω and 17 Ω loads
- 3.3 V rail under light load

## Stage 3: Offset (Vref) generation

**Soldered:** divider (R25, R26), C15, C17, Vref buffer (U8B)
<img width="3024" height="4032" alt="IMG_0920" src="https://github.com/user-attachments/assets/ce5a9dbf-9bd6-4273-8762-3a8baa1b3eee" />

**Tested before continuing:**
- Vref ≈ 1.65 V on TP2, with no oscillation (C33 left unfitted)

## Stage 4: ATmega328PB and support circuitry

> **[PHOTO: PCB with
<img width="3024" height="4032" alt="IMG_0920" src="https://github.com/user-attachments/assets/36092514-119d-4672-8c35-580c6f814472" />
 offset, ATmega and headers soldered]**

**Soldered:** ATmega328PB, crystal (Y1, C21, C22), reset circuit (R28, C31), MCU decoupling (C23, C24, C25), headers

**Tested before continuing:**
- MCU programmed through the ISP header
- LED flash and pin toggle (see Microcontroller Testing)
- OLED display over I²C (see OLED Display Testing)

## Stage 5: Voltage divider and shunts

**Soldered:** shunt resistors (R6, R7), voltage divider (R4, R8)

**Tested before continuing:**
- Vis (TP3) and Vvs (TP4) present on the scope, proportional to the load current and source voltage
- Checking the sensed signals first meant any later fault could be isolated to the amplifiers

## Stage 6: Op-amp amplifiers (no filters)

> **[PHOTO: PCB after op-amps, no filter]**
<img width="3024" height="4032" alt="IMG_0942" src="https://github.com/user-attachments/assets/ef17d454-3814-40f3-b4d1-e8181f8fbf2a" />

**Soldered:** U4 and U5 (TLC082), current amplifier resistors (R9–R12), voltage amplifier resistors (R19, R20, R22, R23), input clamps (D7, D9, D10, D11), op-amp decoupling

**Tested before continuing:**
- Voltage gain matches the design (see Voltage Channel Gain)
- Current gain matches the design (photos lost)

**Why without the filters:** the amplifier gain was verified first on its own, so any change seen after adding the filters could be attributed to the filters alone.

## Stage 7: Output RC filters

**Soldered:** R13 / C11 (current channel), R21 / C30 (voltage channel)

**Tested before continuing:**
- Gain at 500 Hz unchanged
- No visible phase shift added (expected ~1.8°, ~10 µs)

## Stage 8: Active filter capacitors

> **[PHOTO: PCB with filter capacitors]**
<img width="3024" height="4032" alt="IMG_0954" src="https://github.com/user-attachments/assets/2ff61875-4c93-49a0-b664-3d45c6a38a3a" />

**Soldered:** C9, C10 (current channel), C14, C16 (voltage channel)

**Tested before continuing:**
- Gain at 500 Hz unchanged
- No visible phase difference introduced (see Filter Phase)

**Why the filters were added in two steps:** adding the passive RC first, then the active filter, meant each pole could be checked separately. If a phase or gain problem appeared, it could be traced to one filter rather than both.

## Stage 9: Zero crossing and peak detection

**Soldered:** zero crossing (U5A buffer, R16, R17, U8A Schmitt trigger), peak detector (U4A, D5, C18, R27). C13 not fitted.

**Why after the filters:** both circuits take their input from the filtered outputs (Vvm and Vim), so these had to be verified first.

## Stage 10: TXS0108E level shifter

> **[PHOTO: Final PCB]**

**Soldered:** TXS0108E (U7), decoupling (C7, C8)

**Why last:** it is only needed for ESP32 communication, which does not affect the measurement chain.

# Power Stage Testing

## Load conditions

| Load | 7 V rail current | 5 V rail current | Represents |
|---|---|---|---|
| None | ~0 mA | ~0 mA | Idle |
| 100 Ω (medium) | 70 mA | 50 mA | Typical system load (~72 mA) |
| 17 Ω (heavy) | 412 mA | 294 mA | Peak burst load (~366 mA) |

```
I = V_rail / R_load
```

- The 17 Ω load on the 7 V rail draws slightly more than the designed peak, so it tests the buck converter with some margin

## 7 V rail

Tested at two source voltages, near the low end and the middle of the 12.6–15.4 Vrms range, to check line regulation.

### 12.8 Vrms



> **[PHOTO: 7 V rail, 12.8 Vrms, no load]**
<img width="4032" height="3024" alt="IMG_0910" src="https://github.com/user-attachments/assets/e57797ac-4e59-4d64-938b-7b550bb49741" />

> **[PHOTO: 7 V rail, 12.8 Vrms, 100 Ω load]**
<img width="4032" height="3024" alt="IMG_0912" src="https://github.com/user-attachments/assets/70ab1a9b-4eb4-46c1-aea2-7d3ace595c97" />

> **[PHOTO: 7 V rail, 12.8 Vrms, 17 Ω load]**
<img width="4032" height="3024" alt="IMG_0914" src="https://github.com/user-attachments/assets/f420ee65-0d32-44dc-8a60-a88a8fa01089" />

### 13.9 Vrms

> **[PHOTO: 7 V rail, 13.9 Vrms, no load]**
<img width="4032" height="3024" alt="IMG_0911" src="https://github.com/user-attachments/assets/e297ad29-5721-4b38-80f6-43bdfbb5fdc2" />

> **[PHOTO: 7 V rail, 13.9 Vrms, 100 Ω load]**
<img width="4032" height="3024" alt="IMG_0913" src="https://github.com/user-attachments/assets/de5da78d-b2b2-4470-aece-5e3feb054fea" />

> **[PHOTO: 7 V rail, 13.9 Vrms, 17 Ω load]**
<img width="4032" height="3024" alt="IMG_0915" src="https://github.com/user-attachments/assets/c856dceb-7ab7-42cc-9ace-2f05b8100d4c" />


**Result:**
- The 7 V rail is smooth at both source voltages and all three loads
- The output does not change with source voltage (line regulation) or with load (load regulation)
- At 12.8 Vrms and 412 mA, the rectified input stays high enough for the LM2596 to regulate, which confirms the current limiting resistors and bulk capacitance are sized correctly

## 5 V rail

> **[PHOTO: 5 V rail, 100 Ω load]**
<img width="4032" height="3024" alt="IMG_0918" src="https://github.com/user-attachments/assets/258a487c-4973-49f4-8f94-25e72bc1ab81" />

> **[PHOTO: 5 V rail, 17 Ω load]**
<img width="4032" height="3024" alt="IMG_0919" src="https://github.com/user-attachments/assets/ba1b52f4-395b-4699-b6bb-db8628292efd" />

**Result:**
- The 5 V rail stays smooth from light load up to 294 mA
- At 294 mA the LM1117-5.0 dissipates about (7 − 5) × 0.294 ≈ 0.59 W. It continued to regulate with no sign of thermal shutdown

## 3.3 V rail

> **[PHOTO: 3.3 V rail, light load]**
<img width="4032" height="3024" alt="IMG_0917" src="https://github.com/user-attachments/assets/48b241e7-bc2b-4ee5-a3ef-3dab378336d0" />

**Result:**
- The 3.3 V reference rail is smooth under its normal light load (AREF and the Vref divider)
- This rail is only ever lightly loaded by design, so a heavy-load test was not needed

## Vref

> **[PHOTO TO TAKE: Vref on TP2, with 3.3 V rail measurement]**

**Result:** TBD (Vref and the ratio Vref / V_3.3V, expected 0.500)

# Microcontroller Testing

## LED flash

> **[PHOTO: ATmega328PB flashing LED]**
<img width="3024" height="4032" alt="IMG_0921" src="https://github.com/user-attachments/assets/1dd3749c-e732-4690-b722-5991ed307c32" />

- Confirms the ATmega328PB is powered, programmed through the ISP header, and running code

## Pin toggle

> **[PHOTO: Pin toggling on oscilloscope]**

> **[PHOTO TO TAKE: Pin toggle with scope frequency measurement shown]**
<img width="4032" height="3024" alt="IMG_0922" src="https://github.com/user-attachments/assets/6b33de23-6155-4ec4-9866-1a98d4c53a33" />

- Confirms the I/O pins drive full logic levels (0 V to 5 V)
- The toggle frequency confirms the clock configuration (16 MHz crystal ÷ 8 = 2 MHz system clock)

# OLED Display Testing

> **[PHOTO: OLED display test]**
<img width="4032" height="3024" alt="IMG_0925" src="https://github.com/user-attachments/assets/09a983d2-402e-42db-99c4-20808c6517de" />

- Confirms I²C communication between the MCU and the display
- Confirms the screen module's on-board pull-ups work without R14/R15 fitted

# Signal Conditioning Testing

## Voltage channel gain

> **[PHOTO: Voltage channel gain]**
<img width="3024" height="4032" alt="IMG_0935" src="https://github.com/user-attachments/assets/7659c137-43f9-411d-ba3f-dd280f18fd81" />

The source is not a perfect sine wave, so its peak cannot be calculated from the RMS value. The expected output is calculated from the **measured source peak** instead:

```
Vvm(pk) = 0.0641 × V_source(pk)      (centred on 1.65 V)

Measured gain = Vvm(pk) / V_source(pk)      (design: 0.0641 V/V)
```

| Source (Vrms) | Measured source peak | Expected Vvm amplitude | Measured Vvm amplitude | Measured gain |
|---|---|---|---|---|
| 12.8 Vrms | TBD | 0.0641 × V_pk | TBD | TBD |
| 13.9 Vrms | TBD | 0.0641 × V_pk | TBD | TBD |

- Measure the source peak and Vvm peak from the same scope capture, using the Vmax/Vmin readouts
- Comparing peak to peak (or comparing the waveform shapes) tests the gain without assuming a sine wave
- Any distortion on the source should appear scaled down but with the same shape on Vvm, which also confirms the filters are not distorting it

## Current channel gain

> **[PHOTO TO TAKE: Vis (TP3) and Vim (TP9) together, with load and source voltage noted]**

- Original photos of this test were lost, so it is to be re-tested
- The cleanest test is to measure **Vis** directly (the shunt voltage), so no assumption about the source waveform is needed:

```
Vim(pk) − 1.65 V = 3.3 × Vis(pk)

Measured gain = (Vim(pk) − Vref) / Vis(pk)      (design: 3.3 V/V)
Overall:        1.65 V/A  (0.5 Ω shunt × 3.3)
```

| Load on P2 | Measured Vis (pk) | Expected Vim amplitude (3.3 × Vis) | Measured Vim amplitude | Measured gain |
|---|---|---|---|---|
| 100 Ω | TBD | TBD | TBD | TBD |
| 33 Ω | TBD | TBD | TBD | TBD |

- Keep the load within the 7.5 VA spec. Above that, Vim exceeds its ±1.4 V design swing and clips (e.g. a purely resistive 17 Ω at ~14 Vrms is ~11 VA)
- As a rough guide, Vis(pk) ≈ V_source(pk) × 0.5 / (R_load + 0.5) for a resistive load

**Result:** TBD

## Filter phase

> **[PHOTO: Filter phase comparison, no phase difference]**
<img width="4032" height="3024" alt="IMG_0952" src="https://github.com/user-attachments/assets/9067d038-d9d6-4c8a-8649-a5a07d978790" />
<img width="4032" height="3024" alt="IMG_0953" src="https://github.com/user-attachments/assets/fbd3f1ce-cbcf-4eb3-ba4b-d9776bca8580" />


- Expected phase lag at 500 Hz: about 3.6° (active filter + output RC), which is only ~20 µs
- At typical scope timebases this is a tiny fraction of a division, so it is not visible
- **Result:** no visible phase difference was introduced by the filters, as designed. The 15.9 kHz cutoff, 1.5 decades above 500 Hz, keeps the phase shift negligible

# Zero Crossing Testing

> **[PHOTO TO TAKE: Vvm (TP10) and VvmCZ (TP8) overlaid]**

| Test | Expected | Measured |
|---|---|---|
| VvmCZ waveform | 500 Hz square wave | TBD |
| High level | ≈ 4.3 V | TBD |
| Low level | ≈ 0.18 V | TBD |
| Rising threshold (on Vvm) | ≈ 1.688 V | TBD |
| Falling threshold (on Vvm) | ≈ 1.582 V | TBD |
| Chatter at transitions | None | TBD |

# Level Shifter Testing

> **[PHOTO TO TAKE: ESP32 UART/SPI signal on both the 5 V and 3.3 V sides of U7]**

**Result:** TBD