---
name: mainfx-bcc-twister
description: mainfx-bcc-twister usage notes for the NinoCut MainFX suite.
---

# BCC Twister

Use `com.themikudev.mainfx.bcc_twister` for a clean-room BCC Twister transition: a tight twisting corkscrew rotates slices around a Vertical or Horizontal axis through Center, showing source on the front face and `to` on the reverse side and in edge gaps. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass all work).
- Twist: `axis` Vertical | Horizontal (Vertical), `twist` -720..720 deg (360; extra flips toward the axis edges at the midpoint), `in_plane_twist` -360..360 deg (90; spiral shear around Center), `center` vec2 [0.5, 0.5], `shading` 0..100 (45; edge-on darkening and sheen).
- The Drop Shadow Group: `drop_shadow_on` (true), `shadow_color` (#000000), `shadow_strength` 0..100 (60), `shadow_direction` -180..180 deg (135), `shadow_distance` 0..100 px (18), `shadow_softness` 0..100 px (10; bounded 5-tap coverage average).
- Animation Tuning Group: `ease_in`, `ease_out` 0..100 (default 20 each).

## Presets
`half_twist`, `tight_corkscrew`, `horizontal_roll`, `soft_shadow`, `flat_graphic`, `three_quarter`, `full`.

## Notes
- Single shader, no passes; nearest sampling; one card texel per pixel plus 5 coverage taps only on partial coverage with shadows on. Constant bounded fuel inside the host budget.
- Clean-room approximations: slice-rotation + pre-mirrored back face, axis menu, Twist/In-Plane Twist/Shading/shadow math and all numeric defaults are MainFX choices; View Ease Curve and shared host controls omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_twister --effect-preset tight_corkscrew --effect-input to=shot2.png`.
