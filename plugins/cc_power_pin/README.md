# CC Power Pin

NinoCut MainFX effect `com.themikudev.mainfx.cc_power_pin` (After Effects 27.0.1 Distort, Cycore CC Power Pin, catalog `fx-native-cc-power-pin`). Output is `rgba8`, same dimensions, premultiplied RGBA.

CC Power Pin maps the layer into an arbitrary quadrilateral using four corner pins (Top Left, Top Right, Bottom Left, Bottom Right) with projective perspective, optional reversal (Unstretch) and per-side Expansion of the pinning target area. Unlike the plain bilinear Corner Pin effect, it uses a true inverse homography at Perspective 100%.

## Formula (explicit NinoCut definition)

All pins are normalized vec2 coordinates (0..1 spans the layer; default unit square). Let pin corners be TL, TR, BL, BR in output normalized coordinates and `(pn, qn) = (x/(W-1), y/(H-1))` for an output pixel.

**Homography.** The unit square `(u, v) in [0,1]^2` maps to the pin quad by `H = [[a, b, c], [d, e, f], [g, h, 1]]`:

- `A1 = TRx - BRx`, `B1 = BLx - BRx`, `C1 = TLx - TRx - BLx + BRx`
- `A2 = TRy - BRy`, `B2 = BLy - BRy`, `C2 = TLy - TRy - BLy + BRy`
- `det2 = A1*B2 - A2*B1`; if `|det2| > 1e-12`: `g = (C1*B2 - C2*B1)/det2`, `h = (A1*C2 - A2*C1)/det2`, else `g = h = 0` (affine parallelogram fallback)
- `a = TRx*(g+1) - TLx`, `b = BLx*(h+1) - TLx`, `c = TLx`, `d = TRy*(g+1) - TLy`, `e = BLy*(h+1) - TLy`, `f = TLy`.

The inverse `H^-1` is computed in closed form from the adjugate of H: for output `(pn, qn)`, `w = i20*pn + i21*qn + i22`; if `|w| > 1e-9`, `(U, V) = ((i00*pn + i01*qn + i02)/w, (i10*pn + i11*qn + i12)/w)`, else the pixel is outside. `det = a*i00 + b*i10 + c*i20`; if `|det| <= 1e-12` the map is degenerate and output is transparent.

**Bilinear fallback (Perspective 0%).** `B(u, v)` is the bilinear blend of the four pins: `(1-u)(1-v)TL + u(1-v)TR + (1-u)v BL + uv BR`. For normal direction the inverse bilinear map is solved with up to 8 Newton iterations starting at `(pn, qn)` (singular Jacobian keeps the current estimate).

**Perspective blend.** `p = Perspective / 100` in 0..1 blends pin-domain coordinates: `coords = mix(bilinear_coords, homography_coords, p)`. At 100% (default) only the closed-form inverse homography is evaluated (Newton is skipped); at 0% only bilinear mapping is used; intermediate values interpolate between them.

**Expansion.** Let `l = Left/100`, `r = Right/100`, `t = Top/100`, `b = Bottom/100`, `spanx = 1 + l + r`, `spany = 1 + t + b`. The pin-domain square is expanded to `[-l, 1+r] x [-t, 1+b]`: pin-domain coordinates `(U, V)` map to source `u = (U + l)/spanx`, `v = (V + t)/spany`. Positive expansion enlarges the target area so the layer's corners land outside the pins; negative expansion shrinks it. If `spanx <= 0.0001` or `spany <= 0.0001` the output is transparent.

**Normal vs Unstretch.**

- **Unstretch off (default):** output pixel `(pn, qn)` -> `(U, V)` via inverse map (homography, bilinear, or blend) -> source `u = (U + l)/spanx`, `v = (V + t)/spany`. The layer is distorted to the pins.
- **Unstretch on:** the pins are reversed: output pixel -> pin-domain `(U, V) = (-l + spanx*pn, -t + spany*qn)` -> source `(u, v)` via the forward map `mix(B(U, V), H(U, V), p)`. The source region at the pins is mapped onto the layer boundaries. If the forward homography denominator is near zero, the sample is marked outside.

