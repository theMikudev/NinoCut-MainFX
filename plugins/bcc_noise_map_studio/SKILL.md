---
name: mainfx-bcc-noise-map-studio
description: mainfx-bcc-noise-map-studio usage notes for the NinoCut MainFX suite.
---

# BCC+ Noise Map Studio

Use `com.themikudev.mainfx.bcc_noise_map_studio` as a deterministic 3D procedural noise generator for evolving monochrome/colorized textures, backgrounds, organic mattes or control maps.

Key controls (39 typed parameters in 7 groups):
- Noise: `type` (Cloudy, Bubbly, Eroded Terrain, Sharp Ridges), `texture_style` (Smooth, Blocky, Organic Cells, Cracks), `terrain_offset` -100..100, `pattern_size` 1..100, `octaves` 1..8 (capped), `frequency_step` 1..3, `detail_strength` 0..100, `seed` 0..99999.
- Shape: `swirl` ±360°, `swirl_depth` 0..100, `terrace_steps` 0..24 (0 off), `terrace_smoothness` 0..100.
- Adjust: `input_black`/`input_white` 0..1, `field` 0..200, `invert`, `bias` -100..100, `gain` -100..100, `gamma` 0.1..4, `output_black`/`output_white` 0..1.
- Sharpen: `sharpen_enabled`, `sharpen_amount` 0..500%, `sharpen_radius` 0..20 px (5-tap cross unsharp).
- Color: `gradient` (2..8 stops, default black→white), `gradient_hue` ±180°, `gradient_saturation` 0..200, `gradient_lightness` -100..100.
- Animation: `animation_mode` "Loop (Auto)" (default) or "Manual (Keyframe)"; `morph_amount` 0..100, `loop_duration` 0.1..60 s, `auto_drift_x`/`auto_drift_y` -5..5 tiles/s, `evolution` -50..50 (Manual), `offset_x_tiles`/`offset_y_tiles` -20..20.
- Blend: `mode` (Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light, Difference; default Normal), `mix_with_original` 0..100, `gpu_rendering` (parity only).
- Presets: `cloudy_drift`, `bubbly_cells`, `eroded_terrain`, `sharp_ridges_gold`, `cracked_stone`, `plasma_palette`, `manual_morph`, `terrace_contours`.
- Tips: for a pure noise map use `mode` Normal and `mix_with_original` 0 (default), with a black→white gradient for monochrome mattes. Use Screen/Overlay + Mix 15–30 to layer texture over footage. In Auto mode the loop is seamless over `loop_duration` when Auto Drift is 0; drift adds continuous pan. In Manual mode auto drift and loop are ignored: keyframe `evolution` and offsets. Preset `manual_morph` starts in Manual mode.
- Clean-room note: octaves capped 1..8; only octaves up to the configured count are evaluated. Mix with Original 100% skips noise generation and returns the source; Sharpen off takes the copy path. Auto loop uses a circular path in 3D noise space; gradient hue/sat use YIQ approximations; formula, fuel and approximations are in README.md.
