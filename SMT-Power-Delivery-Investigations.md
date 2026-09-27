# SMT POWER DELIVERY INVESTIGATIONS

## Overview
```
Purpose: Need to power the MCU, displays, signal conditioning circuitry, and wireless module from an AC source.
Input: between 12.6->15.4Vrms 500Hz AC
Output: stable 5V and 3.3V rail
```

## Peak Current Demand estimates:

### 5V rail
```
Component           Typical    Peak

ATmega328pb:        12 mA      20 mA
Op-amp ×3:          5 mA       6 mA
ESP32 (ble burst):  15 mA      300 mA
I2C OLED:           25 mA      25 mA
7 seg dis (ΔDigit): 15 mA      125mA

- will not be sending over BLE and updating the screen at the same time
- ESP will be asleep for the vast majority of the time
- 7seg brightness controlled by OE pin.
Therefore, the maximum current burst assuming all at peak = ~20+6+300+25+15 = 366mA
and usual current draw = 72mA
```
### 3.3V rail
```
Aref:          ~0A
opamp offset:  ~0A

Want to keep 3.3V as stable as possible, since it will directly affect measurements.
```
## Inital plan:
```
1 regulator for 5V and 1 for 3.3V rail.

Issue: Linear regulators drop voltage by expelling power as heat. 
```
### Power Calculations
```
-Assume 0.7V forward voltage drop across the diode in a half rectifier
-Assume worst case for power drop --> 0 voltage ripple
Min Vin = 12.6 * 1.414 - 0.7 = 17.1V
Max Vin = 15.4V * 1.414 - 0.7 = 21.1V

Scenario           V_in     V_out   Delta V   I_out    P_loss

Typical draw        17.1 V   5 V     12.1 V    72 mA    0.87 W
Typical draw        21.1 V   5 V     16.1 V    72 mA    1.16 W
Max draw            17.1 V   5 V     12.1 V    366 mA   4.43 W
Max draw            21.1 V   5 V     16.1 V    366 mA   5.89 W

Will likely get quite hot. Although it only burns 6W for very brief periods. Might be fine with a heatsink.

Efficiency: 
Scenario           V_in    I_out    P_out    P_loss   P_in     Efficiency

Typical, low Vin    17.1V   72 mA    0.36 W   0.87 W   1.23 W   29.3%
Typical, high Vin   21.1V   72 mA    0.36 W   1.16 W   1.52 W   23.7%
Max, low Vin        17.1V   366 mA   1.83 W   4.43 W   6.26 W   29.2%
Max, high Vin       21.1V   366 mA   1.83 W   5.89 W   7.72 W   23.7%

Very inefficient.
```
### Voltage sag
```
Dropping ~16V at 366mA could cause voltage dips on the rail. This is fine for measurements, since we will be sending data at a different point in the cycle. However, this may cause the ATmega or esp32 to reset or corrupt data which needs to be sent.
```
### Conclusion
```
A linear regulator only reaches ~24–29% efficiency here, dissipating most of the input power as heat and requiring a heatsink for the resulting ~1–6W. Consider Buck converter.
```



