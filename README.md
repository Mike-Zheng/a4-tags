# A4 Tag Generator for LEGO Minifigures

Generate perfectly aligned A4 PDF tags for your LEGO Minifigures.

![Demo](screenshot.gif)

<!-- ![Screenshot](screenshot.png) -->

## Features

- **Double-sided printing** — front and back pages are automatically mirrored for perfect alignment when printed on both sides of a sheet.
- **232 labels per page** — 8 columns × 29 rows, each label 10mm × 25mm.
- **Live preview** — see a scaled preview of the front page before printing.
- **Zero-margin layout** — uses `@page { margin: 0 }` for pixel-perfect A4 output.
- **No installation required** — runs entirely in the browser as a single HTML file.

## Usage

1. Open `index.html` in any modern browser.
2. Enter your Minifigure names in the text area, one per line.
3. Click **Generate Labels & Print**.
4. In the print dialog:
   - Set **Margins** to **None**.
   - Enable **Double-sided / Two-sided printing** if available.
5. Cut along the label grid and attach to your storage bins or binders.

## Label Specifications

| Property | Value |
|---|---|
| Paper size | A4 (210 × 297 mm) |
| Label size | 10 mm × 25 mm |
| Grid | 8 columns × 29 rows |
| Labels per page | 232 |
| Page padding | 3.5 mm top/bottom, 5 mm left/right |

## Tech Stack

- Vanilla HTML / CSS / JavaScript
- [Tailwind CSS](https://tailwindcss.com/) (via CDN)
- [Roboto Condensed](https://fonts.google.com/specimen/Roboto+Condensed) (via Google Fonts)

## License

MIT
