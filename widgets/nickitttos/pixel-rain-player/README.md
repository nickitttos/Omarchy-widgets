# 🎵 Pixel Rain Player

[![owl](https://img.shields.io/badge/OWL-23-2ea043)](#requirements) [![license](https://img.shields.io/badge/license-MIT-blue)](#license) [![category](https://img.shields.io/badge/category-media-ff4fd8)](#) [![type](https://img.shields.io/badge/type-widget-8957e5)](#what-it-is) [![needs-linux](https://img.shields.io/badge/needs%20Linux-no-brightgreen)](#requirements) [![notification-access](https://img.shields.io/badge/notification%20access-for%20media-00d4ff)](#requirements)

A **neon pixel-rain music player** widget for
[Oma Launcher / omalauncher](https://github.com/SimonSchubert/omalauncher), written in **OWL**.

The tile becomes a dark neon screen: **falling square pixels** in bright **blue `#00D4FF`**, **pink `#FF4FD8`** and **white `#FFFFFF`**, with scanline-free vignette, pixel frame, and a pixel equalizer. On top it shows what is **currently playing** on the phone and gives you **stylized pixel controls**. It does **not** record audio; it reads Android's media session.

*Pixel-rain live `Canvas`; no PNG preview file in this folder. `owl-check` can still render a temporary PNG to `~/.config/omalauncher/widgets/.preview/`.*

---

## What it is

- **Type:** `widget "pixel rain player" { }` — a home-screen **tile**, not a face.
- **File:** `widget.owl`.
- **OWL level:** `meta { owl: 23 }`. Needs `android.media` basics + `canSeek`/`speed`/`actions` + `media("seek",...)` + `media("action",...)` + `fps` + `hash` + `strings`. Current launcher is **owl 28**; older launchers refuse the file. `strings` needs **16**, `fps` **19**, `hash` **9**, `media("seek")`/`m.canSeek` **23**.
- **Default size:** `size: 4x3`; `minSize: 3x2`; `page: 1`; `order: 21`. For store installs `page`/`order` are ignored; `size` applies on first placement. Resize on home; layout lives in `~/.config/omalauncher/home/layout.toml`.
- **No Linux**, no `cmd`/`stream`, no `requires`, no packages. **No tokens, no personal data, no hard-coded location.** Works on any phone; `android.media` reads whatever app is playing.
- **Own text in `strings { en { ... } }`** (owl 16). Only names from `android.media` (track title, artist, album, app, package, action titles, speed) stay as they come. `meta.description` is English.
- **License:** **MIT** (`meta.license`, root `LICENSE`). No bundled third-party assets/fonts.

---

## Now-playing + track description

Reads `source m = android.media`:

```text
{ available, playing, title, artist, album, app, package,
  position, duration, art, canSeek, speed, actions }
```

`position`/`duration` are seconds. `art` goes in `Image { src: m.art }`. `speed` is playback speed (1 = normal). `actions` are the app's own notification buttons `{id, title}`, pressed with `media("action", a.id)`. Android only shares other apps' sessions with **notification access**; without it `available` is `false` and the widget shows **NOTIFICATION ACCESS NEEDED** + `media("open")`.

The widget shows **`trackTitle`** + **`trackDescription`** of the **currently playing track**:

- `trackTitle` = `m.title`
- `trackArtist` = `m.artist`
- `trackAlbum` = `m.album`
- `trackApp` = `m.app`
- `trackPackage` = `m.package`
- `trackSource` = `app · package`
- `trackDescription` = `artist · album · app · package`, empty fields dropped
- `trackActions` = `m.actions ?? []`, filtered to hide **like / dislike / unlike / favorite / thumbs / not interested / нравится / не нравится / лайк / дизлайк / избранное** rows

> **Important honesty note:** `android.media` has **no arbitrary `description` field**. The “track description” is assembled from real metadata (`title`, `artist`, `album`, `app`, `package`), not invented. Also, this widget **does not capture audio**; it reads the media session and can send controls.

Header states: `PLAYING`, `PAUSED`, `IDLE`. Source app line shows `m.app`, a pixel **equalizer** while `m.playing`, `m.speed` (`x1.5`, …). Album art `m.art`, or a **pixel-note** fallback. Nothing-playing and notification-access states included. **Seek** `m.position`/`m.duration`, `m.canSeek`.

---

## Stylized controls

A `Control` component = **neon pixel button**, not a plain glyph. `size`, `align`, `padding`, `background`, `border: 2`, `borderColor`, `radius`, `ripple: true`, `onTap`, `animate background`, `animate opacity`, `active`, `tint`, `big`, pixel corner brackets, pixel frame.

- **`previous`** → `media("previous")`, tint **blue**.
- **`toggle`** → `media("toggle")`, **big**, `active: playing`, `tint: neonWhite`, draws **pause** when `m.playing`, **play** otherwise, pixel disc.
- **`next`** → `media("next")`, tint **blue**.
- **`open`** → `media("open")`, tint **pink**, opens the player's own screen when provided else the app.
- **Seek** `Slider { value: pos; max: dur; onChange: media("seek", value) }` when `m.canSeek == true`, else `Progress`, neon `color`/`track`, `animate value`.
- **`ActionChip`** — stylized chip for each filtered `trackActions` item, `media("action", a.id)`. `m.speed` is shown; `media("speed", …)` is supported by OWL but not surfaced as a button.
- **Tile tap** → `media("open")`.

`media("toggle" | "play" | "pause" | "next" | "previous" | "open")`, `media("seek", seconds)`, `media("speed", x)`, `media("action", id)`. Apps that can't seek ignore seek; live streams `canSeek=false`. Apps that don't expose actions `m.actions=[]`. Action the app no longer shows does nothing.

---

## Pixel rain

`Canvas`, `rect` squares, `pix: 10`, dark `#050011`, `hash(c, seed)`, per-column `speed`, `period`, `start`, `tail`, `head`, `time`. Head white + stroke, tail blue/pink fading. Neon **vignette** `radial`, neon **border**, no faint pixel grid/scanlines for performance. `fps: modes.saver ? 12 : (m.playing == true ? 30 : 8)`. `source modes = android.modes`. No external font, no images from network (only optional `m.art` from the player).

---

## Performance

`owl-check` compiles, **exit 0**, no `runtime` warnings. Falling pixels + controls under **4000 drawing calls/frame**, tile under **500 nodes**. Removed expensive full-screen pixel grid + scanlines. `fps` low when idle/battery-saver. `Canvas` `time` only in rain/equalizer.

---

## Requirements

- **Oma Launcher / omalauncher**, **owl ≥ 23** (current 28).
- **No Linux**, no packages, no `requires`, no permissions beyond notification access for `android.media`. No secrets/tokens. No `cmd`. No network fetch of the widget itself; `m.art` comes from the player.
- **Android notification access** for `android.media`: without it `available=false`. `media(...)` opens that setting. The widget still renders pixel rain.
- No `screen`, no `persist`, no `secret`, no `http`, no `ws`, no `post`, no `run`, no `notify`.

---

## Install

**By hand:**

1. Copy [`widget.owl`](widget.owl) to `~/.config/omalauncher/widgets/` on the phone. Any name ending in `.owl`. Saved files appear within a second. For hand-install you can rename it `pixel-rain-player.owl`.
2. Start music in any app. Grant **notification access** when prompted / `media("open")`.
3. It appears as a **4×3** tile (`minSize 3×2`). Verify:

   ```sh
   owl-check ~/.config/omalauncher/widgets/pixel-rain-player.owl
   # → compiles, PNG preview (~/.config/omalauncher/widgets/.preview/...), exit 0
   ```

**From this repo (store layout):** this file is `widgets/nickitttos/pixel-rain-player/widget.owl`. A face would be `faces/…`, an app `apps/…`; this is a **widget**.

**Widget store / sharing:** long-press the tile → **share** → *create pull request with agent* / *open GitHub issue*, or share as link/QR. Store standard: `widgets/<github-username>/pixel-rain-player/widget.owl`, lowercase letters/digits/dashes; `meta` `description` 10–200 chars + `version` + `license` + `category` (`media`) + `owl`; no personal data; no PNG preview file required; `strings`; `size`; **raise `version`** for updates. `docs/sharing.md` in omalauncher.

---

## Publishing / updating

- `meta { owl: 23; description: "…"; version: "1.1"; license: "MIT"; category: "media" }`.
- Only `widget.owl`, `README.md`, (root `LICENSE`) inside; no PNG preview file. No extra files.
- `owl-check` first. No `runtime` warnings. `strings.en` complete.
- Higher `version` for updates.

---

## License

**MIT** — see repository `LICENSE`. `meta.license = "MIT"`. No bundled fonts or third-party assets. Media metadata/controls come from the playing app; Android `m.art` is shown, not bundled.
