---
name: mainfx-sapphire-wipewedge
description: mainfx-sapphire-wipewedge usage notes for the NinoCut MainFX suite.
---

# WipeWedge

Use `com.themikudev.mainfx.sapphire_wipewedge` for a single-wedge wipe. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position. Exact 0/1 early-outs return raw source/`to`.
- `wipe_direction`: "Wedge In" (default; wedge region {m <= C} holds source and shrinks) or "Wedge Out" (region holds `to` and grows). Metric `m = |py| - pointiness*px` in rotated pattern coords: one wedge opening toward +px with its apex on the horizontal axis at angle 0.
- Shape: `angle` -360..360 deg (0), `pointiness` 0..8 (2; boundary slope, higher = sharper tip, 0 = flat half-plane), `edge_softness` 0..1 frame-width fraction (0).
- Border: `border_width` 0..1 (0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1. Glow: `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: All Opaque|Normal|As Premult.
- Presets: start, quarter, half, wedge_out_half, pointy_rotated, blunt_half, border_glow, wedge_out_border, reverse, three_quarter, full.
- Limits: single-pass direct shader; exact signed edge distance; border/glow/noise only render during 0 < effective progress < 1; fuel-light (nearest samples only, no loops). Wedge orientation at Angle 0 is a clean-room choice.
