---
name: mainfx-universe-linear-wipe
description: mainfx-universe-linear-wipe usage notes for the NinoCut MainFX suite.
---

# Linear Wipe (Universe)

Use `com.themikudev.mainfx.universe_linear_wipe` as a two-input Universe transition. Source is outgoing clip A; the required image input `to` (`--effect-input to=<image>`) is incoming clip B. Keyframe `mix` 0..100% (0 = pure source, 100 = pure `to`, both exact early-outs).

Key controls:
- `path_angle` degrees (0 left-to-right, 90 top-to-bottom, 270 bottom-to-top); `edge_softness` 0..100% feather width.
- `mirror` adds a second opposing wipe (center-out with Mirror alone, edges-in with `reverse` also on).
- `enable_stroke` draws an inner band (`inner_stroke_width` px, default 12) over an outer band (`outer_stroke_width` px, default 24), both centered on the transition line; `stroke_blend_mode` is one of Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light.
- `stroke_glow` adds a fuzzy glow tapered over `glow_radius` px with brightness `glow_intensity` and hash dither `glow_noise`.

Presets: `line_up`, `soft_diagonal_close`, `phaser_stroke_glow`, `mirror_center_out`, `mirror_edges_in`, `full`.

Approximations: stroke widths are total widths with 1-px AA; blend list, glow equation and several defaults are clean-room choices. Single closed-form shader, one `to` tap per pixel, constant fuel.
