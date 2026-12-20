---
name: mainfx-sapphire-wiperings
description: mainfx-sapphire-wiperings usage notes for the NinoCut MainFX suite.
---

# WipeRings

Use `com.themikudev.mainfx.sapphire_wiperings` for concentric-ring two-input wipes. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position. Exact 0/1 early-outs return raw source/`to`.
- Rings are revealed as `to` while `d = 2*|fract(r*F*(1+0.5*bulge*r) - shift) - 0.5| <= pl`; `pl = pe + 4*pe*(1-pe)*(grad_add*gt - radial_grad*(rn-0.5))`.
- Shape: `frequency` 0.1..64 (4), `rel_width` 0.1..20 (1; >1 wider rings), `rotate` -360..360 deg (0), `center` vec2 offset ([0,0]), `shift_stripes` -5..5 (0), `bulge` -1..1 (0; positive = thicker inner rings).
- Timing: `grad_add` -10..10 (0), `grad_angle` -360..360 deg (0), `radial_grad` -10..10 (0; positive moves outwards, negative inwards). `edge_softness` 0..1 frame-width fraction (0).
- Border: `border_width` 0..1 (0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1. Glow: `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: All Opaque|Normal|As Premult.
- Presets: start, quarter, half, half_shifted, bulge_inner, bulge_outer, oval_rotated, grad_sweep, radial_out, radial_in, border_glow, reverse, full.
- Limits: single-pass direct shader; approximate radial edge distance; border/glow/noise only render during 0 < effective progress < 1; fuel-light (nearest samples only, no loops).
