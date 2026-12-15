# SalineX — Prototype Validation Plan

This document is a planning checklist for an academic prototype. It is not a clinical validation protocol and does not authorize patient use.

## Test record template

For every test, record:

- Test ID and date
- Hardware revision and sensor/controller identifiers
- Firmware version and DGUS project version
- Setup and test conditions
- Expected behaviour
- Observed behaviour
- Pass/fail and evidence link
- Defect or follow-up action

## Functional test groups

### Sensor input
- Verify each sensor output independently.
- Confirm the configured active state and electrical levels.
- Test stable readings, transitions, sensor disconnection, and noisy inputs.
- Confirm the displayed state matches the sensor input after the documented debounce/filter interval.

### Controller and communication
- Confirm each ESP32 reports a unique controller identifier.
- Verify message framing, integrity checks, and malformed-message handling.
- Test serial cable disconnection, restart, and recovery.
- Confirm stale readings are visibly distinguished from current readings.

### HMI
- Verify all four bottle indicators map to the correct sensor channels.
- Check text fields, touch controls, and screen navigation.
- Confirm the interface does not silently display old data after communication loss.

### Offline and gateway behaviour
- Verify local sensing and display continue without internet access.
- Confirm gateway or cloud failure does not block local status updates.
- Test gateway restart and recovery without losing controller identity.

## Safety boundary

Do not connect this prototype to a patient or use it to control infusion. Bottle-level sensing does not establish flow rate, line patency, correct dosing, or absence of air in the line. Any future clinical pathway requires qualified medical-device risk assessment, independent verification, and regulatory review.
