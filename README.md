
# CrossGuard-RF 🚦
### Smart Pedestrian Detection and Wireless Collision Warning System for Two-Wheeler Riders

![Project](https://img.shields.io/badge/Project-Road%20Safety-blue)
![Platform](https://img.shields.io/badge/Platform-ESP32-green)
![Communication](https://img.shields.io/badge/Wireless-ESP--NOW-orange)
![Status](https://img.shields.io/badge/Status-Prototype%20Development-yellow)

## 📌 Project Overview

CrossGuard-RF is a proposed hardware-based road safety system designed to improve pedestrian safety and protect two-wheeler riders.

The system uses a roadside pedestrian-zone detection unit and a wireless vehicle warning unit to provide alerts when a pedestrian enters a designated crossing zone.

The objective is to provide additional warning to riders and help reduce potential pedestrian collisions.

## 🎯 Problem Statement

Pedestrians are vulnerable to road accidents, particularly at unsignalised crossings and locations with limited visibility.

Two-wheeler riders may fail to notice pedestrians due to distraction, blind spots and poor visibility.

CrossGuard-RF proposes a wireless warning mechanism that communicates pedestrian-zone detection information directly to a receiver installed on a two-wheeler.

## 💡 Proposed Solution

The proposed system consists of two modules:

### 1. Roadside Pedestrian Detection Unit

- ESP32 microcontroller
- HC-SR04 ultrasonic sensor
- Pedestrian-zone object detection
- Wireless warning transmission

### 2. Two-Wheeler Warning Unit

- ESP32 receiver
- Buzzer alert
- Vibration motor
- LED warning indicators

## ⚙️ System Architecture

Pedestrian enters crossing zone
          ↓
Ultrasonic Sensor
          ↓
ESP32 Transmitter
          ↓
ESP-NOW Wireless Communication
          ↓
ESP32 Vehicle Receiver
          ↓
Buzzer + Vibration + LED
          ↓
Rider receives warning

## 🔧 Hardware Requirements

| Component | Quantity |
|---|---:|
| ESP32 Development Board | 2 |
| HC-SR04 Ultrasonic Sensor | 1 |
| Buzzer | 1 |
| Vibration Motor | 1 |
| Red LED | 2 |
| Green LED | 1 |
| Resistors | As required |
| Motor Driver Transistor | 1 |
| Power Supply | 2 |

## 💻 Software Requirements

- Arduino IDE
- Embedded C/C++
- ESP32 Board Package
- ESP-NOW Communication

## 🌟 Key Features

- Pedestrian-zone object detection
- Wireless warning transmission
- Audio alert for riders
- Visual warning indication
- Vibration-based alert
- Low-cost embedded hardware architecture

## 📂 Repository Structure

```text
CrossGuard-RF-Road-Safety/
├── Documentation/
├── Hardware/
├── Firmware/
├── Testing/
├── Images/
├── Future_Development/
├── .gitignore
├── LICENSE
└── README.md
```

## 🧪 Testing and Validation

The proposed system will be evaluated using:

- Object detection distance
- Wireless communication range
- Warning activation time
- False detection frequency
- Alert delivery reliability

Actual test results will be documented after prototype testing.

## 🚀 Future Enhancements

- Improved pedestrian classification
- Weather-resistant roadside unit
- Extended wireless communication range
- Solar-powered roadside detection
- Adaptive collision warning

## 👥 Team

Road Safety Innovation Challenge and Hackathon 2027

Organised by IIT Madras

## 📌 Development Status

The project is currently in the design and prototype development stage.

Hardware integration, firmware implementation and validation are ongoing.

## 📜 License

This project is licensed under the MIT License.
