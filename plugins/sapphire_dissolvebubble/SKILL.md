---
name: mainfx-sapphire-dissolvebubble
description: mainfx-sapphire-dissolvebubble usage notes for the NinoCut MainFX suite.
---

# DissolveBubble

Use `com.themikudev.mainfx.sapphire_dissolvebubble` for a bubble-warp dissolve. Required input: `--effect-input to=<image>`.
- `progress` 0..1 with `slow_in`/`slow_out` (default 0.5/0.5) Hermite easing; `auto_trans=true` ramps by frame; `transition_dir` reverses. Exact 0/1 early-out to source/`to`.
- `frequency` (default 8), `frequency_rel_y` (1), `octaves` (1; effective cap 4), `seed` (0.23) shape the fbm bubble field. `amplitude` (1) and `rel_amp2` (-1) scale warp for source and `to` (sign flips direction). Warp is enveloped by sin(pi*progress).
- `wrap_x`/`wrap_y`: Reflect (default) | Tile | No (transparent outside).
- Presets: start, quarter, half_defaults, half_large_bubbles, half_tall, half_linear_timing, three_quarter, reverse_quarter, full.
- Limits: single pass, 8 nearest lookups/pixel, 2 fbm2 calls capped at 4 octaves; no adaptive filter, crop, opacity modes. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolvebubble --effect-preset half_defaults --effect-input to=shot2.png`.
