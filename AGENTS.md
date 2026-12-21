# Laser cutting with LightBurn

These projects use a 10 W Elegoo Phecda with a GRBL controller. Start with the [project index](README.md) and the relevant build guide. Inspect the matching `.lbrn2` file before editing. Check the stock, hardware and revision. Older files include experiments and settings that failed on wood.

| Task                                | Guide                                                              | What to check                                                           |
| ----------------------------------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| Machine setup and material settings | [Machine notes](NOTES.md) and [calibration](Calibration/README.md) | Match the stock and pass count to the recorded result.                  |
| Photo engraving                     | [Photo guide](<Photo Engraving.md>)                                | Check the crop, pixel spacing, image mode and orientation.              |
| Triptych                            | [Panels and bases](Triptych/README.md)                             | Keep the foot clear. Match both base halves and both panel positions.   |
| Oʻahu coasters                      | [Version guide](Oahu/README.md)                                    | Keep each set’s pins, holes, sheets and assembly instructions together. |
| Signs                               | [Sign templates](Signs/README.md)                                  | Check the slot comparison for extra cuts on C00.                        |
| Waypoint                            | [Badge versions](Waypoint/README.md)                               | Match the artwork, stand slot and engraving speed to the revision.      |

## Protect private artwork

- Keep personal photos, QR codes and all files derived from them in `Private/`. Use `work/` for temporary files.
- Save customized copies separately. Keep public templates usable without private files.
- Inspect embedded bitmaps, thumbnails, HTML data URLs, source paths and machine exports before sharing. Hiding a layer leaves its contents in the file.
- For each reviewed public asset that [`.gitignore`](.gitignore) excludes, add an exact `!/` path. Update that path when moving the file. Keep the exclusions for other files.
- Check the public file list and changes to tracked files. Git continues tracking a file after an ignore rule matches it.

## Plan the layout and fit

Preserve the intended dimensions, fit, strength, and finish of each part. Within those constraints, look for ways to use less stock and shorten cutting time.

- Prefer measured stock thickness over nominal thickness. Use gauge results from the same material and cut settings when available. A gauge label gives the drawing width. Applying kerf compensation again changes the fit.
- Adjust the mating feature locally. Keep hole centers, panel dimensions and alignment fixed unless the design requires a change.
- Rotate or nest parts to leave a useful offcut. Respect the grain direction when it affects the finished piece.
- Share an edge when one cut gives both parts the required dimensions after kerf. Draw the shared segment once per pass. Rounded parts can share the straight section between their corners.
- When nesting beside a cut from an earlier job, include the full new outline if the sheet or origin may have shifted.
- Give each independently positioned offcut a complete perimeter. Leave a gap when it improves the cut or keeps a piece stable.
- Engrave first. Cut holes, slots and other internal features while the sheet supports them. Cut shared edges before releasing the outer profiles.

## Edit LightBurn files

- Use millimeters for dimensions and mm/min when reporting speeds. These projects store speed in mm/s. Divide mm/min by 60 when writing XML. For example, 210 mm/min becomes `3.5`.
- Reuse the matching layer settings. Check each shape’s `CutIndex` against the layer index. Verify the actual cut order, power, speed, passes and image interval.
- Keep standalone images upright. For an identity bitmap transform, flip the upright PNG vertically once after cropping and before embedding. Check existing transforms before changing orientation.
- Use grayscale for continuous shading. Use Threshold for artwork that already contains dithered dots. Keep the artwork and its outline aligned when moving them.

## Verify the result

- **Image limit.** Reaching 50 images in one API conversation makes it permanently unusable. Reserve images for visual checks. Combine related previews into one contact sheet and leave room for user uploads.
- Parse edited XML. Apply transforms before checking dimensions, sheet bounds, margins, closed outlines, duplicate cuts and mating features. Allow room for engraving overscan.
- Check the rendered orientation against a recognizable feature. If a preview exports cut files, compare its output with the saved geometry and settings.
- For machine setup, check focus and frame the job on the actual sheet. Follow the ventilation, eye protection and supervision guidance in [Safety habits](NOTES.md#safety-habits).
- Keep HTML previews usable offline. Update the project README and check relative links when files or build steps change.
- Distinguish drawing checks from physical results. Record measured settings and fit in the relevant guide. Identify assumptions about stock, kerf and untested settings.
