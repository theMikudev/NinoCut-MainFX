---
name: mainfx-universe-picture-in-picture
description: mainfx-universe-picture-in-picture usage notes for the NinoCut MainFX suite.
---

# Picture in Picture

Clean-room remake of Universe Picture in Picture (`com.themikudev.mainfx.universe_picture_in_picture`, catalog `fx-rg-universe-picture-in-picture`): composites an inset picture with position, scale, 3D rotation, a white-framed border (Outside/Centered/Inside) and an analytic drop shadow over the base source.

## Inputs

- Optional `picture` image input: `--effect-input picture=inset.png`. When omitted, the source is used as both base and inset.

## Controls and defaults

- `position`: vec2, default [0.2, 0.2] (normalized base-frame center).
- `scale_x` (30%, 1..1000), `scale_proportional` (on), `scale_y` (30%, used when proportional is off).
- `rotate_x` / `rotate_y`: -75..75 degrees, default 0 (3D tilt with 1200 px perspective approximation). `rotate_z`: -180..180, default 0.
- `border_type`: Outside (default) / Centered / Inside; `border_color` #ffffff; `border_width` 8 px; `border_opacity` 100%.
- Drop Shadow: `shadow_direction` 135 deg (0 right, 90 down), `shadow_color` #000000, `shadow_scale` 100%, `shadow_softness` 18 px, `shadow_offset` 10 px, `shadow_opacity` 60%.

## Presets

- `upper_left`, `upper_right`, `lower_left`, `lower_right` - 30% white-bordered bug in each corner.
- `top_banner` - wide 46% x 24% top strip, 6 px border.
- `centered_inset` - 46% centered with inside 10 px border.
- `lower_third` - 60% x 22% lower-third strip, centered 8 px border.
- `tilted_card` - rotated 3D card with 14 px border and deep shadow.

## Tips

- Apply to the base layer; pass the inset clip through the optional `picture` input. Without an input, the same frame is shown inset (useful for previewing placement).
- Animate `position`, `scale_x` or `rotate_z` for sliding/scaling bugs; animate `shadow_offset` or `shadow_opacity` for lift effects.
- Clean-room notes: 3D tilt is an approximate inverse-Euler projection clamped to +/-75 degrees for X/Y; the shadow is an analytic box SDF (not a blurred texture); border widths are pixels and border is drawn last for all three types.
- Fuel: single direct shader, no passes/loops; one analytic shadow SDF, at most 4 bilinear inset taps inside the frame, early-outs for zero border and outside-inset pixels.
