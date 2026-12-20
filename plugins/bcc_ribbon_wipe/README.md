# BCC Ribbon Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_ribbon_wipe` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC Ribbon Wipe** (BCC Transitions), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC Ribbon Wipe is documented as a transition that moves between two layers by animating parallel transparent stripes or ribbons; as those stripes grow thicker, the lower layer becomes progressively visible. The documented controls cover a Gradient group and Ease In/Out animation tuning.

### Clean-room model

1. **Inputs / output**: source is the outgoing clip (premultiplied RGBA); required input `to` is the incoming clip. Output is premultiplied RGBA8 at source dimensions.
2. **Progress and ease**: `progress` 0..1; Ease In blends toward c^2, then Ease Out blends toward 1-(1-c)^2. Exact 0 returns source and exact 1 returns `to`.
3. **Ribbon coordinate**: project pixel centers onto unit direction (cos ribbon_angle, sin ribbon_angle), normalize by the projected frame span to u in 0..1, and multiply by rounded `ribbons` to get ribbon periods. The perpendicular coordinate along the ribbons drives an animated sinusoidal phase: `ribbon_wave/100 * (0.55*sin(along*7.54 + time*0.7) + 0.2*sin(along*17.28 - time*0.4))`.
4. **Ribbons thickening**: distance from the nearest ribbon center is q = abs(fract(s+0.5)-0.5) in 0..0.5. Local progress c_local = clamp(c + gradientBias*(1-c), 0..1); ribbon half-thickness hw = 0.5*c_local. Edge half-width is max(softness/100*0.22, 0.002), m = 1-smoothstep(hw-aa, hw+aa, q); when c_local reaches 1, m = 1. Neighboring ribbons merge as they thicken until the incoming image fully covers the frame.
5. **Gradient**: with Gradient On, projection along `gradient_angle` normalized to 0..1 adds gradient_amount/100*(g01-0.5)*0.55*(1-c) bias.
6. **Mix**: output = mix(source, to, m) in premultiplied RGBA.

### Clean-room approximations and omitted controls

- The public research notes list only the Gradient and Animation Tuning controls for BCC Ribbon Wipe and do not document ribbon count, angle, wave, softness, internal formulas or numeric defaults. Those four layout controls and all numeric defaults, sinusoidal wave, ribbon growth curve, gradient bias and ease curves are clean-room MainFX parameterizations; no undocumented continuation of the original UI is claimed.
- Parallel ribbons are generated procedurally without external mattes; all ribbons are symmetric around their own centers and grow simultaneously.
- UI-only View Ease Curve and shared Continuum host features (Mocha, PixelChooser, Compare Mode, GPU Rendering, Beat Reactor) are not exposed.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `progress` | float | 0 | 0..1 0..1 | Transition progress from 0 (source only) to 1 (the to image only); animate Progress from 0 to 1 to run the wipe. Exact 0 returns the source and exact 1 returns to, bypassing gradient/ease. |
| `ribbons` | int | 8 | 1..64 ribbons | Number of parallel transparent ribbons (stripe periods) across the wipe axis. |
| `ribbon_angle` | float | 0 | -360..360 degrees | Angle of the parallel ribbons in degrees; 0 runs ribbons vertically with growth along the horizontal axis, 90 runs them horizontally. |
| `ribbon_wave` | float | 15 | 0..100 percent | Sinusoidal bend applied along each ribbon, animating slowly with time; 0 keeps ribbons straight and parallel. |
| `softness` | float | 12 | 0..100 percent | Softness of each ribbon's growing edge in ribbon-period units. |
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
| `classic_ribbons` | Eight straight vertical transparent ribbons growing symmetrically to reveal the incoming clip. | progress=0.5, ribbons=8, ribbon_angle=0, ribbon_wave=0, softness=10 |
| `diagonal_silk` | Twelve angled ribbons with a gentle animated wave and soft edges. | progress=0.55, ribbons=12, ribbon_angle=35, ribbon_wave=25, softness=18 |
| `vertical_curtain` | Many wavy vertical ribbons like a flowing curtain. | progress=0.45, ribbons=20, ribbon_angle=0, ribbon_wave=40, softness=8 |
| `horizontal_blinds` | Six horizontal ribbons with wide soft edges. | progress=0.6, ribbons=6, ribbon_angle=90, ribbon_wave=5, softness=20 |
| `gradient_ribbons` | Angled wavy ribbons with linear gradient bias and symmetric quadratic ease. | progress=0.5, ribbons=14, ribbon_angle=-20, ribbon_wave=30, softness=15, gradient_on=true, gradient_amount=80, gradient_angle=90, ease_in=30, ease_out=30 |
| `full` | Progress 1: output is the to image only. | progress=1 |

## Fuel budget and verification

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Single pass, closed-form per-pixel trig math with no loops or extra passes; active transition does four nearest `to` taps. Fuel use is constant per pixel and independent of resolution. Build validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is left to the suite harness.

License MIT.
