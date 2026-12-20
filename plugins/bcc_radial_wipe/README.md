# BCC Radial Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_radial_wipe` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Radial Wipe** (BCC Transitions), implemented from the public control descriptions in `research/docs/bcc/` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

1. **Exact endpoints.** Completion (or Auto progress) at 0 copies the source; 100 returns the nearest `to` pixel before wipe, border or grade work.
2. **Eased progress.** Ease In/Out blend progress with `p^2` and `1-(1-p)^2`; Ease Mid reshapes the radius advance with the power curve `mix(1+0.85m, 1-0.45m, u)`.
3. **Radial field.** Pixels are measured from Center in rotated (Rotation) coordinates with the horizontal axis divided by Aspect, then normalized by the farthest frame corner in the same space so the wipe reaches every corner at 100%. Default mode reveals inside-out (`rho <= progress`); Invert Wipe flips the wipe to travel outside-in (`rho >= 1-progress`). Softness widens the smoothstep edge (up to 25% of the normalized radius).
4. **Borders Group.** Enable All is the master switch for three border groups (enabled individually by Border 1/2/3 Enable). Each border has pixel Thickness, Softness, Offset relative to the wipe edge, Opacity, Color and Clip Edge: Off centres the border on the wipe edge, Inside clips it to the outgoing/source side and Outside clips it to the incoming/revealed side. Animate Thickness scales thickness by `0.25 + 0.75*progress`.
5. **Composition order.** The outgoing `source` and required `to` clip are mixed by the wipe mask, graded by the Color Correct group, then borders 1, 2 and 3 are composited over the graded result (borders are never graded). Output is premultiplied RGBA8 clipped to alpha.

**Color Correct group.** Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green and Blue are applied to the active transition clips; borders are composited afterwards and stay ungraded.

### Clean-room approximations and limitations

- Documentation lists 26 main controls across 4 groups plus working controls without defaults, ranges, formulas or presets; defaults, bounds and the exact radial/aspect/border equations are clean-room choices.
- HUD/host-only controls (OSC Enable, View Ease Curve, GPU Rendering), the host Layer to Reveal popup and Continuum shared host controls are omitted; the reveal layer is always the required `to` input.
- Border distance is measured radially as `(rho - edge) * rmax`, an approximate pixel distance that stretches slightly along diagonals for non-circular Aspect values.
- Each border group has its own Border N Enable bool in addition to the master Enable All switch; spacing between borders is controlled by per-border Offset, Thickness and Softness.
- Auto animation uses NinoCut sequence length (duration x fps).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 | Transition |
| `animation` | enum | Percent Done | Percent Done, Auto | Transition |
| `invert_wipe` | bool | false | true / false | Wipe |
| `center` | vec2 | [0.5, 0.5] | vec2 XY | Wipe |
| `rotation` | float | 0 | -180..180 | Wipe |
| `aspect` | float | 100 | 25..400 | Wipe |
| `softness` | float | 8 | 0..100 | Wipe |
| `enable_all` | bool | true | true / false | Borders Group |
| `animate_thickness` | bool | false | true / false | Borders Group |
| `b1_enabled` | bool | true | true / false | Border 1 |
| `b1_thickness` | float | 24 | 0..200 | Border 1 |
| `b1_softness` | float | 2 | 0..100 | Border 1 |
| `b1_offset` | float | 0 | -200..200 | Border 1 |
| `b1_opacity` | float | 100 | 0..100 | Border 1 |
| `b1_clip_edge` | enum | Off | Off, Inside, Outside | Border 1 |
| `b1_color` | color | #ffffff | color | Border 1 |
| `b2_enabled` | bool | false | true / false | Border 2 |
| `b2_thickness` | float | 10 | 0..200 | Border 2 |
| `b2_softness` | float | 3 | 0..100 | Border 2 |
| `b2_offset` | float | 26 | -200..200 | Border 2 |
| `b2_opacity` | float | 70 | 0..100 | Border 2 |
| `b2_clip_edge` | enum | Inside | Off, Inside, Outside | Border 2 |
| `b2_color` | color | #101418 | color | Border 2 |
| `b3_enabled` | bool | false | true / false | Border 3 |
| `b3_thickness` | float | 6 | 0..200 | Border 3 |
| `b3_softness` | float | 4 | 0..100 | Border 3 |
| `b3_offset` | float | -26 | -200..200 | Border 3 |
| `b3_opacity` | float | 100 | 0..100 | Border 3 |
| `b3_clip_edge` | enum | Outside | Off, Inside, Outside | Border 3 |
| `b3_color` | color | #ffc24a | color | Border 3 |
| `hue` | float | 0 | -180..180 | Color Correct |
| `saturation` | float | 100 | 0..400 | Color Correct |
| `brightness` | float | 0 | -100..100 | Color Correct |
| `contrast` | float | 100 | 0..400 | Color Correct |
| `gamma` | float | 1 | 0.1..4 | Color Correct |
| `temperature` | float | 0 | -100..100 | Color Correct |
| `cyan_magenta` | float | 0 | -100..100 | Color Correct |
| `red` | float | 100 | 0..400 | Color Correct |
| `green` | float | 100 | 0..400 | Color Correct |
| `blue` | float | 100 | 0..400 | Color Correct |
| `ease_in` | float | 0 | 0..100 | Animation Tuning Group |
| `ease_mid` | float | 0 | 0..100 | Animation Tuning Group |
| `ease_out` | float | 0 | 0..100 | Animation Tuning Group |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming/reveal clip), role `image`.
- Output `rgba8`, dimensions `same`; nearest sampling only.

## Presets

7 presets:

- **`start`** - 0%: source only.
- **`half_circle`** - 50% default white-bordered circular wipe.
- **`triple_frame`** - 50% with all three borders enabled: white core, inset dark band and outer gold shadow.
- **`oval_spin`** - 55% wide ellipse rotated 30 degrees with a warm border and animated thickness.
- **`invert_gold`** - 50% outside-in wipe with a golden outer border and a feathered edge.
- **`cool_grade`** - 50% feathered wipe with cool Color Correct grade and no borders.
- **`full`** - 100%: to image only.

## Fuel and performance

Single pass, no buffers or named passes, no loops. Active pixels make 5 nearest channel samples (current source pixel plus one `to` pixel) and evaluate direct closed-form masks for the wipe and three border groups. Endpoints skip all work. Deterministic, non-temporal, comfortably inside the host budget of 200M base + 1024 fuel per source pixel.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_radial_wipe' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_radial_wipe' --out 'D:\fx\ninocut-fx-test\wave18\bcc_radial_wipe\plugin.wasm' --no-package --json
```

MIT License.
