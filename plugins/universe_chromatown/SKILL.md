---
name: mainfx-universe-chromatown
description: mainfx-universe-chromatown usage notes for the NinoCut MainFX suite.
---

# ChromaTown

Clean-room remake of Universe ChromaTown (`com.themikudev.mainfx.universe_chromatown`, catalog `fx-rg-universe-chromatown`): warps/blurs an image into pseudo light rays along a Start-to-End trajectory with colored subdivisions. Output `rgba8`, same dimensions, premultiplied.

## Controls and defaults

- **Style**: `chroma_style` = Chromatic Spectrum (default), Start/End Colorize, Start/End Fill.
- **Trajectory**: `falloff` = None, Smooth In, Smooth Out, Smooth In/Out (default); `falloff_gamma` 0..100 (50, exponent = v/50, 0 = uniform); `completeness` 0..100 (100); `completeness_center` -100..100 (0); `completeness_capped` (true); `quality` 0..100 (30 -> 7 taps, max 12 at 60+).
- **Chromatic Spectrum**: `chroma_tint` -100..100 (0; -100 desaturates start, +100 desaturates end).
- **Start/End Color**: `color_interp` RGB or LAB; `color_normalization` 0..100% (0); `swap_start_end` (false, swaps colors/amounts).
- **Start / End groups**: `*_color` (#ff4d4d / #4d7dff), `*_color_amount` 0..100 (100), `*_position` vec2 [0.5,0.5], `uniform_*_scale`, `*_scale` (100 start, 140 end), `*_scale_x`/`*_scale_y` (100), `*_rotation` (-360..360 deg), `*_lens_distortion` -100..100, `*_blur` 0..100 (10 start, 20 end).
- **Coloring**: `colorfulness` 0..300% (100), `alpha` 0..100% (100).
- **Output**: `repeat_edges` (true = wrap), `linear_gamma` (false), `composite_original` = None/Screen/Add/Behind/In Front, `draw_overlay` (false; draws Start/End rings, dots and crosshairs in the render).

## Presets

- `spectrum_rays`, `chromatic_bloom`, `dual_colorize`, `solid_fill_echo` (documented 20/60%..150/200% + -35/75 deg style examples), `twisted_ribbon`, `partial_echo_in_front`, `rainbow_streak_screen`.

## Tips

- Set Start and End positions apart (e.g. [0.25,0.3] -> [0.8,0.7]) for diagonal trails; keep both at [0.5,0.5] with different scales for radial zoom rays.
- Start/End Fill with `composite_original` = Behind or In Front suits text/alpha layers; Screen/Add glow over footage.
- `completeness` < 100 shortens the trail; pair with `completeness_center` for partial echoes. Turn `completeness_capped` off to extrapolate transforms beyond Start/End.
- Clean-room: trajectory accumulation is an original approximation of the undocumented ray algorithm; blur is a radial sweep; max 12 bilinear taps.
- Fuel: 16 bilinear memory taps per step (4..12 steps) per pixel; LAB helpers only for Start/End styles.

- Fuel note: Start/End CIELAB endpoints are converted once outside the trajectory loop (reduces per-step cost); verified all presets/default pass at 64x64 on CLI 1.8.0 (dual_colorize and twisted_ribbon fixed from fuel exhaustion).
