---
name: mainfx-bcc-eye-light
description: mainfx-bcc-eye-light usage notes for the NinoCut MainFX suite.
---

# BCC Eye Light

Use `com.themikudev.mainfx.bcc_eye_light` for clean-room BCC Eye Light: a targeted soft oval catchlight for eyes in portraits, beauty work and character close-ups.

## Placement and shape

- `position` [0.5, 0.5]: normalized centre of the eye light. Animate it to place or track catchlights.
- `upper_left`, `upper_right`, `lower_right`, `lower_left`: normalized quad corners (default [0.36,0.42], [0.64,0.42], [0.64,0.58], [0.36,0.58]). They define the oval's local orientation and base half-width/half-height around Position, not its centre.
- `scale_x` / `scale_y` 10..400% (default 100) with `gang_scale` (default on: vertical uses Scale X). `rotate` -180..180 degrees adds to the quad angle.

## Light and softness

- `blur_x` (default 24 px) and `blur_y` (default 12 px), 0..200, widen the analytic super-Gaussian oval; `blur_gang` (default off) makes vertical follow Blur X.
- `gels`: None, CTB, CTO, Plus Green, Minus Green, Red, Amber, Blue, Magenta, Cyan; `color` (#fff6ea) multiplies it; `brightness` 0..400% (default 160).
- `blend_mode`: Add (default) or Screen. `shadow_brightness` 0..200% (default 100 = neutral): <100 darkens surroundings outside the light, >100 fills them.
- `mix_with_original` 0..100% (0 = full effect, 100 = original). `view=Light` outputs only the premultiplied light layer with alpha = strongest channel.

## Presets

`catchlight_soft`, `glam_screen`, `cool_moon`, `warm_amber`, `wide_softbox`, `light_only`, `deep_contrast`, `tilted_catch`.

## Tips

- For two eyes, apply the effect twice (or use two nodes) with different `position` values and slightly different scale/rotate.
- Use `view=Light` when you want to blend the catchlight manually in NinoCut; use `mix_with_original` to dial the full effect back.
- `gpu_rendering` is parity-only. Shape, gel, shadow and profile laws are clean-room approximations, not pixel-identical to Continuum.
