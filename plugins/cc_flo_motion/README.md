# CC Flo Motion

NinoCut MainFX effect `com.themikudev.mainfx.cc_flo_motion` (After Effects 27.0.1 Distort, Cycore CC Flo Motion, catalog `fx-native-cc-flo-motion`).

CC Flo Motion produces a two-knot vortex distortion: Knots 1 and Knots 2 are two reference points and Amount 1 / Amount 2 pull the layer into a knot (positive) or push it out (negative). Finer Controls multiplies both Amounts by 20, Falloff controls how concentrated the vortex is, Tile Edges mirror-tiles samples beyond the layer for seamless edges, and Antialiasing samples sub-pixel taps. Output is `rgba8`, same dimensions, premultiplied RGBA warped together.

## Formula (explicit NinoCut definition)

Adobe documents the controls qualitatively (two knots, pull/push Amounts, Finer Controls x20, mirrored Tile Edges, Falloff 0 = highest concentration .. 10 = nearly no falloff) but not the internal mapping. NinoCut uses this closed-form two-knot inverse vortex (pixel centers at integer coordinates, y down):

- **Parameters:** `K1 = (Knots 1.x * W, Knots 1.y * H)`, `K2 = (Knots 2.x * W, Knots 2.y * H)`, sensitivity `m = 20` when Finer Controls is on else `1`, `a1 = Amount 1 * m`, `a2 = Amount 2 * m`, `s = 0.05 + 0.25 * Falloff`, reference radius `Rref = max(0.5 * hypot(W, H), 1)`.
- **One knot inverse map** (center `K`, amount `a`) applied to a coordinate `q`:
  - `d = q - K`, `r = hypot(d.x, d.y)`, normalized radius `t = r / Rref`.
  - Falloff weight `w = 1 / (1 + (t / s)^2)`: at Falloff 0 (s = 0.05) only points very close to the knot move; at Falloff 10 (s = 2.55) the weight stays close to 1 across the whole frame.
  - Effective strength `g = a * w`.
  - Radial factor `f = max(0, 1 + 0.35 * g)`: positive g moves the sample outward (`f > 1`) so content is pulled/sucked into the knot; negative g moves it inward (`f < 1`) so content is pushed/blown out. The radius factor never becomes negative.
  - Swirl angle `theta' = atan2(d.y, d.x) + 0.25 * g` (radians), giving the vortex twist coupled to the pull/push strength.
  - Result `q' = K + (cos(theta'), sin(theta')) * r * f`.
- **Two knots:** for each sample position, first apply the Knot 1 inverse map, then the Knot 2 inverse map to its result. Both knots act independently and compose; setting Amount 2 = 0 leaves only Knot 1 active.
- **Sampling:** bilinear source lookup. Tile Edges on uses mirror wrapping (seamless mirrored tiles past the layer edges). Tile Edges off samples only inside `[0, W-1] x [0, H-1]` (clamped at the edge) and returns transparent outside.
- **Antialiasing:** Low = 1 tap at the pixel center; Medium = 4 taps at offsets (+/-0.25, +/-0.25) px; High = 5 taps at (0, 0), (+/-0.35, 0), (0, +/-0.35) px. Every tap evaluates both knots and is averaged.

## Defaults and NinoCut choices

Adobe does not publish numeric defaults or ranges. NinoCut defaults: Finer Controls off, Knots 1 [0.3, 0.5], Knots 2 [0.7, 0.5], Amount 1 = 5, Amount 2 = 0, Falloff 5, Tile Edges on, Antialiasing Low. Amounts are bounded to -10..10 (with Finer Controls on the effective range is -200..200), Falloff 0..10, knots are normalized 0..1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| finer_controls | bool | false | bool | When on, increases the sensitivity of Amount 1 and Amount 2 by a factor of twenty (a setting of 20 with Finer Controls on equals 1 with it off). |
| knot1 | vec2 | [0.3,0.5] | normalized vec2 (0..1 = layer) | First reference point (knot) in normalized layer coordinates (0..1 = layer extents). This is where distortion at Knot 1 is centered. |
| knot2 | vec2 | [0.7,0.5] | normalized vec2 (0..1 = layer) | Second reference point (knot) in normalized layer coordinates (0..1 = layer extents). |
| amount1 | float | 5 | -10..10 (x) | Vortex strength at Knot 1. Positive values pull (suck) the layer into the knot, negative values push (blow) it out. Multiplied by 20 when Finer Controls is on. |
| amount2 | float | 0 | -10..10 (x) | Vortex strength at Knot 2. Positive values pull the layer into the knot, negative values push it out. Multiplied by 20 when Finer Controls is on. |
| falloff | float | 5 | 0..10 | How quickly the vortex fades with distance from its knot. 0 = highest concentration (effect confined close to the knot); 10 = nearly no falloff (effect reaches the whole frame). |
| tile_edges | bool | true | bool | When on, distorted source samples outside the layer mirror-tile seamlessly past the layer edges. When off, samples outside the layer bounds are transparent. |
| antialiasing | enum | "Low" | Low, Medium, High | Low: one bilinear sample per pixel. Medium: four sub-taps (+/-0.25 px grid). High: five sub-taps (center plus +/-0.35 px cross). Each sub-tap evaluates the full two-knot mapping. |

## Limits and edge cases

- Closed form, no iterative tile loops: cost is 1/4/5 taps x 2 knots x 4 bilinear channel samples per pixel.
- Extremely large effective amounts (Finer Controls on with Amounts near +/-10) compress content into the knot, producing strong magnification and aliasing; raise Antialiasing or lower the Amount.
- The fixed output frame does not grow; with Tile Edges off, pixels whose source sample leaves the layer become transparent.
- Alpha is warped together with premultiplied RGB.

## Presets

- **default**: Amount 1 = 5 pull at Knot 1 (left-center), Knot 2 neutral, mirrored edge tiling.
- **pull_left**: Stronger pull into the left knot with tighter falloff.
- **push_left**: Negative Amount 1 blows the layer out from the left knot.
- **twin_vortex**: Two opposite knots: pull on Knot 1 and push on Knot 2, centered.
- **gentle_spread**: High falloff spreads a mild pull across the whole frame.
- **finer_swirl**: Finer Controls on with Amount 1 = 0.4 (effective strength 8), smooth High antialiasing.
- **clipped_edges**: Tile Edges off: out-of-bounds samples become transparent.
