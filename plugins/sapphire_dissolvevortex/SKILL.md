---
name: mainfx-sapphire-dissolvevortex
description: mainfx-sapphire-dissolvevortex usage notes for the NinoCut MainFX suite.
---

# DissolveVortex

Use `com.themikudev.mainfx.sapphire_dissolvevortex` for a vortex-based dissolve transition. Required input: `--effect-input to=<image>` (source = outgoing first clip, `to` = incoming second clip).

- `progress` 0..1 (Sapphire Dissolve Percent range). `transition_dir` "Dissolve Off to Bg" (default) or "Dissolve On from Bg"; `auto_trans=true` ramps by `frame/(duration_frames-1)`.
- `slow_in`/`slow_out` default 0.5 (cubic Hermite ease). Exact effective progress 0/1 returns raw source/to.
- Warp: `center` [0,0] (offset as fraction of W/H), `vortex_amount` default 72 degrees (+/-1440), `rel_amount2` default -1 (-16..16; positive unwinds to from the opposite direction), `rotate_amount` default 0 degrees (+/-1440), `inner_radius` default 0.04 (0..8). Source twist ramps in with p; `to` unwinds with `(1-p)*rel_amount2`.
- Sampling: `wrap_x`/`wrap_y` No|Tile|Reflect (default Reflect), nearest only; `filter` is a parity no-op. `opacity` All Opaque|Normal|As Premult (default Normal).
- Presets: start, quarter_twist, half_defaults, half_strong_vortex, half_calm_center, half_opposite_unwind, half_added_rotation, reverse_quarter, three_quarter, full.
- Limits/fuel: single shader, no loops/passes/buffers/state; two nearest lookups per channel per pixel (source and `to`, 8 channel reads/pixel) and compact radial vortex math. Clean-room radial vortex approximation; no crop/mask/motion-blur/adaptive filter. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolvevortex --effect-preset half_defaults --effect-input to=shot2.png`.
