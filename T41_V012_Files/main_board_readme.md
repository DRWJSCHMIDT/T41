# K9HZ T41-EP V12 Main Board

![Main Board](<./Images/main.jpg>)

## Builder's Guide

This guide is intended to help you prepare for and build the **T41 V12
Main Board**. It explains the board's purpose, highlights important V12
hardware details, and points you to the documents needed during
assembly.

> **Recommended build order:** Build the Main Board first. The Teensy
> processor on this board can then be used with the available test
> software to help test the other T41 boards as you build them.

------------------------------------------------------------------------

## 1. Board overview

The K9HZ T41 Main Board is the next-generation main board for the T41
software-defined transceiver.

It is based on Al Peter's V011 board, with several additions and
changes:

-   Additional control lines for off-board accessories.
-   Front-panel support.
-   Display-voltage selection.
-   A new display-driver section.
-   A soft-ON/OFF circuit that supports Teensy shutdown code.
-   An onboard power supply.

In this revision, the Teensy board and Teensy Audio Hat are the only
plug-in boards. Hardware that was previously implemented on other
plug-in boards has been moved onto the Main Board, allowing the
circuitry to be customized for the T41. This arrangement is intended to
provide lower-noise and wider, flat-bandwidth signals to and from the
DAC and ADC.

## 2. Build documents and resources

Keep these documents available while building the board.

-   **[Main Board BOM](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_BOMs/T41_Main_Board_BOM_V012.6_09-28-24.pdf)**\
    Component list. Use it to identify the parts required for the build.

-   **[Main Board schematic](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Schematic_PDFs/T41_Main_Board_Schematic_V012.6_04-26-24_KiCad.pdf)**\
    Circuit reference for component connections and signal paths.

-   **[Main Board assembly manual](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Assembly_Manuals/T41_Main_Board_Assembly_Manual_020126.pdf)**\
    Follow this document for the component-by-component assembly
    instructions.

-   **[Order the bare Main Board PCB](https://boardsandkits.com/product/t41-blank-main-pcb/)**\
    Source for the bare Main Board printed circuit board.

**Important:** This README is a builder's overview and reference. Use
the assembly manual for the actual component placement and assembly
sequence.

## 3. Important V12 hardware details

The following items distinguish the V12 Main Board and should be
understood before assembly.

### 3.1 Onboard power supply

The V12 Main Board has its own power supply. All V12 boards have their
own power supplies.

The 12 V supply is switched on at the Main Board and distributed to the
other radio boards.

### 3.2 Components on both sides of the PCB

Components are installed on the back side of the Main Board as well as
the front. This was done to optimize board space and reduce noise.

Be sure to inspect both sides of the PCB when checking component
placement and assembly.

### 3.3 Teensy Audio Hat adapter

The Main Board is supplied with a **Teensy Audio Hat Adapter**. It
shifts the Audio Hat to one side of the Teensy so that it clears the
heatsinks on the Main Board power supply.

When using this adapter:

-   Use 90-degree header pins for the Q-OUT, AGND, and I-OUT
    connections.
-   These connections are adjacent to Teensy pins 17, 18, and 19.
-   The header pins are installed on the top side of the Main Board.

### 3.4 Display voltage selection --- critical

> **WARNING: Incorrect display-voltage selection may destroy the
> display.**

Jumper **J2** selects the display supply voltage. Set it to match the
voltage of the display you ordered:

-   **3.3 V display:** Select 3.3 V at J2.
-   **5 V display:** Select 5 V at J2.

Verify the display's required voltage and the J2 setting before
connecting or powering the display. Do not guess at the setting.

## 4. Front-panel compatibility

The Main Board supports the newer K9HZ Front Panel boards and
connections. There is also a compatibility requirement for builders
using the older switch-matrix hardware.

### Using the legacy V010/V011 Switch Matrix board and encoders

Install one jumper wire:

-   Connect **pin 9** of the Main Board Front Panel/Encoder connector to
    **Teensy pin 39**.
-   Install this jumper on the **bottom side** of the Main Board.

### Using the newer K9HZ Front Panel boards

The pin 9-to-pin 39 jumper is **not required**.

## 5. Build preparation checklist

Before beginning assembly, work through this checklist.

-   [ ] Obtain the V12 Main Board PCB.
-   [ ] Download the BOM, schematic, and assembly manual.
-   [ ] Check the BOM against the components on hand.
-   [ ] Review the schematic and note that components are located on both sides of the PCB.
-   [ ] Determine whether the display is a 3.3 V or 5 V model.
-   [ ] Confirm that J2 is set for the correct display voltage.
-   [ ] Decide whether you will use the newer K9HZ Front Panel or the legacy V010/V011 Switch Matrix and encoders.
-   [ ] If using the legacy hardware, plan to install the pin 9-to-Teensy pin 39 jumper on the bottom of the board.
-   [ ] Review the Teensy Audio Hat adapter arrangement and the required 90-degree headers for Q-OUT, AGND, and I-OUT.
-   [ ] Assemble the board by following the assembly manual.

The Main Board should be built before the other T41 boards because its
Teensy processor and the available test software can be used to test
those boards.

## 6. Quick reference

------------------------------------- ---------------------------------------
  Item                                                     Requirement or detail
  ----------------------------------- ---------------------------------------
  Board revision                                  V12 Main Board

  Power                                                 Onboard supply; 12 V is switched at the Main Board and                                                                               distributed to other radio boards

  Display selection                            J2: 3.3 V or 5 V, matching the display

  Audio Hat                                         Supplied adapter shifts the Audio Hat to clear the power-supply                                                                heatsinks

  Audio Hat signal headers            90-degree headers for Q-OUT, AGND,
                           and I-OUT, adjacent to Teensy pins
                          17/18/19, on the top side

  Legacy front-panel hardware    Jumper Main Board connector pin 9
                           to Teensy pin 39, on the bottom

  New K9HZ Front Panel                Legacy jumper not needed

  Recommended build order        Main Board first
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Project references

-   PCB ordering: [T41 Main PCB --- Boards and Kits](https://boardsandkits.com/product/t41-blank-main-pcb/)
-   BOM: [T41 Main Board BOM V012.6](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_BOMs/T41_Main_Board_BOM_V012.6_09-28-24.pdf)
-   Schematic: [T41 Main Board Schematic V012.6](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Schematic_PDFs/T41_Main_Board_Schematic_V012.6_04-26-24_KiCad.pdf)
-   Assembly manual: [T41 Main Board Assembly Manual](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Assembly_Manuals/T41_Main_Board_Assembly_Manual_020126.pdf)
