
# CrossGuard-RF – Circuit Connections

## 1. Roadside Detection Unit

Controller: ESP32 DevKit

Sensor: HC-SR04 Ultrasonic Sensor

| HC-SR04 Pin | ESP32 Pin |
|---|---|
| VCC | 5V / VIN |
| GND | GND |
| TRIG | GPIO 5 |
| ECHO | GPIO 18 (through voltage divider) |

### Important
HC-SR04 ECHO can output 5V. ESP32 GPIO pins are not 5V tolerant.

Use a suitable resistor voltage divider to reduce ECHO voltage to approximately 3.3V before connecting GPIO 18.

## 2. Two-Wheeler Warning Unit

Controller: ESP32 DevKit

| Component | ESP32 Pin |
|---|---|
| Buzzer control | GPIO 25 |
| Red LED | GPIO 26 |
| Green LED | GPIO 27 |
| Vibration motor driver | GPIO 33 |

### Important
- Use a suitable transistor or MOSFET to drive the vibration motor.
- Never connect the motor directly to an ESP32 GPIO.
- Use a flyback diode for a suitable brushed DC motor driver circuit.
- Use appropriate current-limiting resistors for LEDs.
- Ensure a common ground for the driver and controller.

## 3. Wireless Communication

Protocol: ESP-NOW

- Roadside ESP32: Transmitter
- Vehicle ESP32: Receiver

Both ESP32 boards communicate wirelessly.

## 4. Power Supply

Use a regulated and suitable power supply for each ESP32 module.

Check the voltage and current requirements of every component before powering the circuit.

## 5. Development Status

These are proposed GPIO assignments. Physical wiring and electrical validation are pending.
