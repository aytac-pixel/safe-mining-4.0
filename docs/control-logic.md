# Control logic

This is the planned behavior of the ESP32 firmware. The firmware itself is not published here.

## 1. Start-up

1. The worker puts on the jacket and presses the button.
2. The ESP32 checks the sensors on the I2C bus.
3. The MQ gas sensors warm up and calibrate against clean air.
4. The display shows that the system is ready.

## 2. Monitoring loop, 10 times per second

1. Read the angle and movement from the MPU-6050.
2. Read pulse and SpO2 from the MAX30102.
3. Read the gas sensors from the analog pins.
4. Update the display.

## 3. Response

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal: Normal, pump 30%
    Elevated: Elevated, pump 70%
    Danger: Danger, pump 100% and warning
    Normal --> Elevated: temperature or pulse rises
    Elevated --> Normal: values return to range
    Normal --> Danger: critical gas, low oxygen or fall
    Elevated --> Danger: critical gas, low oxygen or fall
```

In the danger state, full pump power builds pressure so that toxic gas does not leak into the mask. The display tells the worker to leave the area.
