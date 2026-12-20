---
name: mainfx-sapphire_wipeclock
description: mainfx-sapphire_wipeclock usage notes for the NinoCut MainFX suite.
---

# WipeClock

Use `com.themikudev.mainfx.sapphire_wipeclock` for clock-style radial two-input wipes. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position.
- Direction (param `wipe_dir`): `Clockwise` (default) or `CounterCW`. `edge_softness` 0..1 (frame-width fraction, default 0). `angle_open` / `angle_close` -360..360 degrees (default 0); set `angle_close=180` for a double-edged clock wipe. `center` vec2 [0,0] normalized offset in frame-width units.
- Border: `border_width` 0..1 (default 0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1 (+ shifts ahead of edge). Glow: `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: All Opaque|Normal|As Premult.
- Presets: start, quarter, half, half_soft, double_edge, countercw_half, offset_border, open_close_45, reverse_glow, three_quarter, full.
- Limits: single-pass direct shader; edges measured by angular distance * radius (arc length in frame-width units); border/glow/glow-noise only render during 0 < effective progress < 1 (exact 0/1 early-outs return raw source/to).
