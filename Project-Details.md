## Project Title
EqualCare BCI - Team 2, Maker's Asylum Innovation School

## Problem Statement
Enable people with limited mobility or speech to communicate basic requests to caregivers. The existing wiki identifies inaccessible speech/manual controls and uncertainty about request receipt as the problem; published user-research evidence is unavailable.

## Solution
The documented EqualCare design connects gel electrodes around the eyes to a BioAmp EOG amplifier, then an ESP32 for gesture detection. Wi-Fi connects the ESP32 to a patient request menu; patient and staff laptops exchange requests and acknowledgements. A joystick supplies backup input. All of these end-to-end behaviors are **planned/documented, not verified as built**.

### Functionality and evidence

| Area | Verified material | Status |
| --- | --- | --- |
| Architecture | EqualCare hardware diagram and control flowchart | Documented design |
| Components | BoM marks several items ordered/delivered | Procurement recorded; assembly not demonstrated |
| Eye-signal acquisition and gesture detection | Electrode, BioAmp and ESP32 blocks | Planned; no firmware or recordings published |
| Patient menu, staff dashboard and acknowledgements | Hardware diagram | Planned; no application code or integration results published |
| OLED feedback and joystick correction | Control flowchart | Planned; not validated |
| Circuit and enclosure | Folder placeholders only | No published wiring schematic, PCB or CAD model |
| Performance and demonstration | No project demo or measurements in repository | Not verified |

### Documented control flow
The flowchart begins with power-on and bio-signal acquisition. The ESP32 detects a configured command, a laptop game/application applies it, and an OLED displays the movement name. A correct movement continues the loop; an incorrect movement is corrected using the joystick. If no command is detected, the OLED displays “Focus”. This label is UI feedback, not evidence of attention measurement. Gesture definitions, thresholds, calibration and communication protocol are not specified.

## Additional Information
### Team
The BoM names Aarush Mehta, Avaneesh Devendra Phadte, Kanika Suri and Jiyaan Shah; mentor: Shivam Kulkarni. The README identifies the 2026 Winter Diwali Cohort #8, while the BoM header says Cohort 1. This metadata discrepancy remains unresolved.

### Scope and remaining work
The README and BoM describe accessible gaming; the EqualCare hardware diagram describes caregiver communication. The OLED appears in the flowchart/BoM but not in the EqualCare hardware diagram. The hardware diagram labels the processor generically as ESP32; the BoM specifies ESP32-S3-N16R8, while a reference datasheet covers ESP32-WROVER-E. These documents need reconciliation before reproducible assembly instructions can be provided.

No supported installation procedure, pin assignment, build command, validated gesture set, request vocabulary, accuracy, latency or clinical testing result is published. Future documentation should establish these from implementation and tests rather than assume them.

## TLDR
EqualCare proposes eye-movement control for a patient request menu, with caregiver acknowledgement and joystick backup.

## Sources

- [EqualCare hardware block diagram](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/Documentation/EqualCare%20%E2%80%93%20Hardware%20Block%20Diagram.pdf), page 1.
- [EqualCare BCI flowchart](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/Documentation/EqualCare%20BCI%20-%20Flowchart.pdf), page 1.
- [Project bill of materials](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/BCI_Gaming_BOM%20-%20Team_BoM.csv).
- [Repository README](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/README.md).

Reviewed against repository commit `07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431` on 10 November 2026. Diagrams describe intended behavior; they are not evidence of a working implementation.
