# Light Matrix Pixel Editor v1.0

A lightweight, browser-based pixel art editor designed for embedded and LED matrix workflows. No install, no build step, no dependencies — open `ltmx-pixel-edit.html` in any modern browser and start painting.

---

## Overview

Light Matrix Pixel Editor gives you a grid canvas where every cell represents a single 24-bit RGB pixel. It was built specifically for designing graphics destined for LED matrices, small displays, and microcontroller-driven light panels — where pixel-perfect control and compact hex output matter more than layers and filters.

The default canvas is **10 × 20** (200 pixels), matching common LED panel aspect ratios. Canvas size is fully adjustable up to 200 × 200.

---
## Demo

A. Editor interface loaded image in 128x128 pixels 
B. Saves icon from the pixels array
|A|B|
|-|-| 
|<img src="resources/ltmx-pixel-editor-demo-1.png" width="200px">|![alt text](resources/ltmx-pixel-editor-demo-saved128x128.png)|

## Features

### Draw Tools
- **Pencil** — freehand pixel painting with click and drag
- **Line** — click-drag to draw a straight line (Bresenham algorithm)
- **Rect** — click-drag to draw a rectangle outline
- **Circle** — click-drag to draw a circle (center = mousedown, radius = drag distance)
- **Triangle** — three consecutive clicks define the vertices; live preview while moving
- **Fill** — flood-fill a contiguous same-color region
- **Solid Fill** checkbox — render shapes filled or outline-only

All tools support **foreground color** (left-click) and **background color** (right-click). Shape drag shows a live preview; pixels are committed on mouse release.

### Color Maps
Two side-by-side color pickers on the right panel give instant access to foreground and background colors.

### Text Placement
Drop text directly onto the canvas with a draggable overlay. Supports font selection, size (4–16 px), opacity (1–100%), and optional anti-aliasing. Live preview updates on every keystroke. Press **Enter** to commit or **Escape** to cancel.

### Mosaic Tool
Select a rectangular region with two clicks to apply block-averaging pixelation. The **Detect** function scans the canvas for uniform-color blocks aligned to the current block size and logs each region's coordinates — useful for reverse-engineering LED panel layouts.

### Flexible Canvas
- Resize from 1 × 1 up to 200 × 200 with optional **aspect-ratio lock**
- Zoom slider: 4–64 px per cell (displayed as percentage; 20 px = 100%)
- Toggle pixel grid overlay on or off
- Clear all pixels to white with one click

### Import / Export
| Action | Description |
|---|---|
| Export hex | `RR GG BB` per pixel, two spaces between pixels, one row per line |
| Hex string | All pixels as a single continuous 600-character hex string |
| Copy / Paste | Clipboard read/write of the hex string |
| Save `.hex` | Download pixel data as `pixels.hex` |
| Save PNG | True-resolution PNG (`pixels_WxH.png`), 1 output pixel per grid pixel |
| Load file | Read a `.hex` file from disk |
| Load image | Import any browser-supported image (PNG, JPG, GIF, BMP, WebP) via a modal dialog; downsampled and letterboxed to fit the canvas |

### Auto Sync
When enabled, the hex output textarea updates live on every brush stroke.

---

## Usage

```
1. Open ltmx-pixel-edit.html in Chrome, Firefox, Safari, or Edge.
2. Paint pixels using the draw tools.
3. Export or copy the hex output for use in your firmware or pipeline.
```

No server required. All processing runs locally in the browser.

---

## File Structure

```
ltmx-pixel-edit.html   — single-file application (HTML + CSS + JS)
USER-GUIDE.md          — detailed user guide
PRD-pixel-edit.md      — product requirements and feature specification
LICENSE                — MIT License
```

---

## License

MIT License — © 2026 Ben Wei (PRD), Claude Code / Anthropic (code generation).
See [LICENSE](LICENSE) for full terms.
