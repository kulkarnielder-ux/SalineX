# SalineX — Smart Saline Administration System

**An IoT-based concept for monitoring IV fluid levels and improving bedside awareness of saline-bottle status.**

SalineX is a student engineering project designed around a practical hospital workflow: monitor multiple IV bottles, make their status visible to staff, and support timely intervention when a bottle becomes empty.

> **Project status:** Academic prototype / ongoing development. This repository should be updated with verified hardware test results, photographs, circuit diagrams and source code as they are published.

## Problem

Manual monitoring of IV fluid bottles can place an additional observation burden on nursing staff. Delayed awareness of an empty bottle may interrupt care and requires prompt attention. SalineX explores an electronic monitoring and alerting approach.

## Project Objectives

- Monitor the fill/empty state of IV bottles using non-contact sensing.
- Present bottle status clearly on a bedside display.
- Provide an alert when a bottle reaches the configured empty state.
- Explore multi-bottle monitoring and centralized status reporting.
- Design the system with practical deployment, reliability and patient safety in mind.

## Prototype Architecture

The current development direction uses two ESP32 controllers, each responsible for two bottle sensors, with a Raspberry Pi acting as a central communication and cloud gateway. A DWIN 7-inch DGUS HMI is connected to the ESP32 controllers for bedside status display.

```text
Bottle sensors (4 total)
        |
   Two ESP32 boards
   (2 sensors each)
        |
   Bedside DWIN HMI
   (bottle status display)

Two ESP32 boards
        |
   Raspberry Pi gateway
        |
   Firebase / web dashboard
   (when network connectivity is available)
```

The display and monitoring path is intended to support local operation. Cloud reporting is an additional feature and depends on network availability; it must not be treated as the only alert path.

## Hardware Direction

| Component | Intended role |
|---|---|
| ESP32 DevKit V1 | Sensor acquisition and local control |
| XKC-Y26-NPN non-contact sensors | Bottle fill/empty detection |
| DWIN 7-inch DGUS HMI (800 × 400) | Bedside status and user interface |
| Raspberry Pi | Gateway for aggregation and optional web/cloud reporting |
| Power and interface circuitry | Regulated supply and safe signal interfacing |

Confirm exact wiring, voltage levels, isolation and component revisions against the actual prototype before reproducing the setup.

## Software & Communication

- ESP32 firmware for sensor acquisition and bottle-state handling.
- UART communication between controller(s) and the HMI.
- ESP32-to-Raspberry Pi communication for aggregation.
- Optional cloud/dashboard integration through the Raspberry Pi.

Implementation details, pin assignments and message formats should be documented alongside the corresponding verified firmware revision.

## Safety & Validation

SalineX is an academic prototype, not a certified medical device. It must not be used to control patient infusion or replace clinical monitoring.

Before any real-world clinical use, the system would require engineering verification, fail-safe design, electrical and medical-device safety assessment, usability testing, risk management, and appropriate regulatory approvals. Sensor errors, power loss, communication failure and false alerts must be evaluated.

## Planned Repository Structure

```text
SalineX/
├── README.md
├── firmware/
│   ├── esp32-controller-a/
│   └── esp32-controller-b/
├── raspberry-pi/
├── hardware/
│   ├── diagrams/
│   └── photos/
├── docs/
└── tests/
```

Folders will be added as the corresponding source files and validated artifacts are ready.

## Project Recognition

SalineX received the **Best Project – 1st Prize** recognition at college, as reported by the project team.

## Contributors

- Alpa Pande
- Ayush Nimje
- Omkar Kulkarni
- Omsail Rajurkar
- Rugved Pardhy

**Guide:** Mr. Rohan Vaidya  
**Department:** Industrial Internet of Things

---

For project background and portfolio work, visit [Omkar's portfolio](https://omkar-kulkarni-portfolio.omkar260205.chatgpt.site/).


## Engineering documentation

- [System architecture](docs/architecture.md) — prototype components, data flow, communication design notes, and safety boundaries.
- [Prototype validation plan](docs/validation-plan.md) — functional and offline test checklist with a test-record template.
