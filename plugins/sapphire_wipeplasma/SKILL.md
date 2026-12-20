---
name: mainfx-sapphire_wipeplasma
description: mainfx-sapphire_wipeplasma usage notes for the NinoCut MainFX suite.
---

# WipePlasma

Use `com.themikudev.mainfx.sapphire_wipeplasma` for a moving plasma tendril wipe. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position. Exact 0/1 early-outs return raw source/`to`.
- Plasma field: `frequency` 0.05..50 (4), `freq_rel_x` 0.01..100 (1), `octaves` 1..10 (4), `seed` 0..1000 (0.12), `shift` vec2 [0,0], `layers` 0..16 (8; 0 = fractal field only), `plasma_grad` 0..10 (0), `plasma_grad_angle` -360..360 (0), `phase_start` -100..100 (0), `phase_speed` -50..50 rad/s (2).
- `edge_softness` 0..1 frame-width fraction (0). Gradient: `grad_add` -10..10 (0.5), `grad_angle` -360..360 (0).
- Border: `border_width` 0..1 (0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1. Glow: `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: All Opaque|Normal|As Premult.
- Presets: start, quarter, half, zebra, few_layers, smooth_tendrils, moving_phase, grad_sweep_glow, reverse_glow, full.
- Limits: single-pass direct shader; bounded taps (octaves noise3 + layers sin + optional 1 glow noise3); clean-room plasma model, not bit-exact with Sapphire; border/glow only render during 0 < effective progress < 1.
