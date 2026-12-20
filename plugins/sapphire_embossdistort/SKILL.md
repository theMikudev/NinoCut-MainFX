---
name: mainfx-sapphire-embossdistort
description: mainfx-sapphire-embossdistort usage notes for the NinoCut MainFX suite.
---

# EmbossDistort

Use `com.themikudev.mainfx.sapphire_embossdistort` (Sapphire 2027 EmbossDistort, clean-room remake) to emboss footage with a bump relief map and warp the source through bump-driven lens distortion.

- **Lighting:** `light_dir` vec2 default [-0.5, 0.361] (X right, Y down; normalized with 0.35 elevation), `brightness` (0..10, default 1), `light_color` ([1,1,1] default).
- **Bumps:** by default source straight luminance is the relief map; enable `use_bumps_input` and pass `--effect-input bumps=<image>` for an external map. `bumps_scale` (-10..10, default 1; negative inverts relief and warp), `bumps_threshold` (0..4, default 0), `bumps_smooth` (0..50 px cross-Gaussian sigma, default 0.1), `subpixel_smooth` (default true: bilinear taps; false: rounded nearest taps).
- **Highlights:** `hilight_brightness` (0..1, default 0.5), `hilight_size` (0.1..4, default 0.5; exponent = 8 / size).
- **Lens:** `distort_amount` (-10..10, default 1; negative inverts warp; 24 px per unit height slope at defaults), `filter` (default true bilinear warped source, false nearest), `wrap_x` and `wrap_y` enum No/Tile/Reflect (default Reflect/Reflect; No = black outside).
- **Matte / Opacity / Crop:** enable `use_matte` with `--effect-input matte=<image>`; `matte_use` Luma/Alpha, `blur_matte` (0..50 px cross blur), `invert_matte`. `opacity` Normal (default), All Opaque (alpha 1), As Premult (clamped to warped alpha). `crop_top/bottom/left/right` px (0..4096) output transparent black outside. `show_light_dir` is a UI-only no-op.
- **Presets:** `default_emboss_distort`, `soft_lens`, `deep_liquid`, `gold_specular`, `crystal_sharp`, `bumps_map_refract` (needs bumps input), `matte_luma_lens` (needs matte input), `premult_crop`.
- **Limits:** RGBA8 premultiplied, same dimensions. Clean-room 4-tap slopes, 5-tap cross bump smoothing, gain 4, Blinn-Phong; manual wrap mapping clamps bilinear at Tile seams/No borders. Fuel: 2 small passes + shader, fixed taps (~22–37 reads/px), crop outside early-out, under SDK 1.8.0 fuel.
