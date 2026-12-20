---
name: mainfx-bcc-composite-2
description: mainfx-bcc-composite-2 usage notes for the NinoCut MainFX suite.
---

# BCC Composite (classic)

Use `com.themikudev.mainfx.bcc_composite_2` (classic BCC Composite, distinct from BCC+ Composite `bcc_composite`) to layer a required `mix_layer` with the `source` through Apply Mode, front/behind weights, optional 2D transform, grading, alpha selection and Mix Back.

- **Input:** `mix_layer` (role image, required). Supply `--effect-input mix_layer=layer.png`; source-sized RGBA8 premultiplied recommended.
- **Geometry (only when `apply_geometrics_to_mix_layer` = true, default false):** `position_xy` [0.5,0.5], `scale_x`/`scale_y` 0.05..4 (default 1, `lock_scale_to_x` true), `rotate` -180..180, `crop_top_left` [0,0], `crop_bot_right` [1,1], `mix_layer_blend` 0..100% inward feather. 2D only (no Position Z/Tumble/Spin).
- **Blend:** `apply_mode` Normal (default), Add, Subtract, Multiply, Screen, Darken, Lighten, Difference, Exclusion, Overlay, Soft Light, Hard Light; `apply_mix` 0..100% (default 100) mixes with Normal. Backdrop = source, top = Mix Layer.
- **Layer weights:** `mix_in_front` 0..100% (default 100, uses Apply Mode), `mix_behind` 0..100% (default 0, source-over). Front+Behind normalized when sum > 100%; remainder stays source.
- **Grades (opt-in):** `enable_bright_contrast` with `brightness` -100..100 (+b/200), `contrast` -100..100; `enable_levels_gamma` with `input_black`/`input_white` 0..1, `gamma` 0.1..4, `output_black`/`output_white` 0..1.
- **Alpha:** `alpha` = Composite (default), Original, Mix Layer. Output RGB = straight graded composite * selected alpha.
- **Mix Back:** `enable_mix_back` (false), `mix_back_from` Slider (default) or Original Alpha, `mix_back` -100..100 (-100 source, 0 composite, +100 Mix Layer), `mix_back_min`/`mix_back_max` -100..100.
- **Presets:** composite_normal, multiply_front, screen_glow, soft_light, mix_behind_source, half_front_half_behind, graded_composite, levels_legal, original_alpha, mix_layer_alpha, fade_to_mix_layer, original_alpha_mix_back, matte_inset_transform.
- **Clean-room limits:** vendor page lists controls with no formulas/defaults; defaults above are NinoCut choices. PixelChooser, 3D geometrics and GPU Rendering selector omitted.
- **Fuel:** single pass, zero loops, 4 RGBA taps/pixel (nearest or bilinear); early-outs for geometry, empty crop mask, grades and Mix Back. Output rgba8, same dimensions.
