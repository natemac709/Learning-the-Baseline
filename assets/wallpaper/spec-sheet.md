# Layout and Canvas Notes

> **Status:** Paused / Reference Archive  
> Active updates remain on hold for now, while these notes stay open as a reference library for quiet attention, Scripture-paired visuals, and future display concepts.

## Vision and Direction

Constant screen pull and rapid digital loops leave little room for steady attention or time with Jesus. These layout notes explore how static visuals, deliberate spacing, and restrained color can create calmer screens and open room for intentional focus—both on personal devices and across broader display formats.

These specifications document early layout ideas and working dimensions from visual experiments rather than a finished production pipeline or an active support system.

## Core Palette and Type

### Colors
* **Deep Green (`Everglade`):** `#285127` — Low-glare dark green for dim rooms, large displays, and calm backdrops.
* **Olive (`Olivetone`):** `#7B8B0F` — Thin rules, borders, simple lines, and small labels.
* **Warm Off-White (`Warm White`):** `#FDFBF7` or `#F4F1EA` — Soft paper-like light tone used instead of harsh `#FFFFFF`.

### Typography
* **Headings and quotes:** Classical serif fonts (such as Garamond, Georgia, or Merriweather) with slight letter spacing (`+0.04em`).
* **Short reference labels:** Monospace fonts (such as JetBrains Mono or SF Mono), uppercase, tracked out generously (`+0.1em`), and kept small.
* **Line spacing:** Keep multi-line copy open (`140%` to `160%` of font size) for steady reading.

---

## Format Notes by Folder

### `alternative-web/`

* **Smart TV Backdrop (`3840 x 2160 px`, 16:9):** Keep the left `40%` (`0` to `1536 px`) solid `#285127` to leave room for TV menus. Place a thin double border in `#7B8B0F` in the upper-right area with a single short label inside.
* **Link-in-Bio Background (`1125 x 2436 px`, 9:19.5):** Use a `#FDFBF7` or `#F4F1EA` background, keep the top `150 px` and bottom `200 px` clear for phone bars, and place narrow text (around 45 characters per line) between two thin `#7B8B0F` vertical rules.

### `smart-appliances/`

* **Full-Screen Layout (`1080 x 1920 px`, 9:16):** Use a warm off-white background with wide side margins (`120 px` minimum) and keep the bottom `300 px` clear of core graphics. Place a bold `#285127` drop-cap or header around `y = 400 px` to `800 px`.
* **Widget Panel (`1080 x 1080 px`, 1:1):** Keep the top `100 px` clear for hardware status items. Use a `#285127` background with a `1 px` `#7B8B0F` border inset `60 px` from the edges, and center a short three-line serif passage inside.

### `virtual-worlds/`

* **Roblox Billboard (`1024 x 512 px`, 2:1):** Leave the outer `10%` edge clear for camera framing. Use a flat `#285127` field with a simple, flat `#7B8B0F` and warm off-white shape near the center, avoiding gradients or artificial shadows.
* **Minecraft Map Art (`128 x 128 px`, 1:1):** Treat each pixel as one block (`1:1`) with no margins or overlays. Use `#285127`, warm off-white, and clean stair-stepped lines so nothing shifts or blurs in-game.

### `billboard/`

* **Wide Outdoor Display (`7680 x 4320 px`, 16:9):** Keep the top and left `60%` (`0` to `4608 px` wide) as a steady `#285127` field. Place simple `#7B8B0F` line work above and a short serif phrase with a small monospace reference below inside the lower-right `40%` (`4608` to `7680 px`, `y = 2160` to `4320 px`).
* **Curved Dome / Projection Layout (`8192 x 4096 px`, 2:1):** Keep the upper `70%` a flat `#285127` field. Place a continuous `#7B8B0F` border and a short serif phrase across the lower `30%` band (`y = 2867` to `4096 px`) using clean, unblended shapes.

### `monument/`

* **Historic Surface Projection (`7680 x 4320 px` reference):** Align elements with existing stone, brick, or structural lines rather than cutting across seams. Use flat `#7B8B0F` lines and low-glare brightness suited to textured surfaces and nighttime surroundings.

### `e-panel/`

* **E-Ink Display (`2560 x 1600 px`, 16:10):** Keep a `40 px` outer margin for the frame or bezel. Use a warm off-white surface, a thin `#285127` or dark border, and a short two-line serif quote centered inside without soft anti-aliasing blur.

### `pillar/`

* **Floor Kiosk (`1080 x 2340 px`, 9:19.5):** Keep the top and bottom `400 px` clear of key text. Center a narrow serif column (roughly 40 characters per line) between vertical `#7B8B0F` rules from `y = 400 px` to `1940 px` over a `#285127` background.

### `transit/`

* **Vertical Pylon (`2160 x 3840 px`, 9:16):** Keep the bottom `50%` (`y = 1920` to `3840 px`) as a calm `#285127` or dark field. Place a short serif phrase and simple, clean lines in the upper `50%` (`y = 0` to `1920 px`).

### `liturgy/`

* **Wide Stage Screen (`3840 x 1080 px`, 32:9):** Leave the left and center `75%` open as a calm `#285127` or dark backdrop. Place fine `#7B8B0F` lines and a short serif reference with generous padding in the lower-right `25%`.

---

## Rough Build Order

1. **Set the canvas and color base:** Start with `#285127` or warm off-white at the target pixel size.
2. **Mark off clear zones:** Block out edge buffers, menus, or glare-prone areas before placing content.
3. **Add text and simple lines:** Keep copy brief, readable, and spaced inside the open area.
4. **Check contrast and scale:** Confirm the text reads clearly at real viewing distance without visual clutter.