**Sampling.** If `0 <= u <= 1` and `0 <= v <= 1` (checked with a 0.0005 tolerance, then clamped to 0..1), the premultiplied source is sampled bilinearly at `(u*(W-1), v*(H-1))` with clamped edges; otherwise the pixel is transparent `(0, 0, 0, 0)`. RGB and alpha map together.

## Defaults, ranges and NinoCut choices

Adobe documents the control names (Top Left/Right, Bottom Left/Right, Perspective 0-100%, Unstretch, Expansion Top/Left/Right/Bottom %) but not numeric defaults or expansion ranges. NinoCut defaults: pins at the unit-square corners (identity), Perspective 100%, Unstretch off, all four Expansions 0%. Ranges: Perspective 0..100, Expansion -100..500% (negative shrinks). Pins are normalized 0..1 (AE uses layer pixel coordinates).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| top_left | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Output position (normalized 0..1 = layer bounds) of the top-left corner pin. |
| top_right | vec2 | [1,0] | normalized vec2 (0..1 = layer) | Output position of the top-right corner pin. |
| bottom_left | vec2 | [0,1] | normalized vec2 (0..1 = layer) | Output position of the bottom-left corner pin. |
| bottom_right | vec2 | [1,1] | normalized vec2 (0..1 = layer) | Output position of the bottom-right corner pin. |
| perspective | float | 100 | 0..100 (percent) | Perspective applied when pinning: 100% is natural projective perspective (inverse homography); 0% (Off) reduces perspective distortion as much as possible using bilinear corner-pin mapping. Values in between blend the pin-domain coordinates. |
| unstretch | bool | false | bool | Reverses the pins: instead of distorting the layer to the pins, the pin quad is mapped forward onto the layer boundaries (source is sampled at the forward pin map). |
| expansion_top | float | 0 | -100..500 (percent) | Expands (positive) or shrinks (negative) the pinning target area at the top by this percentage of the quad height. |
| expansion_left | float | 0 | -100..500 (percent) | Expands or shrinks the pinning target area at the left by this percentage of the quad width. |
| expansion_right | float | 0 | -100..500 (percent) | Expands or shrinks the pinning target area at the right by this percentage of the quad width. |
| expansion_bottom | float | 0 | -100..500 (percent) | Expands or shrinks the pinning target area at the bottom by this percentage of the quad height. |

## Limits and edge cases

- Twisting or crossing the pins can make the quad non-convex or self-intersecting; H is still evaluated and produces folded or mirrored regions (the manual likewise warns that twisting pins gives unexpected results).
- Degenerate quads (zero-area/collinear), zero-size triangles, or expansion spans `<= 0` produce transparent output where marked invalid by the epsilon guards above.
- Fixed output frame: content mapped outside the source unit square is clipped to transparency; AA is bilinear only.
- Fuel: at Perspective 100 the default normal path is a closed-form inverse homography plus one bilinear lookup (no loops). Perspective < 100 adds an 8-iteration Newton loop for the bilinear inverse; all presets fit the 200M fuel budget at 64x64 (verified with NinoCut 1.5.1). Measured limit: at 256x256 the Perspective 0 preset keystone_flat exceeds 200M fuel because of the Newton loop, while Perspective 100 presets (for example expanded_pins) still render.

## Presets

- **identity**: Unit-square pins, natural perspective, no expansion.
- **keystone**: Top narrower than bottom with natural projective perspective.
- **keystone_flat**: Same trapezoid pins with Perspective 0 (bilinear corner-pin fallback).
- **skew**: Skewed parallelogram.
- **tilted_card**: Four arbitrary pins forming a tilted perspective card.
- **expanded_pins**: Inset pins with 30% expansion on all four sides so the layer grows past the pins to fill the frame.
- **shrunk_target**: Negative -15% expansion shrinks the target area inside the pins, leaving a transparent border.
- **unstretch_card**: Unstretch on: the pin quad (central 60% of the source) is mapped forward onto the full layer boundary.
