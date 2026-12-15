---
title: 3D Renovation Walk-through
section: tools
order: 3
line: A browser 3D model of my 5-room flat where I test real paint, laminate, stone and vinyl finishes before the contractor builds anything.
meta: 3D · JavaScript
media:
  type: video
  src: media/house3d.mp4
  poster: media/house3d.webp
  alt: Switching colour schemes in the dollhouse view, then jumping into the living room and kitchen
  caption: Switching colour schemes in the dollhouse view, then walking the living room and kitchen
highlights:
- Walk the flat in first person or orbit a dollhouse view; click any surface to swap its finish
- 445 paint colours pulled from a PDF colour chart with text bounding boxes, plus Tesseract OCR for ~130 missing names
- Real stone and vinyl swatches laid out as tiles and planks at true catalogue sizes, not one stretched image
- One click exports a spec list with product names and codes for the contractor
stack:
- Three.js
- JavaScript
- Python
- Pillow
- NumPy
- Tesseract OCR
- Headless Chrome
- Built with Claude Code
links:
  live: /demos/house3d/
dates: Dec 2026
---

A single-page 3D model of my 5-room HDB flat that I can walk through and repaint. Every finish in it comes from a real supplier catalogue: wall paint, cabinet laminates, sintered stone countertops and vinyl flooring. It replaced going back and forth on static renders from the interior designer.

## Problem

Interior designer renders are fixed images. Every "what if the cabinets were lighter?" meant another round of renders, and the colours in a render rarely match the real swatch. I wanted to change finishes myself, see them in the actual room proportions, and hand the contractor exact product codes.

## How it works

1. **Model the flat.** I converted the dimensioned floor plan into a metre-based coordinate system and built walls, beams, windows and sliding doors procedurally. The designer's renders and carpentry sketch gave the cabinet layout, and HDB's public 360° virtual tour confirmed windows, solid walls and beams.
2. **Pull the catalogues.** Laminates came from the supplier's product JSON; I sampled each swatch photo for a representative colour and shortlisted ~40. Stone, vinyl and paint came from PDFs: rendered with `pdftoppm`, swatches cropped with Pillow, average colours computed.
3. **Parse the paint chart.** 445 colours extracted by reading word bounding boxes (`pdftotext -bbox`), grouping text into chip cells and sampling each chip. About 130 names were missing from the PDF text layer, so I recovered them with Tesseract OCR.
4. **Match colours.** My proposed wall colours were matched to the nearest catalogue paints by CIELAB distance (ΔE).
5. **Explore.** Click any surface to recolour it across 20+ colour groups. Schemes save in the browser, and "Copy colour list" exports the spec sheet.

## Key decisions

- **No framework, no build step.** Three.js r128, one HTML file plus one bundled texture file. Easy to host and easy to share with the designer.
- **Per-face wall materials.** Each side of a wall can take a different room's paint, like a real flat.
- **Real scale floors.** One swatch tiled like wallpaper looked boxy. I rebuilt the floor as real 935 x 457 mm tiles in half-offset rows and 1220 x 179 mm planks with random stagger. Each piece samples a random, flipped patch of the swatch with slight brightness variation and joint lines. Plank swatches are rotated automatically by measuring grain direction with a structure tensor.
- **Textures bundled as data URIs.** Swatch images loaded cross-origin failed CORS inside a sandboxed viewer and rendered black. Bundling them in a lazily loaded script fixed it, with the flat colour shown until each texture is ready.
- **Check every change on screen.** Each change was verified with headless Chrome screenshots (SwiftShader WebGL) before publishing.

## Result

The interior designer and I can walk the flat and swap real catalogue finishes in seconds. The contractor gets an exact spec list instead of another round of static renders. I also used it to compare colour schemes against my mood board and constraints (no wood tones, and a terracotta-tiled foyer to work around).

*Positions are approximate (±10 cm). Colours on screen are close to, not identical to, the physical samples. [Open full screen](/demos/house3d/).*
