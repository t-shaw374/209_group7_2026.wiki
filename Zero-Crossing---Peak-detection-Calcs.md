# PEAK CURRENT AND ZERO CROSSING DETECTION
-Thomas Shaw
## Overview

**Purpose:** Derive timing and peak information from the conditioned signals.

- **Zero crossing (U5A, U8A):** converts the voltage signal (Vvm) into a digital square wave (VvmCZ) for the MCU, marking each voltage zero crossing
- **Peak current detection (U4A, D5, C18, R27):** precision peak detector on the current signal (Vim), output Vipk

| Ref | Value | Role |
|---|---|---|
| U5A | TLC082 | Unity-gain buffer for Vvm |
| C13 | Not fitted | Buffer output filter |
| R16 | 10 kΩ | Schmitt trigger input resistor |
| R17 | 390 kΩ | Schmitt trigger feedback (hysteresis) |
| U8A | TLC082 | Schmitt trigger comparator |
| U4A | TLC082 | Peak detector amplifier |
| D5 | SS34 | Peak detector diode |
| C18 | 4.7 µF | Peak hold capacitor |
| R27 | 22 kΩ | Discharge resistor |

**Signal levels (from gain selection):**
- Vvm: centred on 1.65 V, amplitude 1.12–1.39 V
- Vim: centred on 1.65 V, amplitude 0.38–1.36 V

# Zero Crossing Detection

## U5A: input buffer

Vvm is buffered by a unity-gain follower before the Schmitt trigger.

- Positive feedback through R17 pushes current back through R16 into whatever drives it:

```
I_R16(max) = (V_OH − V_in) / (R16 + R17) ≈ (4.3 − 0.26) / 400k ≈ 10 µA
```

- Without the buffer, this current would flow through R21 (1 kΩ) into the Vvm ADC node, adding up to ~10 mV of error that switches with the comparator state
- The buffer isolates the ADC measurement path from the comparator completely

### C13: not fitted

- A capacitor directly on a unity-gain follower output reduces phase margin and can cause oscillation (this was observed on the Vref buffer with C33)
- Vvm is already filtered by the active filter and the 1 kΩ / 10 nF output RC, so no extra filtering is needed

## U8A: Schmitt trigger

Non-inverting Schmitt trigger: the signal enters the + input through R16, with positive feedback through R17. The − input is tied to Vref (1.65 V).

The output switches when V+ crosses Vref:

```
V+ = V_in × R17/(R16 + R17) + V_out × R16/(R16 + R17) = Vref

V_in,threshold = Vref × (1 + R16/R17) − V_out × (R16/R17)

R16/R17 = 10k / 390k = 0.02564
```

### Output levels

The output only drives R17 (390 kΩ) and an MCU input, so the load is tiny and the TLC082 reaches its light-load swing:

```
V_OH ≈ 4.3 V
V_OL ≈ 0.18 V
```

### Thresholds

| Threshold | Output before switching | V_in | Relative to Vref |
|---|---|---|---|
| Rising (V_TH) | Low (0.18 V) | **1.688 V** | +38 mV |
| Falling (V_TL) | High (4.3 V) | **1.582 V** | −68 mV |

```
Hysteresis = (V_OH − V_OL) × R16/R17
           = (4.3 − 0.18) × 0.02564
           ≈ 106 mV   (~33 LSB)

Band centre = Vref × (1 + R16/R17) − (R16/R17) × (V_OH + V_OL)/2
            ≈ 1.635 V
```

- The band is centred ~15 mV below Vref, because the output midpoint (~2.24 V) is not equal to Vref

### Why 10 kΩ / 390 kΩ

- **Hysteresis vs signal:** 106 mV is 8–9% of the smallest peak-to-peak swing (2.24 V), so the comparator triggers reliably every cycle
- **Noise immunity:** 106 mV is well above the few mV of residual noise after filtering, so there is no chatter (multiple transitions) near the crossing
- **Small threshold offset:** a small R16/R17 ratio keeps both thresholds close to Vref, so detection stays close to the true zero crossing
- **Light loading:** the large R17 keeps feedback current to ~10 µA

### Timing offset

Detection happens slightly after the true zero crossing:

```
Phase delay = asin(V_offset / V_amplitude)
1° at 500 Hz = 5.56 µs
```

| Edge | Offset | Phase delay (worst case, amplitude 1.121 V) | Time |
|---|---|---|---|
| Rising | +38 mV | 1.9° | 10.7 µs |
| Falling | −68 mV | 3.5° | 19.3 µs |

At the largest amplitude (1.389 V), the rising-edge delay drops to 1.6°.

- The firmware triggers on the **rising edge**, which has the smaller error
- The zero crossing is used for timing and synchronisation. The ~2° delay is a fixed, known offset

### MCU interface

