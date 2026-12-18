
# CrossGuard-RF – System Architecture

## 1. Architecture Overview

CrossGuard-RF consists of two hardware modules communicating wirelessly using ESP-NOW.

## 2. Roadside Pedestrian Detection Unit

Components:
- ESP32 Development Board
- HC-SR04 Ultrasonic Sensor
- LED Indicator
- Power Supply

Functions:
- Monitor a designated crossing zone.
- Detect nearby objects.
- Process sensor readings.
- Send warning messages wirelessly.

## 3. Two-Wheeler Warning Unit

Components:
- ESP32 Development Board
- Buzzer
- Vibration Motor
- Red LED
- Green LED

Functions:
- Receive wireless warning messages.
- Activate audio alerts.
- Activate vibration alerts.
- Display warning status.

## 4. Communication

Protocol: ESP-NOW

The roadside ESP32 acts as the transmitter, while the vehicle-mounted ESP32 acts as the receiver.

## 5. Block Diagram

```mermaid
flowchart TD
 A["Pedestrian / Object"] --> B["HC-SR04 Sensor"]
 B --> C["ESP32 Roadside Unit"]
 C --> D["ESP-NOW Wireless"]
 D --> E["ESP32 Vehicle Unit"]
 E --> F["Buzzer"]
 E --> G["Vibration Motor"]
 E --> H["Red LED Warning"]
```

## 6. Development Status

System architecture proposed. Hardware integration and testing are in progress.

## 7. Important Limitation

The ultrasonic sensor detects nearby objects and cannot independently identify whether an object is a pedestrian. The initial prototype will demonstrate object detection in a controlled crossing model.
