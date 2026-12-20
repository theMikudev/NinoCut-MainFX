---
name: mainfx-bcc-rack-focus
description: mainfx-bcc-rack-focus usage notes for the NinoCut MainFX suite.
---

# BCC+ Rack Focus

Use `com.themikudev.mainfx.bcc_rack_focus` for camera defocus with shaped lens bokeh highlights (polygon-to-circle aperture), matte-limited bokeh, diagnostic Matte/Aperture views and Mix with Original.

## Key parameters
- `view`: Output (default), Matte (bokeh-limiting luminance matte), Aperture (centered diagnostic of the bokeh kernel shape).
- Effect controls: `blur_x`, `blur_y` 0..100 px (default 25) with `blur_gang` (default on). Defocus = 5-tap separable Gaussian; aperture radius = 0.5*(BlurX+BlurY).
- Aperture Group: `blend` (Add, Screen; default Screen), `bokeh_brightness` 0..400% (default 100), `bokeh_facets` 3..12 (default 6), `bokeh_curvature` 0..100% (default 100 = round, 0 = polygonal), `bokeh_angle` -180..180 deg, `bokeh_color` (default #ffffff), `bokeh_blur` 0..100% (default 20; bokeh highlight softness).
- Matte Group: `matte_position` 0..100% (default 50), `matte_range` 0..100% (default 100 = whole frame), `mix_with_original` 0..100% (default 0), `gpu_rendering` (documented no-op).

## Presets
`classic_bokeh`, `hexagonal_bokeh`, `round_dream`, `octagonal_bokeh`, `anamorphic_streak`, `highlight_bokeh_only`, `aperture_pentagon`, `matte_view`.

## Notes
- 3 passes total (rf_h, rf_v, final shader); final shader uses center + at most 4 nearest outline taps for the aperture gather. Alpha preserved, RGBA8 source-sized output.
- Early-outs: copy in blur passes when a sigma <= 0.25 px; identity in Output view when both blur axes <= 0.25 px or Mix = 100; bokeh loop skipped when radius <= 0.25 px or Brightness = 0.
- Sparse 5-tap aperture gather, fixed highlight threshold 0.55..0.95 and all defaults are clean-room approximations (see README.md).
