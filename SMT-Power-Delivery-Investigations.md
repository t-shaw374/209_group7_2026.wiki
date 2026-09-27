# SMT POWER DELIVERY INVESTIGATIONS

## Overview
Purpose: Need to power the MCU, displays, signal conditioning circuitry, and wireless module from an AC source.
Input: between 12.6->15.4Vrms 500Hz AC
Output: stable 5V and 3.3V rail

## Peak Current Demand estimates:

### 5V rail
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

### 3.3V rail
Aref:          ~0A
opamp offset:  ~0A

Want to keep 3.3V as stable as possible, since it will directly affect measurements.

## Inital plan:
1 regulator for 5V and 1 for 3.3V rail.

Issue: Linear regulators drop voltage by expelling power as heat. 



