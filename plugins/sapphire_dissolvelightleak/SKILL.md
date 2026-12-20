---
name: mainfx-sapphire-dissolvelightleak
description: mainfx-DissolveLightLeak usage notes for the NinoCut MainFX suite.
---

# DissolveLightLeak

Use `com.themikudev.mainfx.sapphire_dissolvelightleak` for transitions between source (first clip) and required image input to (second clip). Required input: `--effect-input to=<image>`.
- `progress` 0..1; exact effective 0/1 early-outs return source/`to`. `transition_dir` reverses; `auto_trans=true` ramps by frame; `slow_in`/`slow_out` (0.2/0.2) ease the curve; `dissolve_speed` (11) accelerates only the clip crossfade while the leak still spans the whole transition.
- Leak look: `transition_brightness` (1.5), `scale_lights` (1.1), `transition_scale_mode` No|Size Up Down|Size Up|Size Down, `elements_min_size`/`elements_max_size`, `color`, `hue_shift`, `saturation`, `gamma`, `speed`, `shift` vec2, `flicker_amp/freq`, `random_motion/frequency`, `seed`.
- Elements 1-3: `elementN_enable`, `sizeN`, `rel_heightN`, `brightnessN`, `speedN`, `angleN`, `centerN` vec2, `outer_colorN`/`mid_colorN`/`center_colorN`, `midpointN`, `softnessN`, `noise_ampN`, `noise_freqN`, `noise_freq_rel_yN`, `noise_detailN` (1..4 fBm octaves), `noise_boilN`. Elements 1/2 on, 3 off by default.
- Combine & output: `bg_brightness`, `combine` Screen|Add|Leaks Only, `affect_alpha`, `offset_darks`, `glow_brightness` (0.5), `glow_width` (0.4), `glow_threshold` (0.8), `opacity` Normal|All Opaque|As Premult.
- Fuel: 2 passes, no state; up to 3 elements with 4-octave fBm each; final glow is a fixed 5-tap cross. Exact early-outs skip the final glow work. Approximate visual remake, not bit-exact.
- Presets: start, quarter_warm_rise, half_defaults, half_cool_cyan, half_add_bright, half_leaks_only, half_element3_streak, half_flicker_grain, three_quarter_fast, reverse_half, full.
- Presets: start, quarter_warm_rise, half_defaults, half_cool_cyan, half_add_bright, half_leaks_only, half_element3_streak, half_flicker_grain, three_quarter_fast, reverse_half, full.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolvelightleak --effect-preset half_defaults --effect-input to=shot2.png`.
