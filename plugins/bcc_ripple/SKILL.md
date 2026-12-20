---
name: mainfx-bcc-ripple
description: mainfx-bcc-ripple usage notes for the NinoCut MainFX suite.
---

# BCC+ Ripple

Use `com.themikudev.mainfx.bcc_ripple` (clean-room BCC+ Ripple) to simulate one to three auto-animated water ripples from origin points, summed into a single nearest-neighbour lookup per displaced pixel.

- Ripple 1 Group: `center1` (vec2, default [0.5,0.5]), `radius1` (1..4096 px, default 220), `height1` (-200..200 px, default 18), `perp_height1` (-200..200 px, default 0), `wave_width1` (1..1000 px, default 40), `speed1` (-20..20 cycles/s, default 0.5), `phase1` (-360..360 deg), `inside_radius1` (0..95 %, default 0), `falloff1` (1..100 %, default 35).
- Ripple 2/3 Groups: `enable2`/`enable3` (default false), `link_center2`/`link_center3` (default true = use Center Point 1), `center2`/`center3`, `radius2`/`radius3`, `height2`/`height3`, `perp_height2`/`perp_height3`, `wave_width2`/`wave_width3`, `speed2`/`speed3`, `phase2`/`phase3`, `inside_radius2`/`inside_radius3`, `falloff2`/`falloff3`.
- Waveform Group: `wave_shape` (`Sine` | `Triangle` | `Rounded` | `Square` | `Spectrum`), `wave_distortion` (-100..100 %, default 0), `twirl_perp` (`Off` | `On` | `Super Twirl` | `Hyper Twirl`), `intensity` (`Normal` | `Low` x0.1 | `Super` x10), `stretch` (-90..400 %, default 0), `stretch_angle` (-180..180 deg).
- Light Group (analytic, no extra lookups): `light_level` (0..200 %, default 0 = off), `light_color`, `light_angle`, `ambient_light` (0..200 %, default 100).
- Advanced: `edge_mode` (`Repeat` | `Transparent` | `Reflect` | `Wrap`, default `Repeat`), `mix_with_original` (0..100 %, default 0; > 0 adds one source read).
- Omitted: Film Glow Group, Lens Distortion Group, Light Width/Focus/Elevation/Blend Mode, Spectrum Hybrid/Blend Strength, Allow Resizing, GPU Rendering and shared host controls.
- Fuel: ripples with zero height, disabled ripples 2/3, pixels outside every radius and zero-net-displacement pixels cost 0 lookups; otherwise 1 nearest lookup (`filter = 0`, edge-mode wrap) for the sum of all ripples. No loops/multi-tap; HD-safe for 1.8.0 (default 1024 fuel/pixel). Light slope adds 2 shape evaluations per active ripple only when Light Level > 0.
- Presets: pond, wide_swell, triple_drop, cross_ripple, stretched_low, lit_water, square_wave, spectrum_ring.
- Example: `--effect-preset triple_drop` or `--effect-params '{"enable2":true,"link_center2":false,"center2":[0.3,0.3],"height2":16,"wave_width2":30,"twirl_perp":"On"}'`.
