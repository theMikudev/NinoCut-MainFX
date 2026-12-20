---
name: mainfx-bcc-color-spot
description: mainfx-bcc-color-spot usage notes for the NinoCut MainFX suite.
---

# BCC+ Color Spot

Use `com.themikudev.mainfx.bcc_color_spot` to tint footage with a photographic filter while leaving an adjustable elliptical spot at its normal color.

Key controls:
- Effect Controls: `view` ("Output" or "Spot" matte diagnostic), `color` (filter colour, default #e3a35c), `opacity` 0..100 (default 70), `preserve_highlights` 0..100 (default 40), `exposure_compensation` -4..4 stops (default 0).
- Spot group: `position_x`/`position_y` 0..1 (default 0.5/0.5), `aspect` 0.1..10 (>1 wider horizontally, <1 taller), `radius` 0..300 (% of frame half-diagonal, default 35), `falloff_radius` 0..200 (default 35), `falloff` 0..100 (default 50; shifts edge toward center), `invert` bool (default false), `mix_with_original` 0..100, `gpu_rendering` (parity only).
- Geometry: inner = radius - falloff*falloff_radius, outer = radius + (1-falloff)*falloff_radius; smoothstep spot matte 1 inside (protected) to 0 outside (filtered); invert flips the matte. View "Spot" shows white protected spot on black, premultiplied by source alpha.
- Formula: filtered = clamp(src * color * 2^exposure, 0, 1); weight = (1 - spot) * opacity/100 * [1 - preserve_highlights/100 * smoothstep(0.5,1,luma)] * (1 - mix_with_original/100); out = mix(src, filtered, weight). Alpha is preserved.
- Presets: `warming_spot`, `cooling_spot`, `red_enhancer`, `tobacco_spot`, `inverted_spot`, `tall_spot`, `spot_preview`.
- Tips: use `spot_preview` to frame the protected spot, then return to Output. Positive exposure_compensation adds back brightness lost through the filter. Invert turns the look into a center-filter/vignette style. Animate position/radius/falloff/opacity/color/mix with keyframes.
- Clean-room note: single pass, zero taps, O(1) per pixel. Output early-outs when opacity is 0, mix is 100, source alpha is 0, or the filter is neutral white with zero stops. Defaults, falloff split and filter maths are documented in README.md.
