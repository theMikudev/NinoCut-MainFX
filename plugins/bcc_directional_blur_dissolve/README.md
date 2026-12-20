# BCC Directional Blur Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_directional_blur_dissolve` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Directional Blur Dissolve** (BCC Transitions). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC+ Directional Blur Dissolve applies an animated directional blur whose intensity rises and falls across the transition, masking the dissolve between two clips. The documented control list has 27 controls in 3 groups: Directional Blur Group (11 controls), Color Correct Group (10) and Animation Tuning (Ease In/Mid/Out, Dissolve Duration, OSC Enable, GPU Rendering). No formulas, defaults or ranges are published; numeric values here are MainFX clean-room choices.

### Clean-room model

1. **Inputs / output**: implicit `source` is the outgoing clip, required input `to` is the incoming clip (premultiplied RGBA). Output is premultiplied RGBA8 at source dimensions.
2. **Early-outs**: `completion` 0 returns source unchanged; `completion` 100 returns `to` unchanged (blur, dissolve and grade bypassed) using nearest taps.
3. **Progress**: `t = completion/100`; underlying dissolve weight `d = clamp(0.5 + (t - 0.5)/max(Dissolve Duration/100, 0.0001), 0, 1)`. Blur envelope: `u = mix(t, t*t, EaseIn/100)`, `u = mix(u, 1-(1-u)*(1-u), EaseOut/100)`, `env = (4u(1-u))^(1 + EaseMid/100)` (zero at both endpoints, weaker or stronger/wider mid hold depending on Ease Mid).
4. **Blur line**: direction angle in degrees clockwise from +X (`dx = cos`, `dy = sin`). Base line length `L = Blur * env`; per-channel X/Y extents are `ex = dx * L * BlurX * channelMult` and `ey = dy * L * BlurY * channelMult`, so an axis multiplier only scales the component along that axis.
5. **Kernel**: five nearest taps along the line at `t_k = (k + 0.5)/5 - 0.5` (-0.4, -0.2, 0, 0.2, 0.4), weighted per Blur Quality: Box = uniform 0.2; Pyramid = triangular `max(1-2|t|, 0)/2.6`; Pyramid Smoother = quadratic B-spline `(0.75 - t^2)/3.35`; Gaussian = `exp(-18 t^2)/2.085774`. Every weight set sums to 1. Each channel accumulates its own line taps of `mix(source, to, d)`.
6. **Edge Mode**: Transparent drops taps whose nearest coordinate falls outside `[-0.5, size-0.5]` (so borders fade toward transparent); Repeat clamps to edge pixels; Reflect uses mirrored sampling (host wrap 2).
7. **Premultiply**: accepted for control parity. NinoCut always delivers premultiplied RGBA and writes premultiplied RGBA, so both settings blur premultiplied channels identically.
8. **Color Correct**: Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta and Red/Green/Blue gains apply to the unpremultiplied blended result only while the transition is active and only when at least one control differs from neutral. Constants match the rest of the MainFX suite.
9. **Premultiplication**: alpha is blurred with its own line length and RGB is clamped to the resulting alpha.

### Clean-room approximations

- The directional blur is a compact 5-tap nearest line, not a true box/pyramid/gaussian or multi-pass convolution. Large Blur values (tens of pixels) show discrete stepped taps instead of continuous streaks, and short lines collapse to repeated hits on the same nearest pixel.
- The documented Blur range is unknown; MainFX caps it at 100 px and multipliers at 2x (line extents up to 400 px per channel).
- Gaussian weights are sampled at the 5 tap midpoints with sigma chosen for t in [-0.5, 0.5]; Box uses 5 midpoints instead of an area integral.
- OSC Enable and GPU Rendering are host/UI-only controls and are not exposed.

## Parameters

