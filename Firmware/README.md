
# Firmware Module

This directory contains the embedded firmware for the CrossGuard-RF system.

## 1. Development Platform

- ESP32 Development Board
- Arduino IDE
- Embedded C/C++

## 2. Firmware Modules

### Transmitter Firmware

File: transmitter.ino

Responsibilities:

- Read ultrasonic sensor data.
- Monitor the designated pedestrian detection zone.
- Process detection conditions.
- Transmit warning messages using ESP-NOW.

### Receiver Firmware

File: receiver.ino

Responsibilities:

- Receive wireless warning messages.
- Activate the buzzer.
- Activate the vibration motor.
- Control warning LEDs.
- Indicate communication failure.

## 3. Communication Protocol

ESP-NOW is proposed for communication between the roadside transmitter and vehicle receiver.

## 4. Development Status

Firmware implementation and integration are in progress.

## 5. Future Enhancements

- Detection filtering
- Communication reliability checks
- False alarm reduction
- Warning signal timeout
