## 📋 Bill of Materials (BoM)

The [repository BoM CSV](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/BCI_Gaming_BOM%20-%20Team_BoM.csv) is the source of component quantities, recorded costs and order status. It still describes the gaming concept. Listed or delivered parts do not establish a completed EqualCare prototype.

| Component | Quantity recorded | Unit cost recorded (INR) | Order status recorded |
| --- | --- | --- | --- |
| ESP32-S3-N16R8 development board | 1 | 795 | Ordered; delivered |
| BioAmp V3 spare cable | 1 | 339 | Ordered; delivered |
| BioAmp EXG Pill | 1 | 2,599 | Ordered; delivered |
| PS2 joystick module | 1 | 120, with shipping | Ordered; delivered |
| OLED display module | 1 | 489 | Ordered; delivered |
| Companio electrode gel | 2 | 199 | Ordered; delivered |
| Gel electrodes | 1 pack of 100 | 650 | Ordered; estimated delivery “10 Oct”, not marked delivered |
| Breadboard | Not recorded | Not recorded | Not recorded |
| Jumper wires and resistors | Not recorded | Not recorded | Not recorded |
| Headbands / Velcro strip | Not recorded | Not recorded | Not recorded |

### Gaps and specification checks
- The isolated battery pack and patient/staff laptops in the hardware diagram have no corresponding costed rows in this CSV.
- The OLED row names a 1.54-inch module but links to a 1.3-inch product; the reference folder also contains a 1.3-inch SH1106 datasheet. Confirm the actual part and interface.
- The BoM specifies ESP32-S3-N16R8; the reference folder contains an ESP32-WROVER-E datasheet. Do not assume matching pinouts.
- Hardware numbering and purpose descriptions in the BoM differ from the EqualCare diagram. Use component names when comparing them.
- Prices are historical entries, not current quotations. A complete system cost cannot be established from the incomplete CSV.

## Sources

- [EqualCare hardware block diagram](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/Documentation/EqualCare%20%E2%80%93%20Hardware%20Block%20Diagram.pdf), page 1.
- [EqualCare BCI flowchart](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/Documentation/EqualCare%20BCI%20-%20Flowchart.pdf), page 1.
- [Project bill of materials](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/BCI_Gaming_BOM%20-%20Team_BoM.csv).
- [Repository README](https://github.com/MakersAsylumPrograms/IS2026_WI_Team02_BCI_gaming/blob/07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431/README.md).

Reviewed against repository commit `07cddce2c080f7a8aa9588aeaa9f1dc6a5d27431` on 10 November 2026. Diagrams describe intended behavior; they are not evidence of a working implementation.
