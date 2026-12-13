# K9HZ T41-EP V12 Automatic Antenna Tuner

![Antenna Tuner Controller](<./Images/atu_control.jpg>)    ![Antenna Tuner](<./Images/atu.jpg>)`

## Builder's Guide

This guide is intended to help you prepare for and build the **T41 V12 Automatic Antenna Tuner (ATU)**. It explains the board's purpose, highlights important V12 hardware details, and points you to the documents needed during assembly.

> **Recommended build order:** Build after the 20W Power Amp

------------------------------------------------------------------------

## 1. Board overview

The Automatic Antenna Tuner matches the antenna to the radio. In V12.8 the LPF's TR carrier board was modified so the tuner sits in the RF chain before the T/R switch and before the one-of-four antenna selection.  It was designed to cover a wide range of impedances by restructuring the antenna tuner capacitor and inductor elements.

The ATU consists of 2 interconnected boards, a control board and a RF board.

## 2. Build documents and resources

Keep these documents available while building the board.

-   **[BOM](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Antenna_Tuner/K9HZ_Antenna_Tuner_BOMs/K9HZ_100W_Antenna_Tuner_BOM_012826.xlsx)**\
    Component list. Use it to identify the parts required for the build.\

-  **Schematics**
	-Circuit reference for component connections and signal paths.\
	-  **[Control Board Schematic](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Antenna_Tuner/K9HZ_Antenna_Tuner_Schematic_PDFs/K9HZ_100W_Antenna_Tuner_Control_Board_Schematic_V2.01_PDF_111526.pdf)**\
	-  **[RF Board Schematic](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Antenna_Tuner/K9HZ_Antenna_Tuner_Assembly_Instructions/K9HZ_Antenna_Tuner_RF_Board_V2.0_Assembly_Instructions.pdf)**\
	    
-   **Assembly manuals**\
    Follow this document for the component-by-component assembly instructions.\
	-   [**Control Board**](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Antenna_Tuner/K9HZ_Antenna_Tuner_Assembly_Instructions/K9HZ_Antenna_Tuner_Control_Board_V2.0_Assembly_Instructions.pdf)\
	-   [**RF Board**](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Antenna_Tuner/K9HZ_Antenna_Tuner_Assembly_Instructions/K9HZ_Antenna_Tuner_RF_Board_V2.0_Assembly_Instructions.pdf)\
	-   [**LPF Daughter Board**](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Antenna_Tuner/K9HZ_Antenna_Tuner_Assembly_Instructions/K9HZ_LPF_Daughter_Board_V2.0_Assembly_Instructions.pdf)\
		 
-   **[Order the bare PCB board set](https://boardsandkits.com/product/k9hz-auto-tuner-board-set-blank/)**\
    Source for the bare ATU board or kit.\
    

**Important:** This README is a builder's overview and reference. Use
the assembly manual for the actual component placement and assembly
sequence.

## 3. Important V12 hardware details

### 3.1 Onboard power supply

The ATU is powered with 12 V through a connector on the back side of the
board. A 5 V regulator supplies the remaining parts. 

### 3.2 I2C address

The ATU is controlled entirely over I2C by an MCP23017 I/O expander and a MCP23008 I/O expander.  Solder shut J4, J5, J6, J8 and J9 and leave J7 open.  This corresponds to I2C address **0x20** and **0x21**

### 3.3 Required LPF configuration

The tuner requires the V12.8 TR carrier board on the [Low Pass Filter](./low_pass_readme.md) board.


## 4. Build preparation checklist

Before beginning assembly, work through this checklist.

-   [ ] Obtain the boards.
-   [ ] Download the BOM, schematics, and assembly manuals.
-   [ ] Check the BOM against the components on hand.
-   [ ] Confirm that you have the V12.8 LPF TR carrier board.
-   [ ] Assemble the boardsby following the assembly manuals.

## 5. Quick reference

| Item                    | Requirement or detail               |
| ----------------------- | ----------------------------------- |
| Board revision          | V2.0                                |
| Recommended build order | after [20W PA ](./20W_readme.md)    |
| Power Requirements      | 12-15 VDC at 100ma max              |
| RF Input                | Up to 150W max                      |
| Control                 | I2C for commands to impedance match |
| Impedance Matching      | 35-1,200 Ohms inclusive             |

------------------------------------------------------------------------
## Project references

-   PCB ordering: [Order the bare PCB board set](https://boardsandkits.com/product/k9hz-auto-tuner-board-set-blank/)
-   BOM: [BOM](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Antenna_Tuner/K9HZ_Antenna_Tuner_BOMs/K9HZ_100W_Antenna_Tuner_BOM_012826.xlsx)
-   Schematics: 
	  [Control Board Schematic](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Antenna_Tuner/K9HZ_Antenna_Tuner_Schematic_PDFs/K9HZ_100W_Antenna_Tuner_Control_Board_Schematic_V2.01_PDF_111526.pdf)
	  [RF Board Schematic](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Antenna_Tuner/K9HZ_Antenna_Tuner_Assembly_Instructions/K9HZ_Antenna_Tuner_RF_Board_V2.0_Assembly_Instructions.pdf)
-   Assembly manual: 
	[Control Board](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Antenna_Tuner/K9HZ_Antenna_Tuner_Assembly_Instructions/K9HZ_Antenna_Tuner_Control_Board_V2.0_Assembly_Instructions.pdf)
	[RF Board](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Antenna_Tuner/K9HZ_Antenna_Tuner_Assembly_Instructions/K9HZ_Antenna_Tuner_RF_Board_V2.0_Assembly_Instructions.pdf)
	[LPF Daughter Board](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_Antenna_Tuner/K9HZ_Antenna_Tuner_Assembly_Instructions/K9HZ_LPF_Daughter_Board_V2.0_Assembly_Instructions.pdf)
