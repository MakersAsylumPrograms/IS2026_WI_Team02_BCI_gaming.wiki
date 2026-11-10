## Project Title
EqualCare BCI (Equal Care)

## Problem Statement
Patients with limited mobility or speech impairments may find verbal requests and manual nurse-call buttons difficult to use. EqualCare explores an alternative way to communicate basic needs to caregivers and receive acknowledgement. This problem statement is retained from the existing project wiki; no user study is published in the repository.

## Solution
EqualCare is a proposed assistive communication system that uses electrodes around the eyes and a BioAmp EXG Pill to acquire eye-movement signals (EOG). An ESP32 is intended to detect gestures and send commands over Wi-Fi to a patient laptop's request menu. A staff laptop would display requests and exchange acknowledgements with the patient interface. A joystick provides a planned backup input.

**Status:** the architecture and component list are documented. A working end-to-end system is not verified by the published repository: firmware, application code, assembled-prototype evidence and test results are not present.

## Additional Information
- **Terminology:** the repository retains the name BCI Gaming, but the EqualCare hardware diagram specifies EOG from eye movements. It does not establish EEG-based thought decoding.
- **Design differences:** the flowchart describes a laptop game/application, OLED command feedback and joystick correction. The hardware diagram instead shows patient/staff request interfaces and Wi-Fi acknowledgement. Treat these as distinct documented design views, not a fully integrated implementation.
- **Next steps:** reconcile these designs and publish the firmware, applications, wiring, calibration procedure and measured test results. These are documentation and implementation gaps, not completed work.
- **Project safety requirement:** the hardware diagram specifies isolated battery power only while electrodes are worn, with no USB or charger connected during human testing. This statement is a design constraint, not evidence of safety validation.
- See [Project Details](Project-Details), [Bill of Materials](Bill-of-Materials-(BOM)) and [Circuit & CAD Files](Circuit-&-CAD-Files).

## TLDR
EqualCare proposes eye-movement control for a patient request menu, with caregiver acknowledgement and joystick backup.

## Sources

- [EqualCare hardware block diagram](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/Documentation/EqualCare%20%E2%80%93%20Hardware%20Block%20Diagram.pdf), page 1.
- [EqualCare BCI flowchart](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/Documentation/EqualCare%20BCI%20-%20Flowchart.pdf), page 1.
- [Project bill of materials](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/BCI_Gaming_BOM%20-%20Team_BoM.csv).
- [Repository README](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/README.md).

Reviewed against repository commit `07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431` on 10 November 2026. Diagrams describe intended behavior; they are not evidence of a working implementation.