| Name | Type | Default | Range / options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. |
| `direction` | float | 0 | -360..360 deg | Directional Blur Group | Angle of the blur line in degrees, clockwise from +X: 0 = horizontal, 90 = vertical. |
| `blur_quality` | enum | "Pyramid" | Box / Pyramid / Pyramid Smoother / Gaussian | Directional Blur Group | Tap weighting along the 5-tap blur line: uniform Box, triangular Pyramid, quadratic B-spline Pyramid Smoother or Gaussian. |
| `blur` | float | 30 | 0..100 px | Directional Blur Group | Peak blur line length in pixels at the midpoint of the transition; the envelope scales it to zero at both ends. |
| `blur_x` | float | 1 | 0..2 x | Directional Blur Group | Horizontal multiplier applied to the blur line's X component. |
| `blur_y` | float | 1 | 0..2 x | Directional Blur Group | Vertical multiplier applied to the blur line's Y component. |
| `blur_red` | float | 1 | 0..2 x | Directional Blur Group | Red channel blur-length multiplier; 0 leaves red sharp. |
| `blur_green` | float | 1 | 0..2 x | Directional Blur Group | Green channel blur-length multiplier; 0 leaves green sharp. |
| `blur_blue` | float | 1 | 0..2 x | Directional Blur Group | Blue channel blur-length multiplier; 0 leaves blue sharp. |
| `blur_alpha` | float | 1 | 0..2 x | Directional Blur Group | Alpha channel blur-length multiplier; 0 leaves alpha sharp. |
| `edge_mode` | enum | "Repeat" | Transparent / Repeat / Reflect | Directional Blur Group | How taps outside the frame are handled: Transparent drops them (edges fade), Repeat clamps to edge pixels, Reflect mirrors edge pixels. |
| `premultiply` | bool | true | undefined..undefined | Directional Blur Group | Control-parity toggle: NinoCut always supplies premultiplied RGBA, so both settings blur premultiplied channels identically. |
| `hue` | float | 0 | -180..180 deg | Color Correct Group | Rotates hue of the active transition output in degrees; 0 leaves colors unchanged. |
| `saturation` | float | 100 | 0..400 percent | Color Correct Group | Saturation of the active transition output in percent; 100 is neutral. |
| `brightness` | float | 0 | -100..100 percent | Color Correct Group | Additive brightness offset in percent of full scale; 0 is neutral. |
| `contrast` | float | 100 | 0..400 percent | Color Correct Group | Contrast around mid-gray in percent; 100 is neutral. |
| `gamma` | float | 1 | 0.1..4 x | Color Correct Group | Gamma exponent; values above 1 brighten midtones, below 1 darken them. |
| `temperature` | float | 0 | -100..100 percent | Color Correct Group | White-balance shift: negative cools (blue), positive warms (red). |
| `cyan_magenta` | float | 0 | -100..100 percent | Color Correct Group | Color balance shift: negative adds cyan, positive adds magenta. |
| `red` | float | 100 | 0..400 percent | Color Correct Group | Red channel gain in percent; 100 is neutral. |
| `green` | float | 100 | 0..400 percent | Color Correct Group | Green channel gain in percent; 100 is neutral. |
| `blue` | float | 100 | 0..400 percent | Color Correct Group | Blue channel gain in percent; 100 is neutral. |
| `ease_in` | float | 0 | 0..100 percent | Animation Tuning Group | Slows the start of the blur envelope by blending progress toward a quadratic ease-in. |
| `ease_mid` | float | 0 | 0..100 percent | Animation Tuning Group | Shapes the middle of the blur envelope: higher values keep the blur stronger for longer (env = (4u(1-u))^(1+mid)). |
| `ease_out` | float | 0 | 0..100 percent | Animation Tuning Group | Slows the end of the blur envelope by blending progress toward a quadratic ease-out. |
| `dissolve_duration` | float | 100 | 0..100 percent | Animation Tuning Group | Width of the underlying cross-dissolve in transition-progress units; 100 spans the whole transition, smaller values concentrate the dissolve in the middle. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `horizontal_pan` | Halfway soft horizontal blur simulating a whip-pan smear. | `{"completion":50,"direction":0,"blur_quality":"Pyramid","blur":70,"blur_x":1,"blur_y":1}` |
| `vertical_pan` | Halfway vertical Gaussian style streak. | `{"completion":50,"direction":90,"blur_quality":"Gaussian","blur":64}` |
| `diagonal_anamorphic` | 35 degree diagonal blur with stretched X and shortened Y extent plus blue emphasis. | `{"completion":50,"direction":35,"blur_quality":"Pyramid","blur":55,"blur_x":1.6,"blur_y":0.6,"blur_blue":1.5}` |
| `channel_split` | Gaussian style chromatic smear with sharp red and long blue streaks. | `{"completion":55,"direction":15,"blur_quality":"Gaussian","blur":60,"blur_red":0.15,"blur_green":1.1,"blur_blue":1.9,"blur_alpha":1}` |
| `transparent_edges` | Halfway 45 degree Pyramid Smoother streak with transparent edges and a wider mid hold. | `{"completion":50,"direction":45,"blur_quality":"Pyramid Smoother","blur":48,"edge_mode":"Transparent","ease_mid":30,"dissolve_duration":85}` |
| `warm_grade` | Halfway horizontal blur with a warm, saturated transition grade. | `{"completion":50,"direction":-20,"blur_quality":"Box","blur":52,"hue":-10,"saturation":125,"temperature":45,"contrast":112}` |
| `full` | 100%: output is the to image only. | `{"completion":100}` |

## Fuel budget and verification

SDK 1.8.0 gives `min(2,000,000,000, 200,000,000 + width*height*1024)` fuel per call. Exact completion 0 returns the source immediately; exact completion 100 performs four nearest `to` taps and nothing else. The active path is a single pass with no extra passes. When all per-channel blur extents are zero it performs one mixed nearest sample (8 reads); otherwise a fixed 5-iteration loop reads 4 channels x 2 inputs = 8 nearest input taps per iteration, i.e. at most 40 nearest reads per pixel (fewer in Transparent mode near borders). The grade block runs only when non-neutral and adds arithmetic only. Fuel is constant per pixel for fixed parameters. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.

License MIT.
