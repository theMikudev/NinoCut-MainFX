---
name: mainfx-sapphire_wipeweave
description: mainfx-sapphire_wipeweave usage notes for the NinoCut MainFX suite.
---

# WipeWeave

Use `com.themikudev.mainfx.sapphire_wipeweave` (WipeWeave) for woven-strand two-input wipe transitions. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position. Exact early-outs: effective progress 0 returns source, 1 returns `to`.
- Weave: `strands` = Grow (default; strands grow outwards) | Shrink (strands shrink inwards); `frequency` 0.01..64 (20), `rel_length` 0.1..50 (10; longer thinner strands), `octaves` int 1..10 (2), `seed` 0..1000 (0.123), `shift` vec2 [0,0], `h_speed_x` -20..20 (0; horizontal strand crawl along x), `v_speed_y` -20..20 (0; vertical strand crawl along y). `edge_softness` 0..1 (default 0, frame-width fraction).
- Gradient: `grad_add` -10..10 (0; signed sweep), `grad_angle` -360..360 deg (0 = left-to-right, 90 = top-to-bottom).
- Border: `border_width` 0..1 (0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1 (+ ahead of front). Glow: `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: All Opaque | Normal (default) | As Premult. `show_wipe`/`show_glow_width` parity-only.
- Presets: start, quarter, half, three_quarter, grow_soft, shrink_weave, crawl_horizontal, crawl_vertical, grad_sweep, border_glow, reverse_glow, full.
- Limits: single-pass direct shader; 2 noise2 samples per octave (1..10) + 1 noise3 glow-noise sample only when Border Glow > 0 and Noise Amp > 0; border/glow only during 0 < effective progress < 1. Clean-room approximation: woven field = per-octave max of horizontal/vertical anisotropic value-noise families.
