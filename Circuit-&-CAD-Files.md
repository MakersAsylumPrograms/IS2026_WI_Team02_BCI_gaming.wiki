## 🔗 Block and Circuit Diagram

### EqualCare architecture - planned
[Hardware block diagram (PDF)](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/Documentation/EqualCare%20%E2%80%93%20Hardware%20Block%20Diagram.pdf)

Gel electrodes around the eyes → BioAmp Pill (EOG amplifier) → ESP32 (gesture detection) → Wi-Fi → patient laptop (request menu). The patient laptop exchanges requests/acknowledgements over Wi-Fi with the staff laptop (request dashboard).

The joystick supplies analog X/Y and button input to the ESP32. The diagram shows an isolated battery supply to the ESP32 and a 3.3 V/GND connection from ESP32 to BioAmp. These are diagram labels, not a verified circuit or wiring recommendation.

**Safety requirement stated in the diagram:** electrodes are used only on isolated battery power; no USB or charger is connected during human testing. No safety validation report is published.

### Control loop - planned
[BCI flowchart (PDF)](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/Documentation/EqualCare%20BCI%20-%20Flowchart.pdf) describes command detection, laptop game/application control, OLED movement feedback, a “Focus” message when no command is detected, and joystick correction. It does not show the staff dashboard or acknowledgement flow. The two diagrams need reconciliation.

### Circuit availability
The [Electronics folder](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/tree/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/Electronics) contains only a placeholder README. No pin-level circuit, PCB layout or CirkitDesigner project is published. Wiring and voltage compatibility must be established before this becomes a reproducible build guide.

## 🧩 CAD Files
The [CAD folder](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/tree/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/CAD) contains only a placeholder README. No enclosure, electrode mounting design or editable CAD model is published.

The [Reference_Data folder](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/tree/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/Reference_Data) holds supplier documentation for BioAmp EXG Pill, KY-023 joystick, SH1106 OLED and ESP32-WROVER-E. These describe components, not an assembled EqualCare system; processor/display selection differs from parts of the BoM.
