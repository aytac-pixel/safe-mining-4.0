# Hardware

## Prototype components

| Function | Model | Quantity |
|---|---|---|
| Controller | ESP32 DevKit | 1 |
| Methane | MQ-4 | 2 |
| Carbon monoxide | MQ-7 | 1 |
| Air quality | MQ-135 | 1 |
| Pulse and SpO2 | MAX30102 | 2 |
| Infrared temperature | MLX90614 (GY-906) | 2 |
| Temperature and humidity | DHT22 | 1 |
| Motion and impact | MPU-6050 | 1 |
| Pressure and altitude | BMP280 | 1 |
| Display | 0.96" OLED | 1 |
| Air flow | Brushless fan | 4 |
| Switching | 4-channel relay | 1 |
| Long-range radio | LoRa module (E32 / SX1278) | 1 |
| Battery | 18650 Li-ion cell | 4 |
| Battery protection | BMS board | 2 |
| Voltage regulation | LM2596 buck converter | 4 |
| Power connector | XT60 | 4 |

The wiring plan also uses an IRF520 MOSFET module to control the air pump motors with PWM.

## Wiring blocks

**Power.** The 12 V battery feeds the motor driver directly. An LM2596 steps it down to 5 V for the ESP32 and the gas sensors. All parts share a common ground.

**I2C bus.** The OLED, MPU-6050 and MAX30102 share two pins: SDA on GPIO 21 and SCL on GPIO 22.

**Analog inputs.** Each gas sensor output goes to its own analog pin. MQ outputs can reach 5 V, so they need a voltage divider before the 3.3 V ESP32 inputs.

**Motor output.** The MOSFET signal pin connects to a PWM pin, for example GPIO 27.

## Simulation schematic

![Simulation schematic with an ESP32, gas, motion, pulse, temperature and pressure sensors, a display, a fan and a power supply](../images/simulation-schematic.png)

This schematic was made for simulation, so some parts differ from the prototype list above:

| Function | Simulation | Prototype |
|---|---|---|
| Display | Nokia 5110 LCD | 0.96" OLED |
| Temperature | LM35 | MLX90614 |
| Pressure | BMP180 | BMP280 |
| Pulse | Generic heart beat sensor | MAX30102 |
| Supply | 9 V battery with LM317T | 18650 cells with LM2596 |

Use the component list and the wiring blocks for a build, not this drawing.

## Battery

The battery connects through a locking XT60 connector, so a worker can swap it at the end of a shift and vibration does not pull the cable out.
