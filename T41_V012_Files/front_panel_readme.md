# K9HZ T41-EP V12 Front Panel

## Builder's Guide

This guide is intended to help you prepare for and build the **T41 V12 Front Panel**. It explains the board's purpose, highlights important V12 hardware details, and points you to the documents needed during assembly.

> **Recommended build order:** Build the Display first. 
------------------------------------------------------------------------
## 1. Board overview

The Front Panel board carries the user controls (switches and encoders) for the radio and connects to the Front Panel/Encoder connector on the Main Board.

The Main Board supports the newer K9HZ Front Panel boards. They replace the legacy V010/V011 Switch Matrix board.

## 2. Build documents and resources

Keep these documents available while building the board.

-   **BOMS**\
    Component list. Use it to identify the parts required for the build.\

	-   [Front Panel Electronics](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Front_Panel_Boards/K9HZ_Front_Panel_Boards_BOMs/K9HZ_Front_Panel_Electronics_BOM_V012.6_10-5-26.pdf)
	-   [Switch Matrix Board](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Front_Panel_Boards/K9HZ_Front_Panel_Boards_BOMs/K9HZ_Switch_Matrix_Board_BOM_V012.6_11-15-23.pdf)
    
-   **Schematic**\
    Circuit reference for component connections and signal paths.\
    
	-   [Front Panel Electronics](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Front_Panel_Boards/K9HZ_Front_Panel_Boards_Schematics_PDFs/K9HZ_Front_Panel_Electronics_Schematic_V12.6_11-17-25.pdf)
	-   [Switch Matrix Board](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Front_Panel_Boards/K9HZ_Front_Panel_Boards_BOMs/K9HZ_Switch_Matrix_Board_BOM_V012.6_11-15-23.pdf)
	
-   **[Assembly manual](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Front_Panel_Boards/K9HZ_Front_Panel_Assembly_Manuals/K9HZ_Front_Panel_Boards_Assembly_Manual_V12.6_10-05-26.pdf)**\
    Follow this document for the component-by-component assembly instructions.\

-   [**Order the bare PCB set**](https://boardsandkits.com/product/t41-v12-front-panel-pcb-set-bare/)\
    Source for the bare Front Panel board.\


**Important:** This README is a builder's overview and reference. Use
the assembly manual for the actual component placement and assembly
sequence.

## 3. Important V12 hardware details

### 3.1 Main Board connection

The Front Panel connects to the Front Panel/Encoder connector on the Main Board. The Main Board readme covers a compatibility jumper for the legacy Switch Matrix hardware. That jumper (connector pin 9 to Teensy pin 39) is **not** needed with the K9HZ Front Panel.

### 3.2 Enclosure

3D-printable front panels for the V12 are in `T41_3D_Printed_Stuff`. The KI3P front panel example schematic is in `T41_V012_Schematic_PDFs`.

*TODO: add the Front Panel power, encoder, and display connections.*

## 4. Build preparation checklist

Before beginning assembly, work through this checklist.

-   [ ] Obtain the PCB or kit.
-   [ ] Download the BOM, schematic, and assembly manual.
-   [ ] Check the BOM against the components on hand.
-   [ ] Confirm that the Main Board is built.
-   [ ] Decide on a front panel enclosure (see `T41_3D_Printed_Stuff`).
-   [ ] Assemble the board by following the assembly manual.

## 5. Quick reference

| Item                     | Requirement or detail                               |
| ------------------------ | --------------------------------------------------- |
| Board revision           | V12                                                 |
| Recommended build order  | [Display](./T41_V012_Files/display_readme.md) first |
| Main Board connection    | Front Panel/Encoder connector                       |
| Legacy Main Board jumper | Not required with the K9HZ Front Panel              |

------------------------------------------------------------------------

## Project references

-   PCB ordering:  [Order the bare PCB set](https://boardsandkits.com/product/t41-v12-front-panel-pcb-set-bare/)
-   BOM: 
	-   [Front Panel Electronics](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Front_Panel_Boards/K9HZ_Front_Panel_Boards_BOMs/K9HZ_Front_Panel_Electronics_BOM_V012.6_10-5-26.pdf)
	-   [Switch Matrix Board](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Front_Panel_Boards/K9HZ_Front_Panel_Boards_BOMs/K9HZ_Switch_Matrix_Board_BOM_V012.6_11-15-23.pdf)
-   Schematic: 
	-   [Front Panel Electronics](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Front_Panel_Boards/K9HZ_Front_Panel_Boards_Schematics_PDFs/K9HZ_Front_Panel_Electronics_Schematic_V12.6_11-17-25.pdf)
	-   [Switch Matrix Board](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Front_Panel_Boards/K9HZ_Front_Panel_Boards_BOMs/K9HZ_Switch_Matrix_Board_BOM_V012.6_11-15-23.pdf)
-   Assembly manual: [Assembly manual](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Front_Panel_Boards/K9HZ_Front_Panel_Assembly_Manuals/K9HZ_Front_Panel_Boards_Assembly_Manual_V12.6_10-05-26.pdf)