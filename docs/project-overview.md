# 36 V Hall-Sensor BLDC Motor Controller

Three-phase ESP32 motor controller that uses Hall sensor feedback to choose the commutation step and commands a MOSFET power stage.

![BLDC motor controller on the bench showing an ESP32 and the drive electronics](../assets/project.webp)

**Stage** · Bench prototype

## System overview

```mermaid
flowchart TD
    n0["Throttle and Hall signals"] --> n1["ESP32 commutation and PWM"]
    n1["ESP32 commutation and PWM"] --> n2["Gate driver stage"]
    n2["Gate driver stage"] --> n3["Three-phase BLDC motor"]
```

## Project notes

- The controller reads three Hall signals and maps them to six-step commutation.
- The bench build combines PWM motor control, gate drivers, and discrete power MOSFETs.

## Components

| Component | Use | Verified model or detail |
| --- | --- | --- |
| ESP32 Dev Module | Reads rotor position and generates commutation commands | Six-step firmware with PWM |
| Hall-sensor BLDC motor | Provides three rotor-position signals | Three-phase 36 V design |
| IR2110 gate drivers | Interface the controller logic with the power stage | Parts visible on the bench prototype and documented in the project notes |
| IRFB4115 MOSFETs | Switch the three-phase motor stage | Design part number from the project notes |
| Throttle input | Provides the speed command | Analog input in the firmware |

## Pin assignments

| Board | Signal | Pin | Notes |
| --- | --- | --- | --- |
| ESP32 Dev Module | Throttle input | GPIO34 | ADC input used by the firmware. |
| ESP32 Dev Module | Hall A | GPIO22 | Digital input as declared. |
| ESP32 Dev Module | Hall B | GPIO19 | Digital input as declared. |
| ESP32 Dev Module | Hall C | GPIO21 | Digital input as declared. |
| ESP32 Dev Module | Phase A logic outputs (high/low) | GPIO25 / GPIO26 | Controller output identifiers. |
| ESP32 Dev Module | Phase B logic outputs (high/low) | GPIO27 / GPIO14 | Controller output identifiers. |
| ESP32 Dev Module | Phase C logic outputs (high/low) | GPIO32 / GPIO33 | Controller output identifiers. |

## Setup and verification

1. Build the ESP32 firmware for the esp32dev target.
2. Use a logic-only fixture to step through Hall input states and observe the commutation outputs with the power stage disconnected.
3. Record the expected outputs for each test state and compare them with the observed logic trace.

## Configuration notes

- Pin source: src/main.cpp, SHA-256 prefix 9f7c431bd059. Pin names describe MCU logic, separate from gate power or motor wiring.

## Source files

- [source/firmware/bench/platformio.ini](../source/firmware/bench/platformio.ini)
- [source/firmware/bench/src/main.cpp](../source/firmware/bench/src/main.cpp)
- [source/platformio.ini](../source/platformio.ini)
- [source/src/main.cpp](../source/src/main.cpp)

## Release notes

- The public bench build retains Hall-state decoding and reports the phase states and PWM decisions over serial. The six motor stage GPIOs remain inputs.

## Project images

![Original ESP32 and three-phase driver bench board.](../assets/images/assembled-drive-board.webp)
*Original ESP32 and three-phase driver bench board.*
