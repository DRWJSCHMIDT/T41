# K9HZ T41-EP V12 Low Pass Filter (LPF)

 ![Low Pass Filter Controller](<./Images/lpf_controller.jpg>)

## Builder's Guide

This guide is intended to help you prepare for and build the **K9HZ
LPF Module**. It explains the module's purpose, highlights important
hardware details, and points you to the documents needed during
assembly.

> **Recommended build order:** Build the Band Pass Filter (BPF) first. 

------------------------------------------------------------------------

## 1. Board overview

The K9HZ LPF Module is a compact 11-band low-pass filter network that
also handles much of the RF management for the radio. It is a set of
**three boards**, and you can build as much or as little of it as you
need.

-   **Filter Board:** Eleven low-pass filters covering 160 m to 6 m
    (1.8--54 MHz), most with better than 50 dB attenuation. It can be
    built for 20 W or 100 W. It can also be used stand-alone as just a
    filter.
-   **Control Board:** Band selection, antenna selection, SWR and power
    measurement, and connections for the optional BPF, transverter, and
    PA modules.
-   **TR Carrier Board:** The transmit/receive switch (relay version;
    a PIN diode version was in design).

Features:

-   Works with the K9HZ 20W PA and 100W PA, the Digital Attenuator, a
    passive BPF (selectable in TX, RX, both, or bypass), and the
    Automatic Antenna Tuner.
-   Electronically selectable connections for an off-board BPF and for
    a transverter (4 m up to 10 GHz).
-   Passive 1.8 MHz high-pass filter on receive, which can be left off
    for a 630 m band.
-   Selection of four antenna connections plus a separate receive
    antenna input.
-   Transmit input of up to 10 mW, and a protected receive antenna
    output.
-   Forward and reflected power measurement.
-   No hardware changes are needed to integrate with the V12 T41. It
    can also be used with other QRP radios (some programming required).

## 2. Build documents and resources

Keep these documents available while building the boards.

-   **BOMs**\
    Component lists. Use them to identify the parts required for the
    build. Do not order the full Control Board BOM. It lists every
    option. Choose your options first.
    -   [Control Board BOM V1.10](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_BOMs/K9HZ_LPF-Control_Board_BOM_V1.10_08-26-25.xlsx)
    -   [Filter Board BOM, 20W V1.10](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_BOMs/K9HZ_20W_LPF-Filter_Board_BOM_V1.10_07-02-25.xlsx)
    -   [Filter Board BOM, 100W V1.00](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_BOMs/K9HZ_100W_LPF-Filter_Board_BOM_V1.00_09-22-24.xlsx)
    -   [TR Carrier Board BOM V1.00](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_BOMs/K9HZ_LPF-TR%20Carrier_Board_BOM_V1.00_01-10-24.xlsx)

-   **Schematics**\
    Circuit reference for component connections and signal paths.
    -   [Control Board V1.2](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_Schematic_PDFs/K9HZ_LPF-Control_Board_Schematic_V1.2_07-28-25_KiCad.pdf)
    -   [Filter Board V1.00](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_Schematic_PDFs/K9HZ_LPF-Filter_Board_Schematic_V1.00_01-17-24_KiCad.pdf)
    -   [TR Carrier (Relay) Board V2.00](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_Schematic_PDFs/K9HZ_LPF-Carrier_Relay_Board_Schematic_V2.00_01_06_26_KiCad.pdf)

-   **Assembly instructions**\
    Follow these for the build.
    -   [Filter Board V1.10 assembly instructions](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_Assembly_Instructions/K9HZ_LPF_Filter_Board_V1.10_Assembly_Instructions.pdf)
    -   [Control Board V1.10 assembly instructions](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_Assembly_Instructions/K9HZ_LPF_Control_Board_V1.10_Assembly_Instructions.pdf)

-   **[Module specifications](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_Specifications/K9HZ_LPF_Module_Specifications_V1.00_050224.docx)**\
    Full feature list and options.

-   **[Power measurement design notes](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_Design_Documents/K9HZ_LPF_V1.00_Power_Measurement_Design.docx)**\
    How the SWR and power section is scaled for 20 W or 100 W.

-   **[Prototype test report](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_QC_Logs/K9HZ_LPF_module_testing_14Feb24.pdf)**\
    Testing by KI3P.

-   **Gerbers**\
    [Control Board V1.10](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_Gerbers/K9HZ_LPF-Control_Board_V1.10_02-14-24.zip),
    [Filter Board V1.00](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_Gerbers/K9HZ_LPF-Filter_Board_V1.00_02-04-24.zip),
    [TR Carrier Board V1.00](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_Gerbers/K9HZ_LPF-TR_Relay_Carrier_Board_V1.00_01-18-24.zip)

