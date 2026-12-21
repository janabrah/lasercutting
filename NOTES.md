# Laser cutting notes

Running notes from setting up and learning the Elegoo Phecda with LightBurn.
[Calibration files](Calibration/README.md) · [Photo engraving](<Photo Engraving.md>) · [Sign templates](Signs/README.md).

## Oʻahu test strips on 4 mm plywood

The test strip labels were vertically mirrored in LightBurn Preview and on the wood. The two label rows switched places. With an identity bitmap transform, the original sign projects store the embedded PNG bottom-up. Flip the PNG vertically after cropping, while keeping its center and all cut paths unchanged. The 4 mm production files use this convention. Check **25 M →** in LightBurn Preview before cutting.

The test at 240 mm/s did not cut through. Strip 00c used 240 mm/min (4 mm/s) at 100% power for one pass. Counting from the smallest hole, the fifth and seventh holes gave the preferred fits. The production drawings use 3.70 mm for the cap and 3.80 mm for the coasters and base.

## Setup

| Item | Value |
| --- | --- |
| Laser | Elegoo Phecda, 10 W diode module |
| Software | LightBurn Pro (Trial) 2.2.01 on macOS |
| LightBurn device profile | Named `Elegoo`, type `GRBL` |
| Serial port | `cu.usbserial-*` |
| Baud rate | 115,200 |
| Transfer mode | Buffered |
| S-value max | 1000 |
| Air assist command | M8 |

The touchscreen on the machine could jog the head from the start, so the hardware was never the problem.

## Problem 1: LightBurn "connected" but jogging did nothing

**Symptom.** The Laser panel showed `Ready`, but jog arrows did nothing. The Console showed only `Waiting for connection...` repeated. That line means LightBurn opened the serial port but the controller never answered; the `Ready` status is misleading.

**Checked and found fine.** Port (`cu.usbserial-*`), device type (`GRBL`), baud rate (115,200).

**Fix.** `Laser Tools > Device Settings > Basic Settings`, turn **Enable DTR signal** off, click OK. Jogging worked immediately. The DTR line can hold some controller boards in reset or bootloader mode when the port opens.

**Other candidate causes that turned out not to apply** (kept for future troubleshooting): alarm state (`$X` in the Console unlocks), wrong device type, wrong baud rate, failed homing cycle locking the machine, jog command rejected (`error:20` after a `$J=` line, fixed by the `GRBL-M3 (1.1e or earlier)` device type), touchscreen holding control, zero distance or speed in the Move window.

**Device settings as seen in the screenshot** (before the DTR change):

- Auto-Home on Startup: on
- Enable $J Jogging: off
- Enable DTR signal: on (now off)
- Enable Laser Fire Button: off
- Enable 'Out of Bounds' Warning: on
- Return to Finish Position: on, X 0 / Y 0
- Query regularly for laser position: on

Open point: Auto-Home on Startup is still on. The Phecda is believed to have no limit switches (not verified against the manual). If the machine ever locks or errors at connect, turn this off and send `$X`.

## Where things are in LightBurn 2.2

Several menu locations differ from older guides.

| Thing | Location |
| --- | --- |
| Console | `Window > Console`, then the Console tab beside Cuts / Layers and Move |
| Device Settings | `Laser Tools > Device Settings` (not under Edit) |
| Material Test | `Laser Tools > Material Test` |
| Print and Cut | `Laser Tools > Print and Cut` |
| Corner radius of a rectangle | `Window > Shape Properties`, then the Corner Radius field (not in the top toolbar) |
| Start From and Job Origin | Laser panel in the main window, right side, below Run G-code |
| Devices button, port list, device list | Bottom of the Laser panel |
| Macros | Macros tab beside Console |

## Zeroing the position

- The machine treats wherever the head is at power-on as 0,0. After jogging left or down from there, coordinates go negative (seen: X -265, Y -170).
- **Set Origin** in the Move tab does not zero the displayed coordinates. It stores the current position as the User Origin, which only matters when Start From is `User Origin`.
- To make the current head position 0,0, type `G92 X0 Y0` in the Console. Confirm with **Get Position** in the Move tab.
- There is no built-in button for this. Make one: Macros tab, right-click an empty macro button, name it `Zero XY`, contents `G92 X0 Y0`.
- The zero point is lost at power-off, so re-zero each session.

## Material Test generator

