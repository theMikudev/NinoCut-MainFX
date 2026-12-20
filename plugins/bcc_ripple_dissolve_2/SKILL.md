---
name: mainfx-bcc-ripple-dissolve-2
description: mainfx-bcc-ripple-dissolve-2 usage notes for the NinoCut MainFX suite.
---

# BCC Ripple Dissolve 2

Clean-room BCC+ Ripple Dissolve (BCC Transitions) transition. Plugin id: `com.themikudev.mainfx.bcc_ripple_dissolve_2`. Implicit `source` is outgoing; required `--effect-input to=<image>` is incoming/reveal. Output is `rgba8`, same dimensions. Exact progress 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **Transition:** `completion` 0 (0..100); `animation` Percent Done (Percent Done|Auto).
- **Center Point 1 Group:** `point1_anim` Center (Center|Manual Pct Done); `center1` [0.5,0.5]; `center1_start` [0.15,0.5]; `center1_end` [0.85,0.5]; `center1_ease` 30 (0..100).
- **Center Point 2 Group:** `point2_anim` Center (Center|Manual Pct Done); `center2` [0.28,0.64]; `center2_start` [0.2,0.7]; `center2_end` [0.8,0.3]; `center2_ease` 30 (0..100).
- **Center Point 3 Group:** `point3_anim` Center (Center|Manual Pct Done); `center3` [0.74,0.36]; `center3_start` [0.8,0.25]; `center3_end` [0.25,0.75]; `center3_ease` 30 (0..100).
- **Ripple 1 Group:** `r1_radius_peak` 100 (1..300); `r1_height` 40 (0..300); `r1_perpendicular_height` 15 (0..300); `r1_wave_width` 30 (1..200); `r1_width_pct_increase` 25 (0..300); `r1_speed` 55 (-300..300); `r1_speed_decel` 35 (0..100); `r1_phase` 0 (-360..360); `r1_inside_radius` 0 (0..100); `r1_falloff` 55 (0..100).
- **Ripple 2 Group:** `ripple2_enable` false; `ripple2_link_center` false; `r2_radius_peak` 80 (1..300); `r2_height` 28 (0..300); `r2_perpendicular_height` 12 (0..300); `r2_wave_width` 24 (1..200); `r2_width_pct_increase` 15 (0..300); `r2_speed` 70 (-300..300); `r2_speed_decel` 25 (0..100); `r2_phase` 60 (-360..360); `r2_inside_radius` 10 (0..100); `r2_falloff` 50 (0..100).
- **Ripple 3 Group:** `ripple3_enable` false; `ripple3_link_center` false; `r3_radius_peak` 65 (1..300); `r3_height` 22 (0..300); `r3_perpendicular_height` 8 (0..300); `r3_wave_width` 19 (1..200); `r3_width_pct_increase` 10 (0..300); `r3_speed` 85 (-300..300); `r3_speed_decel` 20 (0..100); `r3_phase` 120 (-360..360); `r3_inside_radius` 15 (0..100); `r3_falloff` 45 (0..100).
- **Global Group:** `global_radius` 100 (10..300); `global_height` 100 (10..300); `global_perp_height` 100 (10..300); `global_wave_width` 100 (10..300); `global_phase` 0 (-360..360).
- **Waveform Group:** `waveform_shape` Sine (Sine|Triangle|Square|Sawtooth|Circle|Semi-Circle|Uncircle|Half-Sine|Spectrum Hybrid); `spectrum_hybrid` 0 (0..140); `spectrum_blend_strength` 0 (0..100); `wave_distortion` 0 (-100..100); `twirl_perp_height` Off (Off|On|Super Twirl|Hyper Twirl); `intensity` Normal (Low|Normal|Super); `stretch` 0 (0..100); `stretch_angle` 0 (-180..180).
- **Light Group:** `light_level` 60 (0..400); `light_color` #fff4d6; `light_width` 35 (0..100); `light_focus` 55 (0..100); `light_angle` 45 (-360..360); `light_elevation` 70 (0..200); `ambient_light` 100 (0..200); `light_blend_mode` Screen (Add|Screen|Multiply|Overlay|Soft Light|Hard Light).
- **Film Glow Group:** `glow_enable` false; `glow_intensity` 60 (0..400); `glow_color` #ffffff; `glow_radius` 30 (0..100); `glow_radius_x` 100 (0..200); `glow_radius_y` 100 (0..200); `glow_desaturation` 20 (0..100); `glow_threshold` 70 (0..100); `glow_red` 100 (0..200); `glow_green` 100 (0..200); `glow_blue` 100 (0..200).
- **Extras Group:** `pin_width` 20 (0..100); `apply_ripple_to` Dissolve (Dissolve|Outgoing|Incoming|Incoming and Outgoing|Off); `apply_scale` 100 (0..300).
- **Color Correct Group:** `color_correct_enable` true.
- **Color Correct:** `hue` 0 (-180..180); `saturation` 100 (0..400); `brightness` 0 (-100..100); `contrast` 100 (0..400); `gamma` 1 (0.1..4); `temperature` 0 (-100..100); `cyan_magenta` 0 (-100..100); `red` 100 (0..400); `green` 100 (0..400); `blue` 100 (0..400).
- **Animation Tuning Group:** `ease_in` 0 (0..100); `ease_mid` 35 (0..100); `ease_out` 0 (0..100); `dissolve_duration` 100 (0..100).

## Presets

8 presets: `start`, `half_pond`, `twin_ripples`, `triple_cascade`, `hybrid_spectrum`, `outgoing_only`, `traveling_origin`, `full`.

## Clean-room notes

- Documentation lists 142 controls across 15 groups without defaults, ranges, formulas or presets; this remake implements a clean-room representative subset (101 parameters). Defaults, bounds, tap counts, waveform formulas and the light/glow model are clean-room choices.
- Omitted documented controls: Secondary Film Glow sub-group, Lens Distortion warp group (only Pin Width and Apply Ripple Scale/To are kept under Extras Group), Edge Mode, HUD/host-only controls (OSC Enable, View Ease Curve, GPU Rendering), the host Layer to Reveal popup and Continuum shared host controls; the reveal layer is always the required `to` input.
- Waveform formulas are clean-room definitions: Triangle = 1-4|frac(phase/2pi)-0.5|, Square = +/-1, Sawtooth = 2*frac-1, Circle = 2*sqrt(1-(2frac-1)^2)-1, Semi-Circle = sqrt(1-(2frac-1)^2), Uncircle = negative Semi-Circle, Half-Sine = sin on the first half-cycle else 0; the 14 spectra are three-harmonic sine mixes.
- Twirl Perp Height multipliers are clean-room choices (On 1+1.5*r/peak, Super Twirl 1+3*r/peak, Hyper Twirl 1+5*r/peak, clamped radius ratio 0..2).
- Film Glow uses a single 9-tap ring gather on the mixed inputs rather than separate passes on the warped output; light and glow are computed analytically in the same shader.
- Auto animation uses NinoCut sequence length (duration x fps); dissolve_duration and ease_mid are included as clean-room working controls consistent with the suite.

## Fuel notes

Single pass, no buffers/passes. Apply Ripple To is branch-bound to 8 nearest channel taps (source + `to`) in every mode; enabled ripples add closed-form math with no taps; optional Film Glow adds one bounded 9-tap loop (centre + 8-tap ring, 72 channel reads). Endpoint early-outs skip all work. Well inside 200M base + 1024 per source pixel.

See README.md for behavior details, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_ripple_dissolve_2 --effect-preset half_pond --effect-params '{"completion":50}' --effect-input to=shot2.png`.
