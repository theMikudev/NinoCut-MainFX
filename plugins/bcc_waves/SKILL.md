---
name: mainfx-bcc-waves
description: mainfx-bcc-waves usage notes for the NinoCut MainFX suite.
---

# BCC Waves

Clean-room BCC+ Waves (BCC Warp) 3-wave distortion. Plugin id: `com.themikudev.mainfx.bcc_waves`. Single input `source`; output `rgba8` at source dimensions. No extra inputs.

## Parameters
- **Effect controls:** `view` Output|Grid|Grid over Source (diagnostic 48 px grid in displaced space); `mix_with_original` 0..100 (100 = exact source early-out); `gpu_rendering` no-op.
- **Waves Group 1/2/3 (21):** each `wN_enable`, `wN_height` (-400..400 px, defaults 32/20/12), `wN_perp_height`, `wN_width` (px, 140/90/56), `wN_speed` (cycles/s, 0.6/0.9/-0.7), `wN_direction` (deg, 0/38/-32), `wN_phase`. Only wave 1 is enabled by default.
- **Waveform (8):** `wave_shape` Sine|Triangle|Square|Sawtooth|Half Sine; `spectrum_hybrid` 0..100; `spectrum_blend_strength` 50; `wave_distortion` 0..100; `intensity` Low|Normal|Super; `peak_point` -100..100; `decay_distance` 0..100; `decay_ratio` 50.
- **Global Group (6):** `global_height`, `global_perp_height`, `global_width` (10..400), `global_speed` (percent, default 100 each); `global_direction` deg; `global_phase` deg.
- **Lights Group (6):** `light_level` 0..100 (default 0 = off), `light_color` #ffffff, `light_width` 50, `light_focus` 50, `ambient_light` 15, `light_blend_mode` Overlay|Add|Screen|Soft Light|Multiply.
- **Chromatic Separation Group (8):** `spread` 0..100 (default 0 = off), `bias` -100..100, `spectral_blend` 0..100, `samples` int 2..8 (default 4), `red_amount`/`green_amount`/`blue_amount`/`alpha_amount` 0..200 (Advanced).
- **Pinning Group (10):** `edge_pin` None|All Edges|Left Edge|Right Edge|Top Edge|Bottom Edge|Center, `edge_pin_width` px; Point Pin 1/2: `pinN_position` vec2, `pinN_strength` 0..100 (default 0), `pinN_range` 0..200 (% of min dim), `pinN_center` 0..100.
- **Edge Mode:** `edge_mode` Transparent|Repeat (default)|Reflect|Wrap.

## Presets
`gentle_ripple`, `triple_swell`, `flag_triangle`, `rainbow_prism`, `relief_light`, `center_pin_ripple`, `super_waves`, `grid_view`.

## Clean-room notes
- Official docs publish control names only; defaults/bounds/waveform set/blend set/dispersion channel positions/grid spacing are clean-room approximations. Lights shading projects the displacement field on a fixed upper-left light (no surface normals). Chromatic separation blends 3 discrete taps with a triangular multi-sample spectral reconstruction (samples capped 8).
- Speed is driven deterministically by frame `time`, so no keyframes are needed for motion; animate `global_speed` or `global_phase` for sweeps. Example: `--effect-plugin com.themikudev.mainfx.bcc_waves --effect-preset triple_swell --effect-params '{"w1_height":40,"edge_mode":"Reflect"}'`.

## Fuel notes
Single pass, no buffers. Base: wave sum + 1 bilinear tap. Chromatic adds 7 taps plus 4 taps x samples (max 8) only when spread > 0 and spectral_blend > 0. Disabled waves/light skip work; inside the 200M base + 1024/source-pixel host budget for defaults.

See README.md for parameter table, approximations and build commands.
