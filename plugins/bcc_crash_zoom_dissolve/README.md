# BCC Crash Zoom Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_crash_zoom_dissolve` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Crash Zoom Dissolve** (BCC Transitions). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC+ Crash Zoom Dissolve simulates a rapid zoom distortion whose intensity animates across the transition, obscuring the dissolve between clips. The documented control list has 31 controls in 3 groups: Crash Zoom Group (Center, Zoom Delta, Angle Delta, Reverse Zoom Direction, Prism Weight, Colors / Short / Mid / Long Color, Lock Center Start/End, Center Start, Center End, Boost Motion Blur, Motion Blur Amount), Color Correct Group (10) and Animation Tuning (Ease In/Mid/Out, Dissolve Duration, OSC Enable, View Ease Curve, GPU Rendering). No formulas, defaults or ranges are published; numeric values here are MainFX clean-room choices.

### Clean-room model

1. **Inputs / output**: implicit `source` is the outgoing clip, required input `to` is the incoming clip (premultiplied RGBA). Output is premultiplied RGBA8 at source dimensions.
2. **Early-outs**: `completion` 0 returns source unchanged; `completion` 100 returns `to` unchanged (zoom, blur, prism and grade bypassed) using nearest taps.
3. **Progress / envelope**: `t = completion/100`; `u = mix(t, t*t, EaseIn/100)`, then `u = mix(u, 1-(1-u)^2, EaseOut/100)`, and `env = (4u(1-u))^(1 + EaseMid/100)`. The envelope is zero at both endpoints and peaks mid-transition (Ease Mid > 0 holds the peak longer). Underlying dissolve weight `d = clamp(0.5 + (t - 0.5)/max(Dissolve Duration/100, 0.0001), 0, 1)` uses raw progress.
4. **Center**: normalized picture coordinates (0..1) map to pixel coordinates `c = n * (size - 1)`. With Lock Center Start/End on, the center is static at `Center`; otherwise it travels linearly from `Center Start` to `Center End` with `u`.
5. **Zoom and spin**: `zf = 1 + Zoom Delta * env`. Normally `scale = zf` and the clockwise rotation is `theta = radians(Angle Delta) * env`; with Reverse Zoom Direction on, `scale = 1/zf` and `theta = -radians(Angle Delta) * env`. Pixel `(x,y)` is inverse-mapped by rotating `(x-cx, y-cy)` by `-theta` and dividing by `scale`; out-of-frame samples clamp to edge pixels (no edge-mode control is documented for this effect).
6. **Motion blur**: `mb = (Motion Blur Amount/100) * env` (x1.8 when Boost Motion Blur is on). When `mb > 0.0001`, five nearest taps are taken along the zoom vector at radial multipliers `1 + t_k * mb * 0.16` with `t_k = -0.4,-0.2,0,0.2,0.4` and weights 0.1, 0.2, 0.4, 0.2, 0.1; each tap mixes source and `to` with `d`. When `mb = 0` a single zoom tap is used.
7. **Prism waves**: `pw = (Prism Weight/100) * env`. When `pw > 0.0001`, the image is sampled at three points displaced radially outward from the zoomed coordinate in the original frame's radial direction from the center: long wave `1.0 * D`, mid wave `0.6 * D`, short wave `0.3 * D` with `D = pw * 0.06 * min(width, height)`. Each wave contributes all three channels tinted by its color chip (Long/Mid/Short Color, defaults red/green/blue): `out_c = mix(base_c, LongColor_c*long_c + MidColor_c*mid_c + ShortColor_c*short_c, pw)`. With default chips this reduces to pure per-channel radial separation (red displaced most, blue least). Alpha is not displaced by the prism.
8. **Color Correct**: Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta and Red/Green/Blue gains apply to the unpremultiplied blended result only while the transition is active and only when at least one control differs from neutral. Constants match the rest of the MainFX suite.
9. **Premultiplication**: RGB is clamped to alpha at the output.

### Clean-room approximations

- Motion blur is a 5-tap radial smear along the zoom vector, not a true accumulation shutter; fast Zoom Delta values above ~4 can show ghosted taps instead of a continuous smear.
- The prism is an original three-wave radial color-dispersion model with tint chips, not an optical simulation; alpha is never displaced, and waves clamp at the frame border.
- Zoom scale interpolates linearly in scale space through the hump (not physically integrated depth), and the rotation shares the same envelope.
- Defaults/ranges (Zoom Delta 0..10, Angle Delta -360..360, Prism Weight 0..100, Motion Blur Amount 0..100) and the center-travel interpolation are MainFX choices. OSC Enable, View Ease Curve and GPU Rendering are host/UI-only and not exposed.

## Parameters

