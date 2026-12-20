---
name: mainfx-sapphire-dissolvedistort
description: mainfx-sapphire-dissolvedistort usage notes for the NinoCut MainFX suite.
---

# DissolveDistort

Use `com.themikudev.mainfx.sapphire_dissolvedistort` for a gradient-warp dissolve. Required input: `--effect-input to=<image>`.
- `progress` 0..1 with `slow_in`/`slow_out` (default 0.2/0.2) Hermite easing; `auto_trans=true` ramps by frame; `transition_dir` reverses. Exact 0/1 early-out to source/`to`.
- `amplitude` (1), `rel_amp_from` (1), `rel_amp_to` (-1) scale warps: source follows the gradient of `to`, `to` follows the gradient of source. `smoothness` (0.25; bigger = larger-scale smoother warp), `rotate_warp_dir` (0 deg; 90 twists similar-brightness areas). `wrap_x`/`wrap_y`: Reflect (default) | Tile | No (transparent outside).
- Presets: start, quarter, half_defaults, half_swirl, half_large_scale, half_same_dir, three_quarter, reverse_quarter, full.
- Limits: single pass, <=16 nearest lookups/pixel (green-channel gradient probes), sin(pi*p) warp envelope, offsets clamped to 30% of min frame dimension; no opacity modes, adaptive filter, or crop. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolvedistort --effect-preset half_swirl --effect-input to=shot2.png`.
