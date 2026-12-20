# BCC Multi-Stretch Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_multi_stretch_wipe` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC Multi-Stretch Wipe** (BCC Transitions), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC Multi-Stretch Wipe is documented as a radial wipe with three Taffy Stretch controls (amount, angle, rotation rate) that do not significantly change render time, plus Scale Controls to Radius, a linear Gradient group and Ease In/Out animation tuning.

### Clean-room model

1. **Inputs / output**: source is the outgoing clip (initial premultiplied RGBA); required input `to` is the incoming clip. Output is premultiplied RGBA8 at source dimensions.
2. **Progress and ease**: `progress` 0..1; Ease In blends toward c^2, then Ease Out blends toward 1-(1-c)^2. Exact 0 returns source untouched; exact 1 returns `to` untouched.
3. **Radial coordinate**: aspect-correct circular distance from `center` (normalized 0..1 frame coords) divided by the farthest frame corner distance, giving r01 in 0..1.
4. **Taffy stretch**: three lobes with weights 0.40/0.26/0.18 at 3/5/7 cycles over polar angle relative to `taffy_angle`; `taffy_rot_rate * time` advances each lobe with 2pi-scaled phase. The radial distance is multiplied by clamp(1 + (taffy_stretch/100)*0.72*env, 0.08..), so negative stretch reverses the lobes.
5. **Radius and Softness**: r = clamp(r01 / (radius/100), 0..1). Softness is converted to a sharpness half-width of max(softness/100*0.5*scale, 0.5/rmax_px), where scale is radius/100 when Scale Controls to Radius is on, otherwise 1.
6. **Gradient**: with Gradient On, the projection along `gradient_angle` normalized to 0..1 biases the front by gradient_amount/100 * (g01-0.5) * 0.55, modulated by the same radius scale.
7. **Reveal**: m = 1 - smoothstep(c - halfwidth, c + halfwidth, front), and output = mix(source, to, m) in premultiplied RGBA.

### Clean-room approximations and omitted controls

- The research table lists the Taffy Stretch, Gradient and Animation Tuning groups without internal formulas, defaults, or an explicit completion control. The three-lobe harmonic warp, radial normalization, Radius/Softness model, gradient bias scale and ease curves are clean-room parameterizations; numeric defaults not stated in the notes are chosen by MainFX.
- The notes mention Softness, Border Widths, Texture and Influence in the Scale Controls to Radius description but do not list them as separate controls; this remake exposes Radius and Softness and omits undocumented border/texture/influence controls.
- UI-only View Ease Curve and shared Continuum host features (Mocha, PixelChooser, Compare Mode, GPU Rendering, Beat Reactor) are not exposed.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `progress` | float | 0 | 0..1 0..1 | Transition progress from 0 (source only) to 1 (the to image only); animate Progress from 0 to 1 to run the wipe. Exact 0 returns the source and exact 1 returns to, bypassing gradient/ease. |
| `center` | vec2 | [0.5, 0.5] | - | Center point of the radial wipe in normalized frame coordinates (0..1, default frame center). |
| `radius` | float | 100 | 1..200 percent | Maximum radial reach of the wipe in percent of the radius needed to cover the frame; 100 covers the entire frame. Softness and gradient influence scale with Radius when Scale Controls to Radius is on. |
| `softness` | float | 15 | 0..100 percent | Softness of the radial wipe edge as percent of the radial range; 0 gives a crisp anti-aliased front. |
| `taffy_stretch` | float | 25 | -100..100 percent | Amount of radial taffy stretch; negative values bow the wipe front in the opposite direction. |
| `taffy_angle` | float | 0 | -360..360 degrees | Angle of the taffy stretch lobes in degrees. |
| `taffy_rot_rate` | float | 0.5 | -10..10 turns/s | Sets the rotation for each taffy stretch lobe over time; 0 holds the lobe pattern fixed. |
| `scale_controls_to_radius` | bool | true | true / false | When enabled, Softness and Gradient influence are scaled to the Radius setting. |
| `gradient_on` | bool | false | true / false | Enables modulating the wipe shape by an additional linear gradient. |
| `gradient_amount` | float | 50 | 0..100 percent | Intensity of the linear gradient modulation. |
| `gradient_angle` | float | 0 | -360..360 degrees | Direction of the linear gradient ramp in degrees; 0 ramps left to right. |
| `ease_in` | float | 0 | 0..100 percent | Controls how quickly or slowly the effect amount increases at the beginning of the transition (0 = linear, 100 = full quadratic ease-in). |
| `ease_out` | float | 0 | 0..100 percent | Controls how quickly or slowly the effect amount decreases at the end of the transition (0 = linear, 100 = full quadratic ease-out). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `center_burst` | Unstretched halfway radial reveal with a crisp soft front. | progress=0.5, center=[0.5,0.5], radius=85, softness=10, taffy_stretch=0 |
| `taffy_swirl` | Three/five/seven-lobe taffy warp rotating steadily through the transition. | progress=0.55, taffy_stretch=65, taffy_angle=20, taffy_rot_rate=0.8, softness=20 |
| `negative_flower` | Inverted taffy stretch with wide radius and feathered edge. | progress=0.45, taffy_stretch=-70, taffy_angle=-35, taffy_rot_rate=0.25, radius=110, softness=12 |
| `gradient_sweep` | Taffy radial wipe biased along a 45-degree linear gradient. | progress=0.5, taffy_stretch=35, gradient_on=true, gradient_amount=75, gradient_angle=45 |
| `soft_eased` | Soft radius-scaled radial reveal with symmetric quadratic ease. | progress=0.6, center=[0.5,0.5], radius=100, softness=55, taffy_stretch=20, ease_in=35, ease_out=35 |
| `full` | Progress 1: output is the to image only. | progress=1 |

## Fuel budget and verification

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Single pass, closed-form per-pixel math with no loops or extra passes; active transition does four nearest `to` taps and direct trig. Fuel use is constant per pixel and independent of resolution. Build validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is left to the suite harness.

License MIT.
