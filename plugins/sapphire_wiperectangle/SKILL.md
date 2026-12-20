---
name: mainfx-sapphire-wiperectangle
description: mainfx-sapphire-wiperectangle usage notes for the NinoCut MainFX suite.
---

# WipeRectangle

Use `com.themikudev.mainfx.sapphire_wiperectangle` for growing/shrinking rectangle two-input wipes. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position. Exact 0/1 early-outs return raw source/`to`.
- `wipe_direction`: "Rect In" (default; rectangle holds source and shrinks) or "Rect Out" (rectangle holds `to` and grows).
- Shape: `angle` -360..360 deg (0), `rel_width` 0.02..20 (1.25; >1 wider, <1 thinner), `center` vec2 offset from frame center in frame-width units ([0,0] default), `edge_softness` 0..1 frame-width fraction (0). Rmax adapts to the farthest frame corner so the wipe always completes.
- Border: `border_width` 0..1 (0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1. Glow: `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: All Opaque|Normal|As Premult.
- Presets: start, quarter, half, rect_out_half, rotated_wide, tall_offset, diamond_half, border_glow, rect_out_border, reverse, three_quarter, full.
- Limits: single-pass direct shader; exact cornered rectangle; border/glow/noise only render during 0 < effective progress < 1; fuel-light (nearest samples only, no loops).
