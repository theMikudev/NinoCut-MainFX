---
name: mainfx-bcc-lens-distortion-wipe
description: mainfx-bcc-lens-distortion-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Lens Distortion Wipe

Clean-room remake of BCC Lens Distortion Wipe (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_lens_distortion_wipe`. Use it as a two-input transition: implicit `source` is the outgoing clip and required `--effect-input to=<image>` is the incoming/reveal clip. Output is `rgba8` at source dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **completion** - Transition Completion 0..100% (default 0); animate it from 0 to 100 to run the transition.
- **Lens Group:** `lens_center` [0.5, 0.5] (XY vector); `lens_radius` 100 (20..160 percent); `distortion` 70 (0..200 percent); `edge_softness` 12 (0..100 percent)
- **Drop Shadow Group:** `drop_shadow_on` false (true / false); `shadow_color` #000000 (color); `shadow_strength` 65 (0..100 percent); `shadow_direction` 135 (-360..360 degrees); `shadow_distance` 18 (0..300 pixels); `shadow_softness` 14 (0..150 pixels)
- **The Animation Tuning Group:** `ease_in` 0 (0..100 percent); `ease_out` 0 (0..100 percent)

## Presets

Six presets (`clean_reveal`, `soft_bubble`, `strong_glass`, `shadow_lens`, `shadow_long`, `full`) cover neutral, soft, strong magnification, floating shadow, long shadow and exact 100%.

## Clean-room notes

- The public documentation for BCC Lens Distortion Wipe lists only Drop Shadow On/Color/Strength/Direction/Distance/Softness and Ease In/Out (plus HUD View Ease Curve). It does not document a lens size/magnification parameter set or optical equations. `lens_center`, `lens_radius`, `distortion` and `edge_softness` are therefore explicit clean-room extensions needed to implement the documented "lens of changing size"; their defaults/ranges and all formulas are original.
- The lens is a 2D radial thin-lens approximation (center-symmetric magnification), not a 3D optical simulation. There is no chromatic aberration, inversion, barrel/pincushion mode or environment refraction.
- The incoming `to` layer is revealed fully inside the lens; there is no separate partial dissolve inside the lens. The drop shadow is cast only onto the outgoing source outside the lens.

## Fuel notes

Single pass, no render buffers, loops or taps. Active pixel work is constant: geometry/trig plus 4 nearest channel reads from `to` at refracted coordinates (and the implicit source pixel). Drop shadow adds one `hypot` and smoothstep when enabled and the pixel is outside the lens. Endpoints skip all lens/shadow math.

See README.md for the full behavior formulas, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_lens_distortion_wipe --effect-preset clean_reveal --effect-params '{"completion":50}' --effect-input to=shot2.png`.
