# Iris Wipe

NinoCut MainFX effect `com.themikudev.mainfx.iris_wipe` (After Effects 27.0.1 Transition, catalog `fx-native-iris-wipe`). Source = outgoing layer, **`to`** = revealed image (`--effect-input to=shot2.png`).

Builds a regular polygon with 6..32 points around normalized Center (default [0.5,0.5]). The polygon radius at angle theta is `R * cos(pi/N) / cos(local)`, where `local` is the angle within the nearest polygon sector (apothem at edge centers, R at vertices). Pixels inside the polygon `Outer Radius` reveal the `to` image with 1-pixel anti-aliasing. With **Use Inner Radius** enabled and Inner Radius > 0, pixels inside the inner polygon remain hidden, producing a ring-shaped iris. If Outer Radius is 0 the iris is invisible and the source shows unchanged, matching Adobe's documented 0-radius behavior.

Iris Wipe has no Transition Completion property in After Effects; animate Outer Radius and/or Inner Radius instead.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| points | int | 6 | 6..32 | Number of sides of the iris polygon (6..32). |
| use_inner_radius | bool | false | bool | Use Inner Radius |
| inner_radius | float | 100 | 0..4000 (pixels) | Inner Radius |
| outer_radius | float | 200 | 0..4000 (pixels) | Outer Radius |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Iris center in normalized layer coordinates. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| To | image | yes | Revealed image. |

## Notes
Radii are in pixels (0..4000; defaults inner 100, outer 200), center is normalized. Adobe's page lists Points 6..32, Use Inner Radius, Inner Radius and Outer Radius; the center point and defaults are NinoCut choices.