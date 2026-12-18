# Linear Wipe

NinoCut MainFX effect `com.themikudev.mainfx.linear_wipe` (After Effects 27.0.1 Transition, catalog `fx-native-linear-wipe`). Transition implementation with two image inputs: **source** is the outgoing layer, **`to`** is the underlying/revealed image (supply with `--effect-input to=shot2.png`).

The wipe direction vector is `(cos(angle), sin(angle))` (0 deg wipes left-to-right, 90 deg top-to-bottom). Pixel projection is normalized across the frame corners to `t` in 0..1. As **Transition Completion** goes 0..100%, region `t <= completion` reveals the `to` image. **Feather** is specified in pixels and converted to a normalized smoothstep edge band. Source is fully visible at 0% and `to` fully visible at 100%. Output is a premultiplied mix of both inputs.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Transition Completion |
| wipe_angle | float | 0 | -360..360 (degrees) | Wipe Angle |
| feather | float | 0 | 0..1000 (pixels) | Feather |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| To | image | yes | Revealed image. |

## Notes
AE's wipe makes the layer transparent at 100% revealing layers below; NinoCut receives that underlying layer explicitly as the `to` input. Feather range capped at 1000 px.