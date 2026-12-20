---
name: mainfx-sapphire_wipeblobs
description: mainfx-sapphire_wipeblobs usage notes for the NinoCut MainFX suite.
---

# WipeBlobs

Use `com.themikudev.mainfx.sapphire_wipeblobs` for organic noise-blob two-input transitions. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position.
- Pattern: `frequency` 0.1..50 (default 6), `rel_width` 0.01..100 (default 1; >1 wider blobs), `octaves` int 1..10 (default 1), `seed` 0..1000 (default 0.432), `shift` vec2 [0,0]. `edge_softness` 0..1 (frame-width fraction, default 0).
- Gradient: `grad_add` -10..10 (default 0), `grad_angle` -360..360 degrees (default 0). Signed sweep across the frame.
- Border: `border_width` 0..1 (default 0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1 (+ shifts ahead of front). Glow: `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: All Opaque|Normal|As Premult.
- Presets: start, quarter, half, three_quarter, soft_blobs, fine_fractal, grad_sweep, border_glow, reverse_glow, full.
- Limits: single-pass direct shader; fractal value-noise blob field with explicit octave loop (1..10); border/glow/glow-noise only render during 0 < effective progress < 1 (exact 0/1 early-outs return raw source/to).
