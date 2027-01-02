# SAFE-MINING 4.0

**A smart wearable safety system for underground miners.** A modular kit for a standard work jacket that monitors gas and vital signs, pushes filtered air to the mask, and reports to a control room over LoRaWAN.

Developed by the KUTech student team at Karabakh University for the TEKNOFEST 2026 Mining Technologies Competition and presented at Engineer of the Future 2026.

[**Watch the prototype video**](https://youtu.be/8UhpkIh1XY4) (2 minutes, in Turkish)

| Electronics on the bench | Inside the jacket |
|---|---|
| ![ESP32 with gas, pulse, temperature and motion sensors, fan and batteries](images/electronics.jpg) | ![Sensor and fan module fitted inside a high-visibility jacket](images/jacket-prototype.jpg) |

> **Status:** working student prototype. It has not been field tested or certified. Do not use it as real protective equipment.

## The problem

Gas leaks, low oxygen, collapses and panic are major causes of death in underground mining. Long exposure to dust also causes lung diseases such as pneumoconiosis and silicosis. Many smart jackets measure and sound an alarm, but the worker still has to react alone. Our goal is to add an active response: filtered air under positive pressure.

## How it works

```mermaid
flowchart LR
    S[Gas, pulse, SpO2, motion,<br>temperature sensors] --> E[ESP32]
    E --> D[OLED display on the sleeve]
    E --> M[MOSFET driver] --> F[Air pump motors] --> A[Filtered air]
    E --> L[LoRaWAN] --> C[Control room database]
    B[12 V battery] --> M
    B --> V[LM2596 buck converter] --> E
```

### Live dashboard

The control room view shows pulse, body temperature, methane, carbon monoxide, air quality, air temperature, humidity and pressure for each device, with a log of warnings. Gas values are raw sensor readings, not calibrated concentrations.

![Web dashboard with live sensor cards and a warning log](images/dashboard.png)

### Control logic

The control logic is designed in three levels:

| State | Trigger | Response |
|---|---|---|
| Normal | All values in range | Air pump at about 30% power |
| Elevated | Temperature or pulse rises | Air pump at about 70% power |
| Danger | Critical methane, low oxygen, or a fall without movement | Air pump at 100% power and an evacuation warning on the display |

More detail: [hardware](docs/hardware.md) and [control logic](docs/control-logic.md).

## Design

### Sensor layout

![Jacket prototype from the front and back with labelled sensors, display, air reservoir and fan](images/sensor-layout.png)

The labels in the picture are mostly in Turkish. In English:

| Position | Part | Purpose |
|---|---|---|
| Right cuff | MLX90614 | Body and ambient temperature |
| Left cuff | MAX30102 | Pulse and SpO2 |
| Left sleeve | OLED display | Information for the worker |
| Chest pocket | Mask with activated carbon filter | Filtered breathing air |
| Collar, front | Air outlets | Deliver air near the face |
| Shoulders and upper back | MQ-4, MQ-7, MQ-135 | Methane, carbon monoxide and other harmful gases |
| Upper back | MPU-6050 | Impact and fall detection |
| Back | Air reservoir | Stores air for the mask |
| Lower back | DHT22, BMP280 | Temperature, humidity and air pressure |
| Below the reservoir | Fan | Moves the air |

The ammonia capsule and its outlet belong to the alertness stimulus concept. That part is not validated and needs medical and legal review (see [open questions](#open-questions)).

### First sketch

![Jacket design sketch, front and back](images/jacket-design-v1.jpg)

### Fitting and use

The modules attach to a standard work jacket with zippers, Velcro and snap fasteners, so a mine does not need to buy new jackets. The battery swaps through an XT60 connector. The design target is 9 to 10 hours per charge, which still has to be measured.

Intended users are underground shift workers, safety specialists and control room operators.

## Development

We follow the V-model with iterative improvements. The plan has seven work packages:

| Work package | Planned period (2026) |
|---|---|
| Literature review, needs analysis and FMEA | February |
| System design: mechanics, electronics and software | March |
| Prototyping: sensors, air pump, battery, display and jacket | April to mid-May |
| ESP32 firmware, control algorithm and LoRaWAN | May to mid-June |
| Testing: gas simulation, impact, energy use and field tests | Mid-June to mid-July |
| Improvement of weight, comfort and energy use | Mid-July to 10 August |
| Final documentation and presentation | August |

These are planned dates. The tests that are still open are listed under [open questions](#open-questions).

## Prototype and target design

| | Prototype | Target product |
|---|---|---|
| Gas sensing | MQ-4, MQ-7, MQ-135 | ATEX-certified industrial sensors |
| Vital signs | MAX30102 | ATEX-certified pulse oximetry |
| Power | 18650 Li-ion cells with a BMS | Intrinsically safe 12 V / 10 Ah battery |
| Estimated cost | 282 AZN in parts | 950 to 1,200 USD per unit |

MQ sensors are suitable for a lab demo only. They are not safe or accurate enough for an explosive atmosphere.

## Open questions

- Gas simulation, impact, battery and ergonomic tests still have to be done.
- Weight, comfort and maintenance need measured data.
- The concept also studies an automatic alertness stimulus (ammonia) for a worker who may lose consciousness. It needs toxicology, medical and legal review, so it is not part of the control logic documented here.
- Pulse readings sometimes drop to 0 bpm and trigger false warnings. Sensor contact and filtering need work.

## Conference paper

**SafeMining 4.0: Smart Wearable Safety System for Underground Mines**

- **Authors:** Aytaj Mirzayeva, Səidə Həsənli, Orxan Güləhmədov (scientific advisor)
- **Presented by:** Aytaj Mirzayeva
- **Event:** *Engineer of the Future* (EOF2026), the First Scientific and Technical Conference of Students, Karabakh University, 24 April 2026.

<img src="images/eof2026-certificate.jpg" width="520" alt="EOF2026 certificate for Aytaj Mirzayeva for presenting the SafeMining 4.0 paper">

The signatures are blurred on purpose.

## Team

KUTech is a multidisciplinary team of six students with an academic advisor. It covers embedded software, electronics, data platforms and medical risk assessment.

**Aytaj Mirzayeva**, team captain: project management, work package coordination and team communication.

## Contents

```
docs/hardware.md        Components, wiring blocks and power
docs/control-logic.md   Start-up, monitoring loop and danger protocol
images/                 Prototype photos, sensor layout, schematic, dashboard, design sketch and certificate
```
