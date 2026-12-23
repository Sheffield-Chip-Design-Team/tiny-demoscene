![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# Tiny SHaRC Demo 

<img width="1258" height="942" alt="image" src="https://github.com/user-attachments/assets/74638e19-93c6-46f1-9219-42639bcd0f27" />

- [Project datasheet](docs/info.md)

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

The images are made with [`docs/layout/render_layout.py`](docs/layout/render_layout.py) (KLayout).

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that aims to make it easier and cheaper than ever to get your digital and analog designs manufactured on a real chip.

To learn more and get started, visit https://tinytapeout.com.

## What this project is

This design outputs a 640×480 VGA demo scene featuring three 128×128 “DVD-style” bouncing logos over a parallax checkerboard background. Optional effects include ripple warping/tinting and color cycling on bounces.

The top module is `tt_um_vga_sharc_demo` in `src/project.v`.

## Inputs and controls

- `ui_in[0]`: Enable checkerboard background
- `ui_in[1]`: Enable ripple warp + ring tint
- `ui_in[2]`: Enable color cycling on logo bounces
- `ui_in[5:0]`: Base checkerboard color when background is enabled

## Outputs

`uo_out` packs VGA sync and 2‑bit RGB channels:

`{hsync, B[0], G[0], R[0], vsync, B[1], G[1], R[1]}`

## How it works (high level)

- `hvsync_generator.v` provides VGA timing and pixel coordinates.
- `bitmap_rom.v` stores a 128×128 monochrome logo.
- `palette.v` maps 3‑bit color indices to 2‑bit-per‑channel RGB.
- `project.v` composites three logos over the animated background and updates motion once per frame.

## How to test

The cocotb testbench renders a few frames and optionally compares against reference images.

```zsh
cd /Users/macbook/chip_dev/sharc/sharc_ip/tiny-demoscene/test
make -B
```

The GitHub action will automatically build the ASIC files using [LibreLane](https://www.zerotoasiccourse.com/terminology/librelane/).


## Resources

- [FAQ](https://tinytapeout.com/faq/)
- [Digital design lessons](https://tinytapeout.com/digital_design/)
- [Learn how semiconductors work](https://tinytapeout.com/siliwiz/)
- [Join the community](https://tinytapeout.com/discord)
- [Build your design locally](https://www.tinytapeout.com/guides/local-hardening/)

Special thanks to Matt Venn and the TT team for making this chip possible!

---

Part of **[SHaRC](https://sheffield-chip-design-team.github.io/SHaRC/)**, the University of Sheffield's student-led chip design group.
