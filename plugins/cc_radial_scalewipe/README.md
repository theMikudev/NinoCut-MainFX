# CC Radial ScaleWipe

NinoCut MainFX effect `com.themikudev.mainfx.cc_radial_scalewipe` (After Effects 27.0.1 Transition -> Cycore -> CC Radial ScaleWipe, catalog `fx-native-cc-radial-scalewipe`). Two-input transition: **source** is the outgoing layer, **`to`** (`--effect-input to=<image>`) is the revealed image.

## Behavior and formulas

- **Geometry**: with center in pixels `(cx, cy) = (Center.x*width, Center.y*height)`, pixel offset `(dx, dy) = (x-cx, y-cy)`, and `Rmax = hypot(max(cx, width-1-cx), max(cy, height-1-cy))` (distance from Center to the farthest pixel corner), normalized radius is `r = hypot(dx, dy) / Rmax` in 0..1.
- **Progress** `p = clamp(Completion, 0, 100) / 100`. Endpoints are exact: `p <= 1e-6` gives source only (mask 0, zoom 1); `p >= 1 - 1e-6` gives `to` only (mask 1).
- **Fold band** width is `fw = 0.15` in normalized radius.
- **Normal direction** (Reverse Transition off): the `to` image opens from Center outward. `m = 1 - smoothstep(p, p + fw, r)`: fully `to` for `r <= p`, fading across the folded band `[p, p+0.15]`, source beyond.
- **Reverse Transition on**: direction flips to outside-in; the `to` image enters from the outer edge and closes toward Center. With `f = 1 - p`, `m = smoothstep(f, f + fw, r)`: source for `r <= f`, folded fade band `[f, f+0.15]`, fully `to` beyond. Completion 0 is still source only and 100 is still `to` only.
- **Radial zoom / fold**: the remaining source is magnified about Center as progress advances: `z = 1 + 0.5*p`, source sample coordinate `(cx + dx/z, cy + dy/z)` with bilinear sampling. At p = 0 this is the identity; at p = 1 the source is magnified 1.5x as it vanishes. Combined with the soft radial front this produces the zooming, edge-folding wipe.
- **Output**: premultiplied RGBA `mix(sourceSample, to, m)`.

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Outgoing image. |
| to | image | required | Incoming image revealed by the radial scale wipe. |

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Completion percentage of the radial scale wipe; animate 0..100. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Normalized origin of the radial wipe (0..1 across the frame; 0.5,0.5 is frame center). |
| reverse_transition | bool | false | bool | Runs the radial direction in reverse: the wipe then starts at the outer edge and closes inward toward Center instead of expanding outward from Center. |

## Presets
- **center_quarter**: 25% expanding from frame center.
- **center_half**: 50% expanding from frame center.
- **center_half_reverse**: 50% closing inward from the outer edge.
- **offset_three_quarter**: 75% expanding from an off-center origin (0.35, 0.40).
- **full**: 100% (to image only).

## Notes and limits
The CycoreFX HD 1.8.9 manual documents only Completion, Center and Reverse Transition with no defaults, ranges or formulas. NinoCut defaults (Completion 0, Center [0.5, 0.5], Reverse off), the normalized farthest-corner radius, the 0.15 fold band, the expanding/closing direction semantics and the z = 1 + 0.5*p zoom mapping are documented NinoCut choices. Cost is closed-form: one bilinear source tap + one bilinear to tap per pixel.
