# K9HZ T41-EP V12 20W Power Amp

![20 Watt Power Amp unpopulated board](<./Images/K9HZ_20W.png>)

## Builder's Guide

This guide is intended to help you prepare for and build the **T41 V12 20W Power Amp**. It explains the board's purpose, highlights important V12 hardware details, and points you to the documents needed during assembly.

> **Recommended build order:** Build after the LPF boards.

------------------------------------------------------------------------
## 1. Board overview

The 20W Power Amp raises the transmit output of the T41 exciter.  It works from 1-54Mhz, 1mW input,  12V powered, and indestructible/ key-down. Gain is +0.1/-0.2dB over the entire frequency range.  The board is best built as Semi-Kit from Boards and Kits.Com

## 2. Build documents and resources

Keep these documents available while building the board.
   
-   **[20W PA Semi-Kit BOM](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_20W_PA/K9HZ_20W_PA_BOM/20W%20AMP%20160M-6M%20V2.4%20Semi-kit%20BOM%20121523.pdf)**\
    Component list. Use it to identify the parts required for the build.

-   **[20W PA Schematic](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_20W_PA/K9HZ_20W_PA_Schematics_PDF/20W%20AMP%20160M-6M%20Schematic%20V2.4%20092523.pdf)**\
    Circuit reference for component connections and signal paths.

-   **[20W PA Assembly Manual](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_20W_PA/K9HZ_20W_PA_Assembly_Instructions/20W_Amp_Build_Instructions_V2.4_060824.pdf)**\
    Follow this document for the component-by-component assembly
    instructions.

-   **[Order the 20W PA Semi Kit](https://boardsandkits.com/product/k9hz-20w-1-54mhz-pa-semi-kit/)**\
    Source for the bare Main Board printed circuit board.

**Important:** This README is a builder's overview and reference. Use
the assembly manual for the actual component placement and assembly
sequence.

## 3. Important V12 hardware details

### 3.1 Onboard power supply

The BPF is powered with 12 V through a connector on the front side of the
board. 

## 4. Build preparation checklist

Before beginning assembly, work through this checklist.

-   [ ] Obtain the PCB or kit.
-   [ ] Download the BOM, schematic, and assembly manual.
-   [ ] Check the BOM against the components on hand.
-   [ ] Plan heat sinking for the amplifier.
-   [ ] Assemble the board by following the assembly manual.

## 5. Quick reference

| Item                    | Requirement or detail                                |
| ----------------------- | ---------------------------------------------------- |
| Board revision          | V2.4                                                 |
| Recommended build order | after [Low Pass Filters (LPF)](./low_pass_readme.md) |
| Power Requirements      | 12-15VDC at 3A max.                                  |
| Frequency Range         | 1.8Mhz - 54Mhz                                       |
| Input                   | 1mW nominal, 50 Ohms.  Pad for higher power input    |
| Output                  | 10W or 15W RMSmin, 20W PEP, 50 Phms                  |
| Pre-driver              | OPA2674ID High Frequenct Dual Video Amplifier        |
| Final Transistors       | Push-Pull pair of RD16HHF1-501                       |
| Class of Operation      | Normally AB2, but can be any class C-A               |
| Bias Setting            | 250ma per RD16HHF1 for AB2 operation                 |
| PTT                     | 3-12V positive at J3                                 |
| Modes of Operation      | AM, CW, SSB, FM                                      |

------------------------------------------------------------------------

## Project references

-   PCB ordering: [Order the 20W PA Semi Kit](https://boardsandkits.com/product/k9hz-20w-1-54mhz-pa-semi-kit/)
-   BOM:  [20W PA Semi-Kit BOM](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_20W_PA/K9HZ_20W_PA_BOM/20W%20AMP%20160M-6M%20V2.4%20Semi-kit%20BOM%20121523.pdf)
-   Schematic: [20W PA Schematic](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_20W_PA/K9HZ_20W_PA_Schematics_PDF/20W%20AMP%20160M-6M%20Schematic%20V2.4%20092523.pdf)
-   Assembly manual: [20W PA Assembly Manual](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_20W_PA/K9HZ_20W_PA_Assembly_Instructions/20W_Amp_Build_Instructions_V2.4_060824.pdf)
