---
name: mainfx-universe-soft-edge-wipe
description: mainfx-universe-soft-edge-wipe usage notes for the NinoCut MainFX suite.
---

# Soft Edge Wipe (Universe)

Use `com.themikudev.mainfx.universe_soft_edge_wipe` as a two-input linear wipe transition with a feathered edge. Source is outgoing clip A; the required image input `to` (`--effect-input to=<image>`) is incoming clip B. Keyframe `mix` 0..100% (0 = pure source, 100 = pure `to`, both exact early-outs).

Key controls:
- `edge_start`: Top Left, Top Middle, Top Right, Middle Left, Middle Right, Bottom Left, Bottom Middle, Bottom Right (default Top Middle, moving downward). Edge starts enter perpendicular to their face.
- `edge_angle`: Diagonal (corner toward opposite corner) or 45 Degree (fixed 45-degree boundary); only used for corner starts.
- `edge_softness` 0..100% feather width (default 25).
- `animation`: Linear, Ease In Quad, Ease Out Quad, Ease In Out Quad, Ease In Out Cubic (default; internal easing applied to Mix; clean-room tween list).
- `stroke_border` draws a colored band of `border_width` px (default 30, 0 disables) in `border_color` centered on the moving boundary.

Presets: `top_middle_soft`, `top_left_diagonal_border`, `bottom_right_45_soft`, `middle_left_border`, `full`.

Approximations: tween list, range 0..100% softness, diagonal/45-degree direction definitions and default Edge Start are clean-room choices. Single closed-form shader, one `to` tap per pixel, constant fuel.
