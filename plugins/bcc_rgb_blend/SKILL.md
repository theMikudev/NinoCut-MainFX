---
name: mainfx-bcc-rgb-blend
description: mainfx-bcc-rgb-blend usage notes for the NinoCut MainFX suite.
---

# BCC RGB Blend

Use `com.themikudev.mainfx.bcc_rgb_blend` (clean-room BCC RGB Blend) to composite the source with a required Mix Layer per RGB channel, with independent channel mixes, order/mode/alpha mix, per-channel brightness/contrast, Mix Back transitions and optional 2D Mix Layer transform.

- **Input:** `mix_layer` (role image, required). Supply `--effect-input mix_layer=layer.png`; source-sized RGBA8 recommended.
- `apply_geometrics_to_mix_layer` (default false): when on, 2D transform of Mix Layer using `position_xy` [0.5,0.5], `scale_x`/`scale_y` 0.05..4 (default 1, `lock_scale_to_x` true), `rotate` -180..180, `crop_top_left` [0,0], `crop_bot_right` [1,1], `mix_layer_blend` 0..100% inward crop feather. `position_z`, `tumble`, `spin` are parity no-ops (no 3D projection).
- `order`: Mix On Top (default) or Original On Top. `lock_mix` default true makes `red_mix` drive `green_mix`/`blue_mix`. Mixes 0..100 (default 50): 0 = source channel, 100 = full composite.
- `alpha_mix` 0..100 (default 0): linear mix source alpha (0) to Mix Layer alpha (100).
- `apply_mode`: Normal (default), Add, Subtract, Multiply, Screen, Darken, Lighten, Difference, Exclusion, Overlay, Soft Light, Hard Light. `apply_mix` 0..100 (default 100) blends selected mode with Normal.
- `lock_brightness`/`lock_contrast` default true; brightness -100..100 adds value/200; contrast -100..100 scales around 0.5 by 1+c/100.
- `enable_mix_back` (default false) + `mix_back_mode` Slider (default) or Original Alpha. Slider `mix_back` -100..100: -100 outputs source, 0 composite, +100 Mix Layer. Original Alpha uses `mix_back_min`..`mix_back_max` weighted by source alpha and treats source as opaque in compositing.
- Presets: `balanced_50`, `red_tint_channels`, `multiply_mix`, `screen_mix`, `difference_blend`, `original_on_top`, `warm_channel_grade`, `matte_inset_mix`, `fade_to_mix_layer`, `mix_back_original_alpha`, `soft_half_apply`.
- Fuel: single pass, zero loops, <= 4 bilinear Mix Layer RGBA samples/pixel (1 nearest when geometry off). Output RGBA8, same dimensions.
