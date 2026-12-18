# CC Scale Wipe

NinoCut MainFX effect `com.themikudev.mainfx.cc_scale_wipe` (After Effects 27.0.1 Transition -> Cycore -> CC Scale Wipe, catalog `fx-native-cc-scale-wipe`). Two-input transition: **source** is the outgoing layer, **`to`** (`--effect-input to=<image>`) is the incoming image. Combines a swipe and zoom: the outgoing image is scaled about a center along a direction and shrinks away (or enlarges onto) the frame.

## Behavior and formulas

- **Controls**: Scale (0..200%), Center (normalized vec2, default [0.5, 0.5]) and Direction (degrees, 0 = horizontal X axis, 90 = vertical Y axis). The After Effects/Cycore manual lists exactly these three controls for CC Scale Wipe.
- `k = clamp(Scale, 0, 200) / 100`. Center in pixels `(cx, cy) = (Center.x*width, Center.y*height)`. Unit axis `d = (cos(Direction), sin(Direction))`, perpendicular `n = (-d.y, d.x)`.
- For output pixel `p`, let `rel = p - center`, `along = rel·d`, `perp = rel·n`. The forward layer mapping is `p = center + (k * along_src) * d + perp_src * n`; inverting it gives the source lookup:
  - `s = center + (along / k) * d + perp * n`.
  - `k = 1` is the identity (source only). `k < 1` squeezes the source along `d` into a band of fraction `k` around Center while keeping full extent along `n`, exposing `to` on both sides of the band. `k > 1` magnifies the source along `d` (source only, zoomed).
- **Coverage**: source is shown where the mapped coordinate lies inside the frame. For `k > 1` the magnified source always covers the frame, so `cov = 1`. For `k < 1`, let `din = min(sx, width-1-sx, sy, height-1-sy)`; coverage `cov = clamp(din + 0.5, 0, 1)`, a 1-source-pixel anti-aliased edge. If `k <= 0.0001` (Scale 0) coverage is 0 (`to` only); near `k = 1` coverage is 1 and the source is sampled directly.
- **Output**: premultiplied RGBA `mix(to, sourceSample(sx, sy), cov)` with bilinear source sampling (coordinates clamped, masked out by coverage outside the scaled source).
- **Animating the wipe**: animate Scale from 100 down to 0 to wipe the source away and reveal `to`; animate 0 to 100 for the reverse (`to` swiped away onto the source).

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Outgoing image. |
| to | image | required | Incoming image revealed where the scaled source does not cover. |

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| scale | float | 100 | 0..200 (percent) | Scale factor of the outgoing layer along Direction: 100 = unchanged (source only), below 100 shrinks the source toward Center revealing the to image, 0 = fully collapsed (to only), above 100 enlarges the source. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Normalized center of the scaling (0..1 across the frame; 0.5,0.5 is frame center). |
| direction | float | 0 | -360..360 (degrees) | Axis along which the source is scaled: 0 = horizontal (X axis), 90 = vertical (Y axis). |

## Presets
- **half_horizontal**: Scale 50, horizontal axis, frame center.
- **quarter_vertical**: Scale 25, vertical axis, frame center.
- **diagonal_zoom**: Scale 35, Direction 45 deg, Center [0.45, 0.50].
- **zoom_in**: Scale 140 (magnified source, still source only).
- **fully_revealed**: Scale 0 (to image only).

## Notes and limits
The After Effects/Cycore documentation lists Scale, Center and Direction, and notes there is no Completion control, no defaults, ranges or units; NinoCut defines Scale as a 0..200% factor (default 100%), Center normalized (default [0.5, 0.5]) and Direction in degrees (default 0), with the inverse scaling math above as a documented NinoCut implementation choice. Direction is animatable; Scale and Center are animatable parameters. Cost is closed-form: one bilinear source tap + one bilinear to tap per pixel.
