# Skyjo Score Counter

A **single-page web app** (`index.html`) to track **Skyjo** rounds: typed scores, optional **camera + OCR** to read a player’s 3×4 card grid, house rules for **who finished first**, and a **colorful** UI inspired by Skyjo card backs.

No build step or server required—open the file in a browser (or serve the folder locally).

---

## Quick start

1. Open `index.html` in a modern browser (Chrome, Safari, Firefox, Edge).
2. **Game setup:** choose player count (2–8), names, and **losing score** (default 100). Tap **Start game →**.
3. Each round: **End round & enter scores**, fill the modal, then **Confirm round**.
4. Optional: use **📷** next to a player to scan their grid; OCR fills that player’s round total.

**Network:** The page loads [Tesseract.js](https://github.com/naptha/tesseract.js) from a CDN (`cdn.jsdelivr.net`). The first OCR run downloads the English model; scanning works offline only if those assets are already cached.

---

## Game rules (implemented)

### Elimination & winner

- Each player accumulates **round scores** into a running **total**.
- A player is **eliminated** when their total **reaches or exceeds** the configured **loss limit** (e.g. 100).
- The **last player not eliminated** wins; a **winner banner** is shown when the game ends.

### “Who finished first?” (house rule)

When you confirm a round, you pick **who finished the round first** (among players still in that round).

- The app finds the **unique lowest** round score among active players (no tie for lowest).
- **If the first finisher is that unique lowest scorer:** their score is applied as entered (no penalty).
- **Otherwise** (they are not the sole lowest, or there is **no** unique lowest because of ties): **only the first finisher’s** round score is **doubled** (×2). Other players keep the values you typed.
- **Exception:** the first finisher’s score is **never** doubled if their entered round score is **negative** (e.g. −1 / −2 on purple cards).

Round history shows **`×2`** only in that player’s cell for rounds where the penalty applied.

### Alerts after confirming a round

- **Elimination:** if anyone crosses the loss limit this round, an **alert** lists who is out.
- **80% danger zone:** if a player who **stays in** crosses **80% of the loss limit** for the first time (was strictly below before, at or above after), an **alert** warns them. Eliminated players in the same round only get the elimination message, not the 80% one.

### Undo & new game

- **Undo last round** removes the last round’s scores (and associated first-finish / double flags) and steps the round counter back when appropriate.
- **New game** opens a **confirmation modal** (Cancel / **Leave & go to setup**) every time—whether the game finished or not—so you don’t leave the game screen by accident. Copy explains loss of in-progress scores vs. returning after a finished game.

---

## Photo scan & OCR

### Flow

1. From the round modal, **📷** opens the **Scan cards** modal for that player.
2. **Take / choose photo** loads an image; the app detects a **card grid** region, draws a **3×4 overlay**, and runs **per-cell OCR** (Tesseract, English digits).
3. Detected values appear in the chip grid and on the overlay; **Use this score** writes the **sum** into that player’s round field.

### Preview tools

| Control | Purpose |
|--------|---------|
| **Pan** | Drag on the preview stage (image moves under a fixed overlay). |
| **Zoom** | Slider, +/- buttons, or mouse wheel. |
| **Reset view** | Pan + zoom back to default. |
| **−90° / +90°** | Rotate the photo in 90° steps; the **original** image is cached so quality doesn’t stack. After rotation, **OCR runs again** on the new orientation. |
| **Adjust each cell** | Drag a cell to move it, drag the **corner grip** to resize (when the grid doesn’t match the photo). |
| **Snap to cards** | Re-runs **auto-align**: each slot tightens to **card-like pixels** inside that cell. |
| **Reset cells** | Restores the uniform 3×4 layout for manual frames. |

On first load after a photo, cells **auto-snap** to detected cards when possible; manual edits still apply.

### OCR details (high level)

- **Color hints:** each cell is classified (purple / blue / green / yellow / red) from pixels; where it helps, only **legal Skyjo values** for that color are accepted from OCR.
- **Fallbacks:** looser parsing and **consensus across variants** help when color is wrong; extra **PSM** pass on a preprocessed crop helps single digits.
- **Re-scan:** after pan/zoom or cell layout changes (debounced ~1s), cells can be **re-OCR’d** from the current on-screen frames.
- **Rotation** uses a **master canvas cache** of the upload; display and OCR stay aligned.

OCR is **heuristic**—poor light, glare, or a messy table can still misread. Use **Adjust each cell**, **Snap to cards**, rotation, or **tap a chip** to fix values.

---

## UI & design

- **Theme:** deep purple / indigo base with **Skyjo-like** accents (cyan, green, yellow, pink, violet) in gradients, buttons, and backgrounds.
- **Glass-style** panels, **rainbow-tinted** progress bar for OCR, and **brighter** slot tints matching card families.
- Layout is **responsive** (e.g. two-column name inputs on wider screens).

---

## Project layout

```
skyjo-score-counter/
├── index.html    # Entire app: HTML, CSS, and JavaScript
└── README.md     # This file
```

There are no other source files or dependencies to install.

---

## Browser support

Uses **canvas**, **async/await**, **FileReader / blob URLs**, **ResizeObserver**, and **pointer events**. Use an up-to-date mobile or desktop browser.

---

## Tips

- For scans: **even lighting**, **fill the frame** with the grid, and use **rotation** so rows read horizontally if needed.
- If the app blocks mixed content, open `index.html` via **`file://`** or a **local static server** (e.g. `npx serve .`) so the Tesseract CDN can load.
- **Round total** in the scan modal is the sum of all 12 cells; you can confirm with missing cells after a warning.

---

## License

Use and modify for personal or group play as you like. Skyjo is a trademark of its rights holders; this project is an independent score helper, not affiliated with the official game.
