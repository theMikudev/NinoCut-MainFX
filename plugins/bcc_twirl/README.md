# BCC Twirl

Clean-room NinoCut remake of the documented **BCC Twirl** effect (Boris FX Continuum 2027, category BCC Warp). The official documentation describes BCC Twirl as a warp that "rotates the image about a center point" creating a "spiral distortion", and documents four controls: **Process Alpha Only**, **Outside Soften**, **Inset** and **Aspect**. The centre/radius/angle controls and all numeric formulas, ranges and defaults are clean-room choices of this plugin (the consulted research notes summarise only the four listed controls).

## Behavior

For each output pixel `(x, y)`:

1. **Center / coordinates**: `cx = center.x * width`, `cy = center.y * height`, `dx = x - cx`, `dy = y - cy` (center defaults to [0.5, 0.5]).
2. **Aspect** `a` in -1..1: `sx = 1 + max(a, 0)`, `sy = 1 + max(-a, 0)`. Positive values stretch the twirl horizontally (x offsets divided by `1 + a`, so reach along X extends up to 2x at `a = 1`); negative values stretch it vertically.
3. **Normalized radius**: `q = hypot(dx / sx, dy / sy) / radius`. Pixels with `q >= 1` are outside the twirl and are returned unchanged (default source channels, zero lookups).
4. **Inset** `i` in -1..1:
   - `i >= 0`: peak position `q0 = min(i, 0.99)`. Rise `rise(q) = smoothstep(0, q0, q)` when `q0 > 0.001`, else `rise = 1`. Increasing positive Inset moves the peak displacement away from the center and produces an undistorted region in the center.
   - `i < 0`: `rise = 1` and the angle is scaled: `angle_eff = Twirl Angle * (1 + i)` (so -1 gives no twirl, "similar to reducing the Twirl Angle value").
5. **Radial falloff with Outside Soften** `s` in 0..1:
   - `linear_fall(q) = 1 - clamp((q - q0) / max(1 - q0, 0.0001), 0, 1)` (falls linearly from 1 at `q0` to 0 at `q = 1`)
   - `smooth_fall(q) = 1 - smoothstep(q0, 1, q)` (smoothstep S-curve falloff)
   - `fall(q) = mix(linear_fall, smooth_fall, s)`.
   - Weight `w(q) = rise(q) * fall(q)`; `s = 0` gives a sharper linear transition at the radius, `s = 1` a fully smoothed transition.
6. **Rotation**: `theta = radians(angle_eff) * w(q)`; the sample position is the offset vector rotated by `theta`:
   - `wx = cx + dx * cos(theta) + dy * sin(theta)`
   - `wy = cy - dx * sin(theta) + dy * cos(theta)`
   - Positive Twirl Angle rotates image content clockwise; negative counter-clockwise.
7. **Lookup**: **one nearest-neighbour lookup** (`filter = 0`, clamp wrap `0`) of RGBA at `(wx, wy)`.
8. **Process Alpha Only**: when true, only alpha is warped: the warped alpha is sampled at `(wx, wy)`, the original straight colour is recovered as `RGB / original_alpha` (0 if alpha is 0), and the output keeps that straight colour with premultiplied RGB = straight RGB * warped alpha. On opaque footage nothing changes.
9. **Mix with Original** (clean-room extension, 0..100 %): `out = mix(twirled, source, mix_with_original / 100)`; 0 = fully twirled, 100 = source.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| twirl_angle | float | 90 | -720..720 (degrees) | Rotation at peak displacement; positive clockwise, negative counter-clockwise. Clean-room control not listed on the summarized vendor page. |
| center | vec2 | [0.5, 0.5] | normalized coordinates | Twirl center (center.x * width, center.y * height). |
| radius | float | 150 | 0..4096 (px) | Twirl radius in pixels; outside pixels are returned unchanged. |
| outside_soften | float | 0.5 | 0..1 | 0 = linear outer falloff (sharper edge at the radius), 1 = smoothstep S-curve falloff. |
| inset | float | 0 | -1..1 | Positive: peak moves to q = inset with an undistorted center region. Negative: effective angle scaled by (1 + inset). |
| aspect | float | 0 | -1..1 | Positive stretches horizontally, negative stretches vertically. |
| process_alpha_only | bool | false | bool | Distorts only the alpha channel; straight RGB colour stays unchanged. |
| mix_with_original | float | 0 | 0..100 (%) | Clean-room extension: 0 = fully twirled, 100 = original source. |

## Output and alpha notes

- Output: `"formats": ["rgba8"], "dimensions": "same"`. Single shader pass, no extra passes or inputs.
- Input and output are premultiplied RGBA8. The warp samples the premultiplied RGBA channels directly; `Process Alpha Only` un-premultiplies and re-premultiplies so the underlying straight colour is unchanged while coverage is distorted.

## Caps, approximations and fuel

- **Nearest-neighbour sampling**: the single lookup uses `filter = 0` (nearest, clamp wrap) to keep HD fuel low. Strong angles, small radii or large `inset` values show blocky stair-stepping/aliasing instead of bilinear smoothing; this is a deliberate clean-room approximation.
- **Radial weight**: the vendor's exact twirl profile and the semantics of Outside Soften / Inset / Aspect are undocumented; the formulas above are clean-room interpretations (quadratic-like smoothstep rise/fall, linear/smoothstep blend for Outside Soften, scale factor 1+Inset for negative Inset, axis reach 1+|Aspect|).
- `radius` is clamped to 0..4096 px, `twirl_angle` to -720..720 deg, `inset`/`aspect`/`outside_soften` to their declared ranges, `mix_with_original` to 0..100.
- **Fuel**: pixels outside the radius cost 0 lookups (only `r,g,b,a` default source read); inside pixels cost 1 nearest 4-channel lookup and two trig calls (cos/sin); `process_alpha_only` adds 4 nearest source reads. Mix adds 4 nearest reads only when `mix_with_original > 0`. This keeps 1920x1080 within the host per-pixel fuel budget even at full-frame radius.
- **Clean-room extension**: `mix_with_original` is not among the four controls listed in the research notes for BCC Twirl; it is added for parity with the other MainFX BCC plugins.

## Presets

- `gentle`: Twirl Angle 45, Radius 200, Outside Soften 0.5.
- `vortex`: Twirl Angle 270, Radius 300, Outside Soften 0.25.
- `ring_twirl`: Twirl Angle 180, Radius 320, Inset 0.55, Outside Soften 0.8.
- `anamorphic`: Twirl Angle 120, Radius 260, Aspect 0.6.
- `alpha_only`: Process Alpha Only on, Twirl Angle 180, Radius 200.
- `reverse`: Twirl Angle -180, Radius 220, Outside Soften 0.7.
- `negative_inset`: Twirl Angle 240, Inset -0.5, Radius 250.
- `vertical_stretch`: Twirl Angle 150, Radius 280, Aspect -0.5, Outside Soften 0.4.
