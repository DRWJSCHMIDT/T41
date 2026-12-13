# T41-EP

This is the repository for the officially released V10, V11, and V12 versions of the T41 Software Defined Transceiver hardware and kits.  Please read the areas below to understand this project, order boards, make your own boards, find build part lists (BOMs), order kits, and documentation that supports the T41 project.

![A completed T41-EP SDT with a 3D printed case and front panel](<T41_3D_Printed_Stuff/Front Panel From Jack KC7VLO/Finished Front Panel Picture 101826.jpg>)

*A completed T41-EP SDT in a 3D printed case with the V12 front panel (built by Jack Wilson -KC7VLO).*

## What is the T41 project?

The T41 is an open-source, amateur radio **Software Defined Transceiver (SDT)** for the HF bands.  It is a "build it yourself" radio:  the schematics, PCB designs, Gerbers, BOMs, assembly manuals, and 3D printable case files are all published here so that anyone can order boards, source parts (or buy a kit), and build a working radio.

How it works, in brief:

* **Teensy 4.1 does the DSP.**  A [Teensy 4.1](https://www.pjrc.com/store/teensy41.html) microcontroller (the "T41") performs all of the digital signal processing, user interface, and radio control in software.  New modes and features are added by updating the software, not the hardware.
* **Quadrature RF front end.**  An Si5351 clock generator provides quadrature local oscillator signals to a Tayloe-style quadrature sampling detector (receive) and quadrature sampling exciter (transmit).  The resulting I and Q signals are digitized and processed by the Teensy, which allows phase-based demodulation, image rejection, and wide spectrum/waterfall displays.
* **Complete transceiver.**  Band pass and low pass filtering, T/R switching, attenuators, audio in and out, a TFT display, encoders, and buttons make up the rest of the radio, split across a set of modular boards (Main, RF, Band Pass Filter, Display Driver, Second Receiver, etc.).  Optional add-ons such as power amplifiers, low pass filter modules, and an antenna tuner are available from the K9HZ projects.
* **Evolving open hardware.**  The project has gone through several hardware generations (V10, V11, V12, and the V12 Mini), each driven by builder feedback.  Hardware for the latest V12.8 board set is the most current and recommended for new builds.

The repository holds the hardware side of the project.  The radio's software (the T41-EP SDT firmware shown on the display above) is maintained separately; the V10 source code is archived in `T41_V010_Files` for reference.

> **Looking for a file and can't find it?**  See [Where are my files.pdf](<Where are my files.pdf>) for a guide to where the T41, K9HZ_KI3P, and K9HZ project files live.


## What is in this repository?

| Folder | Description |
| --- | --- |
| [`T41_V010_Files`](T41_V010_Files) | Schematics, PCBs, Gerbers, BOMs, and source code for the original V10 hardware. |
| [`T41_V011_Files`](T41_V011_Files) | Schematics, PCBs, Gerbers, BOMs, documents, and modifications for the V11 hardware. |
| [`T41_V012_Files`](T41_V012_Files) | Everything for the current V12 (through V12.8) board set: schematics, PCBs, Gerbers, BOMs, and assembly manuals. |
| [`T41_V012_Mini_Files`](T41_V012_Mini_Files) | Schematics, KiCad projects, board pictures, and filter assembly instructions for the compact V12 Mini radio. |
| [`T41_Upgrade_Paths`](T41_Upgrade_Paths) | Diagrams showing how to upgrade V11 boards to V12 and the V12 single receiver wiring options. |
| [`T41_KiCad_Library`](T41_KiCad_Library) | Shared KiCad symbols, footprints, and 3D models needed to open the T41 PCB projects. |
| [`T41_Displays_For_T41_Radios`](T41_Displays_For_T41_Radios) | Datasheets for the 5, 7, 8, and 9 inch TFT displays used with the T41. |
| [`T41_Cases`](T41_Cases) | Information on commercially made cases (Cheval) for the T41. |
| [`T41_3D_Printed_Stuff`](T41_3D_Printed_Stuff) | STL, FreeCAD, and G-code files for printable cases, panels, knobs, brackets, and tools. |

### `T41_V010_Files`

| Subfolder | Description |
| --- | --- |
| `T41_V010_BOM` | Bills of materials for the V10 boards and transmit filters. |
| `T41_V010_Gerbers` | Gerber files for ordering V10 PCBs. |
| `T41_V010_PCB_PDFs` | PDF printouts of the V10 PCB layouts. |
| `T41_V010_PCBs` | KiCad PCB design projects for V10. |
| `T41_V010_Schematic_PDFs` | PDF printouts of the V10 schematics. |
| `T41_V010_Schematics` | KiCad schematic files for V10. |
| `T41_V010_Source_Code` | The original SDT Ver010 radio software source files. |

### `T41_V011_Files`

| Subfolder | Description |
| --- | --- |
| `BOMs` | Bill of materials for all V11 boards. |
| `Gerbers`, `T41_V011_Gerbers` | Gerber files for ordering V11 PCBs. |
| `PCB_PDFs`, `T41_V011_PCB_PDFs` | PDF printouts of the V11 PCB layouts. |
| `PCBs`, `T41_V011_PCBs` | KiCad PCB design projects for V11. |
| `Schematic_PDFs`, `T41_V011_Schematic_PDFs` | PDF printouts of the V11 schematics. |
| `Schematics`, `T41_V011_Schematics` | KiCad schematic files for V11. |
| `T41_V011_Documents` | Supporting V11 documents such as hardware hacks and oscillator notes. |
| `T41_V011_Modifications` | Community modifications to V11 (anti-aliasing filters, output transformer, TCXO and buffers). |

### `T41_V012_Files`

| Subfolder | Description |
| --- | --- |
| `T41_V012_Assembled_PCBs_V12.8` | Files for assembled V12.8 boards, including oscillator daughter card and fix-it notes. |
| `T41_V012_Assembly_Manuals` | Step-by-step assembly manuals for each V12 board, cables, and order of assembly. |
| `T41_V012_BOMs` | Bills of materials for V12 boards, plus oscillator and regulator alternatives. |
| `T41_V012_BPF_Design_Files` | Band pass filter design files and core datasheets contributed by builders. |
| `T41_V012_Design_Documents` | Datasheets, articles, pin usage tables, and design notes behind the V12 design. |
| `T41_V012_Differences_in_Versions` | Explanations of what changed between V11, V12, and V12.8 and why. |
| `T41_V012_Gerbers` | Gerber files for ordering V12 PCBs. |
| `T41_V012_PCB_Mechanical_Drawings` | Dimensioned mechanical drawings of the V12 boards. |
| `T41_V012_PCB_Pictures` | Photos and renders of blank and built V12 boards. |
| `T41_V012_PCBs` | KiCad PCB design projects for V12. |
| `T41_V012_Programming_Notes` | Notes on programming parts used on the boards, such as the ATtiny85. |
| `T41_V012_QC_Logs` | Test and quality-control reports for the filter and RF boards. |
| `T41_V012_Schematic_PDFs` | PDF printouts of the V12 schematics. |
| `T41_V012_Schematics` | KiCad schematic files for V12. |
| `T41_V012_Solder_Stencils` | Instructions for making printed solder stencils. |
| `T41_V012_Wiring_Diagrams` | Wiring diagrams for connecting the V12 boards together. |

### `T41_V012_Mini_Files`

| Subfolder | Description |
| --- | --- |
| `T41_V012_Mini_Assembly_Instructions` | Assembly instructions for the QRP Labs band pass and low pass filter kits used in the Mini. |
| `T41_V012_Mini_Board Pictures` | Pictures of the combined Main + RF board for the Mini. |
| `T41_V012_Mini_Projects` | KiCad projects for the Mini Main + RF board and LPF + PA board. |
| `T41_V012_Mini_Schematics_PDFs` | PDF printouts of the Mini schematics. |

### `T41_Upgrade_Paths`

| Item | Description |
| --- | --- |
| `Old Files` | Superseded upgrade path diagrams kept for reference. |

### `T41_KiCad_Library`

| Subfolder | Description |
| --- | --- |
| `3D_models` | 3D models of the T41 components for PCB rendering. |
| `SparkFun-Qwiic.pretty` | SparkFun Qwiic connector footprints. |
| `T41_Library.pretty` | T41 custom footprints (symbols are in the `.kicad_sym` files alongside). |

### `T41_3D_Printed_Stuff`

| Subfolder | Description |
| --- | --- |
| `BOard Mounting Brackets` | Printable STL for mounting the PCBs. |
| `BPF Core Holders` | Trays that hold toroid cores while winding the band pass filters. |
| `Ender_Printer_G-Code` | Ready-to-print G-code for Creality Ender CE3 Pro printers (V10 and V11 cases). |
| `Front Panel From Jack KC7VLO` | Pictures and files for a V12 7 inch front panel. |
| `KF5N_T41_V10_V11_Case` | KF5N's FreeCAD design for the V10/V11 case. |
| `KM5GT_V12_Modifications` | KM5GT's modifications of the KF5N case for the V12 boards. |
| `Knobs for dual encoders` | Concentric knob designs for dual encoders. |
| `Microphone` | A printable microphone design. |
| `STL_Files_From_Larry_Acklin` | STL files for the Zulkit front panels. |
| `Toroid_Winding_Devices` | G-code for a toroid winding aid. |
| `V010_5_in_Case_Stl_Files` | STL files for the V10 case with a 5 inch display. |
| `V010_5_in_Display_ Case_FreeCad_Files` | FreeCAD source files for the V10 5 inch case. |
| `V011_7_in_Display_Case_Files` | FreeCAD and 3MF source files for the V11 7 inch case. |
| `V011_7_in_Display_Case_Stl_Files` | STL files for the V11 7 inch case. |
| `V012_Front_Panel_With_Callsign` | A V12 front panel that can carry your call sign. |
| `Vxxx_Fan_Brackets` | A 24 mm fan bracket usable with any version. |
## Getting Started (Lets build it!)

[Getting Started](getting_started.md)
