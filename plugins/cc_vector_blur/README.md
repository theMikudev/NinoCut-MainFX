# CC Vector Blur

NinoCut MainFX effect `com.themikudev.mainfx.cc_vector_blur` (After Effects 27.0.1 / Cycore CC, Blur & Sharpen, catalog `fx-native-cc-vector-blur`). Output is `rgba8`, same dimensions, premultiplied RGBA.

CC Vector Blur uses a Vector Map (a second image) to define a vector field and blurs the source along that field. The map is supplied with the required input `map`: `--effect-input map=<image>`. Renders without it are rejected by the host.

## Required input

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| map | map | yes | Vector Map image (--effect-input map=<image>). The selected Property is read from it; sampled bilinearly in its native pixel space at layer coordinates (clamped). Pre-size the map to the layer size for predictable alignment. |

## Property extraction

At each map sample, stored premultiplied R, G, B, A are bilinearly interpolated. Red/Green/Blue return the stored (premultiplied) R/G/B; Alpha returns A. Straight RGB is recovered as (R,G,B)/A (0 when A = 0) for the computed properties:

- **Luminance**: Rec.709 luminance `0.2126*R + 0.7152*G + 0.0722*B` of straight RGB, clamped 0..1.
- **Lightness**: HSL lightness `(max(R,G,B) + min(R,G,B)) / 2`.
- **Saturation**: HSV saturation `(max - min) / max` (0 when max = 0).
- **Hue**: normalized hue 0..1: 0 for red, 1/3 green, 2/3 blue, wrapping with `mod(..., 6) / 6`.

## Formula (explicit NinoCut definition)

Let F(x, y) be the selected scalar property of the map. Map Softness first blurs F with a separable 5-tap Gaussian (weights `exp(-0.5*k^2)`, k = -2..2) using `sigma = Map Softness / 2` pixels, clamped edges; Map Softness 0 leaves F unchanged. The final shader evaluates the field at the current pixel and averages exactly 9 uniformly spaced bilinear premultiplied source samples (offsets `u_i = i / 8`, i = 0..8) with clamped edges. Amount 0 returns the source unchanged. The field at the pixel is rotated by Angle Offset in every type (positive = clockwise on screen).

- **Natural**: G = central-difference gradient of the smoothed field G = (dF/dx, dF/dy) (one-pixel central differences, bilinearly interpolated from the gradient pass). Direction is the normalized gradient rotated by Angle Offset (fallback (1, 0) when the gradient is zero). Local half-length = `0.5 * Amount * clamp(|G| * 64 * Ridge, 0, 1)`, so flat areas fade toward no blur and steeper slopes blur longer. Samples lie on `P + dir * t`, `t` uniformly in [-half, +half].
- **Constant Length**: same gradient direction as Natural with the same zero-gradient fallback, but half-length = `0.5 * Amount` regardless of slope magnitude (straight strength, no fading).
- **Perpendicular**: same as Natural (including the slope fade and Ridge gain) but the direction is the gradient rotated 90 degrees: `(-dF/dy, dF/dx)` normalized (fallback (0, 1) for zero gradient), then rotated by Angle Offset, so blur follows contours around hills.
- **Direction Center**: direction angle `theta = radians(Angle Offset) + 2*pi*Revolutions*F` where Revolutions is the Ridge Smoothness/Revolutions value; vector `(cos theta, sin theta)`. Vector length does not vary; samples are `P + v * (u_i - 0.5) * Amount`, blurring symmetrically in both directions from the pixel.
- **Direction Fading**: same angle formula and unit vector as Direction Center, but one-way samples `P + v * u_i * Amount` (only along the vector direction).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| type | enum | "Natural" | Natural, Constant Length, Perpendicular, Direction Center, Direction Fading | How the vector field is derived from the Vector Map. |
| amount | float | 20 | 0..200 (pixels) | Blur extent along the vector field. 0 = identity. |
| angle_offset | float | 0 | -360..360 (degrees) | Rotates the vector field (positive = clockwise on screen). |
| ridge_smoothness_revolutions | float | 1 | 0.1..8 | Slope-to-length gain for Natural/Perpendicular; field revolutions (angle = 2*pi*value*F) for Constant Length and Direction types. |
| property | enum | "Luminance" | Red, Green, Blue, Alpha, Luminance, Lightness, Hue, Saturation | Map channel/value used as the scalar field. |
| map_softness | float | 0 | 0..20 (pixels, sigma = value/2) | 5-tap separable Gaussian softening of the scalar field before vector derivation. |

## Defaults, ranges and NinoCut choices

After Effects documents the five Types, the eight Property choices and the roles of Amount, Angle Offset, Ridge Smoothness/Revolutions, Vector Map and Map Softness, but not numeric defaults, ranges or the field math. NinoCut uses: Type default Natural; Amount default 20, range 0..200 px; Angle Offset default 0, range -360..360 degrees; Ridge Smoothness/Revolutions default 1.0, range 0.1..8; Property default Luminance; Map Softness default 0, range 0..20 px. NinoCut defines Ridge Smoothness as a slope-magnitude gain `|G| * 64 * Ridge` for Natural/Perpendicular (the map value 0..1 has no intrinsic ridge height) and uses it as revolutions for the direction types. Blur length for Natural/Perpendicular/Constant Length is in pixels; Direction types use the same Amount in pixels as the vector length.

## Limits

- Fixed 9 samples along the vector per pixel (no quality slider), plus 5+5 scalar-field taps and 4 gradient taps computed once per pixel in passes. Fuel use is constant per pixel.
- The field is evaluated at the current pixel only; the blur line is straight per pixel and does not curve along the map inside one sample run.
- Three rgba32f render passes (map_h, map_v, grad) plus the final shader = 4 of the allowed 8 passes.
- Edges are clamped; alpha is blurred together with premultiplied RGB.
- NinoCut cannot read extra-input dimensions; the map is sampled 1:1 at layer pixel coordinates with clamped edges.

## Presets

- **natural_soft**: Natural, Luminance, Amount 24, Map Softness 2.
- **constant_streak**: Constant Length, Luminance, Amount 40, Map Softness 2.
- **perpendicular_flow**: Perpendicular, Luminance, Amount 36, Ridge 1.5, Map Softness 3.
- **direction_center**: Direction Center, Luminance, Amount 32, Revolutions 1, Map Softness 2.
- **direction_fading**: Direction Fading, Luminance, Amount 36, Revolutions 1, Map Softness 2.
- **red_twist_center**: Direction Center, Red, Amount 28, Angle Offset 30, Revolutions 2.
- **hue_fading**: Direction Fading, Hue, Amount 30, Revolutions 1.5.
- **alpha_natural**: Natural, Alpha, Amount 20, Map Softness 0.
