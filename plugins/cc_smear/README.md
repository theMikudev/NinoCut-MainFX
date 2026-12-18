# CC Smear

NinoCut MainFX effect `com.themikudev.mainfx.cc_smear` (After Effects 27.0.1 Distort, Cycore CC Smear, catalog `fx-native-cc-smear`).

CC Smear warps a radial area around From toward To, stretching/smearing content there. From and To are normalized vec2 points, Reach scales the warp toward To (negative smears the opposite way, and small values let a far tracking point produce a subtle smear), and Radius sets the pixel radius of the affected circular area around From. Output is `rgba8`, same dimensions, premultiplied RGBA sampled bilinearly.

## Formula (explicit NinoCut definition)

Convert points to pixels: `F = (from.x*(W-1), from.y*(H-1))`, `T = (to.x*(W-1), to.y*(H-1))`, and `V = T - F`. Let `R = max(Radius, 1)` pixels and `k = clamp(Reach, -400, 400) / 100`.

For each output pixel `p = (x, y)`:

- **Radial coordinate:** `r = hypot(p.x - F.x, p.y - F.y)`, normalized radius `t = clamp(r / R, 0, 1)`.
- **Smooth falloff:** `w(t) = 1 - smoothstep(0, 1, t) = 1 - t^2 (3 - 2t)`. Thus `w(0)=1` with zero slope at the center, `w(1)=0` with zero slope at the radius boundary, and `w=0` for `r >= R` (pixels outside Radius are exact identity).
- **Inverse sampling coordinate:** `q = p - V * k * w(t)`. Equivalently, content is displaced by `+V * k * w(t)` from its source position toward To for positive `k`, opposite for negative `k`. At the From center the sample is pulled back by the full `k*V`; at the radius rim it is unchanged. If From = To, `V = 0` and the effect is identity.

The source is sampled bilinearly at `(q.x, q.y)` with clamped edge addressing after clamping `q` to `[0, W-1] x [0, H-1]`; premultiplied RGB and alpha warp together. The mapping is evaluated directly on the output pixel (a closed-form inverse pull warp with an output-space radial falloff), so there is no iteration and no loop.

## Defaults and limits (NinoCut choices)

Adobe/Cycore documents From, To, Reach (positive/negative, useful when To is a tracking point), and Radius, but does not publish numeric defaults, units, ranges, or alpha behavior. NinoCut defaults: From `[0.5, 0.5]`, To `[0.65, 0.5]`, Reach `100` (percent), Radius `100` (pixels). Ranges: Reach `-400..400` percent (clamped), Radius `1..4000` pixels (minimum 1 px enforced in the shader), From/To normalized vec2 (all keyframeable). No separate "Smear Amount", "Smear Percent", or "Tip Type" control is documented in the CC Smear controls table, so none is exposed. Limits: one pass, one bilinear tap per pixel, no iteration/supersampling, clamped (not transparent) sampling when `q` leaves the layer.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| from | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the radial smear area in normalized layer coordinates (0..1). Falloff is measured from this point. |
| to | vec2 | [0.65,0.5] | normalized vec2 (0..1 = layer) | Destination point in normalized layer coordinates (0..1). The vector To-From gives both the smear direction and the base drag distance scaled by Reach. |
| reach | float | 100 | -400..400 (percent) | Smear strength toward To in percent: 100 drags the From center by the full To-From vector, 0 is identity, negative values smear in the opposite direction, values beyond +/-100 extrapolate. Clamped to -400..400. |
| radius | float | 100 | 1..4000 (pixels) | Radius in pixels of the circular area around From that is warped. Full strength at the center fades smoothly to zero at this radius and outside it. |

## Presets

| Preset | Description |
| --- | --- |
| identity | Reach 0: no smear, exact source. |
| pull_right | Reach 100%, Radius 28 px: drags content near From 30% toward the right-hand To point. |
| pull_up | Reach 90%, Radius 26 px: smears content upward from lower-middle toward upper-middle. |
| negative_reach | Reach -100%: smears in the direction opposite To (pulls content left). |
| wide_diagonal | Reach 120%, Radius 42 px: wide diagonal smear toward upper right. |
| reach_override | To point far upper right but Reach only 35%: tracking-point use case where the actual smear is much smaller than the To-From distance. |
| small_radius | Reach 100%, Radius 14 px: small localized diagonal smear near the center. |

## Notes and limitations

- **Direction convention:** sampling is shifted by `-V*k*w`, so content appears dragged toward To for positive Reach and toward the opposite side for negative Reach. Reach 100% with From/To 0.15 apart moves the center tap by the full 0.15-layer vector, while the visible content displacement is slightly less because the falloff is evaluated at the output location.
- **Output-space falloff:** the falloff is evaluated at the output pixel `p` from From, giving a smooth, closed-form radial drag. It is not an iterative inverse of a source-space forward drag; large Reach values (or several stacked instances on the same/different points) create stronger or compound smears as intended.
- **Edges:** sampling is clamped to the layer edge, so a smear that pulls from outside the source repeats the border pixel rather than introducing transparency. Pixels beyond Radius are untouched.
- **Stacking:** multiple CC Smear instances can be stacked at different From/To positions to compound warps; there is no shading, lighting, or extra color handling, and alpha is warped with RGB.
- **Zero cases:** Reach 0 or From = To yields exact identity (bilinear tap at the integer pixel). Radius below 1 px is treated as 1 px.
