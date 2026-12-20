---
name: mainfx-sapphire-dissolvediffuse
description: mainfx-sapphire-dissolvediffuse usage notes for the NinoCut MainFX suite.
---

# DissolveDiffuse

Use `com.themikudev.mainfx.sapphire_dissolvediffuse` for a pixel-scramble diffusion dissolve. Required input: `--effect-input to=<image>`.
- `progress` 0..1; `auto_trans=true` ramps by frame; `transition_dir` reverses. Exact 0/1 early-out to source/`to`.
- `max_amount` default 0.2 (0..1; cell size = max_amount * 25% of min frame dimension, offsets up to +/- one cell). `rel_amount` default [1,1] (X/Y components clamped 0..4) stretches diffusion horizontally/vertically. `wrap_x`/`wrap_y`: Reflect (default) | Tile | No (transparent outside).
- Source scrambles with strength `p` (diffuses out); `to` scrambles with strength `1-p` (diffuses into position). Appearance scales with image resolution.
- Presets: start, quarter, half_defaults, half_large, half_wide, half_tall, half_tile, three_quarter, reverse_half, full.
- Limits: single pass, 8 nearest lookups/pixel, hashed cell scrambling (no true diffusion kernel), crop and host UI widgets omitted. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolvediffuse --effect-preset half_defaults --effect-input to=shot2.png`.
