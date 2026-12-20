---
name: mainfx-sapphire_wipemoire
description: mainfx-sapphire_wipemoire usage notes for the NinoCut MainFX suite.
---

# WipeMoire

Use `com.themikudev.mainfx.sapphire_wipemoire` for two-input wipes driven by interfering concentric ring moire fringes. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position.
- Rings: `a_center` vec2 [-0.208,-0.231], `b_center` vec2 [0.208,0.231] (normalized frame-width offsets), `frequency` 0.5..50 (default 5), `edge_softness` 0..1 (default 0.02). Phase: `phase_start` 0, `phase_speed` 1, `moire_phase` 0, `moire_speed` 0 (ring periods; driven by effective progress). Per-pattern: `a_rel_freq`/`b_rel_freq` 0.1..10, `a_rel_width`/`b_rel_width` 0.2..10, `a_rotate`/`b_rotate` -360..360.
- Gradient: `grad_add` -10..10 (default 0), `grad_angle` -360..360 degrees (default 0).
- Border: `border_width` 0..1 (default 0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1. Glow: `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: All Opaque|Normal|As Premult.
- Presets: start, quarter, half, half_soft, phase_sweep, elliptical, asymmetric_freq, grad_sweep, border_glow, reverse_glow, full.
- Limits: single-pass direct shader; two cosine ring families summed into a moire field; border/glow/glow-noise only render during 0 < effective progress < 1 (exact 0/1 early-outs return raw source/to).
