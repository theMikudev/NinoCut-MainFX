---
name: mainfx-sapphire-wipecircle
description: mainfx-sapphire-wipecircle usage notes for the NinoCut MainFX suite.
---

# WipeCircle

Use `com.themikudev.mainfx.sapphire_wipecircle` for growing/shrinking circle or oval two-input wipes. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position.
- `wipe_direction` "Circle In" (default; circle holds source and shrinks) or "Circle Out" (circle holds `to` and grows). Shape: `edge_softness` 0..1, `rel_width` 0.1..10 (oval; >1 wider), `rotate` degrees, `center` vec2 offset from frame center in frame-width units ([0,0] default).
- Border: `border_width` 0..1 (default 0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1. Glow: `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: All Opaque|Normal|As Premult.
- Presets: start, circle_in_quarter, circle_in_half, circle_out_quarter, circle_out_half, circle_out_border, circle_out_shifted_border, oval_glow, circle_in_glow, on_from_bg_quarter, full.
- Limits: single-pass direct shader; radius is linear in progress; border/glow widths use frame-width fractions; border/glow/glow-noise only render during 0 < effective progress < 1 (exact 0/1 early-outs return raw source/to).
