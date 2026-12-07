# ✨ Animated ASCII Portrait

Turn any photo into a **living, glowing ASCII portrait** rendered on an HTML5 `<canvas>` — complete with breathing motion, blinking eyes that track your cursor, wind-blown hair strands, interactive ripples, and a cinematic decoding reveal.

Built with **plain HTML, CSS, and vanilla JavaScript** — zero dependencies, no build step, no server required, and **100% local privacy** (your photo never leaves your computer).

---

## Features

- **Cinematic Full-Window Scene** — Fades in from black with a camera pull-back, feathered edges blending into a drifting ASCII backdrop, volumetric light beam, vignette, film grain, and soft glow.
- **Decoding Reveal** — Characters scramble and settle smoothly from the face outward on load.
- **Breathing & Sway** — Subtle natural motion across the lower body and shoulders.
- **Wind-Blown Hair & Flyaways** — Selected hair strands and fine background flyaways sway in a configurable wind direction.
- **Blinking & Eye Tracking** — Natural blinking plus pupils that follow your cursor in real time.
- **Interactive Physics** — Cursor spotlight, gentle hover ripples, and expanding click/tap ripples.
- **Dark & Paper Themes** — Switch between glowing color-on-black (`dark`) and color-ink-on-white (`paper`), persisted in `localStorage`.
- **Accessibility Friendly** — Respects `prefers-reduced-motion`.
- **PNG Export** — Capture and download the current canvas frame at full device resolution.

---

## Quick Start (30 Seconds)

1. Clone or download this repository:
   ```bash
   git clone https://github.com/Kushalraj123/animated-ASCII-portrait.git
   cd animated-ASCII-portrait
   ```
2. Open **`index.html`** directly in Chrome, Edge, Firefox, or Safari.
3. Click **Choose a photo** (or drag and drop an image onto the page).
4. Press **`C`**, then click:
   1. The center of the eye on the **left** of the screen
   2. The center of the eye on the **right** of the screen
   3. The **bottom of the chin**

Blinking and cursor eye-tracking will turn on immediately.

---

## Make Your Portrait Permanent

Because browsers block reading pixel data from local image files via `file://`, this project includes a tiny zero-dependency Node.js helper script that embeds your photo into a local script file (`my-portrait.js`).

1. Copy your photo into the project folder (e.g., `my-photo.jpg`).
2. Run the embed script with [Node.js](https://nodejs.org):
   ```bash
   node tools/embed-photo.js my-photo.jpg
   ```
   This generates **`my-portrait.js`** containing your base64-encoded photo and current settings.
3. Open `index.html`, press **`C`**, and calibrate your eyes and chin. The generated `eyes` and `face` settings are displayed on screen and copied to your clipboard.
4. Paste those `eyes` and `face` values into the top of `my-portrait.js`, save, and reload `index.html`.

> **Privacy Note:** Before committing or pushing changes to a public repository, make sure you do **not** commit `my-portrait.js` or personal photo files (add them to a `.gitignore` file if you keep them in this folder).

---

## Controls

| Input | Action |
|---|---|
| **Move mouse** | Eyes follow cursor; soft spotlight and ripples trail pointer |
| **Click / tap** | Send a ripple across the portrait |
| **Drop an image** | Load a new photo immediately |
| **`C`** | Enter calibration mode (click left eye, right eye, chin) |
| **`Esc`** | Cancel calibration mode |
| **`D`** | Toggle debug overlay (shows photo + green calibration guides) |
| **`T`** | Toggle between **dark** and **paper** themes |
| **`S`** | Save the current frame as `animated-ascii-portrait.png` |
| **`R`** | Replay the opening reveal animation |

---

## Customization

### Portrait Settings (`my-portrait.js` / `portrait.js`)

All coordinates are normalized fractions of the image dimensions (`x`: `0` left → `1` right, `y`: `0` top → `1` bottom). Press **`D`** at any time to preview these regions as green overlays.

| Setting | Purpose | Example |
|---|---|---|
| `eyes` | Eye centers and dimensions for blinking & gaze | Generated via `C` |
| `face` | Face oval; dark regions outside are animated as hair | Generated via `C` |
| `wind` | Wind direction vector (`x: 1` right, `x: -1` left, `y: -0.2` slightly up) | `{ x: 1, y: -0.2 }` |
| `body` | Polygons for dark clothing so it breathes instead of blowing like hair | `[[[0.05,0.88],[0.2,0.87],[0.25,1],[0.05,1]]]` |
| `hand` | Polygon outline for a visible hand | `[[0.23,0.55],[0.28,0.45],...]` |
| `fingers` | Polylines from knuckle to fingertip for finger highlights | `[[[0.23,0.55],[0.26,0.49],[0.29,0.46]]]` |

### Visual Constants (`animated-ascii.js`)

| Constant | Default | Effect |
|---|---|---|
| `CHAR_SIZE` | `9.5` | Character height in px (smaller = finer detail, larger = chunkier) |
| `RAMP` | `"  .:-~=+*?!7%8@0"` | ASCII brightness ramp from lightest to densest |
| `REVEAL_SECONDS` | `3.4` | Duration of the opening decoding reveal |

### Tips for Best Results

- **Background:** Plain light/white backdrops or transparent PNG cutouts work best (backgrounds are removed automatically while preserving fine flyaway hairs).
- **Lighting:** Evenly lit face with clear contrast against hair.
- **Framing:** Head-and-shoulders composition, face roughly in the upper middle.
- **Resolution:** Around `700–1200 px` wide is ideal for fast loading and small `my-portrait.js` size.

---

## Project Structure

```text
animated-ASCII-portrait/
├── index.html            # Entry page, canvas, and welcome/picker UI
├── style.css             # Fullscreen canvas layout, welcome overlay, and toast styles
├── animated-ascii.js     # ASCII renderer, animation engine, physics, and controls
├── portrait.js           # Default calibration settings (no photo embedded)
├── tools/
│   └── embed-photo.js    # Node.js helper to embed a local photo into my-portrait.js
├── LICENSE               # MIT License
└── README.md             # Project documentation
```

---

## How It Works

1. **Sampling:** The image is drawn onto an offscreen canvas at one pixel per ASCII character cell.
2. **Character Mapping:** Each cell's brightness (with local contrast enhancement) maps onto `  .:-~=+*?!7%8@0`, preserving the original pixel color and layering a blurred pass for a soft glow.
3. **Background Removal & Feathering:** Transparent pixels or edge-connected light backgrounds are stripped out, and outer edges feather smoothly into the drifting ASCII backdrop.
4. **Per-Frame Animation:** On each animation frame, characters receive subtle displacement offsets for breathing, wind-driven hair strands, cursor interaction, and click ripples, while eye cells swap dynamically for blinking and gaze tracking.

---

## Sharing & Deployment

- **Private Sharing:** Zip the folder (including `my-portrait.js`) and send it — the recipient only needs to open `index.html`.
- **GitHub Pages:** Push your repo to GitHub and enable **Settings → Pages** from the `main` branch. Only include `my-portrait.js` if you want that portrait publicly visible.

---

## Credits

- Original project inspired by [@aiwithaarzoo/animated-ASCII-portrait](https://github.com/aiwithaarzoo/animated-ASCII-portrait).

## License

Released under the [MIT License](LICENSE).