`Laser Tools > Material Test` burns a labelled grid of squares, one parameter per axis.

- **Edit Material Setting** sets the mode for the squares: `Fill` for engrave tests, `Line` for cut tests. Fixed values (for example power when the axes are speed and passes) are also set here.
- **Edit Text Setting** controls the labels. They use one fixed setting independent of the grid, fast and low power by default, which is why the labels come out faint. Raise the power there for darker labels.
- **Frame** traces the outline without burning. Always frame first.
- The **Output Size** line shows the total size including labels.
- Defaults seen in the dialog: 10 by 10 grid, speed 600 to 18,000 mm/min, power 10 to 100%, 5 mm squares, center 200/200, output size 77.1 by 82.9 mm.

### Positioning the test

The dialog only has **X Center** and **Y Center**. There is no corner-anchor option.

- To put the bottom-left corner of the test at the zero point, set X Center and Y Center to half of each Output Size number (for 77.1 by 82.9, use 38.6 and 41.5). Add a few millimetres for a margin. Recalculate after changing counts or square size.
- Unverified alternative: with Start From set to `Current Position` and the bottom-left Job Origin dot selected, the test may ignore the center values and start at the head position. Check with Frame before relying on it.

## Test results on the 2 mm plywood that came with the machine

Thickness was measured with calipers at 2 mm.

### Engrave test (Fill, interval 0.1 mm, 1 pass)

Grid: speed 1000 to 6000 mm/min in 5 rows, power 10 to 100% in 5 columns, 5 mm squares, 2 mm spacing. About 50 by 50 mm.

- The power range was too hot. Nearly every square from 32.5% up was similarly dark and visibly recessed.
- The 10% column was barely visible, and only at the slowest speeds.
- 1000 mm/min at 55% and above charred black with scorch halos. Avoid for engraving.
- 6000 mm/min at 55% gave an even, dark, sharp-edged square. Good baseline for a clean engrave.
- 6000 mm/min at 32.5% was lighter and slightly patchy.
- A brown haze around the squares is smoke residue. Masking tape on the surface, air assist, or a light sanding afterwards deals with it.
- A finer test at 10 to 40% power would map the lighter shades. Not run yet.

### Cut test 1 (Line, 1 pass)

Grid: speed 200 to 1000 mm/min, power 60 / 80 / 100%, 5 mm squares.

- No square cut fully through.
- 200 mm/min at 100% almost made it. The back showed partial breakthrough on some sides of the squares only.
- One direction cuts better than the other. Diode beams have a rectangular spot, and wood grain adds to it.
- Weaker than expected for 10 W on 2 mm ply. Possible contributors: focus slightly off, smoke residue on the lens after the charred engrave test. Worth inspecting and cleaning the lens.

### Settings that worked

| Job | Speed | Power | Passes | Notes |
| --- | --- | --- | --- | --- |
| Cut | 400 mm/min | 100% | 3 | Cut through successfully. Recorded right after the switch to 3 mm wood; confirm which thickness this was for. |
| Deep, textured engrave | 4750 mm/min | 100% | 1 | Interval 0.1 mm. Came out very slightly smoked. Next attempt: go a little faster, for example 5200 to 5500 mm/min (suggestion, not yet tested). |
| Clean engrave | 6000 mm/min | 55% | 1 | Interval 0.1 mm. From the test grid; not used on a real job. |

General rules learned:

- For cutting, run 100% power and tune speed and pass count. Multiple passes at moderate speed cut cleaner than one very slow pass.
- A through cut also hits whatever is underneath. Use a honeycomb panel or steel sheet, and refocus if the material height changes.
- Any new material or thickness needs its own test.

## Calibration on the nominal 3 mm plywood

The cut grid used Line mode and 100% power. The front and back photos show which squares came out.

| Passes | Squares that came out (mm/min) | Squares still in place (mm/min) |
| --- | --- | --- |
| 1 | 300, 400 | 500, 600, 700 |
| 2 | 300, 400, 500, 600, 700 | None |
| 3 | 300, 400, 500, 600, 700 | None |

On this sheet, the nominal 24 mm circle in the 30 mm square gave the desired fit at 400 mm/min and 100% power in one pass. This was the fastest successful combination in the grid by nominal cutting time. Two passes at 700 mm/min cover the same contour at an effective 350 mm/min.

