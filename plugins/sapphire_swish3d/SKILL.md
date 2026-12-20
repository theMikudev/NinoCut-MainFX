---
name: mainfx-sapphire-sapphire-swish3d
description: mainfx-sapphire-sapphire-swish3d usage notes for the NinoCut MainFX suite.
---

# Swish3D

Use `com.themikudev.mainfx.sapphire_swish3d` for a two-input 3D perspective swish/dissolve transition with opposing transforms and warp blur or chroma fringing. Required image input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip).

## Key controls

- `progress` 0..1 (default 0.5); exact early-outs at effective 0 (source) and 1 (`to`). `transition_dir` Wipe Off to Bg / Wipe On from Bg; `auto_trans=true` uses frame/(duration*fps-1). `mode` Blur Warp (default) / Chroma Warp.
- Transforms: `z_dist` 0.001..16 (0.5), `rotate` degrees, `swivel`/`tilt` degrees, `perspective_amount` 0.25..4 (1), `shift` vec2 frame fractions, `scale` 0..2 (1), `scale_rel` vec2 (0..2, default [1,1]), `shear` vec2, `center` vec2 pivot. `rel_amp_from` (1) and `rel_amp_to` (-1) scale each clip movement; negative rel_amp_to moves To opposite From.
- Motion/fade: `motion_blur` 0..8 (1); `fade` From and To (default) / Only From / Only To; `fade_mid_time` 0..1 (0.5; 1 holds From opaque until the end, 0 shows To immediately); `slow_in`/`slow_out` 0..1 (0.5).
- Sampling/output: `wrap_from`/`wrap_to` No/Tile/Reflect (default); `brightness` (1), `mid_brightness` (1), `opacity` All Opaque/Normal (default)/As Premult.
- For a bold 3D push use dramatic_swivel; for color fringes use chroma_fringe; for a reveal over opaque footage use only_to_reveal or only_from_over.

## Presets

- `classic_swish`: Documented defaults at 50%: Z Dist 0.5, Motion Blur 1, Blur Warp, Rel Amp From 1 / To -1, From and To fade.
- `quarter_push`: 25% into a gentle perspective push with 20-degree swivel and slight tilt.
- `dramatic_swivel`: Mid-transition strong 3D swivel with tilt, deeper Z Dist and 1.6 perspective.
- `tilt_and_shear`: Tilt 35 degrees with diagonal shear, horizontal shift, 1.15 scale and rotation.
- `chroma_fringe`: Chroma Warp mode at Motion Blur 2.5 with a 28-degree swivel for radial RGB fringing.
- `only_to_reveal`: Only To fade with early Fade Mid Time 0.35, From scaling and swiveling while To fades in over it.
- `only_from_over`: Only From fade at Fade Mid Time 0.65: From rotates 25 degrees and shrinks over opaque To.
- `reverse_shrink`: Reverse direction at Progress 0.25 (75% effective), Z Dist 1.2, scale 0.8, rotation -18 degrees and tiled wraps.

## Clean-room limits and fuel

- Sapphire documents controls and defaults but not internal formulas. The Hermite Slow In/Out curve, sin(pi*e) envelope, perspective camera model and camera distance 2/Perspective Amount, power-based scale/Z Dist composition, power-law Fade Mid Time mapping, 3-tap temporal spacing and radial Chroma Warp offset are clean-room NinoCut choices.
- The documented Wrap From/To are per-axis X/Y popups; this clean-room implementation exposes one enum per clip applying to both axes. The documented Filter checkbox (adaptive resampling), Steps/Color1-3/White Balance spectrum controls and on-screen widget toggles (Show To/From Shift/Transform/Center) are omitted; all sampling is nearest (filter 0).
- The documented Relative Amp, Rotate, Swivel, Tilt, Shift and Shear ranges are "any"; NinoCut bounds them (Rel Amp -8..8, Rotate -1440..1440, Swivel/Tilt -720..720, Shift components -8..8, Shear components -4..4). Scale Rel components clamp to 0.0001..2, Z Dist 0.001..16, Perspective .25..4, Fade Mid Time 0..1.
- Sapphire shared controls (Mocha mask/tracking, OCIO color management, Load/Save Preset, host motion blur, effect camera) are not exposed.
- Single pass, no buffers/state, nearest input sampling only. Blur Warp uses 1 or 3 temporal taps; each tap performs the perspective/affine math twice (From and To) and reads at most 4 channels per clip = 8 reads, so at most 24 nearest reads per pixel. Chroma Warp uses one tap and at most 6 channel reads per pixel (green/alpha shared, red/blue offset). No unbounded loops. Host fuel = `min(2,000,000,000, 200,000,000 + width*height*1024)` in SDK 1.8.0; no manifest override.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_swish3d --effect-preset classic_swish --effect-input to=shot2.png`.
