
# Hardware Module

This directory contains the hardware design and component specifications for the CrossGuard-RF project.

## 1. Hardware Overview

CrossGuard-RF uses two ESP32-based hardware modules:

- Roadside Pedestrian Detection Unit
- Two-Wheeler Rider Warning Unit

## 2. Components Required

| S.No | Component | Quantity | Purpose |
|---|---|---:|---|
| 1 | ESP32 DevKit | 2 | Main controller |
| 2 | HC-SR04 Ultrasonic Sensor | 1 | Pedestrian-zone object detection |
| 3 | Buzzer | 1 | Audio warning |
| 4 | Vibration Motor | 1 | Rider alert |
| 5 | Red LED | 2 | Warning indication |
| 6 | Green LED | 1 | Normal status |
| 7 | Resistors | As needed | Current limiting |
| 8 | Transistor/MOSFET | 1 | Motor driver |
| 9 | Power Supply | 2 | Power source |
| 10 | Breadboard and Jumper Wires | As needed | Circuit connections |

## 3. Module Description

### Module A: Roadside Detection Unit

- ESP32 controller
- Ultrasonic sensor
- Pedestrian-zone detection
- Wireless warning transmission

### Module B: Vehicle Warning Unit

- ESP32 receiver
- Buzzer
- Vibration motor
- LED indicators

## 4. Communication

ESP-NOW wireless communication is proposed between the two ESP32 boards.

## 5. Development Status

Hardware design and component integration are under development.

## 6. Future Improvements

- Weather-resistant enclosure
- Improved pedestrian detection
- Extended communication range
- Solar-powered roadside unit
