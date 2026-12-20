---
name: mainfx-sapphire_wipeclouds
description: mainfx-sapphire_wipeclouds usage notes for the NinoCut MainFX suite.
---

# WipeClouds

Use `com.themikudev.mainfx.sapphire_wipeclouds` for soft organic cloud-bank two-input transitions with automatic drifting texture. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position.
- Clouds: `frequency` 0.1..50 (default 2), `frequency_rel_x` 0.01..100 (default 0.4; lower = wider horizontally), `octaves` int 1..10 (default 8; >8 costs extra fuel), `seed` 0..1000 (default 0.23).
- Motion: `shift_start` vec2 [0,0], `shift_speed` vec2 [2,0] pattern cells/second (applied shift = start + speed * time; set speed [0,0] for a static texture). Gradient: `grad_add` -10..10 (default 0), `grad_angle` -360..360 degrees (default 0). `opacity`: All Opaque|Normal|As Premult.
- No edge softness or border controls exist in WipeClouds (hard cloud threshold with a tiny clean-room anti-alias feather).
- Presets: start, quarter, half, three_quarter, fine_clouds, large_clouds, diagonal_grad, drifting, reverse, full.
- Limits: single-pass direct shader; fractal value-noise cloud field with explicit octave loop (1..10); no border/glow; exact 0/1 early-outs return raw source/to.
