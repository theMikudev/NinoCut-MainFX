---
name: mainfx-sapphire-wipeline
description: mainfx-sapphire-wipeline usage notes for the NinoCut MainFX suite.
---

# WipeLine

Use `com.themikudev.mainfx.sapphire_wipeline` for angled linear two-input wipes. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position.
- `angle` degrees (default 45): 0 = left-to-right, 90 = top-to-bottom vertical, -90 = bottom-to-top, 180 = right-to-left. `edge_softness` 0..1 (frame-width fraction, default 0).
- Border: `border_width` 0..1 (default 0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1 (+ shifts ahead of edge). Glow: `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: All Opaque|Normal|As Premult.
- Presets: start, diagonal_quarter, diagonal_half, soft_diagonal, horizontal_border, vertical_glow, reverse_glow, minus_diagonal_half, full.
- Limits: single-pass direct shader; projection normalized to frame corners; border/glow/glow-noise only render during 0 < effective progress < 1 (exact 0/1 early-outs return raw source/to).
