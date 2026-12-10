# TYPE WEAVE — The Woven Glyph Field

A pointer-driven field of thousands of glyphs rippling in a wave, with DENISE BEST woven bright in the middle. No backend, no build step, no dependencies.

**Live app:** https://aigobuild.github.io/TypeWeave/

![Type Weave — DENISE BEST woven in the glyph field](screenshot.png)

## What this is

A full-screen canvas of monospace glyphs breathing in a travelling wave. Move your pointer and the field parts around a lens — glyphs magnify, rotate, and brighten near you. Hold the pointer down and the field pulls inward. Translucent clears leave motion trails, so every gesture smears and settles like silk.

Woven into the center, bright against the dim field, is **DENISE BEST** — big block letters formed by the glyphs themselves, cycling through the letters of the name. The corners carry the rest of the words:

| Corner | Words |
|---|---|
| Top left | AGGIE PRIDE |
| Top right | NEW JERSEY · JULY 7 |
| Bottom left | BOSS LADY · SWING 5 SWING |
| Bottom right | JULY 7 · cell count |

## Try it

- Move slowly through the field and watch it part around your cursor
- **Hold** to pull the glyphs inward, then release and watch them settle
- Resize the window — the name re-weaves itself to the new size

## What is real and what is not

**Real:** the wave, the pointer lens (push, magnify, rotate), the hold-to-pull gravity, motion trails, the woven center name, and the corner words — all drawn live on canvas, responsive to any window size.

**Simulated:** nothing is simulated — there is no data behind it. The glyphs are decorative characters cycling through numbers, letters, and symbols.

**Not connected:** no accounts, no tracking, no backend. GitHub Pages serves static files only.

## Run locally

No build step. Clone and open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Built with

Plain HTML, CSS, and JavaScript in a single file. No frameworks, no bundler, no package install. The field is drawn on a canvas at runtime — about two thousand glyph cells, one wave function, and a text mask that decides which cells spell the name.

---

Built by **AIGOBUILD**, with you.
