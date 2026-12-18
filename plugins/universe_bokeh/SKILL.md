---
name: mainfx-universe-bokeh
description: mainfx-universe-bokeh usage notes for the NinoCut MainFX suite.
---

# Bokeh

Clean-room remake of Universe Bokeh (`com.themikudev.mainfx.universe_bokeh`, catalog `fx-rg-universe-bokeh`): shaped lens-blur bokeh on premultiplied RGBA with 19 bilinear disc taps (1 center + 6 inner + 12 outer).

Use it for out-of-focus background blur, shaped highlight bokeh, anamorphic squeeze looks, and focus pulls via keyframed Blur Amount or Camera Focus.

## Controls and defaults

- `shape`: Triangle, Square, Circle (default), Pentagon, Hexagon, Heptagon, Octogon, Star. Non-animatable.
- `blur_amount`: 0..1000, default 100. Local bokeh radius `R = blur_amount * 0.1` px. 0 = identity.
- `blur_angle`: 0..360 degrees, default 0 (clockwise on screen).
- `highlight_boost`: -100..100, default 60. Relative luminance weighting of bright taps (-100 flat blur, 0 neutral, +60 up to 2.5x, +100 sparkly up to 3.5x); normalized so uniform frames never brighten.
- `bokeh_ratio`: 0..100, default 50. 50 = round, lower = vertical stretch (0 -> 0.57 x 1.74), higher = horizontal stretch (100 -> 1.74 x 0.57), area-preserving.
- Camera Focus group (off by default): `camera_focus` on/off, `use_blur_map` on/off, `focal_length` 0..100 (default 50), `invert_blur_map`, `focus_position` [0.5, 0.5], `focus_size` 0..100 (default 35), `attenuation` 0..100 (default 37), `focus_aspect` -100..100 (default 0; -65 = circle, 0 = almond oval, +/-100 = straight-edged bands). When on: `R_local = R * map_factor * field_factor`; the focus field is sharp inside and blurred outside, graded by Attenuation.

## Optional map input

- `blur_map` (role map, optional): grayscale image passed with `--effect-input blur_map=map.png`. Used only when `camera_focus` and `use_blur_map` are true. White = more blur at Focal Length 0, dark = more blur at Focal Length 100; `invert_blur_map` flips it. Omitted map reads as black (M = 0). Pre-size the map to the layer (no resampling of the map's own dimensions).

## Presets

- `classic_circle` - default circular bokeh (Blur Amount 100, Highlight Boost 60).
- `hex_bokeh` - rotated hexagon, Blur Amount 240, Blur Angle 15, Highlight Boost 80.
- `star_sparkle` - 5-point star, Blur Amount 180, Highlight Boost 100.
- `anamorphic_wide` - Blur Amount 300, Bokeh Ratio 95 (wide).
- `tall_squeeze` - Octogon, Blur Amount 260, Bokeh Ratio 15 (tall).
- `flat_blur` - Blur Amount 150, Highlight Boost -100 (flat blur, no sparkle).
- `focus_field` - Camera Focus oval field (Size 30, Attenuation 37, Aspect 0), Blur Amount 300.
- `focus_band` - Camera Focus horizontal band (Size 45, Attenuation 50, Aspect 80, Focal Length 70), Blur Amount 320.

## Tips

- Keyframe `blur_amount` (with ease) for rack-focus blur ins/outs, or animate `focus_size`/`attenuation` with `camera_focus` on for breathing focus fields.
- Animate `bokeh_ratio` or `blur_angle` for rotating anamorphic bokeh; `highlight_boost` can be keyframed from -100 (flat) to +100 (sparkle).
- Edges clamp (replicate); alpha stays premultiplied and alpha is averaged without highlight gain.
- Limits: single pass, 19 fixed taps (76 bilinear channel fetches + up to 3 map reads per pixel), no extra passes, deterministic; isolated point highlights may show a discrete 19-tap cluster rather than a continuous disc. All presets and the default pass at 64x64 inside the host 200M fuel budget; larger frames can exhaust the host's per-call fuel limit (NinoCut 1.5.1 has no fuel override).
