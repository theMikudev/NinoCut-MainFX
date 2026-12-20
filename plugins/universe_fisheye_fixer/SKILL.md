---
name: mainfx-universe-fisheye-fixer
description: mainfx-universe-fisheye-fixer usage notes for the NinoCut MainFX suite.
---

# Fisheye Fixer

Clean-room remake of Universe Fisheye Fixer (`com.themikudev.mainfx.universe_fisheye_fixer`, catalog `fx-rg-universe-fisheye-fixer`): flattens GoPro/Superview-style wide-angle barrel distortion with a single-sample radial warp.

## Controls and defaults

- `lens_angle`: `Narrow`, `Medium`, `Wide` (default), `Superview`. Selects the base strength `k0 = 0.15, 0.28, 0.42, 0.62`. Non-animatable.
- `fine_tune`: -100..100, default 0. Scales `k = k0 * (1 + fine_tune/100)`, clamped to 0..0.95. Positive values expand the image more toward the frame edges; -100 disables correction. Animatable.

## Presets

- `narrow`, `medium`, `wide`, `superview` - the four documented Lens Angle profiles.
- `wide_expand` - Wide with Fine Tune +20.
- `superview_gentle` - Superview with Fine Tune -20.
- `uncorrected` - Fine Tune -100 identity.

## Tips

- Try each `lens_angle` profile, then animate `fine_tune` with ease keyframes for a lens-correction reveal.
- Sampling is nearest-neighbor with clamped edges for HD fuel safety (one lookup per channel per pixel). Extreme positive values may show stair-stepped edges or replicated border pixels.
- Alpha is warped together with RGB.
