# BCC+ Prism Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_prism_dissolve` - a clean-room remake of Boris FX Continuum 2027 **BCC+ Prism Dissolve** (BCC Transitions), implemented only from the public control descriptions in `research/parts/third_continuum.md` plus the suite's own transition conventions. No third-party code, binaries, textures or presets were used.

## Behavior

Clean-room BCC+ Prism Dissolve transition: automatically animated radial prismatic chromatic aberration conceals the dissolve between source and to, with moving center, depth/angle deltas, smear axis, per-clip application modes, reveal mirroring, fringe colors, edge modes and color correction.

Transition contract: implicit `source` is the outgoing clip, required `--effect-input to=<image>` is the incoming clip, output is `rgba8` at source dimensions. `completion` 0..100 drives the transition; exact 0 returns the untouched source and exact 100 returns `to` through early-outs before any effect math runs. Internal sampling of `to` and internal taps are nearest-neighbour (`filter = 0`).

### Pipeline

- Animation tuning: `ease_in`, `ease_mid`, `ease_out` define `u` and the bell envelope `env = (4u(1-u))^(1+ease_mid)`; `dissolve_duration` times the underlying dissolve mix `d`.
- Center Point Group: with `point_animation` Center, the prism axis is `center` (normalized XY). With Start -> End, the axis interpolates from `center_start` to `center_end` using `center_ease` (blend between linear `u` and smoothstep `u`). `smear_offset` shifts the axis by offset * 50% of the frame * envelope, biasing the chromatic separation toward that direction.
- Prism radial weight: `rr = hypot(x - cx, y - cy) / min(width,height)`; `rad = pow(clamp(rr / 0.8, 0, 1), 1 + 1.5 * falloff)`. In Manual smooth mode (or `smooth_mode`) the radial weight is quantized into 3..20 steps chosen by `smoothness` (higher = more steps, smoother) and mixed 65% with the continuous weight.
- Prism displacement: `amp = depth_delta/100 * 0.42 * env * rad * min(width,height) * weight/100`. The displacement direction is the radial vector rotated by the spin angle: `angle_delta * (u - 0.5)` degrees; red is sampled outward along that direction and blue inward (nearest taps, `filter = 0`). `apply_prism_to` selects which clips receive the displaced taps: Dissolve and Incoming & Outgoing prism both clips before mixing (clean-room equivalent), Outgoing prisms only `source`, Incoming prisms only `to`, and Off disables the prism block entirely. `reverse_depth_on_reveal` flips the depth sign for the incoming clip and `reverse_angle_on_reveal` flips its spin, mirroring the chromatic reveal. `edge_mode` selects Transparent (out-of-frame taps read 0), Repeat (wrap) or Reflect (mirror) for prism taps.
- Fringe colors: a Short -> Mid -> Long gradient is evaluated along the radial phase `clamp(rr * (0.9 + 0.7 * env) / 0.8, 0, 1)`; red/green/blue prism results are tinted by `(1 + tint * (gradient_channel * 1.9 - 0.55))` where `tint = abs(depth_delta) * 2.2 * env * weight * rad` (clamped 0..1). At zero depth, weight or envelope the prism block collapses to the plain dissolve.
- Color Correct group + Mix with Original: hue, saturation, RGB gains, temperature, cyan/magenta, brightness, contrast and gamma are applied to the straight prism composite; `mix_with_original` blends back toward the untouched plain dissolve.

### Clean-room approximations and limitations

