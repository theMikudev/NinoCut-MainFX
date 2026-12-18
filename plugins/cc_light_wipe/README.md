# CC Light Wipe

NinoCut MainFX effect `com.themikudev.mainfx.cc_light_wipe`, ported from After Effects 27.0.1 Transition -> Cycore -> CC Light Wipe (catalog `fx-native-cc-light-wipe`). Two-input transition: **source** is outgoing, **`to`** (`--effect-input to=<path>`) is the revealed underlying image.

## Behavior and formulas

- **Progress**: `c = clamp(completion, 0, 100)/100`; with Reverse Transition `c = 1 - c`. Normally 0 = source only and 100 = `to` only; reversed, 0 = `to` and 100 = source. At exact endpoints the light is off (`c <= 1e-6 -> mask 0, glow 0`; `c >= 1 - 1e-6 -> mask 1, glow 0`).
- **Shape distance `d`** from Center `(Center.x*width, Center.y*height)`, offset `(dx, dy) = (x-cx, y-cy)`, direction unit vector `(ux, uy) = (cos(Direction), sin(Direction))`, clamped to 0..1:
  - **Radial**: `d = hypot(dx, dy) / hypot(width/2, height/2)`. Direction is ignored, matching the manual's note that Direction is not in use for the round shape.
  - **Doors**: `d = |dx*ux + dy*uy| / (width/2*|ux| + height/2*|uy|)`. Two halves open outward from the center line perpendicular to Direction, each with its own wall of light moving along ±Direction.
  - **Rectangular**: rotated frame `u = dx*ux + dy*uy`, `v = -dx*uy + dy*ux`; half extents `hu = width/2*|ux| + height/2*|uy|`, `hv = width/2*|uy| + height/2*|ux|`; `d = max(|u|/hu, |v|/hv)`. At Direction 0 the rectangle is axis-aligned; Direction rotates it.
- **Wipe mask**: anti-aliased front `mask = clamp((c - d) / aa + 0.5, 0, 1)` with `aa = max(1 / hypot(width/2, height/2), 1e-4)` (about one pixel). Pixels with `d < c` are mostly `to`, outside mostly source.
- **Light wall**: Gaussian band centred on the front `d = c`: `glow = exp(-0.5 * ((d - c) / 0.06)^2) * env`, with envelope `env = smoothstep(0, 0.04, c) * (1 - smoothstep(0.96, 1, c))` so the light fades in at the start and out at the very end. Light opacity `la = clamp(glow * Intensity, 0, 1)`; Intensity is clamped to 0..5.
- **Light color**: the Color parameter (RGB) when Color from Source is off; otherwise the straight (unpremultiplied) color of the outgoing source pixel `base / base_alpha` (black when alpha <= 1e-5). Color is unused while Color from Source is checked.
- **Compositing**: first `base = mix(source, to, mask)` (premultiplied RGBA). The light is composited over it: `out = mix(base, light_rgb, la)` for RGB and `out_a = mix(base_a, 1, la)`, which keeps RGB <= alpha for valid premultiplied output.

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Outgoing image; also sampled for the light color when Color from Source is on. |
| to | image | yes | Incoming image revealed by the light wipe. |

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Completion percentage of the transition; animate 0..100. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Normalized origin of the light wipe (0..1 across frame). |
| intensity | float | 1 | 0..5 | Power/strength of the light wall: scales how opaque and bright the light band becomes. |
| shape | enum | "Radial" | Doors, Radial, Rectangular | Light source shape: Doors splits into two parts with a wall of light each, Radial creates a circle of light, Rectangular creates a rectangle of light. |
| direction | float | 0 | -360..360 (degrees) | Direction of the light rays / sweep axis. Used by Doors (opening axis) and Rectangular (rotation); not used by Radial. |
| color_from_source | bool | false | bool | When checked the light color is sampled from the outgoing source layer instead of the Color control. |
| color | color | "#ffffff" | color | Light color used when Color from Source is off. |
| reverse_transition | bool | false | bool | Reverses the transition: completion 0 shows to, completion 100 shows source. |

## Presets
- **radial_glow**: 50% radial light wipe with a white glowing front.
- **doors_warm**: 50% warm white Doors wipe opening left and right from the center.
- **rect_cyan_reverse**: 50% rotated cyan Rectangular wipe running in reverse.
- **source_color**: 40% radial light wipe whose light color is sampled from the outgoing image.
- **full**: Fully on the to image.

## Notes and limits
The CycoreFX HD 1.8.9 manual documents the controls, shape descriptions, Color from Source default off and that Direction is unused for the round shape; it does not publish defaults, ranges, the light profile or exact shape geometry. NinoCut defaults are NinoCut choices: Completion 0, Center (0.5, 0.5), Intensity 1.0, Shape Radial, Direction 0 deg, Color from Source off, Color `#ffffff`, Reverse Transition off. The Gaussian band sigma 0.06, envelope and anti-aliased mask are NinoCut implementation choices. Intensity range 0..5; Direction -360..360 deg. Sampling is one bilinear tap per channel on `to`; closed form per pixel.