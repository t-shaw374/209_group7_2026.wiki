## Overview

**Purpose:** Subtract the two input signals (Vvs and Vis), apply gain, and low-pass filter the result before measurement. Find the frequency response (Bode plot) and choose component values.

- **Input:** 500 Hz source signals, Vis (inverting) and Vvs (non-inverting)
- **Output:** filtered difference signal, offset by the 2.1 V reference
- **Supply:** 5 V and GND (U5B)

## Circuit

| Item | Description |
|---|---|
| U5B | Op-amp, 5 V supply |
| Vis | Signal input, through R20 to the inverting input |
| Vvs | Signal input, through R22 to the non-inverting input |
| R19 \|\| C14 | Feedback from output to inverting input |
| R23, C16 | Divider and filter at the non-inverting input |
| Vref | 2.1 V reference at the bottom of R23 |
| D7, D9 | Input clamp diodes |

**Assumptions**

- Ideal op-amp: infinite gain, no input current, so V- = V+
- D7 and D9 are open circuits for small-signal AC, so they are ignored
- Vref is DC only. By superposition it only sets the output offset, so set Vref = 0 for the Bode plot
- Notation: w = 2*pi*f, and j is the imaginary unit