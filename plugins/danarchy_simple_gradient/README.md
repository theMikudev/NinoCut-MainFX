# Simple Gradient

NinoCut MainFX clean-room effect `com.themikudev.mainfx.danarchy_simple_gradient` (Digital Anarchy Simple Gradient approximation, slug `danarchy_simple_gradient`, type effect).

## Clean-room note

Digital Anarchy Simple Gradient is a free two-color gradient plug-in created during the development of Light Wrap Fantastic as a simpler masking tool. The public product page describes two gradient colors, a center point/Position, a Width dial, a Direction dial with immediate feedback, and a switch to a circular gradient, intended for masks and gradient-driven filters. It publishes no manual, exact labels, defaults, ranges, units or formulas. Every formula, constant, range, default and preset here is an original clean-room choice; no vendor code, presets or assets were used.

## Behavior

- **Generator**: the effect replaces the image with a two-color gradient on the full frame and does not read the source pixels. `width` and `height` are used only to convert normalized Center Point and the Width percentage into pixels; there are zero input taps.
- **Extent**: `span = max(width, height) * clamp(width_param, 1, 200) / 100` px. Width is relative to the larger layer dimension, so the gradient scales consistently on landscape and portrait frames.
- **Linear mode** (`circular = false`): pixel-center offset from Center Point is `dx = (x+0.5) - center_x*width`, `dy = (y+0.5) - center_y*height`. With `a = radians(clamp(direction, -180, 180))`, the projection is `p = dx*cos(a) + dy*sin(a)` and `t = clamp(p/span + 0.5, 0, 1)`. Color A sits at `p = -span/2`, Color B at `p = +span/2`, and the center line through Center Point is `t = 0.5`. Because image y points down, direction 0 runs left-to-right (A left, B right), 90 runs top-to-bottom (A top, B bottom), and positive angles rotate clockwise on screen.
- **Circular mode** (`circular = true`): `t = clamp(hypot(dx, dy) / max(span*0.5, 0.001), 0, 1)`. Color A is at Center Point and Color B is reached at radius `span/2`; Direction is ignored. Width 100% therefore gives a radius of 50% of the larger layer dimension.
- **Color and alpha**: both endpoint colors are clamped to 0..1 and premultiplied by their own alpha before linear interpolation: `out_premul = mix(A_premul, B_premul, t)`, `out_alpha = mix(A_alpha, B_alpha, t)`. With opaque colors the output is opaque RGBA8; with translucent colors the result is premultiplied. The gradient replaces the source rather than multiplying it.
- **Early-outs**: if the two endpoint colors (including alpha) are identical within 0.00001 total channel difference, the constant Color A field is emitted immediately. Clamped `t = 0` and `t = 1` regions return the premultiplied endpoints directly; only interior pixels run the mix. Width is clamped to 1..200% and span is floored at 0.001 px so projection never divides by zero.
- **Determinism**: per-pixel arithmetic only; no loops, input taps, hash noise, state or clock. Animatable color/center/width/direction parameters make the gradient easy to animate.

## Parameters

| Name | Type | Default | Range | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `color_a` | color | `"#000000"` | color (alpha optional) | Gradient | First gradient color (low side / center). |
| `color_b` | color | `"#ffffff"` | color (alpha optional) | Gradient | Second gradient color (high side / outer radius). |
| `center` | vec2 | `[0.5, 0.5]` | normalized vec2 | Gradient | Center point / position in layer coordinates (0..1). |
| `width` | float | `100` | 1..200 % | Gradient | Total gradient extent as a percentage of max(layer width, height); linear A/B at ±Width/2, circular outer radius at Width/2. |
| `direction` | float | `0` | -180..180 degrees | Gradient | Linear axis angle in image coordinates (y down); ignored in circular mode. |
| `circular` | bool | `false` | true/false | Gradient | Off = linear band; on = circular radial gradient. |

## Presets

| Preset | Description |
| --- | --- |
| `linear_horizontal` | Black left to white right, Center [0.5,0.5], Width 100%, Direction 0. |
| `linear_vertical` | Black top to white bottom, Center [0.5,0.5], Width 100%, Direction 90. |
| `radial_mask` | White center to black outer at radius 40% of max dimension: Circular, Width 80%. |
| `spotlight_radial` | Warm #fff3d6-to-#000000 circular spotlight at [0.5,0.42], Width 65%. |
| `warm_sunset` | Vertical #ffd27a to #3b1f6b, Center [0.5,0.45], Width 110%, Direction 90. |
| `diag_teal_orange` | Diagonal #00d5ff to #ff8a3d, Center [0.35,0.35], Width 120%, Direction 45. |

## Inputs and output

Implicit `source` only (not sampled); no extra inputs. Output is `rgba8`, dimensions `same`, premultiplied RGBA. The result is a full-frame gradient, suitable as a standalone background, matte/mask generator (use white-to-black stops), or input to other effects.

## Approximations, caps and fuel

- **Clean-room geometry**: the public page names Width/Direction dials, Position/center point, two colors and a circular switch but gives no formulas, units, defaults or ranges. This port uses a symmetric linear projection across `width%` of the larger layer dimension, a radial gradient with radius `width/2`, 0..200% width bounds (clamped 1..200), -180..180° direction, normalized center, and linear (non-eased) interpolation. The vendor's actual dial mapping and defaults may differ.
- **Circular mode**: Direction is ignored; Center Point moves the radial center. This is a clean-room simplification because the page does not document how Direction interacts with a circular gradient.
- **Output coverage**: the gradient replaces the full frame and is opaque when both colors are opaque. If a source-alpha-preserving gradient is needed, use an alpha-capable stop or a matte downstream; the vendor's alpha policy is undocumented.
- **Fuel**: zero input taps, zero loops, one projection or radial distance per pixel plus 4-channel premultiplied mix; early-outs for identical endpoints (constant field, no trig) and clamped endpoints (no mix). Minimal bounded cost at any frame size within host limits.
- **SDK**: built with NinoCut plugin SDK 1.8.0.
