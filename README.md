# Bluetooth BLE Controlled AC Dimmer (Arduino)

Wireless dimmer for a mains (AC) lamp, controlled from a phone over Bluetooth Low Energy.

## How it works

- A BLE serial module receives a brightness value from the phone and passes it to the Arduino over a serial link (`SoftwareSerial`, pins 10/11, 9600 baud).
- The Arduino drives a zero-cross AC dimmer module with phase control (`RBDdimmer` library, output on pin 5).
- Values **10–90** set the brightness in percent. If the lamp is off, it turns on at that level.
- Values **0–9** turn the lamp off.

## Hardware

- Arduino (Uno / Nano)
- BLE serial module (HM-10 or similar)
- Zero-cross AC dimmer module (RobotDyn or compatible)

> ⚠️ The dimmer module switches mains voltage. Build and test it only with proper insulation and safety precautions.

## Library

- [RBDdimmer](https://github.com/RobotDynOfficial/RBDDimmer)