- The official BCC+ Prism Dissolve page lists 46 controls across 5 groups with no published defaults, ranges, formulas or presets. This clean-room plugin implements 35 representative controls and omits OSC Enable, View Ease Curve and GPU Rendering (host/preview controls); `dissolve_duration` is a clean-room Animation Tuning convenience matching the suite's other transitions.
- Dissolve and Incoming & Outgoing application modes are treated identically in this clean-room implementation (both clips are prism-sampled before the dissolve mix); Outgoing, Incoming and Off behave as documented.
- The prism is a clean-room 3-tap radial chromatic displacement with a radial Short/Mid/Long color fringe, not a 3D depth/angle prism projection. `smear_offset` is implemented as a shift of the prism axis (up to 50% of the frame per unit, scaled by the envelope) rather than an offset smear kernel.
- Smoothness quantization uses 3..20 radial steps blended 65% under Manual mode; Automatic is continuous. Center easing, tint factors, radial scale (0.8 of the short side) and all defaults/ranges/colors are original clean-room choices.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 % | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter from 0 to 100 to run the transition. Exact 0/100 return source/to through early-outs. |
| `point_animation` | enum | Center | Center / Start -> End | Center Point Group | Center keeps the prism axis at Center; Start -> End animates it from Center Start to Center End. |
| `center` | vec2 | [0.5, 0.5] | normalized XY pair | Center Point Group | Normalized prism center when Point Animation is Center. |
| `center_start` | vec2 | [0.25, 0.5] | normalized XY pair | Center Point Group | Normalized prism center at the start of the transition (Start -> End mode). |
| `center_end` | vec2 | [0.75, 0.5] | normalized XY pair | Center Point Group | Normalized prism center at the end of the transition (Start -> End mode). |
| `center_ease` | float | 50 | 0..100 % | Center Point Group | Smooths the Start -> End center movement at its endpoints (0 = linear, 100 = smoothstep). |
| `depth_delta` | float | 35 | -100..100 % | Prism Group | Overall change in prism depth across the transition; higher magnitude gives stronger prismatic chromatic displacement. |
| `angle_delta` | float | 60 | -360..360 degrees | Prism Group | Overall change in clockwise prism spin angle during the transition. |
| `smear_offset` | vec2 | [0, 0] | normalized XY pair | Prism Group | Normalized XY offset of the prism smear axis; shifts the chromatic separation center during the transition. |
| `apply_prism_to` | enum | Dissolve | Dissolve / Outgoing / Incoming / Incoming & Outgoing / Off | Prism Group | Which stage the prism is applied to: the dissolve itself, only the outgoing clip, only the incoming clip, both clips, or none (Off). |
| `reverse_depth_on_reveal` | bool | false | - | Prism Group | Inverts the depth delta for the incoming clip, mirroring the chromatic displacement on reveal. |
| `reverse_angle_on_reveal` | bool | false | - | Prism Group | Inverts the spin angle delta for the incoming clip, mirroring the prism rotation on reveal. |
| `smooth_mode` | enum | Automatic | Automatic / Manual | Prism Group | Automatic uses a continuous radial falloff; Manual quantizes the radial falloff by Smoothness. |
| `smoothness` | float | 60 | 0..100 % | Prism Group | Manual smoothness of the prism: higher values give more radial steps (smoother), lower values give stepped offsets. |
| `weight` | float | 60 | 0..100 % | Prism Group | Chromatic separation weight between the red (outward) and blue (inward) prism taps. |
| `short_color` | color | #3366ff | - | Prism Colors Group | First color of the prism fringe gradient (short wavelengths, near the center). |
| `mid_color` | color | #33cc66 | - | Prism Colors Group | Middle color of the prism fringe gradient. |
| `long_color` | color | #ff4433 | - | Prism Colors Group | Last color of the prism fringe gradient (long wavelengths, far from the center). |
| `falloff` | float | 50 | 0..100 % | Prism Colors Group | Biases the radial prism falloff between the center and the frame edges. |
| `edge_mode` | enum | Repeat | Transparent / Repeat / Reflect | Prism Colors Group | How out-of-frame prism taps are handled. |
| `hue` | float | 0 | -180..180 degrees | Color Correct group | Overall hue rotation of the transition in degrees (0 = neutral). |
| `saturation` | float | 100 | 0..400 % | Color Correct group | Overall color saturation (100 = neutral, 0 = grayscale). |
| `brightness` | float | 0 | -100..100 % | Color Correct group | Additive brightness offset (0 = neutral). |
| `contrast` | float | 100 | 0..400 % | Color Correct group | Contrast around mid-gray (100 = neutral). |
| `gamma` | float | 1 | 0.1..4 | Color Correct group | Gamma applied as pow(x, 1/gamma) (1 = neutral). |
| `temperature` | float | 0 | -100..100 % | Color Correct group | Color temperature: negative cools toward blue, positive warms toward orange. |
| `cyan_magenta` | float | 0 | -100..100 % | Color Correct group | Cyan/magenta balance: negative adds cyan, positive adds magenta. |
| `red` | float | 100 | 0..400 % | Color Correct group | Red channel gain in percent (100 = neutral). |
| `green` | float | 100 | 0..400 % | Color Correct group | Green channel gain in percent (100 = neutral). |
| `blue` | float | 100 | 0..400 % | Color Correct group | Blue channel gain in percent (100 = neutral). |
| `mix_with_original` | float | 0 | 0..100 % | Color Correct group | Shared Mix with Original: blends the graded result back toward the plain dissolve (0 = fully processed, 100 = original dissolve). |
| `ease_in` | float | 0 | 0..100 % | Animation Tuning group | Shapes how quickly the effect advances at the start of the transition. |
| `ease_mid` | float | 0 | 0..100 % | Animation Tuning group | Shapes the rate of change during the middle of the transition. |
| `ease_out` | float | 0 | 0..100 % | Animation Tuning group | Shapes how quickly the effect advances at the end of the transition. |
| `dissolve_duration` | float | 100 | 0..100 % | Animation Tuning group | Timing of the underlying dissolve relative to the effect; lower values concentrate the dissolve around the midpoint (100 = same timing as completion). |

