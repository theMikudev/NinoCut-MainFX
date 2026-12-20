---
name: mainfx-bcc-cartooner
description: mainfx-bcc-cartooner usage notes for the NinoCut MainFX suite.
---

# BCC Cartooner

Use `com.themikudev.mainfx.bcc_cartooner` to draw cartoon outlines around edges from a selected channel (Luma/Alpha/Red/Green/Blue) over an ambient-lit fill, or to output outline animations only (`alpha_mode` Edges Only / Mask / Stencil / Screen Alpha / Multiply Alpha / Composite Under).

## Key parameters
- `edges_from` "Luma" (default) | "Alpha" | "Red" | "Green" | "Blue"; `threshold` 0..100 (default 20; gradient threshold 0..0.5 with a 0.18 ramp).
- `pre_blur` 0..100 (default 0): widens the forward-difference baseline 1..4 px (no extra taps).
- `width_mode` "Constant" (default) or "Min / Average / Max - PC Disabled"; `stroke_width` 0..20 px (default 2), `min_stroke_width` / `max_stroke_width` 0..20 px (defaults 1 / 4, averaged in the second mode).
- `stroke_distance` -20..20 px (default 0): translates the gradient window diagonally; non-zero adds center taps.
- `intensity` 0..100 (default 100), `color` #000000, `ambient_light` 0..100 (default 50 = neutral fill gain 1.0), `ambient_follow` (default false).
- `alpha_mode` "Source Alpha" (default) | "Edges Only" | "Screen Alpha" | "Multiply Alpha" | "Composite Under" | "Mask" | "Stencil"; `mix_with_original` 0..100 (default 0).

## Presets
`ink_outline`, `bold_ink`, `edges_only_white`, `sepia_sketch`, `gold_screen_alpha`, `anime_line`, `stencil_cutout`, `alpha_edges`.

## Notes
- Single pass, source-sized premultiplied RGBA8. Taps: 2 scalar fetches (Alpha/Red/Green/Blue) or 6 (Luma, default) with stroke_distance 0.
- Clean-room approximations: gain-based thickness (1 + 0.45*width), diagonal window translation for Stroke Distance, 0.18 threshold ramp, alpha-mode formulas. Omitted: Post Blur / Post Blur Quality, Apply Mode / Apply Mix, Reduce Flicker, second Edge Source layer, PixelChooser/Mocha, GPU Rendering (see README.md).
