![Simulated output with all effects on](images/demo.png)

## How it works

The chip draws three SHaRC logos that bounce around a 640x480 VGA screen over a scrolling checkerboard. There is no processor and no frame buffer: each pixel is worked out just before it is shown.

- **Logos.** Three sprites share one 128x128 single-bit ROM. Once a frame, each one moves, bounces off the screen edges and off the others, and takes a new speed from a 16-bit shift register that makes pseudo-random numbers. With colour cycling on, it changes colour at each bounce.
- **Background.** Several checkerboards scroll at different speeds, which gives the impression of depth. The ripple effect bends their coordinates and darkens alternate diamond rings.
- **Output.** 2 bits each of red, green and blue, with active-low sync pulses.

## How to test

1. Connect the VGA Pmod and a monitor, select the design, set the clock to 25 MHz and reset it.
2. With all switches off, three white logos bounce on black.
3. Turn the switches on:

| Switch | Effect | Also sets |
|---|---|---|
| `ui[0]` | Checkerboard background | Blue, low bit |
| `ui[1]` | Ripple (needs `ui[0]`) | Blue, high bit |
| `ui[2]` | Colour cycling | Green, low bit |
| `ui[3]` | | Green, high bit |
| `ui[4]` | | Red, low bit |
| `ui[5]` | | Red, high bit |

`ui[5:0]` together choose the background colour (the bits are inverted inside the chip), so each combination looks different. Try `000111`, `001101`, `110011` and `111011`.

If the picture sparkles, lower the clock a little: at the slowest corner (100 °C, 1.6 V) the longest path is about 2.2 ns over the 40 ns budget. At room temperature there is time to spare.

A step-by-step bring-up plan, including a test that prints the logo without a monitor, is in the [project repository](https://github.com/Sheffield-Chip-Design-Team/tiny-demoscene/blob/main/docs/bringup.md).

## External hardware

A VGA monitor through the [Tiny VGA Pmod](https://github.com/mole99/tiny-vga) on the outputs.
