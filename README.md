# Tinkering with laser cutting

Repo where I'm tracking tinkering with my new laser cutter. It's a 10W Elegoo Phecda, and so far I'm doing everything in lightburn.

I'm using AI very heavily for the .lbrn2 and .gc files, generally just instructing it what to do and then vetting the appearance of the files. I doubt much of this will be useful to other people, but it's fun to track as I go and maybe there'll be some value. I'm certainly happy to chat about this with anyone curious.

# Everything below is LLM-written

[![Oʻahu contour coasters stacked on the left and separated on the right](<Oahu/3 mm/Oahu - Stack and Parts.jpg>)](Oahu/README.md)

## Choose a project

| Project                                      | Where to start                                                                                            |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| [Oʻahu coasters](Oahu/README.md)             | Choose the island shape or the square set. The island set has separate layouts for 3 mm and 4 mm plywood. |
| [Triptych](Triptych/README.md)               | Add your artwork to three blank panels. Two bases let the side panels sit flat or turn inward by 20°.     |
| [Waypoint badge](Waypoint/README.md)         | Cut a badge and stand, or compare the map detail at two sizes.                                            |
| [Signs](Signs/README.md)                     | Add artwork to a square sign or make a taller sign with a slotted base.                                   |
| [Fit and calibration](Calibration/README.md) | Check the fit of circles and tiles. Import the 3 mm plywood settings into LightBurn.                      |

## Use the files

Download a project or clone the repository. Open `.lbrn2` files in LightBurn. Download the HTML previews and open them locally in a browser. They work offline.

Use the [machine notes](NOTES.md) for setup, calibration results and troubleshooting. The [photo engraving guide](<Photo Engraving.md>) explains grayscale, dithering and image orientation.

Check the speed units, pass count, focus and material before cutting. Preview the layer order and frame the job on the actual sheet. Use ventilation and suitable eye protection. Stay with the machine.

## Add your own artwork

Save personal copies in a `Private/` folder. LightBurn projects, previews and G-code can contain the artwork even after you remove the source image.

[The ignore rules](.gitignore) exclude new project files, images, HTML previews and machine exports by default. After reviewing a file, add its exact path with a leading `!/` to the appropriate section. Git still tracks changes to files it already knows about. Keep customized copies separate from the published templates.
