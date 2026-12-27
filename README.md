# LPC BIOS module for PC Engines ALIX.2D

A small board with a BIOS flash chip for the LPC header J11 of the PC Engines ALIX.2D13. With the module plugged in, the ALIX
starts from the BIOS on the module and not from the chip soldered on the board. This brings a board with a broken BIOS back to life, and
lets you try a modified BIOS without touching the original one.

The circuit follows the [LPC1A](https://www.pcengines.ch/lpc1a.htm) by PC Engines
([schematic](https://www.pcengines.ch/schema/lpc1a.pdf)). The layout is new, drawn in KiCad 9. This is not a PC Engines product; it is
published with the kind permission of Pascal Dornier of PC Engines. If you only need one module, ask PC Engines first: they may still
have some.

**Status: not built yet.** The design files have been checked, see [below](#what-has-been-checked), but no board has been ordered or
tried on an ALIX. Measure your board before you order, and use it at your own risk.

<img src="rev3.0/images/plcc32-view.png" width="49%" alt="module with the chip in a PLCC-32 socket"> <img src="rev3.0/images/tsop32-view.png" width="49%" alt="module with a soldered TSOP-32 chip">

These are renderings of revision 3.0, not photos: with a chip in the socket, and with a soldered TSOP-32 chip.

## Features

- 30 x 40.5 mm, 2 layers, 1.6 mm. Stands upright on J11, about 51 mm above the ALIX, so the lid of the case stays open.
- PLCC-32 socket (U1): the chip can be taken out and written in a programmer.
- A place for the same chip in TSOP-32, 8 x 14 mm (U2). **Fit either U1 or U2, never both.**
- JP1 on: the chip on the module can be written. Off: write protected.
- JP2 on: the chip on the module is taken off the bus. This is for repairing the BIOS on the ALIX with a 1 MB chip on the module.

## Revisions

| revision | what is new | size |
|---|---|---|
| [1.0](rev1.0) | the first one, for 512 KB chips | 30 x 37.5 mm |
| [2.0](rev2.0) | JP2 and R3. A 1 MB chip covers the addresses of the chip on the ALIX, so it has to be switched off before that one can be written | 30 x 37.5 mm |
| **[3.0](rev3.0)** | a place for a TSOP-32 chip (U2) and its capacitor (C3); everything else stays where it was | 30 x 40.5 mm |

Order 3.0, or 2.0 if you want the lower board and do not need TSOP-32. Every folder has:

- `kicad` - the project, the schematic as PDF, own symbols and footprints;
- `fab` - the zip with the gerbers for the board house, the same files unpacked, the parts list, a paper template 1:1;
- `images` - both sides drawn from the gerbers, and 3D renderings.

<img src="rev3.0/images/board-front-gerber.png" width="49%" alt="front side"> <img src="rev3.0/images/board-back-gerber.png" width="49%" alt="back side">

## Which chip

The bus is LPC, 3.3 V. The BIOS, tinyBIOS 0.99m, takes 512 KB.

| chip | fits? |
|---|---|
| **SST49LF080A**, 1 MB | yes, the first choice: in December 2026 it was the only one still sold new (SST49LF080A-33-4C-NHE is PLCC-32, -WHE is TSOP-32) |
| SST49LF040B, AMIC A49LF040 and A49LF040A, Winbond W39V040A, 512 KB | yes, old stock only |
| Winbond W39V040B, W39V040C, 512 KB | yes; in TSOP-32 lift pin 30 and leave it unsoldered: it is an output, and the board has 3.3 V there |
| 49LF004, 49LF008, W39V040**F** | no, these are FWH and not LPC |
| 29xxx, 39xxx | no, parallel flash |

## Before you order

The distances to the parts around J11 were taken from photos, to about a millimetre.

1. **J11:** all 20 pins fitted, 2.54 mm pitch, straight.
2. **Pin 1.** By the photos it is at the end of J11 next to the button S1, on the CompactFlash side. To be sure: turn the ALIX so that S1 is at
   the top and CompactFlash on the left, and power it without the module. In the **right** column of J11 the 8th pin from S1 must have
   5 V and the 9th 3.3 V. If not, do not order.
3. **CompactFlash frame:** the lower edge of the module hangs about 10 mm above the ALIX, between J11 and the frame. The frame must be
   lower than that.
4. **CPU side:** the socket needs about 9 mm from the middle of J11, from 20 mm above the ALIX upwards. Only a tall heat sink gets in the way.
5. **The PLCC-32 socket:** buy it first and compare it with the paper template. Hold the socket with its opening towards you and the side
   with the pin 1 mark up. The middle contact of that side (pin 1) must lead to the first pin of the inner row to the **right** of the
   middle.

Then upload `rev3.0/fab/alix-lpc-bios-rev3.0-gerber.zip`: 2 layers, 1.6 mm, 1 oz copper, HASL. Tracks are 0.2 mm and wider, gaps from
0.2 mm, holes from 0.3 mm. The parts are in [`rev3.0/fab/bom.csv`](rev3.0/fab/bom.csv).

## Assembly

1. R1, R2, R3, C1, C2, then JP1 and JP2.
2. One of these two:
   - the socket U1, its cut corner over the one on the board (upper right), pin 1 at the figure 1;
   - the TSOP-32 chip U2 and C3. **Write the chip first:** a blank one cannot be written on the ALIX. Pin 1 is at the lower right, at
     the triangle.
3. J1: the body lies on the front side, the openings point down over the edge.
4. Cut the tails on the back short: that side faces the CompactFlash frame.
5. Measure without a chip: no short between pins 18 and 17 of J1, about 100 Ohm between 18 and 15.

## Writing the chip

The BIOS is in [`alix099m.zip`](https://www.pcengines.ch/file/alix099m.zip) by PC Engines. The file depends on the chip:

- **1 MB: `ALIX1.IMG`.** The BIOS is in its upper half. `alix1.bin` written to the start of a 1 MB chip does not boot.
- **512 KB: `alix1.bin`.**

Write it from address 0 and verify it. The IDs are `BF 5B` for the SST49LF080A and `BF 50` for the SST49LF040B.

## Use

**Plug and unplug the module only with the power off.**

1. The white stripe and PIN 1 go to the button S1, the side with the chip to the CPU, the back to CompactFlash.
2. Check that all 20 pins are in and nothing is shifted. **Shifted or turned round, the chip gets 5 V and may burn.**
3. Connect the console, 38400 baud with a fresh chip, and switch on.

To repair the BIOS on the ALIX:

1. Put `sb.com` and `alix1.bin` from the same zip on a CompactFlash card with FreeDOS.
2. Start with the module, JP2 off, and wait for the DOS prompt.
3. With the power still on, put the cap on JP2. A 512 KB chip does not need this step.
4. Run `sb.com`. Do not use `-l`: that writes to the module.
5. Switch off, take the module off, take the cap off JP2, switch on.

With the module plugged in do not run `flashrom`: it looks for the chip at the boot address, and that is the module.

### How it takes over

The module puts 3.3 V on pin 15 of the header (ISP). On the ALIX this pin is ID0 of the soldered chip, which becomes chip number 1 and
leaves the boot address. The chip on the module is number 0, and the CPU starts from it. Without the module a resistor on the ALIX
puts everything back.

## Differences from the LPC1A

| LPC1A | here | why |
|---|---|---|
| ID0-ID3 open | grounded | number 0 does not depend on resistors inside the chip |
| pin 1 open | 3.3 V | it is VPP on Winbond chips, and at 3.3 V on the ALIX, too |
| J2 connects ISP to 3.3 V or ground | always 3.3 V, through 100 Ohm | with ISP at ground both chips would answer at once |
| J3, three pins | JP1, two pins, and a 10 kOhm resistor | without a cap the chip is write protected, no pin is left open |
| INIT# at 3.3 V | through 10 kOhm, JP2 grounds it | a low INIT# takes the chip off the bus |

Pin numbers: a pin of the PLCC-32 chip plus 8 is the pin of the TSOP-32 chip, counting on from 1 after 32.

## What has been checked

- KiCad: no ERC errors, no DRC errors, no unconnected pins, the board matches the schematic.
- The gerbers and drill files were read back with a program of its own, and every pin was followed through the copper: 46 of the 52 pins
  of the header and the PLCC-32 chip match the LPC1A schematic, the other six are the differences above. All 32 pins of U2 match
  the SST49LF080A data sheet.
- The holes of the socket were compared with the KiCad and Eagle libraries and with the Assmann drawing.

Not checked: a start from the module, the fit on a real ALIX, JP2 while the system is running, `sb.com` with the module, and chips other
than by their data sheets.

If you build one, please open an issue and tell how it went.

## License

MIT, see [LICENSE](LICENSE). Most footprints come from the [KiCad libraries](https://www.kicad.org/libraries/license/) (CC BY-SA 4.0
with the KiCad exception).