| Name | Type | Default | Range / options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. |
| `center` | vec2 | [0.5,0.5] | x, y in 0..1 | Crash Zoom Group | Static zoom center in normalized picture coordinates (0 = left/top edge, 1 = right/bottom edge); used while Lock Center Start/End is on. |
| `zoom_delta` | float | 2.5 | 0..10 x | Crash Zoom Group | Overall change in depth between rest and the peak of the transition: scale is 1 + Zoom Delta * env, or its reciprocal when Reverse Zoom Direction is on. |
| `angle_delta` | float | 15 | -360..360 deg | Crash Zoom Group | Overall change in clockwise image spin across the transition in degrees; the spin follows Reverse Zoom Direction (counterclockwise when reversed). |
| `reverse_zoom_direction` | bool | false | x, y in 0..1 | Crash Zoom Group | Inverts the motion: the image zooms outward from 1/(1+Zoom Delta*env) instead of inward, and the spin runs counterclockwise. |
| `prism_weight` | float | 35 | 0..100 percent | Crash Zoom Group | Amount of chromatic prism displacement at the peak of the transition; 0 disables the prism layers. |
| `short_color` | color | "#0000ff" | hex color | Crash Zoom Group | Color chip of the short (0.3x radial) prism wave; default blue. |
| `mid_color` | color | "#00ff00" | hex color | Crash Zoom Group | Color chip of the mid (0.6x radial) prism wave; default green. |
| `long_color` | color | "#ff0000" | hex color | Crash Zoom Group | Color chip of the long (1.0x radial) prism wave; default red. |
| `lock_center_start_end` | bool | false | x, y in 0..1 | Crash Zoom Group | When on, the zoom center stays fixed at Center. When off, the center travels from Center Start to Center End with the eased progress. |
| `center_start` | vec2 | [0.5,0.5] | x, y in 0..1 | Crash Zoom Group | Normalized zoom center at the start of the transition when Lock Center Start/End is off. |
| `center_end` | vec2 | [0.5,0.5] | x, y in 0..1 | Crash Zoom Group | Normalized zoom center at the end of the transition when Lock Center Start/End is off. |
| `boost_motion_blur` | bool | false | x, y in 0..1 | Crash Zoom Group | Multiplies the radial motion blur spread by 1.8 for a stronger smear. |
| `motion_blur_amount` | float | 30 | 0..100 percent | Crash Zoom Group | Peak radial motion blur strength (percent of a 0.16 radial spread at the sampled coordinate); 0 uses a single zoom tap. |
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
| `ease_in` | float | 0 | 0..100 percent | Animation Tuning Group | Slows the start of the zoom envelope by blending progress toward a quadratic ease-in. |
| `ease_mid` | float | 0 | 0..100 percent | Animation Tuning Group | Shapes the middle of the zoom envelope: higher values hold the peak zoom longer (env = (4u(1-u))^(1+mid)). |
| `ease_out` | float | 0 | 0..100 percent | Animation Tuning Group | Slows the end of the zoom envelope by blending progress toward a quadratic ease-out. |
| `dissolve_duration` | float | 100 | 0..100 percent | Animation Tuning Group | Width of the underlying cross-dissolve in transition-progress units; 100 spans the whole transition, smaller values concentrate the dissolve in the middle. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `crash_in` | Halfway zoom-in crash with 3x depth change, 20 degree clockwise spin, moderate prism and radial smear. | `{"completion":50,"zoom_delta":3,"angle_delta":20,"prism_weight":35,"motion_blur_amount":35}` |
| `crash_out_reverse` | Halfway reversed crash: zooms outward, spins counterclockwise and boosts motion blur. | `{"completion":50,"zoom_delta":2.5,"angle_delta":25,"reverse_zoom_direction":true,"prism_weight":30,"boost_motion_blur":true,"motion_blur_amount":30}` |
| `off_center_drift` | 45% crash whose zoom center drifts from upper-left to lower-right with a 40 degree spin. | `{"completion":45,"zoom_delta":2.2,"angle_delta":40,"prism_weight":20,"motion_blur_amount":20,"lock_center_start_end":false,"center_start":[0.3,0.4],"center_end":[0.7,0.6]}` |
| `prism_wave` | Halfway 1.5x zoom with a strong cyan/magenta/yellow prism split and light motion blur. | `{"completion":50,"zoom_delta":1.5,"angle_delta":0,"prism_weight":85,"short_color":"#00ffff","mid_color":"#ff00ff","long_color":"#ffff00","motion_blur_amount":15}` |
| `subtle_push` | Halfway gentle 0.8x push with light prism, symmetric ease and no spin. | `{"completion":50,"zoom_delta":0.8,"angle_delta":0,"prism_weight":10,"motion_blur_amount":15,"ease_in":30,"ease_out":30}` |
| `warm_grade` | Halfway crash-in with a warm, saturated transition color grade. | `{"completion":50,"zoom_delta":2.5,"angle_delta":15,"prism_weight":40,"hue":-8,"saturation":124,"temperature":42,"contrast":112}` |
| `full` | 100%: output is the to image only. | `{"completion":100}` |

## Fuel budget and verification

SDK 1.8.0 gives `min(2,000,000,000, 200,000,000 + width*height*1024)` fuel per call. Exact completion 0 returns the source immediately; exact completion 100 performs four nearest `to` taps and nothing else. The active path is a single pass with no extra passes: a zoom base of 1 tap (8 nearest reads) or, when Motion Blur Amount * env > 0, a fixed 5-tap loop (40 nearest reads); plus, when Prism Weight * env > 0, 3 prism positions x 4 channels x 2 inputs = 24 nearest reads. Maximum is 64 nearest reads per pixel. The grade block runs only when non-neutral and adds arithmetic only. Fuel is constant per pixel for fixed parameters. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.

License MIT.
