# SalineX — System Architecture

## 1. Purpose

SalineX is an academic prototype concept for monitoring IV fluid bottle levels and notifying caregivers when a bottle approaches an empty state. The design explores multiple bottle inputs, a local display, and a gateway for optional remote monitoring.

## 2. Current prototype direction

| Layer | Planned component | Responsibility |
|---|---|---|
| Bottle sensing | 4 × XKC-Y26-NPN non-contact liquid-level sensors | Detect the configured bottle level state |
| Edge controllers | 2 × ESP32 DevKit boards | Each ESP32 reads two bottle sensors and prepares status updates |
| Local interface | DWIN 7-inch DGUS HMI, 800 × 400 | Display bottle states and bed/patient interface fields |
| Gateway | Raspberry Pi | Receive controller updates and coordinate optional web/cloud forwarding |
| Remote view | Web/tablet dashboard and optional Firebase integration | Present remote status when network connectivity is available |

This table describes the intended prototype architecture. Actual wiring, firmware, and communication behaviour should be confirmed against the latest tested hardware revision before deployment.

## 3. Data flow

```text
Bottle sensors (1–2) ──> ESP32 A ──┐
                                   ├──> Local HMI status display
Bottle sensors (3–4) ──> ESP32 B ──┘
          │                 │
          └──── serial data ┴────> Raspberry Pi gateway
                                      │
                                      └──> Optional web / cloud dashboard
```

The local HMI and gateway are separate integration paths. The Raspberry Pi is not intended to drive the DWIN display directly in this architecture.

## 4. Communication design notes

- Sensor inputs are read by the ESP32 controllers.
- The ESP32-to-HMI UART protocol and VP address mapping must be documented alongside the matching DGUS project.
- The two-controller-to-display arrangement requires a defined arbitration/aggregation strategy. Do not connect two UART transmitters to one receiver line without a designed interface.
- The Raspberry Pi receives status messages through its own serial interface(s). Message framing, controller identity, update interval, timeout behaviour, and error handling should be specified in firmware.
- Cloud forwarding is optional and must not be required for local status indication.

## 5. Safety and validation boundaries

SalineX is an educational prototype, not a certified medical device. It must not be used to control patient infusion or make clinical decisions.

Before any clinical or patient-facing use, the design would require qualified medical-device engineering review, risk management, electrical and software verification, usability testing, cybersecurity assessment, and appropriate regulatory approvals. Sensor state detection alone does not establish fluid flow, line patency, or safe infusion.

## 6. Validation checklist

- [ ] Verify each sensor independently across representative bottle types and fill levels.
- [ ] Confirm sensor polarity, voltage levels, isolation, and ESP32 input protection.
- [ ] Test disconnected, stuck, noisy, and contradictory sensor states.
- [ ] Verify that each ESP32 can be identified unambiguously in gateway messages.
- [ ] Test HMI updates, stale-data indication, and controller disconnect handling.
- [ ] Test operation without Wi-Fi or cloud access.
- [ ] Record firmware version, wiring revision, test conditions, and observed results.

## 7. Recommended repository layout

```text
SalineX/
├── README.md
├── docs/
│   ├── architecture.md
│   └── validation-plan.md
├── firmware/
│   ├── esp32-controller-a/
│   └── esp32-controller-b/
├── raspberry-pi/
└── hardware/
    └── wiring-and-pinout/
```

Only add firmware, wiring diagrams, or test evidence after the corresponding revision has been verified on the physical prototype.
