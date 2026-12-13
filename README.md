# Bluetooth BLE Controlled AC Dimmer (Arduino)

Arduino sketch for a wireless AC lamp dimmer. The brightness value arrives over a serial link from a Bluetooth BLE module.

## How it works

- Reads a number from `SoftwareSerial` (RX pin 11, TX pin 10, 9600 baud).
- Values **10–90** set the dimmer power in percent. If the lamp is off, it turns on at that level.
- Values **0–9** turn the lamp off.
- At startup the lamp turns on at 90%.
- The dimmer output is on pin 5, driven by the `RBDdimmer` library.

> ⚠️ This project switches mains voltage. Build and test it only with proper insulation and safety precautions.

## Library

- [RBDdimmer](https://github.com/RobotDynOfficial/RBDDimmer)