The engraving grid used one fill pass at a 0.10 mm interval. The rows ran from 4,750 to 6,750 mm/min in 500 mm/min steps. The columns ran from 80% to 100% power in 5% steps. The 6,750 mm/min square at 100% still looks dark. Compare its texture by touch with the 4,750 mm/min square before choosing the QR setting.

On the depth strip, the fastest three-pass square gave the preferred deep engraving. It used Fill mode at 6,750 mm/min, 100% power, and a 0.10 mm line interval. The Phecda material library stores this as **Deep engraving** and the 400 mm/min one-pass Line setting as **Through cut** under **Plywood → 3 mm**. [LightBurn material library](<Calibration/Elegoo Phecda 10W.clb>)

## QR code engraving

### Source and conversion

The source was a styled QR code screenshot: light blue round dots and rounded finder patterns on a dark grey rounded card, 1724 by 1680 px. It is 33 modules per side.

LightBurn burns dark pixels, and burned wood is dark. Engraving the screenshot as-is would burn the background and leave light dots, which is inverted polarity that not every phone scanner reads. So the image was converted to pure black dots on pure white, with the card background and its rounded corners removed.

- Save the converted file as `qr-engrave.png` in your own working folder. Use a code you can share.
- Method: threshold on the brightest colour channel. Pixels brighter than 150 become black, everything else white. No Pillow was available, so `sips` converted the PNG to BMP and a small numpy script wrote an 8-bit greyscale PNG.
- Scan your code on screen before engraving. Check the engraved result with a phone.
- The pattern and style were kept deliberately. Decoding and regenerating a plain square-module code was considered and rejected.

Conversion script, for reuse on other styled codes:

```python
import struct
import sys
import zlib

import numpy as np

src, dst = sys.argv[1], sys.argv[2]
data = open(src, "rb").read()
offset = struct.unpack_from("<I", data, 10)[0]
width, height = struct.unpack_from("<ii", data, 18)
bpp = struct.unpack_from("<H", data, 28)[0]
channels = bpp // 8
row_size = (width * channels + 3) & ~3
rows = abs(height)
pixels = np.frombuffer(data, dtype=np.uint8, count=row_size * rows, offset=offset)
pixels = pixels.reshape(rows, row_size)[:, : width * channels].reshape(rows, width, channels)
if height > 0:
    pixels = pixels[::-1]

color = [pixels[:, :, c] for c in range(channels) if pixels[:, :, c].min() < 255]
brightest = np.max(np.stack(color), axis=0)
out = np.where(brightest > 150, 0, 255).astype(np.uint8)


def chunk(kind, body):
    return struct.pack(">I", len(body)) + kind + body + struct.pack(">I", zlib.crc32(kind + body))


raw = b"".join(b"\x00" + row.tobytes() for row in out)
png = b"\x89PNG\r\n\x1a\n"
png += chunk(b"IHDR", struct.pack(">IIBBBBB", width, rows, 8, 0, 0, 0, 0))
png += chunk(b"IDAT", zlib.compress(raw, 9))
png += chunk(b"IEND", b"")
open(dst, "wb").write(png)
```

Usage: `sips -s format bmp input.png --out in.bmp`, then `python3 convert.py in.bmp out.png`.

### Sizing

- On wood, each module wants about 0.5 mm or more. For 33 modules that is roughly 17 mm minimum; 20 mm is a safer floor because the round dots are smaller than a full module.
- A phone needs a plain border around the code (2 to 3 mm at small sizes).
- Chosen size: 50 mm wide, which makes the height about 48.7 mm and each module about 1.2 mm. The image already contains about 5 mm of white margin on each side.

### LightBurn steps used

1. Drag `qr-engrave.png` into the workspace.
2. Select it, close the lock icon between Width and Height, set Width to 50.
3. Cuts / Layers, double-click the image layer: Image Mode `Threshold`, Line Interval 0.1 mm, Passes 1, Negative Image off, plus the engrave speed and power from the table above.
4. Laser panel: Start From `Current Position`, Job Origin bottom-left dot. The job then starts at the head position, which becomes the bottom-left corner.
5. Frame, then Start.

### Cut-out around the code

1. Rectangle tool, drag any rectangle.
2. Open the lock icon, set Width 50 and Height 50.
3. `Window > Shape Properties`, Corner Radius 3.
4. Put the rectangle on its own layer in `Line` mode with the cut settings, centred on the image, ordered after the engrave so the piece is still attached while it is engraved.

