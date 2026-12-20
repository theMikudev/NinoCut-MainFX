---
name: mainfx-universe-shape-wipe
description: mainfx-universe-shape-wipe usage notes for the NinoCut MainFX suite.
---

# Shape Wipe (Universe)

Use `com.themikudev.mainfx.universe_shape_wipe` as a two-input shape-growing transition. Source is outgoing clip A; the required image input `to` (`--effect-input to=<image>`) is incoming clip B. Keyframe `mix` 0..100% (0 = pure source, 100 = pure `to`, both exact early-outs); Mix also drives shape size from nothing to full-frame coverage.

Key controls:
- `shape`: Star, Circle, Square, Rectangle. Shape options: `star_inset` 0.4..1.0 and `star_points` 3..24 (Star); `rectangle_rounding` 0..100% (Square/Rectangle); `rectangle_width` 10..1000% of height, 100 = square (Rectangle).
- `position` normalized vec2 (keyframeable), `start_angle` degrees, `rotation_speed` degrees accumulated over Mix 0..100, `reverse` swaps inside/outside and shrinks the shape instead.
- `edge_softness` 0..500 px contour feather.
- `enable_stroke` draws an inner stroke centered on the contour (`inner_stroke_width` px) plus an outer ring outside it (`outer_stroke_width` px); `stroke_blend_mode` is Normal, Add, Screen, Multiply, Overlay, Darken, Lighten or Soft Light. `stroke_glow` adds glow from both strokes (`glow_intensity` default 2, `glow_radius` default 4 px, `glow_noise` 0..100%).

Presets: `circle_center`, `soft_circle_glow`, `star_spin`, `rounded_square_reverse`, `wide_rectangle_slide`, `full`.

Approximations: Rectangle Width is a clean-room width/height percentage; shape formulas, ranges, stroke ring layout and glow equation are clean-room choices. Single closed-form shader, one `to` tap per pixel, constant fuel.
