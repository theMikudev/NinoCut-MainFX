# BCC Rectangular Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_rectangular_wipe` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Rectangular Wipe** (BCC Transitions), implemented from the public control descriptions in `research/docs/bcc/` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

1. **Exact endpoints.** Completion (or Auto progress) at 0 copies the source; 100 returns the nearest `to` pixel before wipe, border or grade work.
2. **Eased progress.** Ease In/Out blend progress with `p^2` and `1-(1-p)^2`; Ease Mid reshapes the advance with the power curve `mix(1+0.85m, 1-0.45m, u)`. The wipe grows from the rectangle centre outwards by default; Invert Wipe flips it to reveal from the frame edges inwards.
3. **Rectangular field.** Pixels are rotated by Rotation around Center. Base half-extents come from Aspect and Scale Aspect to Image (clip aspect when on, shorter-side square when off); a cover factor derived from the rotated frame corners guarantees full coverage at 100%, and Scale Override scales both extents. Roundness turns the sharp box into a rounded-box SDF; Softness feathers the zero crossing in pixels. Inside the rectangle is revealed `to` in normal mode (outside in inverted mode).
4. **Borders Group.** Enable All is the master switch for three border groups (each with Border N Enable). Every border has pixel Thickness, Softness, Offset, Opacity, Color and Clip Edge (Off centred on the wipe edge, Inside on the outgoing/source side, Outside on the incoming/revealed side). Join selects the border corner metric: Miter (sharp box SDF), Bevel (45-degree chamfered corners) or Round (rounded-box corner radius). Animate Thickness scales thickness by `0.25 + 0.75*progress`.
5. **Composition order.** Source and `to` are mixed by the wipe mask, graded by the Color Correct group, then borders 1, 2 and 3 are composited over the graded image (border colors are never graded). Output is premultiplied RGBA8 clipped to alpha.

**Color Correct group.** Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green and Blue are applied to the active transition clips; borders are composited afterwards and stay ungraded.

### Clean-room approximations and limitations

- Documentation lists 30 main controls across 4 groups plus working controls without defaults, ranges, formulas or presets; defaults, bounds and the exact rotated rounded-box/joins SDF equations are clean-room choices.
- HUD/host-only controls (OSC Enable, View Ease Curve, GPU Rendering), the host Layer to Reveal popup and Continuum shared host controls are omitted; the reveal layer is always the required `to` input.
- The Invert Wipe help text in the public docs mentions both edge-to-centre and centre-to-edge directions; this implementation uses the consistent convention: default = centre-to-edge reveal, Invert Wipe = edge-to-centre reveal.
- Bevel and Round border joins are computed on each border's own thickness (chamfer/radius derived from thickness and current shape size), so all three borders follow the selected Join with their own geometry.
- Each border group has its own Border N Enable bool in addition to the master Enable All switch.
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
| `scale_aspect_to_image` | bool | true | true / false | Wipe |
| `roundness` | float | 0 | 0..100 | Wipe |
| `scale_override` | float | 100 | 10..300 | Wipe |
| `softness` | float | 6 | 0..100 | Wipe |
| `enable_all` | bool | true | true / false | Borders Group |
| `animate_thickness` | bool | true | true / false | Borders Group |
| `join` | enum | Miter | Miter, Bevel, Round | Borders Group |
| `b1_enabled` | bool | true | true / false | Border 1 |
| `b1_thickness` | float | 20 | 0..200 | Border 1 |
| `b1_softness` | float | 2 | 0..100 | Border 1 |
| `b1_offset` | float | 0 | -200..200 | Border 1 |
| `b1_opacity` | float | 100 | 0..100 | Border 1 |
| `b1_clip_edge` | enum | Off | Off, Inside, Outside | Border 1 |
| `b1_color` | color | #ffffff | color | Border 1 |
| `b2_enabled` | bool | false | true / false | Border 2 |
| `b2_thickness` | float | 10 | 0..200 | Border 2 |
| `b2_softness` | float | 3 | 0..100 | Border 2 |
| `b2_offset` | float | 24 | -200..200 | Border 2 |
| `b2_opacity` | float | 80 | 0..100 | Border 2 |
| `b2_clip_edge` | enum | Inside | Off, Inside, Outside | Border 2 |
| `b2_color` | color | #101418 | color | Border 2 |
| `b3_enabled` | bool | false | true / false | Border 3 |
| `b3_thickness` | float | 6 | 0..200 | Border 3 |
| `b3_softness` | float | 4 | 0..100 | Border 3 |
| `b3_offset` | float | -24 | -200..200 | Border 3 |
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
- **`half_miter`** - 50% default rectangular wipe with a bordered sharp frame.
- **`triple_bevel`** - 50% bevel-joined three-border frame: white core, inset dark band and outer gold shadow.
- **`round_gold`** - 55% rotated rounded rectangle with a warm soft gold border.
- **`soft_square`** - 60% soft-edged square-pixel rounded wipe with no borders.
- **`invert_dark`** - 50% outside-in wipe with a thick dark inner border and cyan grade.
- **`full`** - 100%: to image only.

## Fuel and performance

Single pass, no buffers or named passes, no loops. Active pixels make 5 nearest channel samples (current source pixel plus one `to` pixel) and evaluate direct closed-form rounded-box/join SDFs for the wipe and three border groups (each border block is skipped when disabled). Endpoints skip all work. Deterministic, non-temporal, comfortably inside the host budget of 200M base + 1024 fuel per source pixel.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rectangular_wipe' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rectangular_wipe' --out 'D:\fx\ninocut-fx-test\wave18\bcc_rectangular_wipe\plugin.wasm' --no-package --json
```

MIT License.
