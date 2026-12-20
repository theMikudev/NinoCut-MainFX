---
name: mainfx-bcc-displacement-dissolve
description: mainfx-bcc-displacement-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Displacement Dissolve

Use `com.themikudev.mainfx.bcc_displacement_dissolve` for a clean-room BCC+ Displacement Dissolve: a timed dissolve hidden beneath an auto-animated displacement effect with optional timed glitch. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip); optional `--effect-input map=<image>` for Map Layer = Map Input (falls back to procedural noise when absent). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass everything).
- Map Transform Group: `crop` 0..50 (0), `position` vec2 (-1..1, [0,0]), `scale_x`/`scale_y` 0.1..4 (1), `rotate` -180..180 (0), `shear_x`/`shear_y` -100..100 (0), `anchor` vec2 0..1 ([0.5,0.5]), `map_transform_edge_mode` Transparent | Repeat | Reflect | Wrap (Repeat).
- Map Processing Group: `pre_blur` 0..100 (0; 5-tap cross, 100 = 8% of min dimension), `blur_threshold` 0..100 (0), `map_black_level` 0..1 (0), `map_white_level` 0..1 (1), `map_gamma` 0.1..4 (1).
- Displacement Group: `displacement` 0..200 (100), `horiz_channel`/`vert_channel` Red | Green | Blue | Alpha | Luma | White (Red/Green), `horiz_displacement`/`vert_displacement` -500..500 px (60), `horiz_reference_level`/`vert_reference_level` 0..1 (0.5), `red_amount`/`green_amount`/`blue_amount`/`alpha_amount` 0..200 (100), `disp_edge_mode` Transparent | Repeat | Reflect | Wrap (Reflect).
- Glitch Group: `glitch_on` (false), `global_seed` 0..9999, `glitch_intensity` 0..100 (50), `intensity_randomness`/`interval_randomness` 0..100 (0), `glitch_duration` 1..30 frames (3), `duration_randomness` 0..100 (0), `duration_mode` Actual | Average (Actual), `glitch_interval` 1..60 frames (8), `glitch_edge_mode` Zero | Tile | Reflect | Clamp (Reflect).
- Block Damage Group: `block_damage_intensity` 0..100 (50), `block_min_intensity` 0..100 (0), `block_run_length` 0..100 (50), `block_size` 8..256 px (48), `pattern_amount`/`pattern_opacity` 0..100 (0).
- Shift Group: `shift_intensity` 0..100 (50), `shift_peak_position` 0..100 (50), `line_duplication` 0..100 (0), `shift_amount` 0..100 (50; 100 = 12% width), `shift_density` 0..100 (50), `shift_run_length` 0..100 (50), `shift_skew` -100..100 (0), `shift_jitter` 0..100 (30).
- Pinning Group: `map_layer` Source | To | Map Input | Procedural Noise (Source), `procedural_scale` 0.5..16 (3), `noise_seed` 0..9999 (0), `apply_to` Dissolve | Outgoing | Incoming | Incoming and Outgoing | Off (Dissolve).
- Color Correct Group: `color_correct_enable` (true), `hue` -180..180, `saturation` 0..400 (100), `brightness` -100..100, `contrast` 0..400 (100), `gamma` 0.1..4 (1), `temperature` -100..100, `cyan_magenta` -100..100, `red`/`green`/`blue` 0..400 (100).
- Animation Tuning Group: `ease_in`, `ease_mid`, `ease_out` 0..100 (0), `dissolve_duration` 0..100 (100).

## Presets
`half_default`, `glitch_peak`, `glitch_blocks_only`, `noise_flow`, `outgoing_only`, `opposing_layers`, `map_transform`, `transparent_warm`, `plain_grade`, `full`.

## Notes
- Single shader pass; nearest sampling; bounded loops (map pre-blur <= 5 taps, layer reads <= 8 channels). Constant bounded fuel, inside the host budget.
- Clean-room approximations: inverse transform chain (single Crop, small-angle shear, no corner pin/camera), glitch timing/band/block formulas, `glitch_interval` helper, simplified pattern/duration-mode, envelope scaling and numeric defaults/ranges are MainFX choices; OSC Enable, GPU Rendering and shared host controls omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_displacement_dissolve --effect-preset noise_flow --effect-params '{"completion":50}' --effect-input to=shot2.png`.
