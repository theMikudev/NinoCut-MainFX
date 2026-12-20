---
name: mainfx-universe-clock-wipe
description: mainfx-universe-clock-wipe usage notes for the NinoCut MainFX suite.
---

# Clock Wipe (Universe)

Use `com.themikudev.mainfx.universe_clock_wipe` as a two-input radial clock-hand transition. Source is outgoing clip A; the required image input `to` (`--effect-input to=<image>`) is incoming clip B. Keyframe `mix` 0..100% (0 = pure source, 100 = pure `to`, both exact early-outs).

Key controls:
- `start_angle` degrees clockwise from 12 o'clock (default 90 = 3 o'clock). `counter_clockwise` reverses the sweep.
- `edge_softness` 0..100% feathers the radial hand edges.
- `mirror` adds an opposing duplicate: `mirror_type` `Vertical` mirrors across the vertical center axis; `Flipped` rotates the duplicate 180 degrees.
- `animation`: Linear, Ease In, Ease Out, Ease In Out (internal easing applied to Mix; clean-room stand-in for the unpublished vendor timing presets).

Presets: `quarter_clockwise`, `half_soft_vertical`, `flipped_ccw_soft`, `ease_out_sweep`, `full`.

Approximations: angular softness mapping, easing curves, mirror construction and HiDPI-independent pixel pivot are clean-room choices. Single closed-form shader, one `to` tap per pixel, constant fuel.
