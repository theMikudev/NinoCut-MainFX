---
name: mainfx-universe-color-mosaic-transition
description: mainfx-universe-color-mosaic-transition usage notes for the NinoCut MainFX suite.
---

# Color Mosaic Transition (Universe)

Use `com.themikudev.mainfx.universe_color_mosaic_transition` as a two-input Universe transition. Source is the outgoing clip A; the required image input `to` (`--effect-input to=<image>`) is the incoming clip B. Keyframe `mix` 0..100% (0 = pure source, 100 = pure `to`, both exact early-outs).

Key controls:
- `color_map` (enum, default "Custom"): Named colour map that overrides Highlights/Midtones/Shadows. Custom uses the three colour parameters directly. Chlorophyll, Sultry and Happy are the three documented example palettes, with clean-room colour values.
- `highlights` (color, default "#fff27a"): Brightest colour of the mosaic colour ramp (used when Color Map is Custom).
- `midtones` (color, default "#ff8a3d"): Midrange colour of the mosaic colour ramp (used when Color Map is Custom).
- `shadows` (color, default "#2a1b5e"): Darkest colour of the mosaic colour ramp (used when Color Map is Custom).
- `color_mix` (float, default 100): How much the colourised mosaic blends over the footage (default 100, research also compares 10). Weight = Color Mix/100 * sin(pi*progress). 0 disables the mosaic overlay.
- `evolution_speed` (float, default 100): How fast cell colours change during the transition (periodic phase = time * Evolution Speed * 0.04; research compares 25 and 250).
- `horizontal_scroll` (float, default 0): Scrolls the mosaic pattern horizontally at Horizontal Scroll * 0.6 px/s (research example 30).
- `vertical_scroll` (float, default 0): Scrolls the mosaic pattern vertically at Vertical Scroll * 0.6 px/s.
- `scale` (float, default 75): Zooms the mosaic pattern: cell height = max(8, 64 * Scale/100) px before Size-independent transforms (research compares 75 and 45).
- `aspect` (float, default 1): Width-to-height ratio of the mosaic cells: lower values give thinner, more vertical shapes, higher values give broad shapes.
- `skew` (float, default 0): Skews mosaic columns left/right (negative = left, positive = right; research shows -0.30).
- `glow_mix` (float, default 25): How much soft glow/halation overlays the mosaic edges and highlights onto the footage (research compares 10 and 95).

Presets: `slanted`, `harlequin_small`, `chlorophyll_soft`, `sultry_pulse`, `happy_pop`, `full`.

Hashed mosaic-cell wipe: each cell flips A->to at threshold 0.82*hash+0.18; animated palette colour (Custom/Chlorophyll/Sultry/Happy) is blended over finally by Color Mix * pow(sin(pi*progress), 0.75) and Blend Mode, with white tile edges and glow. Scale=64 px cell * Scale/100, Aspect scales width, Skew shears columns, Scroll moves the pattern, Evolution Speed animates cell colours, Seed drives all hashes.

Approximations: - **Fuel:** single shader pass, no loops, passes, buffers or extra texture taps beyond the incoming clip. Each pixel performs 4 nearest reads of `to` (RGBA), 3 hash lookups, 2 trig/exp evaluations and a handful of arithmetic; source A arrives through the implicit channels. Endpoints cost one nearest copy.

See README.md for the full parameter table and clean-room notes.
