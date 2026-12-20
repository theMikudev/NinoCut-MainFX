---
name: mainfx-bcc-rgb-displacement-dissolve
description: mainfx-bcc-rgb-displacement-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC RGB Displacement Dissolve

Clean-room BCC RGB Displacement Dissolve (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_rgb_displacement_dissolve`. Implicit `source` is outgoing; required `--effect-input to=<image>` is incoming/reveal. Output is `rgba8`, same dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **Transition:** `completion` 0..100% (default 0); `animation` Percent Done|Auto.
- **RGB Misalignment Group:** `render_misalignment` bool (true); `misalignment_animation` Both (Misalignment Opacity|Red/Green/Blue Offset|Both); `misalignment_opacity` 100 (0..100%); `red_offset` [12,0]; `green_offset` [0,0]; `blue_offset` [-12,0] (pixels); `red_intensity`/`green_intensity`/`blue_intensity` 100 (0..200%); `reflect_edges` bool; `apply_mode` Normal (Normal|Add|Screen|Multiply|Overlay); `apply_mix` 100 (0..100%).
- **Displacement Map Group:** `pre_blur` 0 (0..100%); `blur_threshold` 0 (0..100%); `map_black_level` 0 (0..1); `map_white_level` 1 (0..1); `map_gamma` 1 (0.1..4).
- **Displacement Group:** `render_displacement` bool (true); `master_displacement` 100 (0..200%); `horiz_channel` Red (Red|Green|Blue|Luma|Alpha); `max_horiz_displacement` 60 (-500..500 px); `horiz_reference_level` 0.5 (0..1); `vert_channel` Green; `max_vert_displacement` 60; `vert_reference_level` 0.5.
- **Region Animation Group:** `region_animation` bool (true); `animation_type` Forward (Forward|Reverse); `region_type` Radial (Linear|Radial); `direction` 0 (-360..360 deg); `softness` 35 (0..100%); `center_point` [0.5,0.5]; `brightness_peak` 108; `contrast_peak` 108 (0..200%).
- **The Animation Tuning Group:** `ease_in` 0; `ease_mid` 0; `ease_out` 0 (0..100%); `dissolve_duration` 100 (0..100%).

## Presets

Eight presets: `start`, `quarter_shift`, `half_radial`, `half_linear`, `channel_split`, `reverse_center`, `plain_dissolve`, `full`.

## Clean-room notes

- 37 documented controls/notes in 5 groups plus working controls; no published defaults, ranges, formulas or presets. Defaults, bounds, source-as-map choice, the displacement formula, region matte coupling to dissolve progress, and channel-offset pixel units are clean-room approximations.
- Animation Type options Forward/Reverse and Region Type options Linear/Radial are clean-room option sets (official option list not provided). Apply Mode has five representative modes.
- `View Ease Curve` (HUD-only) and Continuum shared host controls are omitted.
- Pre Blur is a 5-tap cross kernel; Reflect Edges mirrors coordinates for out-of-frame channel samples, otherwise they are transparent.

## Fuel notes

Single pass, no buffers. Worst case 34 channel reads per active pixel: up to 5 map taps (20 reads), 8 center base reads, up to 6 split-channel reads; typical 14 reads. One bounded loop (<= 5). Endpoints skip all work. Inside 200M base + 1024 fuel per source pixel.

See README.md for behavior, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_rgb_displacement_dissolve --effect-preset half_radial --effect-params '{"completion":50}' --effect-input to=shot2.png`.
