# Photo engraving on plywood

18 December 2026 · Elegoo Phecda 10 W diode · LightBurn 2.2.01 on macOS · GRBL

**Start with grayscale at 6,000 mm/min, 0–65% power, one pass and a 0.10 mm line interval.** G65 was the preferred sample on wood. We chose G70 for a slightly darker portrait.

The [triptych](Triptych/README.md) includes blank outlines for two panel sizes. Add your own image on a separate engraving layer. Save personal projects in a `Private/` folder.

## What the photo tests showed

We preferred smooth shading on faces. The visible dot patterns in the first previews made them less appealing. The darkest grayscale sample won the comparison on wood. For another portrait, **test a crop of the actual photo at its final size**. A solid square cannot show whether the glasses, teeth and jacket folds remain distinct.

All four samples used 6,000 mm/min, a 0.10 mm interval and one pass. Each photo measured 60 × 42 mm. The label added 4 mm below the photo.

| Label | LightBurn image mode | Power | Purpose |
| --- | --- | --- | --- |
| G45 | Grayscale | 0–45% | Lightest grayscale sample |
| G55 | Grayscale | 0–55% | Same maximum power as D55 |
| **G65** | **Grayscale** | **0–65%** | **Preferred sample on wood** |
| D55 | Threshold | 55% on black pixels | Jarvis dots already in the image |

Put each sample on its own layer. Label each setting and frame the complete job.

### How to repeat the comparison

1. Use an offcut from the final sheet. Keep the same grain direction, focus and surface finish.
2. Prepare the full image first. Crop a face, fine detail, light skin and dark fabric together.
3. Keep the crop at the final pixel spacing. Shrinking the whole portrait changes the detail you are testing.
4. Compare the glasses, smile, flower crown and lapel at the intended viewing distance. Look for blank highlights and shadows that merge.
5. Choose the grayscale sample that keeps detail in both areas. Keep one dithered sample for comparison if the wood gives uneven shading.
6. For a closer comparison around the winning setting, repeat the same crop at 65% and 70% maximum power.

For example, a 60 × 42 mm crop at 254 DPI measures 600 × 420 pixels. Use the same pixels for each setting.

## How the shading works

**Grayscale** varies power between the layer minimum and maximum. White leaves the wood untouched at a 0% minimum. Black requests the maximum. A mid-gray pixel at G70 requests about 35% power. The wood can respond unevenly, so half power does not imply half the visible darkness.

**Dithering** varies the spacing of dark marks. At a distance, the eye blends them into shades. Sparse dots can disappear and dense dots can merge. Use Threshold for an image that already contains black and white dots. Applying another dither changes the pattern.

The first strip used Threshold at 55% for all three patterns.

| Sample | Pattern |
| --- | --- |
| A | Fine dots on a 0.10 mm grid |
| B | Larger 0.20 mm blocks with lighter shadows |
| C | Diagonal lines with crosshatching in the shadows |

B changed both spacing and tone, so this comparison cannot isolate the effect of dot size.

### What the earlier plywood tests tell us

| Stock | Observation |
| --- | --- |
| 2 mm plywood | At 6,000 mm/min, 32.5% gave a light, patchy fill. At 55%, the fill was dark, even and sharp. |
| 2 mm plywood | At 10%, only the slowest runs left a faint mark. At 1,000 mm/min, 55% and above charred the wood. |
| Nominal 3 mm plywood | At 6,750 mm/min, 100% still looked dark. Three passes gave the preferred deep texture. |

Extra energy can deepen a mark with little visible change in darkness. A clean solid fill at 55% can still give a pale face when 55% is the grayscale maximum. Most pixels receive less power. We have not measured how many distinct shades the plywood can reproduce. See the [original calibration notes](<NOTES.md>).

### Resolution and the Waypoint badge

A 0.10 mm line interval gives **10 scan rows per mm**, or **254 rows per inch**. Focus, grain and heat spread affect the actual width of each mark. The scan interval alone cannot establish the smallest reliable dot or gap.

The [50 mm Waypoint badge](<Waypoint/Waypoint Full Badge and Stand v3.lbrn2>) used black and white artwork in Threshold mode at 100% power. Earlier versions used 6,750 mm/min. V3 used 6,500 mm/min. The [map test](<Waypoint/Waypoint Map Detail Test.lbrn2>) compared the same detail at 50 and 60 mm badge widths.

We measured globe lines of about 0.30–0.32 mm and letter strokes of about 1 mm in the artwork. Some islands were smaller than 0.10 mm. For new artwork, start near 0.30 mm for fine lines and allow 0.50 mm for important features. These are design estimates. We have no measurement of the smallest surviving badge feature on wood.

## Preparing a portrait

1. Keep the original color photo. Use a mask to remove the background without redrawing faces or clothing.
2. Inspect the cutout on light and dark backgrounds. Check hair, flowers, cuffs, fingers and gaps between limbs.
3. Crop before resizing. The 1,600 × 900 photo gave a 462 × 770 transparent portrait with a 3:5 aspect ratio.
4. Preserve separation between dark fabrics. Lift the shadows enough to show the lapel and dress folds.
5. Keep highlights smooth. Inspect the full image at high magnification, including areas outside the test crop.
6. Export an upright 8-bit grayscale PNG on white. For 150 × 250 mm at 254 DPI, use 1,500 × 2,500 pixels.

The source crop supplies about 78 pixels per inch at this size. Resizing gives the laser its scan grid. It cannot restore missing facial detail.

For this portrait, we mixed 32% red, 55% green and 13% blue. We adjusted the shadows and midtones before resizing. We then increased the power requested by lighter tones to compensate for faint marks. We saved that adjustment in the grayscale image. We used gamma 1 in LightBurn with brightness, contrast and sharpening at zero.

### Fixing the bright neckline

Sharpening exaggerated the transition from skin to dark fabric. The first G70 image had a bright, speckled rim. We returned to the color photo, reduced the bright edge locally and blended the correction into the grayscale image. This kept the necklace and fabric folds visible. Increasing power would have affected the entire portrait.

## Running the full panel

| Order | Mode | Speed | Power | Passes |
| --- | --- | --- | --- | --- |
| 1. Engrave the photo | Grayscale, 0.10 mm interval | 6,000 mm/min | 0–70% | 1 |
| 2. Cut the outline | Line | 210 mm/min | 100% | 1 |

The templates use the [4 mm plywood cut settings](<Oahu/4 mm/README.md>). Check the cut on an offcut if the stock changes.

- **Panel geometry.** Use 1,500 × 2,500 pixels for a side panel and 1,875 × 2,500 for the center. Both images are 250 mm tall. Leave a blank 4 mm foot below the photo. The top corners have an 8 mm radius.
- **Alignment.** Select the image and outline together before moving them. One earlier autosave shifted only the image by 15 mm left and 10 mm down. The image and outline must share their top and side edges. The image center sits 2 mm above the outline center.
- **Orientation.** Keep standalone PNGs upright. When generating these LightBurn files with an identity bitmap transform, flip the embedded PNG vertically once after cropping. Check the face and labels in Preview.
- **Units.** LightBurn stores speed in mm/s in these project files. The values `100` and `3.5` mean 6,000 and 210 mm/min respectively.
- **Before starting.** Verify the blank foot and the engraving order in Preview. Frame the job with room for overscan. Set focus for the sheet thickness. Use ventilation and laser eye protection. Stay with the machine.

After the full run, record the plywood type and thickness, facial detail, shadow detail, cut-through and slot fit. A photo of the finished panel beside G65 would make the next comparison easier.
