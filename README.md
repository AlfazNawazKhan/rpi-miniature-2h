# RPI Miniature (Mini): Rajshahi Polytechnic Institute Souvenir

A smaller, faster-printing version of the RPI miniature. It prints as a single piece in about **2 h 5 min** using about **22 g of PLA**. It is a stylised design inspired by the institute, not an accurate replica.

![Mini render](RPI_Miniature_Mini_render.png)

## Features

- Three-storey wings with a taller central block
- Four-column entrance with steps and pediment
- Raised **RPI** banner
- Three-line "RAJSHAHI / POLYTECHNIC / INSTITUTE" nameplate
- Window bars, columns and roof edges thickened for the smaller size

## Files

| File | Purpose |
|---|---|
| `RPI_Miniature_Mini.stl` | Printable model |
| `RPI_Miniature_Mini.scad` | Editable OpenSCAD source |
| `RPI_Miniature_Mini_render.png` | Perspective render |

## Dimensions

| Part | Size |
|---|---|
| Overall (W × D × H) | 58.5 × 46 × 74 mm |
| Base height | 13 mm |
| Banner body | 26 mm wide, 3.9 mm thick |
| "RPI" lettering | about 19.5 × 8.6 mm, raised 1.2 mm |
| Nameplate lettering | 3.2 mm tall, raised 1.2 mm |

## Recommended print settings

| Setting | Value |
|---|---|
| Material | PLA, 1.75 mm |
| Nozzle / layer height | 0.4 mm / 0.2 mm |
| Walls | 2, Arachne |
| Top / bottom layers | 4 / 3 |
| Infill | 8% Lightning |
| Nozzle / bed temperature | 210 °C / 60 °C |
| Outer / inner wall speed | 35 / 50 mm/s |
| Infill / solid infill speed | 80 / 60 mm/s |
| Supports | Off |
| Orientation | Upright, as exported |

**Estimate (PrusaSlicer):** about 2 h 5 min and 22 g of PLA (about 7.3 m). Results vary by printer and slicer.

## Printing notes

- PrusaSlicer suggests supports. Try printing without them, since they would be hard to remove from such small features. Check the entrance roof in the layer preview.
- The nameplate and window details are very fine. Print slowly on the outer walls and use good cooling.
- For a two-colour look, paint the raised letters.

## Editing

Open `RPI_Miniature_Mini.scad` in OpenSCAD, press **F6** to render, then **F7** to export the STL. `S` sets the building scale and `HB` the base height. The base and nameplate do not scale fully with `S`, so check the fit if you change it. The source uses the DejaVu Sans Bold font.

## Validation status

- Watertight, manifold, single connected mesh with a flat bottom
- Test-sliced in PrusaSlicer
- Not yet test-printed
