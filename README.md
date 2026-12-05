# Omarchy-widgets

A personal collection of widgets, apps and faces for
[Oma Launcher / omalauncher](https://github.com/SimonSchubert/omalauncher) — widgets written in
**OWL**, a small declarative language in the spirit of QML.

---

## 🟢 matrix — full-screen Matrix digital rain

[![owl](https://img.shields.io/badge/OWL-19-2ea043)](#) [![license](https://img.shields.io/badge/license-MIT-blue)](#license) [![category](https://img.shields.io/badge/category-fun-orange)](#) [![needs-linux](https://img.shields.io/badge/needs%20Linux-no-brightgreen)](#requirements) [![type](https://img.shields.io/badge/type-face-8957e5)](#what-it-is)

Turn the whole home page into **Matrix digital rain**. Half-width katakana (plus a few Latin digits
and symbols) fall down every column in **two depths of green code**; the leading cell of each stream
is **brightest and slightly larger**, its **tail fades into darkness**, glyphs flicker and keep
changing as they fall, and a **vignette sinks the rain into dark at the edges**. No status bar, no
padding, no tiles in the way — just full-screen code.

![Matrix digital rain preview](preview.png)

*Preview rendered by `owl-check` with live data on a 1080×2340 screen, in the current theme.*

### What it is

- **Type:** `face "matrix" { }` — a whole home page (a *face*), sitting **left of page 1**. Not a
  widget tile; it takes no `size`/`minSize`.
- **OWL level:** `meta { owl: 19 }`. `fps:` on a face needs **owl 19**; `face` needs 10, `edge` 14,
  `hash` 9. The current launcher is **owl 28**; older launchers refuse the file with
  “update the launcher”. 19 is the lowest that works.
- **Full screen:** `statusBar: false`, `edge: true`, `padding: 0`. The page runs under the status
  bar and navigation bar; layout adapts to `tileWidth` / `tileHeight` (with `??` fallbacks),
  including **foldables and landscape**. Content is drawn edge-to-edge.
- **Theme-aware.** Colors come from your Omarchy theme — `green`, `foreground`, `mix(...)`, plus a
  `#000000` shadow — not hard-coded `#00ff00`. It recolors automatically when you change theme.
- **No interaction:** no tap handlers, no `state`, no triggers. Pure `time` animation at `fps: 20`
  (the rain moves at most 16 rows/second, so every step is shown; on slower devices the launcher
  automatically animates at half rate).
- **Half-width katakana** ｱｲｳｴｵ… rely on Android's per-glyph fallback to a system font; Latin
  digits and symbols come from JetBrains Mono.

### The rain

- **Columns:** one per `colW` (18 dp); ~85% of columns get a stream; per-column `speed`, `tail`
  length, `period` and `start` are derived from `hash(c, seed)` so they are stable yet varied.
- **Tail:** `tail` cells (7–18); head drawn twice for a “glow”; tail alpha `(1 - k/tail) * 0.85`;
  head hot, `mix(foreground, green, 0.2)`, over a faint larger `alpha(green, 0.25)`.
- **Glyphs:** `hash(d.c, r) * 997 + time * flicker`, mod the glyph count, re-rolled every frame;
  `sub(glyphs, g, g + 1)`. Glyph set: `ｱｲｳｴｵ…｜`, `012345789`, `Z : . = * + - < > ¦ |`.
- **Vignette:** `rect(0,0,width,height, fill: radial(width/2, height*0.42, max(width,height)*0.75,
  [alpha(#000000,0), alpha(#000000,0), alpha(#000000,0.7)]))`.
- **Drawing budget:** ~400 `Canvas` `text` calls per frame (one per glyph, heads twice), well under
  the 4000-drawing-call limit. Worked-out column data is computed once, not per frame.

### Requirements

- **Oma Launcher / omalauncher** with **owl ≥ 19** (current: 28).
- **No Linux** needed and **no packages** to install; no `cmd`/`stream`, no `requires`, **no `cmd`
  sources**, no tokens, no permissions beyond downloading a font.
- **No personal data**, no hard-coded location, nothing read from your phone.
- **Network (optional):** one external fetch — the **JetBrains Mono** font (**SIL OFL 1.1**),
  downloaded from Google Fonts at
  `https://raw.githubusercontent.com/google/fonts/main/ofl/jetbrainsmono/JetBrainsMono%5Bwght%5D.ttf`.
  Until it loads — or if you're offline — the launcher's own font is shown. JetBrains Mono itself
  does **not** contain half-width katakana (U+FF61–U+FF9F); Android falls back per glyph. Drop
  `font: mono` to draw entirely in the launcher's font.

### Install

**By hand (hand-install from this repo):**

1. Copy [`matrix.owl`](matrix.owl) — or, for the widget-store layout,
   [`faces/nickitttos/matrix/face.owl`](faces/nickitttos/matrix/face.owl) — to
   `~/.config/omalauncher/widgets/` on the phone. Any name ending in `.owl` works.
   (Saved files show up on home within a second.)
2. It appears **left of page 1**. It's a *face*, not a tile; no placement config needed.
3. Verify on device:

   ```sh
   owl-check ~/.config/omalauncher/widgets/matrix.owl
   # → compiles, a PNG preview (~/.config/omalauncher/widgets/.preview/matrix.owl.png), result ok
   ```

**From the widget store** (when published): long-press empty space on home → **store** → search
`matrix`, or install `nickitttos/matrix`. No Linux install, no packages, no extra permissions
beyond downloading the font.

**Share / pass on without the store:** long-press the face → **share** → *create pull request with
agent* / *open GitHub issue*, or share as a link/QR (`owl1.…`, or `dpaste.…` for bigger files).

### Publishing / updating (widget store standard)

Store standard ([omarchy-widgets](https://github.com/SimonSchubert/omarchy-widgets),
`docs/sharing.md`):

- **A face** lives at `faces/<your-github-username>/matrix/face.owl`; lowercase letters, digits,
  dashes; one folder; only `face.owl`, `page-N.owl`, `preview.png`, `README.md`,
  `previews/<theme>.webp`, `screens.txt`, `screens/…` inside. (Multi-page faces add `page-2.owl`,
  `page-3.owl`, …; `matrix` is single-page.)
- **`meta`** needs a `description` (**10–200 chars** — here `"Full-screen Matrix digital rain"`),
  a `version`, a `license`, ideally a `category` (`fun`), plus `owl`. No personal data; every
  package in `requires` (none); values in commands passed through `sh()` (no commands).
- **`preview.png`** next to the file; the one `owl-check` points to will do; **< 300 KB**. Faces
  using theme colors should also ship per-theme `previews/<theme>.webp` (≤100 KB, made by
  `scripts/store-previews.sh` from a debug launcher build).
- **Raise `version`** for updates. A file ≤ 1 MB. CI runs
  `java -jar tools/owl.jar review . faces/<you>/matrix/face.owl`.

This repo is laid out both ways: `matrix.owl` + `preview.png` at the root, and the store-compatible
`faces/nickitttos/matrix/face.owl` + `preview.png` + `README.md`.

### Performance

Pure `Canvas`; ~**400 drawing calls per frame**; `fps: 20`. On slower devices the launcher
**automatically animates at half rate** when a frame takes over 4 ms — it reports
`drawing takes … ms per frame; animating at half rate`. This is informational, not an error. A view
over **4000** drawing calls or **1000** nodes would be trimmed; `matrix` stays well under.

---

## License

**MIT** — see [`LICENSE`](LICENSE) and `meta.license`. The referenced **JetBrains Mono** font is
**SIL OFL 1.1** (not bundled here; downloaded at runtime).

---

## 🎵 Pixel Rain Player

**`widgets/nickitttos/pixel-rain-player/widget.owl`** — a neon **pixel-rain** music player tile:
falling blue/pink/white pixels, full track description of what's currently playing (`android.media`:
title/artist/album/app/package, progress, `canSeek`, `speed`, `art`, `actions`), styled pixel controls
(`previous`, `toggle`, `next`, `open`, `media("seek",...)`, `media("action",...)`), `size: 4x3`,
`minSize: 3x2`, `meta { owl: 23; category: "media"; license: "MIT"; version: "1.1" }`, `strings`,
no Linux, no `requires`, no personal data; needs **notification access** for `android.media`.
No PNG preview file in `widgets/nickitttos/pixel-rain-player/`. See
[`widgets/nickitttos/pixel-rain-player/README.md`](widgets/nickitttos/pixel-rain-player/README.md).
