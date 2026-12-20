---
name: mainfx-sapphire_wipeflux
description: mainfx-sapphire_wipeflux usage notes for the NinoCut MainFX suite.
---

# WipeFlux

Use `com.themikudev.mainfx.sapphire_wipeflux` for a round-cell flux / bubble texture wipe. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position. Exact 0/1 early-outs return raw source/`to`.
- Flux pattern: `frequency` 0.1..50 (6), `freq_rel_x` 0.1..100 (1), `seed` 0..1000 (0.432), `shift` vec2 [0,0], `octaves` 1..10 (2). Round cells: `bubble_amount` -10..10 (1; negative = inverted dark-centred bubbles), `bubble_smooth` 0.008..10 (0.25), `rotate_warp_dir` -360..360 deg (0), `morph` vec2 [0,1], `morph_speed` -20..20 (0.3).
- `edge_softness` 0..1 frame-width fraction (0). Gradient: `grad_add` -10..10 (0), `grad_angle` -360..360 (0).
- Border: `border_width` 0..1 (0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1. Glow: `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: All Opaque|Normal|As Premult.
- Presets: start, quarter, half, bubble_cells, inverted_bubbles, flux_warp, grad_sweep_glow, reverse_glow, full.
- Limits: single-pass direct shader; bounded taps (2 warp noise2 + octaves noise2 + optional 1 noise3); clean-room flux model, not bit-exact with Sapphire; border/glow only render during 0 < effective progress < 1.
