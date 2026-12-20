---
name: mainfx-bcc-damaged-tv
description: mainfx-bcc-damaged-tv usage notes for the NinoCut MainFX suite.
---

# BCC Damaged TV

Use `com.themikudev.mainfx.bcc_damaged_tv` for a deterministic CRT poor-signal look: rolling, tearing, edge distortion, RGB gun offsets, ghosting, degraded color, noise, scanlines, slanted lines and interference.

- Effect Controls: `control_type` (Auto default, Manual), `seed` (int 0..9999), `signal_strength` (0..100%, default 85; 100 = clean, lower = more damage), `breaking_frequency` (0..100%, tear bands), `max_signal_threshold` / `min_signal_threshold` (Auto bounds, default 90/35).
- Groups: Distorted Edge (`distorted_amount`, `edge_shapes`: Noise/Triangle/Sawtooth, `edge_jaggedness`); Degraded Color (`degraded_amount`, `degraded_to`: Black and White/Tint, `degraded_color`); Color Gun Offset (`red_offset`/`green_offset`/`blue_offset` vec2 [x,y] px, clamped -64..64); Ghosting (`ghost_strength`, `ghost_count` 0..2, `ghost_distance` 0..64 px); Noise (`noise_amount`, `noise_size`); Lines (`line_strength`, `line_direction`, `line_spacing`, `line_thickness`); Scanline Control (`scanline_thickness`, `scanline_spacing`, `scanline_smoothness`, `scanline_alpha`); Miscellaneous (`v_rolling_speed`, `v_rolling_offset`, `h_rolling_speed`, `h_rolling_offset`, `interference`, `mix_with_original`).
- Auto animates signal quality (between Min/Max thresholds), rolling (speed * time), scanline phase, noise (24 steps/s), line motion and interference; Manual freezes automatic animation and ignores speeds, leaving explicit offsets active.
- Presets: `classic_damaged_tv`, `lost_signal`, `clean_crt_manual`, `color_fringe`, `vertical_roll`, `teal_tint`, `subtle_broadcast`.
- Fuel: single shader, nearest repeat taps only. Base 4 fetches (R/G/B + alpha); ghosts add 3 luma fetches each (max 2 ghosts) => at most 8 fetches across 5 sample positions. Each effect early-outs at zero scaled amount; 3 hash3 for noise plus a few hash2 for edges/tears/interference. No CLI render fuel benchmark was run in this wave.
- Output: premultiplied RGBA8 at source dimensions, source alpha follows the displaced red-gun tap; Mix with Original blends back to the original. Clean-room approximation, not pixel-identical to Continuum.