## Inputs and output

- Implicit `source` (RGBA8 premultiplied): outgoing / from clip.
- `to` (role `image`, required): incoming / reveal clip, supplied with `--effect-input to=<image>`.
- Output: `rgba8`, dimensions `same` as source; alpha follows the blended clips (premultiplied).

## Presets

- `classic_prism`: Balanced mid-transition prismatic dissolve at frame center. (`completion=50, depth_delta=35, angle_delta=60, weight=60, falloff=50`)
- `dissolve_chroma`: Stronger chromatic split with a smeared axis shifted to the right. (`completion=50, depth_delta=55, angle_delta=120, weight=80, smear_offset=[0.3,0], smoothness=70`)
- `outgoing_only`: Prism applied only to the outgoing clip as it dissolves away. (`completion=50, apply_prism_to="Outgoing", depth_delta=45, angle_delta=-90, weight=70`)
- `incoming_mirror`: Prism applied only to the incoming clip with reversed depth and angle for a mirrored reveal. (`completion=50, apply_prism_to="Incoming", depth_delta=45, angle_delta=90, reverse_depth_on_reveal=true, reverse_angle_on_reveal=true, weight=65`)
- `manual_steps`: Manual smooth mode with low smoothness for stepped radial prism bands. (`completion=50, smooth_mode="Manual", smoothness=25, depth_delta=60, angle_delta=140, weight=85`)
- `travel_prism`: Prism axis travels diagonally across the frame with a wide spin. (`completion=50, point_animation="Start -> End", center_start=[0.2,0.4], center_end=[0.8,0.6], center_ease=75, depth_delta=40, angle_delta=180, weight=70, falloff=65`)
- `warm_prism_grade`: Warm-tinted prism fringe colors with a bright, warm grade. (`completion=50, depth_delta=30, angle_delta=45, short_color="#7a3cff", mid_color="#ff9d3c", long_color="#ff3355", saturation=118, contrast=110, temperature=12`)
- `full`: Fully transitioned: exact completion 100 returns the incoming image. (`completion=100`)

## Fuel and determinism

- Single pass, no internal buffers or pass reads. Endpoints (`completion` <= 0 / >= 1) skip all work.
- In the active path: up to 4 nearest input reads for the unprismed base dissolve, plus up to 6 nearest input reads for the prism channel taps (outgoing/incoming R and B when applied; G and unprismed clips come from cheap local reads) and the shared Color Correct block. The prism block is skipped when `apply_prism_to` is Off, depth is 0, weight is 0, or the envelope is 0.
- Constant bounded work with no loops; inside the SDK 1.8.0 fuel budget at any resolution.
- All randomness comes from explicit `hash1/hash2/noise2/fbm2` seeds plus `time`/`frame`; there is no ambient clock. Endpoints skip the entire effect path.

## Build (SDK 1.8.0)

```powershell
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_prism_dissolve' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_prism_dissolve' --out 'D:\fx\ninocut-fx-test\wave17\bcc_prism_dissolve\plugin.wasm' --no-package --json
```


