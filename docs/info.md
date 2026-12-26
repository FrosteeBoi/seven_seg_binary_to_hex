<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

Combinational 4-bit binary-to-hexadecimal (0-F) decoder mapping `ui[3:0]` onto `uo[6:0]` for a 7-segment display.

## How to test

Apply 4-bit values `0x0` through `0xF` on `ui[3:0]` and verify the matching segment pattern on `uo[6:0]`.

## External hardware

None (uses the Tiny Tapeout demo board's built-in 7-segment display / DIP switches if testing on hardware).
