# BCC Lens Distortion Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_lens_distortion_wipe` - a clean-room remake of the Boris FX Continuum 2027 **BCC Lens Distortion Wipe** (BCC Transitions), implemented only from the public control descriptions in `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Clean-room two-input wipe where a circular lens of changing size sweeps over the outgoing source and reveals the incoming `to` image through radial magnification, with an optional drop shadow on the source outside the lens. Output is premultiplied RGBA8 at source dimensions.

1. **Exact endpoints.** `completion <= 0` returns source; `completion >= 100` returns nearest `to`. Easing and all lens/shadow math happen only strictly between them.
2. **Eased wipe.** `Ease In` and `Ease Out` blend progress toward quadratic and inverse-quadratic ramps.
3. **Lens geometry.** `lens_center` is normalized XY, converted to pixel space. `ld_max` is the distance to the farthest frame corner. Lens radius is `sqrt(eased progress) * ld_max * lens_radius/100 * (1 + 0.35*edge_softness)`, so revealed circle area grows roughly linearly and the radius reaches the corners at 100%. Softness half-width is `edge_softness * 0.22 * ld_max`; mask is `1 - smoothstep(R - sw, R + sw, distance)`, or a hard circle when softness is 0.
4. **Lens refraction.** Inside the lens, normalized radius `d = distance / R`; sample coordinates are pulled toward the center by `1 / (1 + k*(1 - d^2))` where `k = 0.65 * distortion/100`. `distortion=0` samples `to` straight; larger values magnify toward the center; at the lens rim the factor returns to 1. Sampling is nearest (`filter 0`, clamp wrap).
5. **Compositing.** `mask` blends refracted `to` (inside) over outgoing source (outside), including alpha.
6. **Drop Shadow Group.** When enabled, a copy of the lens disc offset by `(cos(direction), sin(direction)) * distance` px defines the shadow shape on the source outside the lens. `softness` (px) smoothsteps the shadow edge around `R + 0.15*sw`; `strength` scales opacity; `color` overlays the source RGB within source alpha so the shadow never adds alpha outside the clips.

### Clean-room approximations and limitations

- The public documentation for BCC Lens Distortion Wipe lists only Drop Shadow On/Color/Strength/Direction/Distance/Softness and Ease In/Out (plus HUD View Ease Curve). It does not document a lens size/magnification parameter set or optical equations. `lens_center`, `lens_radius`, `distortion` and `edge_softness` are therefore explicit clean-room extensions needed to implement the documented "lens of changing size"; their defaults/ranges and all formulas are original.
- The lens is a 2D radial thin-lens approximation (center-symmetric magnification), not a 3D optical simulation. There is no chromatic aberration, inversion, barrel/pincushion mode or environment refraction.
- The incoming `to` layer is revealed fully inside the lens; there is no separate partial dissolve inside the lens. The drop shadow is cast only onto the outgoing source outside the lens.
- HUD-only `View Ease Curve` and Continuum shared host controls are omitted. Clean-room defaults: lens_center [0.5,0.5], lens_radius 100%, distortion 70%, edge_softness 12%, drop shadow off, shadow color black, strength 65%, direction 135 degrees, distance 18 px, softness 14 px, eases 0%.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. |
| `lens_center` | vec2 | [0.5, 0.5] | XY vector | Lens Group | Normalized center of the circular lens front. |
| `lens_radius` | float | 100 | 20..160 percent | Lens Group | Maximum lens radius as a percentage of the distance from Lens Center to the farthest frame corner. |
| `distortion` | float | 70 | 0..200 percent | Lens Group | Strength of the radial lens magnification inside the growing wipe lens. |
| `edge_softness` | float | 12 | 0..100 percent | Lens Group | Softness of the lens wipe boundary. |
| `drop_shadow_on` | bool | false | true / false | Drop Shadow Group | Enables a drop shadow cast by the lens edge onto the outgoing source outside the lens. |
| `shadow_color` | color | #000000 | color | Drop Shadow Group | Color of the lens drop shadow. |
| `shadow_strength` | float | 65 | 0..100 percent | Drop Shadow Group | Effective opacity of the drop shadow. |
| `shadow_direction` | float | 135 | -360..360 degrees | Drop Shadow Group | Direction of the shadow offset from the lens; 0 = right, 90 = down. |
| `shadow_distance` | float | 18 | 0..300 pixels | Drop Shadow Group | How far the shadow shifts from the lens. |
| `shadow_softness` | float | 14 | 0..150 pixels | Drop Shadow Group | Defocus softness of the drop shadow edge. |
| `ease_in` | float | 0 | 0..100 percent | The Animation Tuning Group | How slowly the lens wipe starts. |
| `ease_out` | float | 0 | 0..100 percent | The Animation Tuning Group | How slowly the lens wipe settles at the end. |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming/reveal clip, shot B), declared in `effect.inputs` with role `image`.
- Output `rgba8`, dimensions `same` as source; premultiplied RGBA with RGB clamped to output alpha. Nearest sampling (`filter 0`, clamp wrap).
- Exact 0/1 handling: `completion <= 0` copies source; `completion >= 100` returns nearest `to`.

## Presets

Six presets (`clean_reveal`, `soft_bubble`, `strong_glass`, `shadow_lens`, `shadow_long`, `full`) cover neutral, soft, strong magnification, floating shadow, long shadow and exact 100%.

| Preset | Description | Overrides |
| --- | --- | --- |
| `clean_reveal` | Neutral growing lens reveal with no shadow. | `completion`=50, `distortion`=70, `edge_softness`=8, `drop_shadow_on`=false |
| `soft_bubble` | Soft-edged refracted lens with mild magnification. | `completion`=50, `distortion`=55, `edge_softness`=28, `ease_in`=15, `ease_out`=25 |
| `strong_glass` | Strong magnifying glass front with a crisp edge. | `completion`=50, `distortion`=150, `edge_softness`=4, `ease_out`=20 |
| `shadow_lens` | Floating lens with a soft lower-right drop shadow. | `completion`=50, `distortion`=85, `edge_softness`=14, `drop_shadow_on`=true, `shadow_color`=#000000, `shadow_strength`=70, `shadow_direction`=135, `shadow_distance`=20, `shadow_softness`=16 |
| `shadow_long` | Deep offset shadow for a pronounced floating-glass look. | `completion`=50, `distortion`=100, `edge_softness`=10, `drop_shadow_on`=true, `shadow_strength`=80, `shadow_direction`=120, `shadow_distance`=42, `shadow_softness`=24 |
| `full` | Fully on to image. | `completion`=100 |

## Fuel and performance

Single pass, no render buffers, loops or taps. Active pixel work is constant: geometry/trig plus 4 nearest channel reads from `to` at refracted coordinates (and the implicit source pixel). Drop shadow adds one `hypot` and smoothstep when enabled and the pixel is outside the lens. Endpoints skip all lens/shadow math.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_distortion_wipe' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_distortion_wipe' --out 'D:\fx\ninocut-fx-test\wave9\bcc_lens_distortion_wipe\plugin.wasm' --no-package --json
```

MIT License.
