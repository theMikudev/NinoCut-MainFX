---
name: mainfx-bcc-center-spot
description: mainfx-bcc-center-spot usage notes for the NinoCut MainFX suite.
---

# BCC+ Center Spot

Use `com.themikudev.mainfx.bcc_center_spot` to keep a movable, resizable center spot in focus while defocusing the surrounding background.

## Key parameters
- `view`: Output (default) or Spot (diagnostic matte: white = sharp spot, black = blurred background; ignores blur/mix).
- `position` vec2 (default [0.5, 0.5]), `size` 0..100% (default 30; radius = size/100 x half the shorter frame side), `aspect_ratio` -100..100 (negative wider, positive taller), `feather` 0..100% (default 40).
- `blur_x` / `blur_y` 0..100% (default 35) with `blur_gang` (default on; Blur Y follows Blur X). Radius = value/100 x 0.08 x min(width,height) px, capped at 128 px.
- `mix_with_original` 0..100% (default 0 = full effect). `gpu_rendering` is parity-only.

## Presets
`neutral_focus`, `portrait_spot`, `soft_oval`, `wide_rack_focus`, `heavy_background`, `anamorphic_blur`, `spot_matte_view`, `half_mix`.

## Notes
- Single pass, source-sized RGBA8, alpha preserved; zero blur or mix 100 early-outs in Output view.
- 5-tap nearest cross blur; spot shape and extra controls are clean-room approximations (see README.md).
