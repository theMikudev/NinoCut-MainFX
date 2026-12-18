# Radial Wipe

NinoCut MainFX effect `com.themikudev.mainfx.radial_wipe` (After Effects 27.0.1 Transition, catalog `fx-native-radial-wipe`). Source = outgoing layer, **`to`** = revealed image (`--effect-input to=shot2.png`).

Angles are measured in degrees with 0 = right and increasing clockwise on screen (y down). Starting from Start Angle:
- **Clockwise**: sweep angle = `mod(pixelAngle - start, 360)`.
- **Counterclockwise**: sweep angle = `mod(start - pixelAngle, 360)`.
- **Alternates**: sweep angle is the smaller angular distance from Start Angle in either direction, so the reveal expands symmetrically from the start ray and covers 360 degrees at 100% (threshold = 180 * completion).

Pixels whose sweep angle is below `threshold` reveal the `to` image; **Feather** (0..360 degrees) softens the angular boundary with smoothstep. Center is normalized vec2 (default [0.5, 0.5]).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Transition Completion |
| start_angle | float | 0 | -360..360 (degrees) | Start Angle |
| wipe | enum | "Clockwise" | Clockwise, Counterclockwise, Alternates | Wipe |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of radial wipe in normalized layer coordinates. |
| feather | float | 0 | 0..360 (degrees) | Feather |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| To | image | yes | Revealed image. |

## Notes
Adobe's page lists Transition Completion, Start Angle, Wipe and center; NinoCut adds an angular Feather control (default 0) for edge softness. "Alternates" is implemented as symmetric two-direction sweep from the start ray (NinoCut documented choice).