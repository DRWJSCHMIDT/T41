# Getting Started (V12 Version)

At first glance, building the T41-EP may seem a bit intimidating. To be frank, this isn't a "My first electronics project" type of build.  It involves thousands of SMD parts solder to multiple PCB boards.  However, of you are willing to spend some time, its an amazingly satisfying project to build.  Luckily there are some great resources that are available for you.

## Help at your disposal

- The Book "Digital Signal Processing and Software Defined Radio: Theory and Construction of the T41-EP Software Defined Transceiver" by Albert F Peter AC8GY and Dr. Jack Purum W8TEE available at [Amazon](https://www.amazon.com/Digital-Signal-Processing-Software-Defined/dp/B0D25FV48C/)  This book gives all the theory about the radio, Digital Signal Processing (DSP) and Software Define Radio (SDR) into a single, easy-to-read book.

- Online Discussion Group [Groups.io Software Controlled Ham Radio](https://groups.io/g/SoftwareControlledHamRadio).  Here you can post and find just about anything about the project.   The authors of the book as well as all the designers of the boards, software and even 3D printed project files all hang out here and are more than happy to answer any questions.   This group is a must!

-  [Boards and Kits.com](https://boardsandkits.com/) This online store is run by Dr. William J. Schmidt who is extremely active on the above group.   On this site you can buy each of the PCB boards used in the T41.  Bill sells the boards at cost with no markup.  Most boards are just a few dollars.  But if you are just getting going, Bill sells a [complete set of boards](https://boardsandkits.com/product/t41-v12-8-full-board-set-bare/) for less than $20!

- Repositories.  The T41-EP is completely open source!  At present, there are 3 main repositories used in the project.  There are numerous other repositories where people have made their own modifications to the platform.   
	
	-  [Main T41 hardware files](https://github.com/DRWJSCHMIDT/T41) These are the main files for the base T41-EP
	-  [K9HZ Electronic Kits](https://github.com/DRWJSCHMIDT/K9HZ) Additional projects that can (and some should!) be added to your build.  
	-  [KI3P Phoenix](https://github.com/KI3P/Phoenix) Firmware for the T41 EP radio, V12 hardware.  

## Tools needed to be successful

Here are a list of tools you must or should have to make the build successful and enjoyable.  Asterisk ( * ) items are a must!  The others are optional but recommended.

**Disclosure** Some links below are affiliate links. As an affiliate, qualifying purchases will generate money for a 501(c)(3) organization called Youths on The Air at no additional cost to you.  See [youth-on-the-air](https://j62k.com/youth-on-the-air/) for more details.

- Good soldering iron ( * ) or better a soldering station such as this [WEP 882D](https://www.amazon.com/WEP-882D-Soldering-Tweezers-Desoldering/dp/B0BX5KXBPD/?tag=boardsandkits-20)
- Solder Paste - for using hot air on SMD parts [Wonderway Sn42/Bi58 T4 Lead Free Solder Paste No Clean, 138℃ Melting Point (30g)](https://www.amazon.com/dp/B0BLSJQPR6/?tag=boardsandkits-20)
- Solder Wick - To remove excess solder or for removing thru-hole parts [Desoldering Wick Braid Remover](https://www.amazon.com/dp/B094GZ6CPZ/?tag=boardsandkits-20)
- Good pair of tweezers - I like the curved tip [Precision Titanium Alloy Tweezers for Electronics Repair](https://www.amazon.com/dp/B0D6RRJNRQ/?tag=boardsandkits-20)
-  Power Supply - You can use an ordinary power 12V supply, but I like to have something where I can control the max current in case I have a short.  [DE Regulated Power Supply](https://www.amazon.com/Adjustable-Switching-Regulated-Adjustments-Jesverty/dp/B09YSJQWRG/?tag=boardsandkits-20)
- [Circuit Board Holder](https://www.amazon.com/dp/B0F9SJGNWR/?tag=boardsandkits-20) 
- [Magnifying Lamp](https://www.amazon.com/dp/B0C5MC6QNW/?tag=boardsandkits-20)
- Decent Oscilloscope ( * ) - I have this [one](https://www.amazon.com/Siglent-Technologies-SDS1202X-Oscilloscope-Channels/dp/B06XZML6RD/?tag=boardsandkits-20)  but cheaper would work too. 100Mhz or better (Ask what other people are using on the Group.io site)
- [Nano VNA ](https://www.amazon.com/AURSINC-NanoVNA-H-Vector-Network-Analyzer/dp/B07Z5VY7B6/?tag=boardsandkits-20)( * ) - or better
- [TinySA ](https://www.amazon.com/Portable-TinySA-Spectrum-Frequency-Generator/dp/B08FB5XT7B/?tag=boardsandkits-20)
- [IDC Crimp Tool](https://www.amazon.com/dp/B07V42WYNB/?tag=boardsandkits-20) - If you want to make your own cables (highly recommended)
- [IDC Ribbon Cable](https://www.amazon.com/dp/B01NC2L2WB/?tag=boardsandkits-20) - If you want to make your own cables 
- [LCR Meter ](https://www.amazon.com/FNIRSI-LC1020E-Capacitor-Component-Calibration/dp/B0FL7QG7MX/?tag=boardsandkits-20) - Something that you can use to test the coils you need to make

## Note: Buying Parts 

Each of the boards will have its own bill of materials including links to get parts.  When buying the SMD components, it is recommended that you buy a few extras of each of they are not expensive.  There have been many a time when I have tried to pick up a part with the tweezers and inadvertently "Tiddly Winked" the part and so it got sacrificed to the carpet gods never to be seen again.

## Recommended Build Order

There is a preferred building order that allows assembly testing as you go.  Once the Main board is built, you can load specific software to test the Main board and any other subsequent board you build.  The testing software can be found [here](https://github.com/KI3P/Phoenix/tree/main/code/src/BoardTest).

Each of the links below will have links to BOMs, board ordering, and assembly instructions.

[Main Board](./T41_V012_Files/main_board_readme.md)

[Display](./T41_V012_Files/display_readme.md)

[Front Panel](./T41_V012_Files/front_panel_readme.md)

[RF Board](./T41_V012_Files/RF_board_readme.md)

[Band Pass Filter (BPF)](./T41_V012_Files/band_pass_readme.md)

[Low Pass Filters (LPF)](./T41_V012_Files/low_pass_readme.md)

[20W PA](./T41_V012_Files/20W_readme.md)

[Automatic Tuners (ATU)](./T41_V012_Files/automatic_tuner_readme.md)