-   [**Order the boards and toroid kit**]()\
    The boards are sold through [Boards and Kits](https://boardsandkits.com/).
    KitsAndParts.com has a toroid kit for this module.

-   **[Full K9HZ LPF Module folder](https://github.com/DRWJSCHMIDT/K9HZ/tree/main/K9HZ_LPF_Module)**\
    All files, including pictures, mechanical drawings, and
    modifications by other builders.

**Important:** This README is a builder's overview and reference. Use
the assembly instructions for the actual component placement and
assembly sequence. The Control Board instructions are marked
"work in progress", so use the schematic and BOM together with them.

## 3. Important hardware details

The following items should be understood before assembly.

### 3.1 Power

12--15 VDC at 100 mA max. The Filter Board is powered from the Control
Board.

### 3.2 Choose your options before ordering parts

The Control Board has many options. Read the assembly instructions and
decide on each before you order.

-   **Band, BPF, and antenna control:** Select by I2C **or** by the band
    connector and LPF ACC control connector (BCD band data). For I2C,
    leave out R8, R9, R10, and R11. For no I2C, leave out U15, R14, and
    R12. This can be split up.
-   **1.8 MHz high-pass filter:** Build it, or bypass it for MF
    reception. To bypass, leave out C14, C15, C16, L1, and L2. Put 0
    ohm resistors at C14 and C16 and a 0.1 uF 50 V capacitor at C15.
-   **Forward and reflected power detection:** Choose one of four
    methods (diodes, AD8307 log amplifiers, I2C using the A/D, or
    analog signals through the BANDS connector). Each one leaves a
    different set of parts off the board. The lists are in the Control
    Board instructions.

### 3.3 20 W or 100 W filter board

The Filter Board can be built for 20 W (QRP) or 100 W. Use the BOM for
the one you want. The 100 W board is rated for 150 W maximum RF input
and over 43 dB of harmonic reduction. You can leave off bands you do not
need and remove their parts from the BOM before ordering.

The power measurement section is scaled to match the PA. Either vary the
coupler windings (10 or 20 turns) or change the pad resistors. See the
power measurement design notes.

### 3.4 Toroids

The Filter Board uses hand-wound T68-17, T68-6, and T68-2 toroids
(L3--L35) with #20 wire. Wind and label them before building the board.
If you have an LCR meter or VNA, measure each inductor. If not, use the
BOM turns counts. A toroid kit is available from KitsAndParts.com. See
the "Modifications By Others" folder for coil tweaks that improve
return loss.

### 3.5 Known Control Board issue

Some V1.10 Control Boards have a **missing trace at U17**. See the
pictures in the module folder
([photo](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_PCBs_Pictures/Missing%20trace%20on%20Control%20board.jpg),[fix](https://github.com/DRWJSCHMIDT/K9HZ/blob/main/K9HZ_LPF_Module/K9HZ_LPF_PCBs_Pictures/K9HZ_LPF_Control_PCB_Fix_101725.PNG)).
Inspect this area before powering the board.

### 3.6 Automatic Antenna Tuner support (V12.8)

The TR Carrier Board was revised (V2.00) so the
[Automatic Antenna Tuner](./automatic_tuner_readme.md) can be inserted
in the RF chain before the T/R switch, ahead of the one-of-four antenna
selection.

## 4. Build preparation checklist

Before beginning assembly, work through this checklist.

-   [ ] Obtain the three boards (Control, Filter, TR Carrier).
-   [ ] Download the BOMs, schematics, and assembly instructions.
-   [ ] Decide on 20 W or 100 W, and which bands to build.
-   [ ] Decide on I2C or BCD/digital control and omit the matching parts.
-   [ ] Decide on the 1.8 MHz high-pass filter or bypass.
-   [ ] Decide on the power detection method.
-   [ ] Order parts and the toroid kit, then inventory them.
-   [ ] Wind, measure, and label the toroids.
-   [ ] Check the Control Board for the missing trace at U17.
-   [ ] Decide whether you will add the Automatic Antenna Tuner (use the V2.00 TR Carrier).
-   [ ] Assemble the boards by following the assembly instructions.

## 5. Quick reference

| Item                    | Requirement or detail                                 |
| ----------------------- | ----------------------------------------------------- |
| Board set               | Control, Filter, and TR Carrier boards                |
| Power                   | 12--15 VDC, 100 mA max                                |
| Frequency range         | 1.8--54 MHz, 160 m to 6 m in 11 bands                 |
| RF power                | 20 W or 100 W filter build; 150 W max input           |
| Harmonic reduction      | Better than 43 dB (most bands better than 50 dB)      |
| Control                 | I2C, or BCD band data and digital pins                |
| Power measurement       | AD8307, diodes, or I2C A/D                            |
| Antennas                | Four selectable, plus a separate RX antenna           |
| ATU support             | V2.00 TR Carrier board                                |
| Recommended build order | [Band Pass Filter (BPF)](./band_pass_readme.md) first |

------------------------------------------------------------------------
## Project references

-   Module files: [K9HZ LPF Module](https://github.com/DRWJSCHMIDT/K9HZ/tree/main/K9HZ_LPF_Module)
-   BOMs: [K9HZ_LPF_BOMs](https://github.com/DRWJSCHMIDT/K9HZ/tree/main/K9HZ_LPF_Module/K9HZ_LPF_BOMs)
-   Schematics: [K9HZ_LPF_Schematic_PDFs](https://github.com/DRWJSCHMIDT/K9HZ/tree/main/K9HZ_LPF_Module/K9HZ_LPF_Schematic_PDFs)
-   Assembly instructions: [K9HZ_LPF_Assembly_Instructions](https://github.com/DRWJSCHMIDT/K9HZ/tree/main/K9HZ_LPF_Module/K9HZ_LPF_Assembly_Instructions)
-   PCB ordering: [Boards and Kits](https://boardsandkits.com/product/k9hz-lpf-board-set-bare/)
