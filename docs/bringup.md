# SHaRC VGA Demo bring-up plan

For the first board with a TTSKY26b chip on it. Every step says what to do, what to expect and what a failure means. Steps 1 to 3 need nothing but the demo board: they draw the logo in the REPL, without a monitor.

**Status:** waiting for silicon. The Python steps below pass in simulation against the RTL that was taped out (`ttsky26b-tapeout`); nothing here has run on a chip yet.

## What you need

- Tiny Tapeout demo board with a TTSKY26b chip, and a USB cable
- Steps 4 to 6: a [Tiny VGA Pmod](https://github.com/mole99/tiny-vga), a VGA cable and a monitor that accepts 640x480 at 60 Hz
- Useful: an oscilloscope on `uo[7]` (hsync) and `uo[3]` (vsync)

## Read this first

- **Timing is tight at the slowest corner.** Layout analysis at 25 MHz shows the longest path 2.2 ns too slow for a slow chip at 100 °C and 1.6 V. At typical conditions (25 °C, 1.8 V) it has 8.7 ns to spare. A board on a desk should run at 25 MHz; if the picture sparkles or tears, a lower clock is the first thing to try. Step 6 measures the real limit.
- **The colour switches and the effect switches overlap.** `ui[5:0]` sets the background colour, and `ui[2:0]` also turn the effects on. `ui[5:3]` change the colour alone.
- **Ripple needs the background.** `ui[1]` does nothing you can see while `ui[0]` is off.

## Steps

### 1. Select the design

Confirm the factory test counts on the 7-segment display, then open the REPL (the [Commander app](https://commander.tinytapeout.com/) has one) and paste:

```python
from ttboard.mode import RPMode

tt.shuttle.tt_um_vga_sharc_demo.enable()           # project 38
tt.mode = RPMode.ASIC_RP_CONTROL                   # the RP2 drives the inputs
tt.clock_project_stop()

def reset(ui=0):
    tt.ui_in.value = ui
    tt.reset_project(True)
    for _ in range(4):
        tt.clock_project_once()
    tt.reset_project(False)

reset()
print("outputs in the first pixel =", tt.uo_out.value)
```

### 2. Line timing

```python
def period(bit, limit):
    last, seen = 1, []
    for n in range(limit):
        tt.clock_project_once()
        now = int(tt.uo_out.value[bit])
        if now and not last:
            seen.append(n)
            if len(seen) == 2:
                return seen[1] - seen[0]
        last = now

h = period(7, 2000)
print("hsync period =", h, "clocks")
assert h == 800
```

**Expect** 800 clocks: 31.25 kHz at 25 MHz. **If it returns `None`:** the design is not selected, or it is held in reset.

### 3. Draw the logo without a monitor

Steps the clock through the top of the first frame and prints a sample of the pixels. It takes about 120,000 hand-made clocks, so give it a minute or two.

```python
reset(ui=0)                                        # white logos on black
rows = []
for y in range(148):
    row = ""
    for x in range(800):
        tt.clock_project_once()
        if y >= 20 and y % 6 == 0 and 20 <= x < 150 and x % 3 == 0:
            row += "#" if tt.uo_out.value[0] else "."
    if row:
        rows.append(row)
        print(row)
assert sum(r.count("#") for r in rows) > 100
```

**Expect** the SHaRC fin with its circuit traces underneath:

```text
.........###...............................
..........######...........................
...........########........................
............##########.....................
............############...................
.............#############.................
.............##############................
.............##.#############..............
.............##...############.............
.............##...##############...........
............##..#################..........
...........##.#####################........
.........############################......
.....##########################........###.
.................................######..##
...........#.#########.#####.#####.....###.
...........................................
..................................####.....
................#######...#########..#.....
.......................###.........##......
...........................................
```

This proves the sprite ROM, the compositor and the pixel counters before any monitor is involved.

### 4. A picture

Take the board out of USB power, plug the VGA Pmod into the **output** header (`uo`), connect the monitor, power up, repeat step 1 and then:

```python
reset(ui=0)
tt.clock_project_PWM(25000000)
```

**Expect** three white logos bouncing on black. **If the monitor says "no signal":** check both syncs with a scope (31.25 kHz on `uo[7]`, 59.5 Hz on `uo[3]`, both active low). **If it says "out of range":** try another monitor; some reject a 25.000 MHz pixel clock in place of 25.175 MHz.

### 5. Every effect

Set each value and compare with the gallery in the [README](../README.md#switches).

```python
for ui in (0b000000, 0b000001, 0b000011, 0b000100, 0b000111, 0b001101, 0b110011, 0b111011):
    tt.ui_in.value = ui
    input("ui = {:06b}, press Enter for the next".format(ui))
```

**Expect** a picture for each row of the gallery. Watch for one minute with `0b000111`: the logos should bounce off all four edges and off each other, and change colour each time.

### 6. How fast will it go?

With `ui = 0b000111`, try `clock_project_PWM` at 20, 23, 25, 27 and 30 MHz. Look for sparkling pixels along the edges of the checkerboard, which is where the longest paths are. Most monitors lose the picture some way above or below 25 MHz, so note which happened: a bad picture, or no picture. This number tells us how good the timing estimate was, so please write it down.

## Results

Fill this in on the day, one row per board, and open a pull request.

| Date | Board and chip | Who | 1 | 2 | 3 | 4 | 5 | 6: clean up to | Monitor | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |
