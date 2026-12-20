---
name: mainfx-universe-glo-fi
description: mainfx-universe-glo-fi usage notes for the NinoCut MainFX suite.
---

# Glo Fi

Clean-room remake of Universe - Glo Fi (catalog `fx-rg-universe-glo-fi`, Blurs and Glows, original legacy engine). Use `com.themikudev.mainfx.universe_glo_fi` for organic, self-animating fractal glows on titles and text (premultiplied alpha friendly). Prefer `universe_glo_fi_ii` for the refactored engine.

## Key parameters
- Source Pattern: `loop_duration` sec (default 4), `speed` 0..50 (default 3, phase = 2*pi*time*speed/loop), `pattern_scale` 0..1000% (default 100; 0 = no variation), `pattern_amplitude` 0..300%, `pattern_contrast` -500..500 (value = 0.5 + (noise-0.5)*(1+c/250); -500 inverts), `show_pattern` (grayscale preview).
- Glow: `glow_brightness` 0..10 (default 4; gate threshold = 1 - b/10, near 1 = sparse spots, 0 = off), `glow_size` 0..100 (5-tap halo radius glow_size*0.6 px), `blur_radius` 0..200 px (step = radius*0.5), `blur_direction` Vertical|Horizontal|Gaussian (default Gaussian).
- Color/Boost: `first_color` (outer, default #ff7a3d), `second_color` (inner, default #fff4d6), `boost` 0..10 (default 1.8).
- Diffuse: `diffuse_radius` 0..100 px, `diffuse_mix` 0..100%, `diffuse_color_from_main` 0..100% (0 white, 100 source color).
- Composite: `blend_mode` Normal/Add/Screen/Overlay/Soft Light/Multiply/Lighten/Darken (default Add).
- Mask: `use_mask`, `show_masked_area`, `mask_shape` Elliptical|Rectangular, `invert_mask`, `point_a`/`point_b` normalized, `mask_radius` 0..100, `feather_size` 0..100%, `feather_direction` -100..100%.

## Presets
`default_glow`, `nostalgic_shift`, `neon_pulse`, `vertical_beams`, `clean_title`, `masked_halo`.

## Clean-room notes
- All formulas (4-octave fbm2 pattern, circular drift loop, brightness threshold gate, 5-tap kernels, halo/diffuse crosses, colorization, mask) and defaults not stated in docs are clean-room. Animate `speed`/`pattern_scale` or `time` drives the loop automatically; no extra inputs. See README.md for fuel details.