| Parameter | U8A output | ATmega328PB (5 V) | OK |
|---|---|---|---|
| High level | ≈ 4.3 V | V_IH ≥ 0.6 × V_CC = 3.0 V | ✅ |
| Low level | ≈ 0.18 V | V_IL ≤ 0.3 × V_CC = 1.5 V | ✅ |

- Drives an external interrupt pin directly, with no level shifting needed

# Peak Current Detection

## Circuit operation

Precision peak detector ("superdiode"):

- U4A drives D5 (SS34) into C18
- Feedback is taken **after** the diode, so the op-amp cancels the diode's forward voltage and Vipk tracks the true peak of Vim
- When Vim falls below Vipk, D5 is reverse-biased and C18 holds the peak
- R27 slowly discharges C18 so Vipk can follow a decreasing current

### Why SS34

- Schottky: low forward voltage, so U4A's output only needs to rise ~0.3 V above Vipk while charging
- Max Vipk = 1.65 + 1.36 = 3.01 V, so U4A's output reaches ~3.3 V, well within its ~4.1 V swing
- Fast switching, so it recovers quickly when the next peak arrives

## Droop analysis

```
τ = R27 × C18 = 22k × 4.7µ = 103 ms
```

C18 discharges towards **0 V**, not Vref, so the 1.65 V offset is included in the voltage that decays:

```
ΔV per cycle = Vipk × (1 − e^(−T/τ))
             = Vipk × (1 − e^(−2ms / 103ms))
             = Vipk × 1.92%
```

| Case | I_pk | Vipk | Droop per cycle | % of signal amplitude | Average error |
|---|---|---|---|---|---|
| 1 | 842 mA | 3.01 V | 58 mV | 4.2% | ~2.1% |
| 2 | 689 mA | 2.77 V | 53 mV | 4.7% | ~2.4% |
| 3 | 230 mA | 2.03 V | 39 mV | **10.3%** | ~5.2% |
| 4 | 281 mA | 2.11 V | 40 mV | **8.8%** | ~4.4% |

- Droop is worst **relative to small currents**, because most of Vipk is the fixed 1.65 V offset
- At light load, the average error reaches the ±5% accuracy limit on its own
- SS34 reverse leakage adds further discharge on top of R27's ~90–140 µA. Schottky leakage rises sharply with temperature, so this error is unpredictable

## Time constant trade-off

| τ | Droop (case 3) | Time to follow a load decrease (5τ) |
|---|---|---|
| 103 ms (fitted) | 10% | 0.5 s |
| 1 s | ~1% | 5 s ❌ |

- Less ripple needs a longer τ, which makes Vipk too slow to follow load changes within the 1 s display update
- Both requirements can't be met with a simple RC peak detector

## Decision: peak calculated in firmware

The current waveform is already sampled for RMS and power calculation, so peak current is calculated from those samples. The hardware peak detector is not used for measurement.

### Why not the maximum sample

```
ADC rate = 10 kHz, shared between 2 channels → 5 kHz per channel
Samples per 500 Hz cycle = 10  → one every 36°
Worst-case sample position = 18° from true peak

Error = 1 − cos(18°) = 4.9%
```

- This would use nearly the whole ±5% budget

### Method used

```
I_pk = √2 × I_rms
```

- I_rms is already calculated (sum of squares) for the power measurement
- Exact for a sinusoidal current, which applies here since the load is linear (RL)
- Averaging over many cycles suppresses noise
- **Cross-check:** the 500 Hz ±2% source is not synchronised to the ADC, so sample phases drift from cycle to cycle. The maximum sample over many cycles converges to the true peak

# Summary

| Block | Component | Value | Reason |
|---|---|---|---|
| Zero crossing | U5A | Follower | Isolates Vvm ADC path from comparator feedback current |
| Zero crossing | C13 | Not fitted | Capacitive load on follower can oscillate |
| Zero crossing | R16 / R17 | 10 kΩ / 390 kΩ | 106 mV hysteresis, thresholds within +38 / −68 mV of Vref |
| Zero crossing | U8A | Schmitt trigger | Clean square wave for MCU interrupt |
| Peak detect | D5 | SS34 | Low V_F, fast recovery |
| Peak detect | C18 / R27 | 4.7 µF / 22 kΩ | τ = 103 ms, 0.5 s settling |
| Peak detect | — | Not used | 4–10% droop; peak calculated as √2 × I_rms in firmware |

| Parameter | Value |
|---|---|
| Hysteresis | 106 mV |
| Rising threshold | 1.688 V (1.9° delay worst case) |
| Falling threshold | 1.582 V (3.5° delay worst case) |
| Peak detector droop | 1.92% of Vipk per cycle |

## References

- [TI TLC082 datasheet (SLOS254)](https://www.ti.com/lit/ds/symlink/tlc082.pdf)