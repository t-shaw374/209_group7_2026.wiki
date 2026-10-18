# 7V BUCK STAGE COMPONENT SELECTION
-Thomas Shaw
## Overview

**Purpose:** Half-wave rectify the AC source, limit inrush current, store bulk energy, and step down to a regulated 7 V rail using an LM2596-ADJ buck converter.

- **Input:** 12.6–15.4 Vrms, 500 Hz AC
- **Output:** 7 V DC (feeds the 5 V and 3.3 V rails)
- **Load estimate (from power delivery page):** 72 mA typical, 366 mA peak on the downstream rails

| Ref | Part | Value |
|---|---|---|
| CR1 | 1N4007 (was SS34) | Rectifier diode |
| R2, R3, R18 | Resistors in parallel | 6.8 Ω each (R_eq = 2.27 Ω), ≥ 0.5 W |
| C2, C32, C4 | Electrolytic, 35 V | 220 µF + 220 µF + 100 µF = 540 µF |
| C3 | Ceramic | 100 nF |
| D2 | M7 (SMD 1N4007) | Reverse-polarity protection |
| U1 | LM2596S-ADJ | Buck regulator, 150 kHz |
| R1, R5 | Feedback divider | 4.7 kΩ / 1 kΩ |
| C1 | Ceramic C0G/X7R | 2.2 nF feedforward |
| L1 | Power inductor (marked "470") | 47 µH |
| CR2 | SS34 | Schottky catch diode |
| C5 | Electrolytic, ≥ 16 V | 220 µF |
| C6 | Ceramic | 100 nF |

# Rectifier Stage

## CR1: 1N4007 instead of SS34

In a half-wave rectifier with a reservoir capacitor, the diode sees the source's negative peak while the capacitor holds the positive peak:

```
V_R(max) = Vpk + Vc ≈ 2 × (15.4 × √2) = 2 × 21.78 = 43.6 V
```

| Parameter | SS34 | 1N4007 | Required |
|---|---|---|---|
| Reverse voltage V_RRM | 40 V | 1000 V | > 43.6 V |
| Average forward current | 3 A | 1 A | < 0.4 A |
| Surge current I_FSM | ~80 A | 30 A | > inrush peak |
| Forward voltage | ~0.5 V | ~0.9–1.1 V | — |

- **SS34 is under-rated:** 43.6 V exceeds its 40 V reverse rating
- **1N4007 has huge reverse voltage margin** (1000 V)
- Its slow reverse recovery doesn't matter at 500 Hz. It only matters at switching frequencies, such as the 150 kHz catch diode
- Its higher forward voltage costs about 0.5 V of headroom, which is acceptable (see below)

## Current limiting resistors (R2 || R3 || R18)

### Equivalent resistance

```
R_eq = 1 / (1/R2 + 1/R3 + 1/R18)
     = R / 3                (if all three are equal)
```

Splitting into three resistors shares the pulse power between them.

### Step 1: Required DC input current

Convert the needed output current into the DC current drawn from the reservoir capacitor:

```
I_dc = (V_out × I_out) / (η × V_req)
```

- V_out = 7 V, η ≈ 0.8 (buck efficiency)
- V_req = minimum allowed reservoir voltage, used here so that I_dc is not underestimated
- LM2596 needs about V_out + V_SAT + margin:

```
V_req ≈ 7 + 1.16 + ~0.8 ≈ 9 V
```

### Step 2: Ripple from the bulk capacitance

Half-wave: one recharge per source cycle (f = 500 Hz):

```
ΔV = I_dc / (f × C_bulk)
```

### Step 3: Allowed voltage drop across the resistor

The resistor reduces how high the capacitor charges (V_top). The available drop is what remains after the diode, ripple and required minimum:

```
δ_max = Vpk,min − V_F − ΔV − V_req

Vpk,min = √2 × Vrms,min = √2 × 12.6 = 17.82 V
```

### Step 4: Maximum R_eq

The capacitor only charges during a short window near the AC peak (conduction angle ±θc). Charge delivered per cycle must equal charge drawn by the load:

```
Charge balance:   (2 × Vpk × θc³) / (3 × R_eq × ω) = I_dc × T

→  θc = ( 3π × R_eq × I_dc / Vpk )^(1/3)
→  δ  = Vpk × (1 − cos θc) ≈ Vpk × θc² / 2
```

Setting δ = δ_max and solving for R_eq:

```
              Vpk           ( 2 × δ_max )^(3/2)
R_eq,max = ---------- ×  ( ----------- )
            3π × I_dc     (    Vpk    )
```

Any source resistance (transformer winding, wiring) counts towards R_eq:

```
R_eq + R_source ≤ R_eq,max
```

### Step 5: Minimum R_eq (inrush)

Worst case: switched on at the AC peak with empty capacitors:

```
             Vpk,max − V_F
R_eq,min = ----------------
              I_surge

Vpk,max = √2 × 15.4 = 21.78 V
I_surge = 1N4007 I_FSM = 30 A (use ~15 A for 2× margin)
```

### Step 6: Resistor power

The charging current is a parabolic pulse,