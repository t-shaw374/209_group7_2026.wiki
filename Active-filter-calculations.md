## Overview

**Purpose:** Subtract the two input signals (Vvs and Vis), apply gain, and low-pass filter the result before measurement. Find the frequency response (Bode plot) and choose component values.

- **Input:** 500 Hz source signals, Vis (inverting) and Vvs (non-inverting)
- **Output:** filtered difference signal, offset by the 1.65 V reference
- **Supply:** 5 V and GND (U5B)

## Circuit

| Item | Description |
|---|---|
| U5B | Op-amp, 5 V supply |
| Vis | Signal input, through R20 to the inverting input |
| Vvs | Signal input, through R22 to the non-inverting input |
| R19 \|\| C14 | Feedback from output to inverting input |
| R23, C16 | Divider and filter at the non-inverting input |
| Vref | 1.65 V reference at the bottom of R23 |
| D7, D9 | Input clamp diodes |

**Assumptions**

- Ideal op-amp: infinite gain, no input current, so V- = V+
- D7 and D9 are open circuits for small-signal AC, so they are ignored
- Vref is DC only. By superposition it only sets the output offset, so set Vref = 0 for the Bode plot
- Notation: w = 2*pi*f, and j is the imaginary unit

## Initial: General transfer function

### Step 1: Non-inverting node

KCL at V+ (no current into the op-amp):

```
(Vvs - V+)/R22 + (Vref - V+)/R23 = V+ * jwC16
```

Multiply through by R22*R23 and solve:

```
        Vvs*R23 + Vref*R22
V+ = --------------------------------
      R22*R23*jwC16 + R22 + R23
```

### Step 2: Op-amp stage

Feedback impedance (R19 in parallel with C14):

```
        R19
Zf = --------------
      1 + jw*R19*C14
```

Output:

```
Vout = -(Zf/R20) * Vis + (1 + Zf/R20) * V+
```

In components:

```
               R19                          R19 + R20*(1 + jw*R19*C14)
Vout = - ------------------------ * Vis + ----------------------------- * V+
          R20 + jw*R20*R19*C14               R20 + jw*R20*R19*C14
```

### Step 3: Combine

Substituting V+ from Step 1:

```
               R19                          R19 + R20*(1 + jw*R19*C14)     Vvs*R23 + Vref*R22
Vout = - ------------------------ * Vis + ----------------------------- * -------------------------------
          R20 + jw*R20*R19*C14               R20 + jw*R20*R19*C14           R22*R23*jwC16 + R22 + R23
```

**Issue:** This has two poles and one zero. The two inputs see different frequency responses, so the circuit is not a true difference amplifier and common-mode rejection is poor.

## Matching the two sides

The circuit is a true difference amplifier when the V+ network matches the feedback network:

```
R23/R22 = R19/R20     and     R22*C16 = R20*C14
```

Simplest way to meet both:

```
R23 = R19,   R22 = R20,   C16 = C14
```

More general family (scales the Vvs network):

```
R22 = k*R20,   R23 = k*R19,   C16 = C14/k
```

### Simplification

With the matched values, the denominator of V+ becomes:

```
R22*R23*jwC16 + R22 + R23  ->  R19 + R20 + jw*R19*R20*C14
```

This is identical to the numerator of the non-inverting gain, so they cancel:

```
R19 + R20*(1 + jw*R19*C14) = R19 + R20 + jw*R19*R20*C14
```

Result:

```
        (R19/R20) * (Vvs - Vis)          Vref
Vout = ------------------------- + ----------------
          1 + jw*R19*C14            1 + jw*R19*C14
```

- Difference gain: R19/R20
- One low-pass pole at w = 1/(R19*C14)
- Vref passes through with unity DC gain, so it sets the output offset

## Bode plot

With Vref = 0:

```
                 Vout           R19/R20
H(jw) = ------------- = ----------------
          Vvs - Vis       1 + jw*R19*C14
```

**Magnitude**

```
|H| = (R19/R20) / sqrt(1 + (w*R19*C14)^2)

|H|dB = 20*log10(R19/R20) - 10*log10(1 + (w*R19*C14)^2)
```

**Phase**

```
angle(H) = -atan(w*R19*C14)
```

For the Vis input alone, add 180 degrees (inverting input).

**Corner frequency**

```
fc = 1 / (2*pi*R19*C14)
```

| Region | Magnitude | Phase |
|---|---|---|
| f << fc | flat at 20*log10(R19/R20) dB | about 0 deg |
| f = fc | 3 dB below passband | -45 deg |
| f >> fc | falls at -20 dB/decade | tends to -90 deg |

