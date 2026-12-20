---
name: mainfx-sapphire-defocusprism
description: mainfx-sapphire-defocusprism usage notes for the NinoCut MainFX suite.
---

# DefocusPrism

Use `com.themikudev.mainfx.sapphire_defocusprism` (DefocusPrism) to defocus a source into separated color-channel rings (prism-like out-of-focus bokeh).

- Defocus: `defocus_width` (default 0.088, fraction of short frame side, capped 0..2; ring radius = 0.5*width*min(w,h)), `rel_height` (default 1), `bokeh` (-1..1; negative = ring-like dark center, positive = brighter core), `gauss_blur` (0..4; compact 5-tap cross blend, extra taps only when > 0).
- Iris: `shape` = Circle (default) | 3 sides..8 sides, `roundness` (0 flat polygon, negative star, >1 flower), `rotate` (deg), `show_shape` (preview). Ring shape is sampled at 8 fixed 45-degree directions.
- Ring color: `chroma_sep` (default 0.3; R ring radius x(1+0.5*sep), B x(1-0.5*sep)), `chroma_ringthick` (default 0.3; radial band thickness), `chroma_distort` (radial RGB fringing), `lens_noise` + `noise_freq`/`noise_freq_rel_x`/`noise_seed`.
- Color/result: `use_gamma`, `boost_highlights`, `hilight_threshold`, `brightness`, `offset_darks`, `scale_color`, `mix_with_source`, `edge_mode` (Transparent | Repeat | Reflect, default Reflect), `opacity` (Normal default | All Opaque | As Premult).
- Optional input: `mask` (`--effect-input mask=<image>`; white = result, black = source; `mask_use` Luma/Alpha, `invert_mask`). `blur_mask` is parity-only (mask is not blurred).
- Presets: default_prism, soft_neutral, six_blade_hex, ring_bokeh, triplet_star, heavy_gauss_soften, shape_preview.
- Fuel/limits: single shader, 9 taps, nearest sampling, early-outs for Show Shape / zero width / disabled noise, gauss, gamma, chroma distort and absent mask. Clean-room approximations: 8-direction ring quadrature, Gauss Blur as blended 5-tap cross average, Blur Mask parity-only.
