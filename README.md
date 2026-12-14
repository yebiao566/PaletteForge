# PaletteForge

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Built with HTML/CSS/JS](https://img.shields.io/badge/built%20with-HTML%20%2B%20CSS%20%2B%20JS-blue.svg)](#)

**PaletteForge** is a tiny, dependency-free color palette generator that runs entirely in your browser. Open one HTML file, hit generate, and get a harmonious five-color palette built on classic color-wheel rules — then copy the HEX codes or export the whole palette as CSS variables, ready to drop into your project.

No build step. No server. No tracking. Just open `PaletteForge.html` and start forging palettes.

## Features

- 🎲 **One-click generation** — a fresh harmonious palette of 5 colors on every click (or press `Space`)
- 🎨 **Six harmony rules** — Analogous, Complementary, Triadic, Split Complementary, Monochromatic, and Tetradic
- 📋 **Click to copy** — click any swatch to copy its HEX value to the clipboard
- 🔒 **Lock colors** — lock the colors you love and regenerate the rest around them
- 📦 **CSS variable export** — export the palette as a `:root { --color-1: ...; }` block and copy it in one click
- 🌙 **Clean dark UI** — readable, distraction-free interface that lets the colors do the talking
- 📴 **Zero dependencies** — a single self-contained HTML file that works offline, straight from disk

## Usage

1. Download or clone this repository.
2. Open `PaletteForge.html` in any modern browser (double-clicking the file works).
3. Click **Generate Palette** — or press `Space` — to forge a new palette.
4. Pick a harmony rule from the dropdown to change how colors relate to each other.
5. Click a swatch to copy its HEX code; click the lock icon on a swatch to keep that color while regenerating.
6. Click **Export CSS Variables** to get a ready-to-paste `:root` block:

```css
:root {
  --color-1: #3A86FF;
  --color-2: #8338EC;
  --color-3: #FF006E;
  --color-4: #FB5607;
  --color-5: #FFBE0B;
}
```

## How It Works

PaletteForge works in the **HSL color space** (Hue, Saturation, Lightness), because hue is exactly the angle on the color wheel — which makes harmony rules simple arithmetic:

1. **Pick a base hue** at random (0–360°).
2. **Derive the other hues** from the base using the selected harmony rule:
   - *Analogous* — base ± 20° and ± 40° (neighbors on the wheel)
   - *Complementary* — base and base + 180°
   - *Triadic* — base, base + 120°, base + 240°
   - *Split Complementary* — base, base + 150°, base + 210°
   - *Tetradic* — base, +90°, +180°, +270°
   - *Monochromatic* — one hue, varied lightness
3. **Vary saturation and lightness** within tuned ranges so the five colors share a mood without looking identical; monochromatic palettes instead use a stepped lightness ramp.
4. **Convert HSL → HEX** in plain JavaScript for display, copying, and export.

Locked colors are simply skipped during regeneration, so the new colors are always generated around the ones you kept.

## Contributing

Contributions are welcome! Fork the repo, make your change in `PaletteForge.html`, and open a pull request. Ideas on the wishlist: named color labels, palette history, and PNG export.

## License

MIT License — see the [LICENSE](LICENSE) file for details. In short: use it, copy it, ship it, just keep the copyright notice.