## Choosing component values

### Target cutoff frequency

Cutoff placed 1.5 decades above the 500 Hz source frequency:

```
fc = 500 * 10^1.5 = 15.81 kHz
```

- Far enough above 500 Hz that the 500 Hz signal is barely attenuated or phase shifted
- Still low enough to roll off high-frequency noise before the ADC

### Resistor values (from gain selection)

| Ref | Value | Notes |
|---|---|---|
| R19 | 100 kΩ | Feedback |
| R20 | 82 kΩ | Vis input |
| R22 | 68 kΩ | Vvs input |
| R23 | 100 kΩ | To Vref |
| R4 / R8 | 270 kΩ / 15 kΩ | Voltage divider driving Vvs |

The divider has a Thevenin resistance that adds in series with R22:

```
R_th     = R4 || R8 = 14.21 kΩ
R22_eff  = R22 + R_th = 68k + 14.21k = 82.21 kΩ  ≈ R20
```

So the matching conditions must use **R22_eff**, not R22:

```
R23/R22_eff = 100/82.21 = 1.216   ≈   R19/R20 = 1.2195
```

### C14 (feedback capacitor)

```
C14 = 1 / (2*pi*R19*fc)
    = 1 / (2*pi * 100k * 15.81k)
    = 100.7 pF   ->  100 pF
```

Resulting cutoff:

```
fc = 1 / (2*pi * 100k * 100p) = 15.92 kHz   (1.50 decades above 500 Hz)
```

### C16 (non-inverting capacitor)

From the matching condition R22_eff*C16 = R20*C14:

```
C16 = R20*C14 / R22_eff
    = 82k * 100p / 82.21k
    = 99.7 pF   ->  100 pF
```

So **C16 = C14 = 100 pF**. This works because R22_eff ≈ R20 and R23 = R19.

### Effect at 500 Hz

```
|H|/H0  = 1 / sqrt(1 + (500/15.92k)^2) = 0.9995   (-0.004 dB, 0.05% gain error)
angle   = -atan(500/15.92k)            = -1.80 deg
```

Across the 490–510 Hz source tolerance:

| f | Gain error | Phase |
|---|---|---|
| 490 Hz | 0.047% | -1.76° |
| 500 Hz | 0.049% | -1.80° |
| 510 Hz | 0.051% | -1.84° |

The gain error is negligible compared with the ±5% accuracy spec.

### Matching the current channel (U4B)

The current amplifier uses the same topology: R11 || C9 feedback, with R12 and C10 at V+. It should use the **same fc**, so both channels have the same phase lag at 500 Hz. Otherwise the phase difference shows up directly as a power factor error.

```
C9 = 1 / (2*pi * R11 * fc)
   = 1 / (2*pi * 33k * 15.81k)
   = 305 pF   ->  300 pF

fc = 1 / (2*pi * 33k * 300p) = 16.08 kHz
```

R12 = R11 and R10 = R9 (no divider in this path), so **C10 = C9 = 300 pF**.

| Channel | R_f | C_f | fc | Phase at 500 Hz |
|---|---|---|---|---|
| Voltage (U5B) | 100 kΩ | 100 pF | 15.92 kHz | -1.80° |
| Current (U4B) | 33 kΩ | 300 pF | 16.08 kHz | -1.78° |

- Phase mismatch between the channels is about 0.02°, so the power/PF error is negligible
- If 300 pF is unavailable, 330 pF gives fc = 14.6 kHz (-1.96°), a 0.16° mismatch, which is still negligible

### Capacitor type

- Use **C0G/NP0** ceramics: stable with temperature and voltage, typically ±5%
- C14/C16 and C9/C10 mismatch only affects common-mode rejection near and above fc, not at 500 Hz

### Trade-off: anti-aliasing

A single pole at 15.9 kHz gives little attenuation near the ADC Nyquist frequency:

| f | Attenuation |
|---|---|
| 5 kHz (Nyquist at 10 kHz sampling) | -0.41 dB |
| 10 kHz | -1.44 dB |
| 159 kHz | -20 dB |

- The cutoff prioritises minimal gain and phase error at 500 Hz over strong anti-aliasing
- The output RC (R21, C30) adds a second pole and extra filtering, which is not included here

### Summary

| Component | Value |
|---|---|
| C14 | 100 pF |
| C16 | 100 pF |
| C9 | 300 pF |
| C10 | 300 pF |
| fc (voltage) | 15.92 kHz |
| fc (current) | 16.08 kHz |