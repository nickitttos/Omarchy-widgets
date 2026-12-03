# 🟢 matrix — full-screen Matrix digital rain

[![owl](https://img.shields.io/badge/OWL-19-2ea043)]() [![license](https://img.shields.io/badge/license-MIT-blue)]() [![category](https://img.shields.io/badge/category-fun-orange)]() [![no-linux](https://img.shields.io/badge/needs%20Linux-no-brightgreen)]()

A full-screen **face** for [Oma Launcher / omalauncher](https://github.com/SimonSchubert/omalauncher):
the whole home page becomes **Matrix digital rain**. Half-width katakana (plus a few Latin digits and
symbols) fall down every column in two depths — the leading cell of each stream is **brightest and
slightly larger**, its **tail fades into darkness**, glyphs flicker and change as they fall — and a
**vignette** sinks the rain into dark at the edges. No status bar, no padding, no tiles in the way.

![Matrix digital rain preview](preview.png)

*Preview rendered by `owl-check` with live data on a 1080×2340 screen, in the current theme.*

---

## What it is

- **Type:** `face "matrix" { }` (a whole home page, sits **left of page 1**; not a widget tile; no `size`).
- **OWL level:** `meta { owl: 19 }`. `fps:` on a face needs **19**; `face` 10, `edge` 14, `hash` 9.
  The current launcher is owl **28**; older launchers refuse with “update the launcher”. (The widget
  store's `owl.txt` lists accepted levels; 19 is the lowest that works.)
- **No Linux needed, no packages, no data sources.** No `cmd`/`stream`, no `requires`, nothing read
  from your phone, no tokens, no personal data, no hard-coded location. Works on **any phone**.
- **No interaction:** no tap handlers, no state, no triggers. Pure `time` animation at `fps: 20`
  (the rain moves at most 16 rows/second, so every step is shown).
- **Theme-aware.** Colors come from your Omarchy theme: `green`, `foreground`, `mix(...)`, and a
  `#000000` shadow. Not hard-coded `#00ff00`.
- **Full screen:** `statusBar: false`, `edge: true`, `padding: 0`; the page runs under the status bar
  and navigation bar; layout adapts to `tileWidth`/`tileHeight` (with `??` fallbacks) including
  foldables and landscape.
- **One external fetch:** the **JetBrains Mono** font (**SIL OFL 1.1**), downloaded from Google
  Fonts at `https://raw.githubusercontent.com/google/fonts/main/ofl/jetbrainsmono/JetBrainsMono%5Bwght%5D.ttf`.
  Until it loads (or if offline) the launcher's own font is shown. JetBrains Mono covers the Latin
  digits/symbols; **half-width katakana** rely on Android's per-glyph fallback to a system font.
  (JetBrains Mono itself does not contain U+FF61–U+FF9F.) Drop `font: mono` to draw entirely in the
  launcher's font. The store lists this as `font GET https://…`.

## Performance

About **400 drawing calls per frame** (`Canvas` `text`, one per glyph; `k == 0` heads draw twice for
a “glow”). `fps: 20`. On slower devices the launcher **automatically animates at half rate** when a
frame takes over 4 ms — it reports `drawing takes … ms per frame; animating at half rate`. This is an
informational note, not an error (and makes `owl-check` exit `1` while `result` is still `ok`).

## Install

### From this repo (hand-install)

1. Copy [`matrix.owl`](../../../matrix.owl) (or `faces/nickitttos/matrix/face.owl`) to
   `~/.config/omalauncher/widgets/` on the phone — any name ending in `.owl`.
2. It appears on home, **left of page 1**. (Saved files show up within a second.)
3. Verify on device: `owl-check ~/.config/omalauncher/widgets/matrix.owl`
   → `compiles`, a PNG preview, and `result ok`.

### From the widget store (omarchy-widgets)

Long-press empty space on home → **store** → search `matrix`, or install `nickitttos/matrix`.
No Linux install, no packages, no permissions beyond downloading the font.

### Publishing / updating

Store standard ([omarchy-widgets](https://github.com/SimonSchubert/omarchy-widgets),
`docs/sharing.md`): a **face** lives at `faces/<your-github-username>/matrix/face.owl`, lowercase
letters/digits/dashes, one folder, only `face.owl`, `page-N.owl`, `preview.png`, `README.md`,
`previews/<theme>.webp`, `screens.txt`, `screens/…` inside. `meta` needs `description` (10–200
chars), `version`, `license`, `category` (`fun`), plus `owl`. No personal data. `preview.png`
< 300 KB. Faces using theme colors should also ship per-theme `previews/<theme>.webp` (≤100 KB),
made by `scripts/store-previews.sh` from a **debug** launcher build on an Android emulator
(`adb root`). Open a PR; CI runs `java -jar tools/owl.jar review . faces/<you>/matrix/face.owl`.
**Raise `version`** for updates. On the phone: long-press the face → **share** →
*create pull request with agent* / *open GitHub issue*.

## License

**MIT** (see `meta.license`). The referenced **JetBrains Mono** font is **SIL OFL 1.1**.
