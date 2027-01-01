# SAFE-MINING 4.0

**A smart wearable safety system for underground miners.** A modular kit for a standard work jacket that monitors gas and vital signs, pushes filtered air to the mask, and reports to a control room over LoRaWAN.

Developed by the KUTech student team at Karabakh University for the TEKNOFEST 2026 Mining Technologies Competition and presented at Engineer of the Future 2026.

![Jacket design sketch, front and back](images/jacket-design-v1.jpg)

> **Status:** design and prototype planning. The system has not been field tested or certified. Do not use it as real protective equipment.

## The problem

Gas leaks, low oxygen, collapses and panic are major causes of death in underground mining. Many smart jackets measure and sound an alarm, but the worker still has to react alone. Our goal is to add an active response: filtered air under positive pressure.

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

The control logic is planned in three levels:

| State | Trigger | Response |
|---|---|---|
| Normal | All values in range | Air pump at about 30% power |
| Elevated | Temperature or pulse rises | Air pump at about 70% power |
| Danger | Critical methane, low oxygen, or a fall without movement | Air pump at 100% power and an evacuation warning on the display |

More detail: [hardware](docs/hardware.md) and [control logic](docs/control-logic.md).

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
- The concept also studies an automatic alertness stimulus for a worker who may lose consciousness. It needs toxicology, medical and legal review, so it is not part of the control logic documented here.

## Team

KUTech is a multidisciplinary team of six students with an academic advisor. It covers embedded software, electronics, data platforms and medical risk assessment.

**Aytac Mirzəyeva**, team captain: project management, work package coordination and team communication.

## Contents

```
docs/hardware.md        Components, wiring blocks and power
docs/control-logic.md   Start-up, monitoring loop and danger protocol
images/                 Jacket design sketch
```
