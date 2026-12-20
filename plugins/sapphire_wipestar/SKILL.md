---
name: mainfx-sapphire-wipestar
description: mainfx-sapphire-wipestar usage notes for the NinoCut MainFX suite.
---

# WipeStar

Use `com.themikudev.mainfx.sapphire_wipestar` for a star-shaped two-input wipe. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position. Exact 0/1 early-outs return raw source/`to`.
- `wipe_direction`: "Star In" (default; star holds source and shrinks) or "Star Out" (star holds `to` and grows).
- Shape: `points` int 3..16 (5), `pointiness` 0..8 (1.1; valley ratio t = 1/(1+pointiness), 0 = regular polygon-like), `angle` -360..360 deg (0), `rel_width` 0.1..20 (1; >1 wider), `center` vec2 offset ([0,0]), `edge_softness` 0..1 frame-width fraction (0).
- Border: `border_width` 0..1 (0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1. Glow: `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: All Opaque|Normal|As Premult.
- Presets: start, quarter, half, star_out_half, seven_points, sharp_six, blunt_polygon, rotated_wide, offset_wide, border_glow, star_out_border, reverse, three_quarter, full.
- Limits: single-pass direct shader; straight-edged n-pointed star polygon; radial edge distance (approximate at glancing angles); border/glow/noise only render during 0 < effective progress < 1; fuel-light (nearest samples only, no loops).
