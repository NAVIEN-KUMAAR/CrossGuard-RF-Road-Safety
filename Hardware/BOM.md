
# CrossGuard-RF – Bill of Materials

## 1. Project Overview

This document lists the hardware components required to develop the CrossGuard-RF pedestrian detection and wireless warning prototype.

## 2. Component List

| S.No | Component | Quantity | Purpose |
|---|---|---:|---|
| 1 | ESP32 DevKit | 2 | Transmitter and receiver |
| 2 | HC-SR04 | 1 | Object detection |
| 3 | Active Buzzer | 1 | Audio warning |
| 4 | Vibration Motor | 1 | Rider alert |
| 5 | Red LED | 2 | Warning indication |
| 6 | Green LED | 1 | Normal indication |
| 7 | Resistors | 1 set | Circuit protection |
| 8 | Transistor/MOSFET | 1 | Motor driver |
| 9 | Diode | 1 | Motor protection |
| 10 | Breadboard | 2 | Circuit assembly |
| 11 | Jumper Wires | 1 set | Connections |
| 12 | Power Supply | 2 | Power requirements |

## 3. Hardware Modules

### Roadside Detection Unit
- ESP32 DevKit
- HC-SR04 sensor
- LED indicator

### Two-Wheeler Warning Unit
- ESP32 DevKit
- Buzzer
- Vibration motor
- LED indicators

## 4. Wireless Communication

ESP-NOW communication is proposed between the two ESP32 development boards.

## 5. Estimated Budget

The initial prototype budget is approximately ₹1,055–₹1,720.

Actual prices will be updated after component procurement.

## 6. Procurement Status

All components are pending procurement.

## 7. Notes

- ESP32 GPIO pins operate at 3.3V logic.
- HC-SR04 ECHO output requires voltage-level reduction.
- A suitable transistor/MOSFET driver is required for the vibration motor.
- Verify component ratings before circuit assembly.
