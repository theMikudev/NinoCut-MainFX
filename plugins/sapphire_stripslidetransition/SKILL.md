---
name: mainfx-sapphire-sapphire-stripslidetransition
description: mainfx-sapphire-sapphire-stripslidetransition usage notes for the NinoCut MainFX suite.
---

# StripSlideTransition

Use `com.themikudev.mainfx.sapphire_stripslidetransition` for a two-input strip slide transition with Slide Off, Slide On and Side by Side styles. Required image input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip).

## Key controls

- `amount` 0..1 (default 0.5); exact early-outs at effective 0 (source) and 1 (`to`). `transition_dir` Wipe Off to Bg / Wipe On from Bg; `auto_trans=true` ramps by frame/(duration*fps-1).
- `style`: Slide Off (default), Slide On, Side by Side. `motion_blur` 0..20 (default 0.3) gives up to 4 trailing nearest taps; `strip_size` 0.01..1 (0.1), `randomize_size` 0..1, `strip_angle` -360..360, `strip_shift` -100..100, `speed` 1..1000 (10), `slow_start` 0..1 (1), `order` Top Down/Bottom Up/Random/Center Out/Edges In, `seed` 0..1000 (0.123).
- `opacity`: All Opaque, Normal (default), As Premult. `crop_top/bottom/left/right` 0..8192 px; `wrap`: No (default), Tile, Reflect.
- Use Slide Off for the classic reveal of `to`; Side by Side for a split strip whip; crop+Tile for edge-artifact hiding. Keep strip_size/strip_angle/speed static while animating amount.

## Presets

- `classic_slide_off`: Documented defaults at 50%: Slide Off, strip size 0.1, speed 10, slow start 1, motion blur 0.3, Top Down.
- `smooth_wave`: Low speed with many overlapping strips in a smooth ripple and extra motion blur.
- `slide_on_fast`: Incoming strips slide on quickly over the outgoing clip with minimal blur.
- `side_by_side_half`: Outgoing and incoming strips slide next to each other at the midpoint.
- `center_burst`: Center Out order with tilted strips, randomized widths and strong slow start.
- `random_shuffle`: Random order with strongly varied strip sizes and a reverse tilt.
- `edges_in_vertical`: Vertical strips closing in from both edges with Bottom Up/Edges In order.
- `reverse_wave_crop`: Reverse direction (Wipe On from Bg) at Amount 0.25 with tiled 100 px crop borders and slow wave timing.

## Clean-room limits and fuel

- Sapphire documents controls, modes and defaults but not internal formulas. Strip layout, timing curve, span, 4-tap shutter kernel, crop-domain wrap and compositing equations are clean-room NinoCut choices.
- The documented Crop controls have a default of 0 and range 0 or greater; NinoCut bounds them to 8192 px and clamps each side to 49% of the clip axis, and exposes Wrap as No/Tile/Reflect.
- Strip Shift, Speed and Speed-related bounds are bounded (-100..100 strips, 1..1000, Slow Start 0..1) whereas the vendor lists some as any. All sampling uses nearest lookup (filter 0) only.
- Sapphire shared controls (Mocha mask/tracking, OCIO color management, Load/Save Preset, host motion blur, effect camera) are not exposed.
- Single pass, no buffers/state, nearest input sampling only. At most 4 motion-blur taps; each tap reads at most 4 channels of source + 4 channels of to = 32 nearest reads per pixel (20 in Slide Off/Slide On when both clips share the loop, 32 for Side by Side), no other loops. Host fuel = `min(2,000,000,000, 200,000,000 + width*height*1024)` in SDK 1.8.0; no manifest override.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_stripslidetransition --effect-preset classic_slide_off --effect-input to=shot2.png`.
