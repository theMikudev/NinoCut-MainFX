---
name: mainfx-bcc-waves-dissolve
description: mainfx-bcc-waves-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Waves Dissolve

Clean-room BCC+ Waves Dissolve (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_waves_dissolve`. Implicit `source` is the outgoing clip; required `--effect-input to=<image>` is the incoming clip. Output `rgba8` at source dimensions. Exact `progress` 0 returns source, 1 returns `to` via early-outs (before easing, waves, grade or extra taps).

## Parameters
- **Transition:** `progress` 0..1 (default 0); `animation` Percent Done|Auto.
- **Waves Group 1/2/3 (21):** `wN_enable` (only wave 1 on by default), `wN_height` (-400..400 px; 32/20/12), `wN_perp_height` (0/8/0), `wN_width` (140/90/56 px), `wN_speed` (cycles/s; 0.6/0.9/-0.7), `wN_direction` (deg; 0/38/-32), `wN_phase`.
- **Waveform (8, shared):** `wave_shape` Sine|Triangle|Square|Sawtooth|Half Sine; `spectrum_hybrid` 0..100; `spectrum_blend_strength` 50; `wave_distortion` 0..100; `intensity` Low|Normal|Super; `peak_point` -100..100; `decay_distance` 0..100; `decay_ratio` 50.
- **Global Group (6):** `global_height`, `global_perp_height`, `global_width` (10..400), `global_speed` (defaults 100); `global_direction`, `global_phase` (deg).
- **Lights Group (6):** `light_level` 0..100 (default 0 = off), `light_color` #ffffff, `light_width` 50, `light_focus` 50, `ambient_light` 15, `light_blend_mode` Overlay|Add|Screen|Soft Light|Multiply.
- **Chromatic Separation Group (8):** `chromatic_on` bool (default false), `spread` 0..100 (default 25), `spectral_blend` 0..100, `samples` int 2..8, `red_amount`/`green_amount`/`blue_amount`/`alpha_amount` 0..200 (Advanced Sub-Group).
- **Pinning Group (10):** `edge_pin` None|All Edges|Left Edge|Right Edge|Top Edge|Bottom Edge|Center, `edge_pin_width` px; `pinN_position` vec2, `pinN_strength` 0..100, `pinN_range` 0..200, `pinN_center` 0..100.
- **Edge Mode:** `edge_mode` Transparent|Repeat|Reflect (default)|Wrap; `apply_waves_to` Dissolve (default)|Outgoing|Incoming|Incoming and Outgoing|Off.
- **Color Correct Group (10):** `hue` -180..180 deg; `saturation`, `brightness`, `contrast`, `gamma`, `temperature`, `cyan_magenta`, `red`, `green`, `blue` -100..100 (all 0).
- **Animation Tuning Group (5):** `ease_in`, `ease_mid`, `ease_out` 0..100; `mix_with_original` 0..100; `gpu_rendering` no-op.

## Presets
`start`, `quarter_waves`, `half_waves`, `three_quarter_waves`, `full`, `half_outgoing`, `half_incoming`, `both_directions`, `dissolve_off`, `prismatic_dissolve`, `lit_surface`, `triple_wave_swell`, `warm_film`, `auto_ease`.

## Clean-room notes
- Official docs publish control names only (no defaults, ranges, waveform/blend option lists or formulas). All concrete values and option lists are clean-room approximations; Waveform controls are shared across the three waves; `Apply Waves To = Dissolve` warps both clips at the displaced coordinate before mixing; chromatic positions are fixed (+1/+0.3/-1/+0.5) with no Bias; light relief projects displacement on a fixed upper-left light.
- Animate `progress` with ease keyframes or use `animation:"Auto"`. Example: `--effect-plugin com.themikudev.mainfx.bcc_waves_dissolve --effect-preset half_waves --effect-input to=shot2.png`.

## Fuel notes
Single pass, no buffers/passes. Endpoints skip everything. Default mid-transition: wave sum + one bilinear tap per clip (unwarped clips use a single nearest tap). Chromatic adds 7 taps + 4 taps x samples per warped clip only when enabled; spectral_blend 0 skips the loop. Disabled waves/light/chromatic skip their work; inside the 200M base + 1024/source-pixel host budget for defaults and presets.

See README.md for parameter table, approximations and build commands.
