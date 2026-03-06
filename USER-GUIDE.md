# Light Matrix Pixel Editor — User Guide

Open `ltmx-pixel-edit.html` in any modern browser. No installation or server required.

---

## Interface Overview

| Area | Description |
|---|---|
| **Toolbar** (top) | File, clipboard, and canvas action buttons (icon-only; hover for tooltip) |
| **Canvas** (center-left) | Pixel grid — left-click paints foreground, right-click paints background |
| **Tools panel** (below toolbar) | Draw, Mosaic, Text, and Canvas control frames |
| **Color panel** (right) | Foreground (top) and background (bottom) color pickers |
| **Hex output** (bottom) | Exported pixel data as text |
| **Log area** (bottom) | Mosaic detect results |

---

## Quick Start: Paint Pixels

1. Pick a color from the **foreground color map** (top-right panel).
2. Select **Pencil** in the Draw frame (default tool).
3. **Left-click** or **click-and-drag** on the canvas to paint pixels.
4. **Right-click** to paint with the background color.

---

## Canvas Size and Zoom

- In the **Canvas frame**, type new values in **W** and **H** (1–200), then click the resize button or press **Enter**.
- Enable the **lock icon** between W and H to maintain aspect ratio while resizing.
- Drag the **Zoom slider** to scale the view (4–64 px per cell; 100% = 20 px default).
- Toggle the **Grid checkbox** to show or hide grid lines.

---

## Drawing Tools

| Tool | How to use |
|---|---|
| **Pencil** | Click or drag to paint freehand |
| **Line** | Click-drag to draw a straight line |
| **Rect** | Click-drag to draw a rectangle outline (check **Solid Fill** for filled) |
| **Circle** | Click-drag from center outward |
| **Triangle** | Three consecutive clicks set the three vertices; live preview shown |
| **Fill** | Click any pixel to flood-fill a same-color region |

---

## Use Case: Pixelize a Photo (Load PNG/JPG)

This workflow converts a real photo into a low-resolution pixel-art grid.

### Step-by-step

1. **Click the Load Image button** in the toolbar (frame icon with an up-arrow). A dialog opens.

2. **Click Open…** and select any PNG, JPG, GIF, BMP, or WebP file from your computer.

3. **Set option A — Long side px** (default 64).
   - This controls the output resolution. The image's longest side will be sampled down to this many pixels.
   - Lower values (e.g. 16–32) give a chunkier, more abstract pixel look.
   - Higher values (e.g. 128–256) preserve more detail.

4. **Set option B — Resize canvas grid to fit image ratio** (checkbox).
   - **Checked (recommended for photos):** The canvas grid W×H is automatically resized to match the image's actual proportions. No letterboxing — every canvas cell contains a meaningful pixel.
   - **Unchecked:** The canvas keeps its current W×H. The image is scaled to fit and centered; empty bars are filled white.

5. **Click ✓ (OK)**. A progress bar animates while the image loads. The canvas updates automatically when done.

6. The view **auto-zooms** so the entire canvas fits your screen.

### Example: Portrait photo → 32×48 pixel art

| Setting | Value |
|---|---|
| A. Long side px | 48 |
| B. Resize canvas grid | ✓ Checked |

Result: canvas resizes to match the photo's portrait ratio; 48 pixels on the tall side; every pixel sampled from the original.

### After loading

- Use **Pencil** or **Fill** to touch up individual pixels.
- Use the **Mosaic** tool to apply block-averaging to selected regions for a coarser effect.
- Click **Save PNG** (photo icon) to export the result as a true-pixel PNG (1 canvas pixel = 1 output pixel, independent of zoom).
- Click **Export** (download arrow) to get the hex color data as text.

---

## Mosaic Tool

1. Select **Mosaic** in the Mosaic frame.
2. Set **Block size** (2–5 pixels).
3. **First click** sets the starting corner of the region; a dashed orange overlay shows the selection as you move the mouse.
4. **Second click** applies block-averaging to the entire selected rectangle.

Use **Detect** in the toolbar to scan the canvas for uniform-color mosaic blocks and log their coordinates and colors.

---

## Text Tool

1. Select **Text** in the Text frame.
2. Click anywhere on the canvas — a dashed overlay appears at that position.
3. Type your text; the canvas updates live.
4. Adjust **Font**, **Size**, **AA** (anti-alias), and **Opacity** in the Text frame.
5. Press **Enter** to commit, **Escape** to cancel.
6. Drag the **⠿ Text** handle on the overlay to reposition before committing.

---

## Toolbar Button Reference

| Icon | Action |
|---|---|
| Download arrow | Export pixels as formatted hex (`RR GG BB` per pixel) |
| `#` | Export as a single continuous hex string |
| Folder | Load hex data from a `.hex` text file |
| Frame + up-arrow | **Load Image** (PNG/JPG/etc.) with pixelize dialog |
| Two pages | Copy pixel hex to clipboard |
| Clipboard | Paste hex from clipboard onto canvas |
| Floppy disk | Save hex data as `pixels.hex` |
| Photo | Save canvas as PNG (`pixels_WxH.png`) |
| Magnifier | Detect mosaic regions (logs to log area) |
| Trash bin | Clear canvas to white |
| Auto sync checkbox | Auto-update hex output on every paint stroke |

---

## Saving and Exporting

- **Save PNG** — exports a pixel-exact PNG at true canvas resolution (e.g. 32×48 px). Suitable for use in games, embedded displays, or further editing.
- **Save As** — exports pixel data as a `.hex` text file for later reloading.
- **Copy / Paste** — share pixel data via clipboard between sessions or browser tabs.

---

*Code generated by Claude Code. PRD by Ben Wei. MIT License.*
