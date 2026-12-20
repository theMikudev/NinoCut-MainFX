# BCC Channel Blur Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_channel_blur_dissolve` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Channel Blur Dissolve** (BCC Transitions). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC+ Channel Blur Dissolve animates a blur over the dissolve between two clips, with independent blur amounts for the red, green, blue and alpha channels, selectable blur quality, edge handling, a 10-control Color Correct group and Animation Tuning (Glow Ease In/Mid/Out, Dissolve Duration). The official documentation lists 30 controls in 3 groups and publishes no formulas, defaults or ranges; all numeric defaults and ranges here are MainFX clean-room choices.

### Clean-room model

1. **Inputs / output**: the implicit `source` is the outgoing clip, required input `to` is the incoming clip (both premultiplied RGBA). Output is premultiplied RGBA8 at source dimensions.
2. **Early-outs**: `completion` 0 returns source unchanged; `completion` 100 returns `to` unchanged (blur, dissolve and grade bypassed) using nearest taps.
3. **Progress**: `t = completion/100`; `d = clamp(0.5 + (t - 0.5)/max(Dissolve Duration/100, 0.0001), 0, 1)` is the underlying cross-dissolve weight. For the blur envelope, `u = mix(t, t*t, EaseIn/100)`, then `u = mix(u, 1-(1-u)*(1-u), EaseOut/100)`, and `env = (4u(1-u))^(1 + EaseMid/100)`, so the blur is zero at both endpoints and peaks mid-transition (higher Ease Mid holds the blur stronger for longer).
4. **Radii**: `base = Blur * env`; `Rx = base * BlurX`, `Ry = base * BlurY`; per-channel radii are `Rx * channelMultiplier` and `Ry * channelMultiplier` for R, G, B and A.
5. **Kernel**: a compact 5-tap nearest cross (center + left + right + up + down) is evaluated per channel on both clips and mixed with `d`. Weights (center, axis) are Box (0.2, 0.2), Pyramid (0.4, 0.15), Pyramid Smoother (0.32, 0.17), Gaussian (0.28, 0.18); every style sums to 1.
6. **Edge Mode**: Transparent skips taps whose nearest coordinate falls outside `[-0.5, size-0.5]` (so borders fade toward transparent); Repeat clamps to edge pixels; Reflect uses mirrored sampling (host wrap 2).
7. **Color Correct**: Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta and Red/Green/Blue gains are applied to the unpremultiplied blended result only while the transition is active and only when at least one control differs from neutral. Constants match the rest of the MainFX suite (luma 0.213/0.715/0.072, temperature +/-20% R/B, cyan-magenta +/-10% shifts, gamma exponent 1/gamma).
8. **Premultiplication**: alpha is blurred by its own radius and RGB is clamped to the resulting alpha.

### Clean-room approximations

- The four Blur Quality styles are **not** true box/pyramid/multi-pass gaussian blurs: all share the same 5-tap nearest cross footprint and differ only in center/axis weights. Large radii therefore show discrete cross-shaped taps instead of smooth gaussians, and diagonal directions receive no direct taps (they are reached only through mixed axial radii between channels).
- Box and Pyramid use the same tap count (5 instead of 3) so box edges are softer than a true box filter.
- Sampling is nearest only; no bilinear resampling is performed.
- Defaults and ranges are chosen for MainFX because the research notes list no numeric values. OSC Enable, View Ease Curve and GPU Rendering are host/UI-only controls and are not exposed.

## Parameters

