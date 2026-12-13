# K9HZ T41-EP V12 Band Pass Filter (BPF)

![Low Pass Filter](<./Images/lpf.jpg>)

## Builder's Guide

This guide is intended to help you prepare for and build the **T41 V12
Band Pass Filter (BPF) board**. It explains the board's purpose,
highlights important V12 hardware details, and points you to the
documents needed during assembly.

> **Recommended build order:** Build the RF Board first.

------------------------------------------------------------------------
## 1. Board overview

The T41 V12 BPF is a general-purpose band pass filter board. It acts as
a preselector on receive and as a true band pass filter on transmit.

-   Filter sections for 160 m, 80 m, 60 m, 40 m, 30 m, 20 m, 17/15 m,
    12/10 m, 6 m, and BYPASS. You do not have to build every section if
    you only need some of the bands.
-   Over 50 dB of isolation on harmonic multiples and better than 40 dB
    on adjacent bands.
-   Filters are selected over I2C. Only one filter (or BYPASS) should be
    selected at a time.
-   Integrated logic switches the board between the receive path
    (antenna to receiver) and the transmit path (low-power exciter to
    PA) using pin 1 of J4, the "BANDS" connector.
-   Each filter is a five-section, ten pseudo-pole, shunt-input
    Chebyshev design for 50 ohms, with narrow bandwidths.

## 2. Build documents and resources

Keep these documents available while building the board.

-   **[BPF BOM](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_BOMs/T41_BPF_Board_BOM_V12.6_02-16-25.pdf)**\
    Component list. Use it to identify the parts required for the build.

-   **[BPF schematic](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Schematic_PDFs/T41_BPF_Board_V12.6_Schematic-KiCad-08-25-24.pdf)**\
    Circuit reference for component connections and signal paths.

-   **[BPF assembly manual](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Assembly_Manuals/T41_BPF_Assembly_Manual_V1.10_021625.pdf)**\
    Follow this document for the component-by-component assembly
    instructions.

-   **[Filter capacitor stacking list](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Assembly_Manuals/T41_BPF_Filter_Caps_For_Building_070424.pdf)** and
    **[BPF building table](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Assembly_Manuals/T41_BPF_Building_Table_021625.xlsx)**\
    Capacitor and inductor values for each band.

-   **[BPF design files](https://github.com/DRWJSCHMIDT/T41/tree/main/T41_V012_Files/T41_V012_BPF_Design_Files)**\
    Elsie design files and plots for every filter.

-   **[Order the bare BPF PCB](https://boardsandkits.com/product/t41-v12-7-band-pass-filter-board-bare/)**\
    Source for the bare BPF printed circuit board. A
    [complete V12.8 bare board set](https://boardsandkits.com/product/t41-v12-8-full-board-set-bare/)
    is also available.

**Important:** This README is a builder's overview and reference. Use
the assembly manual for the actual component placement and assembly
sequence.

## 3. Important V12 hardware details

The following items distinguish the V12 BPF and should be understood
before assembly.

### 3.1 Onboard power supply

The BPF is powered with 12 V through a connector on the back side of the
board. A 3.3 V regulator supplies the remaining parts. Total draw is
about 12 mA.

### 3.2 I2C address

The BPF is controlled entirely over I2C by an MCP23017 I/O expander. For
the primary receiver the address is **0x24**. To set it, fill the solder
jumper for **A2 at JP4** and leave the others open.

### 3.3 Inductors and capacitors

-   Each inductor can be either a hand-wound T-37 toroid or a 1206 SMD
    inductor. Both give good results.
-   Many of the filter capacitor values are not standard values. These
    are built by **stacking** two capacitors in parallel (for example
    C93a + C93b). Check every stack for shorts and good connections as
    described in the assembly manual.
-   Use the precise capacitor values listed in the BOM. Close values
    will degrade filter performance.

### 3.4 Connectors

-   For a V12 radio, populate SMA connectors J1 and J2 and solder shut
    jumpers JP10 and JP11.
-   For a V11 radio, populate J5 and J6 instead.

### 3.5 Assembly order matters

Place the RF switches (MASWSS0179) and inverters (SN74LVC1G04DCK) on the
top of the board **before** the bypass capacitors. Otherwise the bypass
capacitors can slide out of place while you heat the switch pads. Pin 1
on the switch chips is hard to see. Check orientation by reading the
chip markings and test for continuity as described in the manual.

### 3.6 Test before adding the filter parts

Stop and test the board after the switches, inverters, and decoupling
capacitors are in place. Use the BPFTest sketch with the Main Board, then
check the passband on a NanoVNA. S21 should be about -0.6 dB and S11
about -25 dB through each filter path, and about -0.8 dB in BYPASS.

## 4. Build preparation checklist

Before beginning assembly, work through this checklist.

-   [ ] Obtain the V12 BPF PCB.
-   [ ] Download the BOM, schematic, and assembly manual.
-   [ ] Decide which bands you will build.
-   [ ] Decide between hand-wound toroids and SMD inductors.
-   [ ] Check the BOM against the components on hand, including the stacked capacitor pairs.
-   [ ] Set the I2C address jumper (A2 at JP4 for the primary receiver).
-   [ ] Place switches and inverters first, then diodes, resistors, and decoupling capacitors.
-   [ ] Stop and test I2C control and the switch paths before placing filter parts.
-   [ ] Place the filter capacitors, then the inductors.
-   [ ] Have a NanoVNA available for testing.

## 5. Quick reference

| Item                    | Requirement or detail                                  |
| ----------------------- | ------------------------------------------------------ |
| Board revision          | V12 BPF (V12.6 design)                                 |
| Power                   | 12 V; about 12 mA                                      |
| Control                 | I2C through J4 "BANDS" connector                       |
| I2C address             | 0x24 for the primary receiver (A2 at JP4 filled)       |
| TX/RX switching         | Pin 1 of J4: HIGH (3.3 V) = transmit, LOW = receive    |
| Bands                   | 160, 80, 60, 40, 30, 20, 17/15, 12/10, 6 m, and BYPASS |
| Inductors               | Hand-wound T-37 toroids or 1206 SMD                    |
| V12 connectors          | J1 and J2 (close JP10 and JP11)                        |
| Recommended build order | [RF Board](./RF_board_readme.md) first                 |

------------------------------------------------------------------------

## Project references

-   PCB ordering: [Boards and Kits](https://boardsandkits.com/)
-   BOM: [T41 BPF Board BOM V12.6](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_BOMs/T41_BPF_Board_BOM_V12.6_02-16-25.pdf)
-   Schematic: [T41 BPF Board Schematic V12.6](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Schematic_PDFs/T41_BPF_Board_V12.6_Schematic-KiCad-08-25-24.pdf)
-   Assembly manual: [T41 BPF Assembly Manual V1.10](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Assembly_Manuals/T41_BPF_Assembly_Manual_V1.10_021625.pdf)
