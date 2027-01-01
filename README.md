<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo/sharc-vga-demo-dark.svg">
    <img src="docs/logo/sharc-vga-demo-light.svg" width="436" alt="SHaRC VGA Demo">
  </picture>
</h1>

[![Tests](../../actions/workflows/test.yaml/badge.svg)](../../actions/workflows/test.yaml) [![Layout](../../actions/workflows/gds.yaml/badge.svg)](../../actions/workflows/gds.yaml) [![Datasheet](../../actions/workflows/docs.yaml/badge.svg)](../../actions/workflows/docs.yaml)

**Three SHaRC logos bouncing over a rippling checkerboard, drawn live by a piece of chip the size of a grain of salt.** No processor and no frame buffer: every pixel is worked out in the 40 nanoseconds before it is shown.

<p align="center"><img src="docs/images/demo.png" width="640" alt="Simulated output: three coloured SHaRC logos over a warped pink and orange checkerboard"></p>

**[Tiny Tapeout page](https://tinytapeout.com/chips/ttsky26b/tt_um_vga_sharc_demo)** · **[Datasheet](docs/info.md)** · **[Bring-up plan](docs/bringup.md)** · **[Manufactured version](../../releases/tag/ttsky26b-tapeout)** · **[SHaRC website](https://sheffield-chip-design-team.github.io/SHaRC/projects.html)**

## At a glance

| | |
|---|---|
| Made on | Tiny Tapeout SKY 26b, project 38, SkyWater 130 nm |
| Status | Being manufactured, chips expected early 2027. The pictures here are simulated from the RTL |
| Size | 2x2 tiles, 334.88 × 225.76 µm |
| Logic | 5,129 standard cells, only 139 of them flip-flops, joined by 154 mm of wire |
| Clock | 25 MHz ([one timing limit to know about](#known-limits)) |
| Video | 640x480 at 60 Hz, 64 colours, through a [Tiny VGA Pmod](https://github.com/mole99/tiny-vga) |

## Switches

The first three switches turn on effects, and switches 0 to 5 together set the background colour. That overlap means every combination looks different. Switches are listed from `ui[5]` down to `ui[0]`.

| `000000` | `000001` background | `000011` + ripple | `000100` colour cycling |
|---|---|---|---|
| <img src="docs/images/ui_000000.png" width="200" alt="White logos on black"> | <img src="docs/images/ui_000001.png" width="200" alt="White logos on an orange and red checkerboard"> | <img src="docs/images/ui_000011.png" width="200" alt="White logos on a rippling purple and orange checkerboard"> | <img src="docs/images/ui_000100.png" width="200" alt="Coloured logos on black"> |
| **`000111` everything** | **`001101`** | **`110011`** | **`111011`** |
| <img src="docs/images/ui_000111.png" width="200" alt="Coloured logos on a rippling purple checkerboard"> | <img src="docs/images/ui_001101.png" width="200" alt="Coloured logos on a yellow and pink checkerboard"> | <img src="docs/images/ui_110011.png" width="200" alt="White logos on a rippling blue and green checkerboard"> | <img src="docs/images/ui_111011.png" width="200" alt="White logos on a rippling teal checkerboard"> |

## How it works

```mermaid
flowchart LR
  SYNC[VGA timing] -- x, y --> LOGO[Three logo positions] --> ROM[128x128 logo ROM] --> MIX{Compositor}
  SYNC -- x, y --> RIP[Ripple warp] --> CHK[Parallax checkerboard] --> MIX
  SYNC -- frame tick --> MOVE[Bounce and collide] --> LOGO
  RND[16-bit LFSR] -- new speeds --> MOVE
  MOVE -- colour index --> PAL[Palette] --> MIX --> OUT[2 bits each of R, G, B]
```

- **Logos.** One 128x128 single-bit ROM is shared by three sprites. Once a frame, each one moves, bounces off the screen edges and off the others, and picks a new speed from a shift register that makes pseudo-random numbers.
- **Background.** Checkerboards scroll at different speeds, which gives the depth. The ripple bends their coordinates and tints alternate diamond rings.
- **Compositor.** Logos in front, checkerboard behind, black outside the visible area.

| File | Does |
|---|---|
| [`src/tt_um_vga_sharc_demo.v`](src/tt_um_vga_sharc_demo.v) | Top module: motion, effects, compositor |
| [`src/hvsync_generator.v`](src/hvsync_generator.v) | 640x480 timing and pixel coordinates |
| [`src/bitmap_rom.v`](src/bitmap_rom.v) | The logo |
| [`src/palette.v`](src/palette.v) | Eight colours for the colour cycling |

## Pins

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| `ui[0]` | Background on, blue low bit | `uo[0]` `uo[4]` | Red, high and low bit |
| `ui[1]` | Ripple on (needs `ui[0]`), blue high bit | `uo[1]` `uo[5]` | Green, high and low bit |
| `ui[2]` | Colour cycling on, green low bit | `uo[2]` `uo[6]` | Blue, high and low bit |
| `ui[3]` | Green high bit | `uo[3]` | Vertical sync, active low |
| `ui[5:4]` | Red, high and low bit | `uo[7]` | Horizontal sync, active low |

The colour bits are inverted inside the chip: all switches off means a bright base colour. `ui[7:6]` and all `uio` pins are unused.

## Known limits

- **Timing at the slowest corner.** For a slow chip at 100 °C and 1.6 V, layout analysis puts the longest path 2.2 ns over the 40 ns budget, which is about 23.7 MHz. At 25 °C and 1.8 V the same analysis has 8.7 ns to spare, so we expect a normal board on a desk to run at 25 MHz. The [bring-up plan](docs/bringup.md) measures it.
- **Pixel clock.** The chip is clocked at 25.000 MHz, not VGA's nominal 25.175 MHz. Most monitors accept it.

## Layout

The layout submitted to Tiny Tapeout ([`tinytapeout-sky-26b`](https://github.com/TinyTapeout/tinytapeout-sky-26b/tree/main/projects/tt_um_vga_sharc_demo), built from commit `005c8f3`), 334.88 × 225.76 µm (2x2 tiles) in SKY130:

<p align="center"><img src="docs/layout/all_layers.png" width="640" alt="Full layout, all metal layers"></p>

Cells grey, Metal0 (local interconnect) teal, Metal1 light grey, Metal2 orange, Metal3 red, Metal4 purple, vias white.

| Cells and Metal0 | Metal1 | Metal2 |
|---|---|---|
| <img src="docs/layout/layer_cells_M0.png" width="260" alt="Cells and Metal0"> | <img src="docs/layout/layer_M1.png" width="260" alt="Metal1"> | <img src="docs/layout/layer_M2.png" width="260" alt="Metal2"> |
| **Metal3** | **Metal4** | **Vias** |
| <img src="docs/layout/layer_M3.png" width="260" alt="Metal3"> | <img src="docs/layout/layer_M4.png" width="260" alt="Metal4"> | <img src="docs/layout/vias.png" width="260" alt="Vias"> |

Metal4 is the top metal in this layout. Metal0 is the local interconnect layer. The vias image shows Via1 to Via3 together, each drawn up
to 0.31 µm wider per side, because a via is too small to see at this scale.

### Power network

VPWR red, VGND blue. The Metal4 straps run vertically and feed the Metal1 rails of the cell rows through via stacks.

<p align="center"><img src="docs/layout/power.png" width="640" alt="Power network"></p>

The images are made with [`docs/layout/render_layout.py`](docs/layout/render_layout.py) (KLayout), with the project's logo added in the corner afterwards.

## Run the tests

You need Python 3 and Icarus Verilog. The test draws a frame and compares it, pixel by pixel, with a [reference image](test/reference).

```sh
pip install -r test/requirements.txt
cd test
make -B
```

## Credits

James Ashie Kotey and SHaRC, building on VGA demos by Renaldas Zioma, Tom Verbeure and Uri Shaked. Thanks to Matt Venn and the Tiny Tapeout team.

## Use it

Licensed under [Apache-2.0](LICENSE): free to use, change and build on, commercially too. Keep the licence and copyright notices, **credit SHaRC, and tell us what you made** on [LinkedIn](https://www.linkedin.com/company/sharc-sheffield/) or [Instagram](https://www.instagram.com/sharc_sheffield/). We would love to see it.

---

Part of **[SHaRC](https://sheffield-chip-design-team.github.io/SHaRC/)** (Sheffield Hardware and Reconfigurable Computing), the University of Sheffield's student-led chip design group. Made with [Tiny Tapeout](https://tinytapeout.com). · [Website](https://sheffield-chip-design-team.github.io/SHaRC/) · [LinkedIn](https://www.linkedin.com/company/sharc-sheffield/) · [Instagram](https://www.instagram.com/sharc_sheffield/)