| Name | Type | Default | Range / options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. |
| `blur_quality` | enum | "Pyramid" | Box / Pyramid / Pyramid Smoother / Gaussian | Channel Blur Group | Blur style: all four styles use the same 5-tap nearest cross footprint (center plus four axial taps) with different center/axis weights. |
| `blur` | float | 30 | 0..100 px | Channel Blur Group | Peak blur radius in pixels at the midpoint of the transition; the envelope scales it to zero at both ends. |
| `blur_x` | float | 1 | 0..2 x | Channel Blur Group | Horizontal multiplier applied to the blur radius. |
| `blur_y` | float | 1 | 0..2 x | Channel Blur Group | Vertical multiplier applied to the blur radius. |
| `blur_red` | float | 1 | 0..2 x | Channel Blur Group | Red channel blur multiplier; 0 leaves red sharp. |
| `blur_green` | float | 1 | 0..2 x | Channel Blur Group | Green channel blur multiplier; 0 leaves green sharp. |
| `blur_blue` | float | 1 | 0..2 x | Channel Blur Group | Blue channel blur multiplier; 0 leaves blue sharp. |
| `blur_alpha` | float | 1 | 0..2 x | Channel Blur Group | Alpha channel blur multiplier; 0 leaves alpha sharp. |
| `edge_mode` | enum | "Repeat" | Transparent / Repeat / Reflect | Channel Blur Group | How taps outside the frame are handled: Transparent drops them (edges fade), Repeat clamps to edge pixels, Reflect mirrors edge pixels. |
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
| `glow_ease_in` | float | 0 | 0..100 percent | Animation Tuning Group | Slows the start of the blur envelope by blending progress toward a quadratic ease-in. |
| `glow_ease_mid` | float | 0 | 0..100 percent | Animation Tuning Group | Shapes the middle of the blur envelope: higher values keep the blur stronger for longer (env = (4u(1-u))^(1+mid)). |
| `glow_ease_out` | float | 0 | 0..100 percent | Animation Tuning Group | Slows the end of the blur envelope by blending progress toward a quadratic ease-out. |
| `dissolve_duration` | float | 100 | 0..100 percent | Animation Tuning Group | Width of the underlying cross-dissolve in transition-progress units; 100 spans the whole transition, smaller values concentrate the dissolve in the middle. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `soft_rgb` | Halfway smooth cross blur with moderate RGB blur and slightly favored blue channel. | `{"completion":50,"blur_quality":"Pyramid","blur":36,"blur_x":1,"blur_y":1,"blur_red":0.8,"blur_green":1,"blur_blue":1.25,"blur_alpha":1}` |
| `anamorphic` | Halfway wide horizontal Box blur with vertical blur disabled. | `{"completion":50,"blur_quality":"Box","blur":60,"blur_x":2,"blur_y":0.25,"blur_red":1,"blur_green":1,"blur_blue":1.5,"blur_alpha":1}` |
| `chromatic_split` | Maximum-channel split at 55%: red stays almost sharp while green and blue blur strongly. | `{"completion":55,"blur_quality":"Gaussian","blur":48,"blur_red":0.15,"blur_green":1.2,"blur_blue":1.8,"blur_alpha":1}` |
| `transparent_gaussian` | Halfway gaussian-style blur with transparent edges and focused mid envelope. | `{"completion":50,"blur_quality":"Gaussian","blur":42,"edge_mode":"Transparent","glow_ease_mid":35,"dissolve_duration":80}` |
| `warm_grade` | Halfway RGB blur with a warm, saturated color grade. | `{"completion":50,"blur_quality":"Pyramid Smoother","blur":34,"hue":-8,"saturation":122,"temperature":40,"contrast":112,"gamma":1.05}` |
| `full` | 100%: output is the to image only. | `{"completion":100}` |

## Fuel budget and verification

SDK 1.8.0 gives `min(2,000,000,000, 200,000,000 + width*height*1024)` fuel per call. Exact completion 0 returns the source immediately; exact completion 100 performs four nearest `to` taps and nothing else. The active path is a single pass with no extra passes and a fixed 5-iteration loop: each iteration reads 4 channels x 2 inputs = 8 nearest input taps when the tap is in bounds, i.e. at most 40 nearest reads per pixel (fewer in Transparent mode near borders). The grade block runs only when non-neutral and adds arithmetic only. Fuel is constant per pixel for fixed parameters. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.

License MIT.