This version was made and came out well.

## Sign with text and a slotted base

The [sign and base template](<Signs/Sign and base - blank.lbrn2>) leaves room for a script title above a code. It uses a 60 × 20 mm base with a 50 × 3 mm slot for nominal 3 mm wood.

- The 50.00 × 3.00 mm slot gave a light friction fit on this nominal 3 mm wood at 400 mm/min, 100% power, and three passes. The sign could slide sideways. The 0.5 mm figure was a rough estimate by feel.
- Each test slot sits in its own 60 × 20 mm base with 3 mm corner radii. The bases touch along a 54 mm straight edge in a 60 × 40 mm layout. Disable C00 to omit the unrelated rectangle and line. The remaining layers cut the slots first, the shared edge once per pass, then the outlines. The looser 49.80 × 2.95 mm slot gave the preferred fit in the three-pass test. The tighter slot measured 49.60 × 2.90 mm in the drawing. [LightBurn slot test](<Signs/Sign Slot Fit Test.lbrn2>)
- The single base uses the preferred slot dimensions and the calibrated one-pass cut at 400 mm/min and 100% power. Its left and lower boundaries are X65 and Y43 in millimetres. A 60 × 11 mm engraving test strip shares the upper edge. It has three groups of 5 mm squares at 4,750, 5,750, and 6,750 mm/min. In each group, the squares get one, two, and three passes from left to right at 100% power and a 0.10 mm interval. [Base and engraving test](<Signs/Sign Base X65 Y43.lbrn2>)
- The kerf widens the slot. To estimate it from a circle cut without compensation, measure the hole and its disk across the same axis on the same face. Half the difference between their diameters is the approximate cut width.
- The slot is only as deep as the base is thick. Glue the sign in, or stack two base pieces for more depth.
- A 50 mm slot in a 60 mm base leaves 5 mm at each end and 8.5 mm on each side.
- Proposed sign layout, 50 mm wide: about 12 mm for the text, about 49 mm for the code, about 7 mm below with the bottom 3 mm going into the slot. About 68 mm tall in total.
- The rounded bottom corners will leave small gaps at the slot ends. Square bottom corners would fill the slot.
- Text is vector, so it needs its own layer in `Fill` mode with the engrave settings. LightBurn uses system fonts; macOS script options include Snell Roundhand, Zapfino, Apple Chancery, Brush Script MT and Savoye LET.

Choose a font installed on your computer. Check the engraving speed on scrap if the surface shows smoke residue.

## Cutting things bigger than the work area

Goal: a base board for the laser itself with cut-outs for its feet. The head cannot reach the positions of its own feet, so the frame or the board has to move for each hole.

**Method 1: mark by hand and aim (enough for four foot holes).**

1. Measure the foot spacing, mark the four centres on the board in pencil.
2. Draw one circle of the right diameter in LightBurn.
3. Start From `Current Position`, Job Origin centre dot.
4. Place the frame so a mark is in range, jog until the laser dot sits on the mark, cut.
5. Repeat for each mark.

Accuracy is about 0.5 mm, so draw the holes about 1 mm oversize. This does not correct for rotation.

**Method 2: Print and Cut** (`Laser Tools > Print and Cut`). Put two registration marks near each section of the design. After moving the material, jog to each mark and register it; LightBurn shifts and rotates the job to match. More accurate, more setup.

**Seeing where the laser points.** Turn on **Enable Laser Fire Button** in Device Settings. The Move tab then gets a Fire button and a power field. Set about 1%, click Fire, jog until the dim dot is on the mark, click Fire again to turn it off. Focus first so the dot is small. The beam is an eye hazard even at 1%, so keep the glasses on; if the dot is too dim through them, raise the power in small steps and stop before it marks the wood.

A thick board will need many passes. Run a cut test on an offcut of the same board first.

## Safety habits

- Safety glasses whenever the laser can fire, including the low-power Fire button.
- Ventilation.
- Stay with the machine while it runs. Stop the job at any flame.
- Protect the surface under a through cut.
- Set focus with the focus lever on the module before each job, and again when the material height changes.

## Corrections to earlier advice

- Device Settings is under `Laser Tools`, not `Edit`, in LightBurn 2.2.
- Corner Radius is in the Shape Properties panel, not the top numeric toolbar.
- The first suggested slot width note (1.9 mm) was for 2 mm wood and no longer applies now that the material is 3 mm.
