# CC Twister

NinoCut MainFX effect `com.themikudev.mainfx.cc_twister` (After Effects 27.0.1 Transition -> Cycore -> CC Twister). Two-input transition: **source** is the outgoing layer, **`to`** (`--effect-input to=<path>`) is the Backside layer revealed as the source twists away. Premultiplied RGBA8 in/out.

## Behavior and formulas

- Progress `c = clamp(completion, 0, 100)/100`. Endpoints are exact: `c <= 1e-6` outputs source unchanged, `c >= 1 - 1e-6` outputs `to` unchanged.
- **Normalized polar coordinates** around Center: `dx = x - center.x*width`, `dy = y - center.y*height`, `half = max(min(width,height)/2, 1)`, `nx = dx/half`, `ny = dy/half`, radius `r = hypot(nx, ny)`, angle `theta = atan2(ny, nx)`.
- **Axis**: `a = radians(axis)`; axis-frame perpendicular coordinate `v = -nx*sin(a) + ny*cos(a)`. The twisted displacement field combines a radial swirl weight `wr = exp(-(r/twist_radius)^2)` and an axis-line shear weight `wv = exp(-(v/(0.6*twist_radius))^2)`.
- **Twist envelope**: `env = sin(pi*c)` ramps the twist up and back down (0 at both ends). Angular offset `off = radians(twist_angle) * env * (0.65*wr + 0.35*wv)`.
- **Source inverse mapping** (twists away): `r_s = r * (1 + 0.12*env*wr)`, `theta_s = theta + off`, sampled bilinearly from `source` at `Center + half*(cos(theta_s), sin(theta_s))*r_s` (clamped edges).
- **Backside inverse mapping** (twists into place from the other side): `r_t = r * (1 - 0.06*env*wr)`, `theta_t = theta - 0.55*off`, sampled bilinearly from `to` at `Center + half*(cos(theta_t), sin(theta_t))*r_t`.
- **Spiral reveal mask**: softness `sf = wipe_softness/100`, feather `fw = 0.03 + 0.9*sf`, corner radius `maxr = hypot(width/2, height/2)/half`. Spiraling metric `d = r * (1 + 0.22*c*sin(2*(theta - a + 1.5*off + 1.5*c)))`; front `front = mix(-fw, maxr + 2*fw, c)`; mask `m = clamp((front - d)/fw, 0, 1)` (forced to 0/1 at the endpoints). Pixels with small `d` (near Center, along the expanding spiral front) switch to `to` first.
- **Shading** (when Shading is on): `ss = shading_strength/100`; source light band `B_s = 0.5 + 0.5*cos(2*(theta + 2*off - a))`, target band `B_t = 0.5 + 0.5*cos(2*(theta - 1.1*off - a))`. Multipliers `sh_s = 1 - 0.45*ss*env*B_s*(0.4 + 0.6*wr)` and `sh_t = 1 - 0.45*ss*env*B_t*(0.4 + 0.6*wr)` darken RGB (alpha is never shaded). At the endpoints env = 0 so shading vanishes.
- **Output**: `out = clamp(mix(source_sample*sh_s, to_sample*sh_t, m), 0, 1)` per premultiplied channel.

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Outgoing layer that twists away. |
| to | image | yes | Backside layer revealed by the transition (`--effect-input to=<path>`). Revealed centered on the source layer as documented by Cycore. |

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Transition progress; 0 shows source, 100 shows the full to image. Animate 0..100. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Normalized twist origin on the layer (0..1 across frame). |
| axis | float | 0 | -360..360 (degrees) | Orientation of the twist axis through Center; twist displacement is strongest around the origin and shears along this axis line. |
| shading | bool | true | bool | Adds light and shadow bands that deepen mid-transition for a sense of twisted depth. |
| twist_angle | float | 540 | 0..1440 (degrees) | NinoCut helper: peak angular displacement at mid-transition (envelope sin(pi*completion)). |
| twist_radius | float | 1 | 0.05..3 (x) | NinoCut helper: normalized reach of the twist (1 = half the shorter frame side). |
| shading_strength | float | 40 | 0..100 (percent) | NinoCut helper: strength of the Shading light/shadow bands. |
| wipe_softness | float | 30 | 0..100 (percent) | NinoCut helper: feathering of the spiraling reveal front between source and to. |

## Presets
- **quarter**: 25% twisted: centered, axis 0, light shading.
- **half_shaded**: 50% transition with 720 degree twist along a 45 degree axis and stronger shading.
- **offcenter_axis90**: 45% off-center twist with vertical axis and tighter twist radius.
- **unshaded_wide**: 65% unshaded, negative axis, wider twist radius and softer reveal.
- **full**: Transition complete: the to image is shown.

## Notes, defaults and approximations
The CycoreFX HD 1.8.9 manual documents Completion, Backside (a layer pop-up that can also select the same layer or none), Shading, Center and Axis, but no numeric defaults, ranges or internal warp algorithm. NinoCut defaults: Completion 0, Center (0.5, 0.5), Axis 0 deg, Shading on, Twist Angle 540 deg, Twist Radius 1.0, Shading Strength 40%, Wipe Softness 30%.

NinoCut helpers (not AE controls): `twist_angle`, `twist_radius`, `shading_strength`, `wipe_softness`. Approximations: the AE Backside pop-up is replaced by the NinoCut `to` image input (use the source image as `to` to approximate "same layer"; there is no "none" mode). The inverse twist field (radial + axis-shear weights, sin envelope, spiraling reveal metric, counter-twist of the target and cosine shading bands) is a simplified closed-form model, not Cycore's internal algorithm. Axis is treated as the orientation of the twist axis line through Center. Sampling uses one bilinear tap per channel on each layer; cost is constant per pixel with no loops. Ranges: Completion 0..100, Axis -360..360 deg, Twist Angle 0..1440 deg, Twist Radius 0.05..3, Wipe Softness 0..100.