# CC Radial Blur

NinoCut MainFX effect `com.themikudev.mainfx.cc_radial_blur` (After Effects 27.0.1 / Cycore CC, Blur & Sharpen, catalog `fx-native-cc-radial-blur`). Output is `rgba8`, same dimensions, premultiplied RGBA.

CC Radial Blur blurs pixels around a user-positioned Center in zoom-style or rotation-style patterns. The Type menu selects Straight Zoom, Fading Zoom, Centered Zoom, Rotate, Scratch or Rotate Fading.

## Formula (explicit NinoCut definition)

Let `C = (cx * width, cy * height)` with `(cx, cy) = Center`, pixel `P = (x, y)`, `dx = x - cx`, `dy = y - cy`, `r = hypot(dx, dy)`, `Rmax = hypot(max(cx, W-1-cx), max(cy, H-1-cy))` (at least 1), and fade `f = 1 - clamp(r / Rmax, 0, 1)`. The sample count is `K = clamp(round(Quality), 4, 24)` and `u_i = i / (K - 1)` for `i = 0..K-1`. All samples use bilinear premultiplied RGBA with clamped edges; the result is the arithmetic mean of the K samples. Amount 0 returns the source unchanged.

- **Straight Zoom**: outward unit vector `u = (dx, dy) / max(r, 0.0001)`; samples `P + u * u_i * Amount` along a constant-length radial segment of Amount pixels starting at the pixel. Positive Amount radiates outward from Center, negative inward.
- **Fading Zoom**: same outward samples but with length scaled by the edge fade: `P + u * u_i * Amount * f`. Pixels near the center get the full zoom streak; toward the layer edges the streak shrinks smoothly to zero.
- **Centered Zoom**: symmetric in-and-out zoom: `P + u * (u_i - 0.5) * Amount`, so each pixel is blurred equally inward and outward around itself without drifting the layer.
- **Rotate**: one-direction rotation sweep from the pixel across `radians(Amount)` degrees: sample `C + R(angle) * (dx, dy)` for `angle = u_i * sweep`. Positive Amount rotates clockwise on screen (y-down coordinates), negative counter-clockwise. Sample coordinates are advanced with the incremental rotation recurrence `cs' = cs*cos(step) - sn*sin(step)`, `sn' = cs*sin(step) + sn*cos(step)`.
- **Scratch**: symmetric back-and-forth rotation between -Amount/2 and +Amount/2 degrees: `angle = (u_i - 0.5) * radians(Amount)`, like scratching a record. The sign of Amount does not change the result.
- **Rotate Fading**: one-direction rotation like Rotate, but the local sweep is scaled by the edge fade: `angle = u_i * radians(Amount) * f`. Positive Amount is clockwise, negative counter-clockwise; rotation fades to none toward the layer edges.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_type | enum | "Straight Zoom" | Straight Zoom, Fading Zoom, Centered Zoom, Rotate, Scratch, Rotate Fading | Pattern used around Center. |
| amount | float | 20 | -360..360 (px for zoom, degrees for rotate) | Signed zoom span or rotation sweep. 0 = identity. |
| quality | int | 12 | 4..24 (samples) | Number of uniformly spaced taps averaged. Lower is faster with visible steps; higher is smoother. |
| center | vec2 | [0.5, 0.5] | normalized vec2 (0..1 = layer) | Zoom/rotation center; multiplied by layer width and height. |

## Defaults, ranges and NinoCut choices

After Effects documents the six Types and the roles of Amount, Quality and Center, but not numeric defaults, ranges or the internal sampling formulas. NinoCut uses: Amount default 20, range -360..360 (pixels for zoom types, degrees for rotate types); Quality int 4..24, default 12 (the sample cap that keeps per-pixel work bounded); Center normalized with default [0.5, 0.5]; Type default Straight Zoom. Rotate, Scratch and Rotate Fading share the same Amount slider; zoom types use it as a pixel length. The Fading variants are implemented as an edge-distance fade `f` applied to the sweep length, and Straight/Centered Zoom differ by one-sided vs symmetric sampling.

## Limits

- At most 24 bilinear source samples per pixel (Quality cap 24), 4 fixed channel taps each; bounded loops only.
- Edges are clamped (no repeat/transparent border); alpha and premultiplied RGB are blurred together.
- Rotation happens in pixel space, so non-square pixels rotate elliptically.
- The fade radius `Rmax` is measured from Center to the farthest layer corner; centering outside the layer still works with clamped sampling.

## Presets

- **straight_zoom**: 24 px Straight Zoom, Quality 12.
- **fading_zoom**: 60 px Fading Zoom, Quality 16.
- **centered_zoom**: 40 px Centered Zoom, Quality 14.
- **rotate_cw**: Rotate +45 degrees (clockwise), Quality 16.
- **rotate_ccw**: Rotate -90 degrees (counter-clockwise), Quality 20.
- **scratch**: Scratch 60 degrees symmetric, Quality 16.
- **rotate_fading**: Rotate Fading 180 degrees, off-center [0.35, 0.45], Quality 16.
- **offcenter_zoom**: Straight Zoom 80 px from [0.3, 0.35], Quality 20.
