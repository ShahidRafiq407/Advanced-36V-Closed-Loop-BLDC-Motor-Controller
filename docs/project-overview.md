# 36 V Hall-Sensor BLDC Motor Controller

Three-phase ESP32 motor controller that uses Hall sensor feedback to choose the commutation step and commands a MOSFET power stage.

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
