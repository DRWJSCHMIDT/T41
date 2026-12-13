# K9HZ T41-EP V12.8 RF Board

![RF Board](<./Images/rf_board.jpg>)

## Builder's Guide

This guide is intended to help you prepare for and build the **T41 V12.8
RF Board**. It explains the board's purpose, highlights important V12.8
hardware details, and points you to the documents needed during
assembly.

> **Recommended build order:** Build the Main Board first. The Teensy
> processor on the Main Board can then be used with the available test
> software to help test the other T41 boards as you build them.

------------------------------------------------------------------------

## 1. Board overview

The V12.8 RF Board combines the T41 QSE (transmit exciter) and QSD
(receive detector) on a single board. The local oscillator is on the
board and the RF traces are kept as short as possible for improved RF
performance.

The three QFN devices (the Si5351 oscillator and the PE4312
attenuators) have been moved to premade plug-in modules that install
like DIP ICs. This makes the board much easier to assemble than earlier
RF board versions, and allows experimentation with the oscillator and
attenuators without rebuilding the board.

-   **Oscillator Module:** Uses the eight-output Si5351A-B-GM. This
    provides a quadrature clock pair for receive, a pair for transmit,
    and one for CW, so the receiver and transmitter can be active at the
    same time and calibration can be automated. One module is needed per
    RF board.
-   **Attenuator Modules:** One or two PE4312 devices per module. A
    single module gives 0--31.5 dB in 0.5 dB steps. A dual module gives
    0--63 dB in 1 dB steps. Use two modules on a board that both
    receives and transmits, or one on a receive-only secondary board.

The modules are supplied with the QFN parts already installed. You only
solder on the attachment pins.

## 2. Build documents and resources

Keep these documents available while building the board.

-   **[RF Board BOM](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_BOMs/T41_RF_Board_BOM_V012.8_09-26-26.pdf)**\
    Component list. Use it to identify the parts required for the build.

-   **[RF Board schematic](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Schematic_PDFs/T41_RF_Board_Schematic_V12.8_042526.pdf)**\
    Circuit reference for component connections and signal paths.

-   **[RF Board assembly manual](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Assembly_Manuals/T41_RF_Board_Assembly_Manual_V12.8_112426.pdf)**\
    Follow this document for the component-by-component assembly
    instructions.

-   **[RF Board IC DVM check](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Assembly_Manuals/T41_RF_Board_V12.8_IC_DVM_Check.pdf)**\
    Meter checks for the ICs on the board.

-   **[Order the bare PCBs at Boards and Kits](https://boardsandkits.com/)**\
    Source for the bare RF Board and plug-in modules. A
    [complete V12.8 bare board set](https://boardsandkits.com/product/t41-v12-8-full-board-set-bare/)
    is also available.

**Important:** This README is a builder's overview and reference. Use
the assembly manual for the actual component placement and assembly
sequence.

## 3. Important V12.8 hardware details

The following items distinguish the V12.8 RF Board and should be
understood before assembly.

### 3.1 Onboard power supply

The RF Board is powered with 12 V through connector J4 (observe the
polarity). On-board regulators provide 5 V and 3.3 V for the rest of the
circuitry. Total current draw is approximately 100 mA.

### 3.2 I2C control and addressing

The Main Board controls the RF Board over I2C through the "RF CONTROL"
connector, J3. An MCP23017 I/O expander does the switching.

-   **Expander address (JP15, JP16, JP17, near U21):** An open jumper
    sets the address bit to "1" and a shorted jumper sets it to "0".
    -   Primary RF board: leave all three jumpers open for **0x27**.
    -   Secondary RF board: close JP17 for **0x23**.
-   **Oscillator Module address (JP1, JP2 on the module):**
    -   Primary receiver: close JP1 for **0x61**. This is the address
        the radio looks for to detect the new Oscillator Module and
        perform automatic calibration.
    -   Secondary receiver: close JP2 only for **0x60**.

> **WARNING: Never close both JP1 and JP2 on the Oscillator Module.**
> Doing so shorts the 3.3 V supply rail to ground.

### 3.3 Plug-in module pins and sockets

-   Cut male and female IDC pin rows for the modules. Machined pins and
    sockets are preferred. If you use stamped parts, make sure the pins
    and sockets are compatible.
-   Each Attenuator Module needs two six-pin rows of pins and sockets.
-   The Oscillator Module needs three four-pin rows of pins and sockets.
-   Solder the module pins and sockets at the end of RF board assembly.
    Insert the pins into the sockets first, then solder the pins and
    sockets to their boards at the same time. This gives the best
    alignment.

### 3.4 C12 and R14 labeling --- check

Some V12.8 boards have a silkscreen labeling error in the Input RF Amp
area. Do not swap **C12** and **R14**. Check the assembly manual for the
correct labeling before installing these parts.

### 3.5 Frequency stability and diversity options

-   The Oscillator Module ships with a 25 MHz, +/-2 ppm TCXO at U4.
    Other 25 MHz TCXOs can be used at U2, U3, or U4. Jumpers JP3 and JP4
    provide an enable signal for TCXOs that need one (use only one).
-   For diversity reception, J6 on the Primary RF board's Oscillator
    Module can feed the TCXO signal to the Secondary RF board's
    Oscillator Module. Remove the TCXO from the secondary module when
    doing this. See the assembly manual for details.
-   If you use the dual attenuator module, update the software
    configuration file to support it.

## 4. Build preparation checklist

Before beginning assembly, work through this checklist.

-   [ ] Obtain the V12.8 RF Board PCB, Oscillator Module, and Attenuator Module(s).
-   [ ] Download the BOM, schematic, and assembly manual.
-   [ ] Check the BOM against the components on hand.
-   [ ] Decide whether this is a primary or a secondary (second receiver) board and set the I2C jumpers accordingly.
-   [ ] Decide between single and dual attenuator modules.
-   [ ] Prepare the IDC pin and socket rows for the modules.
-   [ ] Note the C12 / R14 labeling caution.
-   [ ] Assemble the board by following the assembly manual. Leave U14 and U15 for the final stage.
-   [ ] Test the board: connect the RF Control cable to the Main Board, apply 12 V to J4, and run the I2C test routine or the Phoenix software to confirm the RF board is detected at the correct addresses.

## 5. Quick reference

| Item | Requirement or detail |
|---|---|
| Board revision | V12.8 RF Board |
| Power | 12 V at J4; approximately 100 mA |
| Control | I2C from the Main Board through J3 "RF CONTROL" |
| Expander address | 0x27 primary (all jumpers open); 0x23 secondary (close JP17) |
| Si5351 address | 0x61 primary (close JP1); 0x60 secondary (close JP2 only) |
| Attenuation | Single module 0--31.5 dB (0.5 dB steps); dual module 0--63 dB (1 dB steps) |
| Install last | U14, U15, J3, J4, and the plug-in modules |
| Recommended build order | Main Board first |

------------------------------------------------------------------------

## Project references

-   PCB ordering: [Boards and Kits](https://boardsandkits.com/)
-   BOM: [T41 RF Board BOM V012.8](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_BOMs/T41_RF_Board_BOM_V012.8_09-26-26.pdf)
-   Schematic: [T41 RF Board Schematic V12.8](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Schematic_PDFs/T41_RF_Board_Schematic_V12.8_042526.pdf)
-   Assembly manual: [T41 RF Board Assembly Manual V12.8](https://github.com/DRWJSCHMIDT/T41/blob/main/T41_V012_Files/T41_V012_Assembly_Manuals/T41_RF_Board_Assembly_Manual_V12.8_112426.pdf)
