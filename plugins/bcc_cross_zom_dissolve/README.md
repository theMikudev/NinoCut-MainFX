# BCC Cross Zom Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_cross_zom_dissolve` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Cross Zom Dissolve** (Cross Zoom Dissolve, BCC Transitions; the "Zom" spelling follows the vendor documentation and the plugin slug). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC+ Cross Zom Dissolve reproduces a rapid zoom distortion in the source footage whose animated intensity masks the dissolve beneath: the outgoing shot zooms in while the incoming shot zooms out. The documented control list has 31 controls in 3 groups: Cross Zoom Group (Master Zoom, Outgoing Zoom, Incoming Zoom, Outgoing Aspect, Incoming Aspect, Zoom Overlap, Lock Centers to Outgoing, Outgoing Zoom Center, Incoming Zoom Center, Edge Mode, Enable Motion Blur, Shutter Angle), Color Correct Group (10) and Animation Tuning (Lock Ease to Outgoing, Outgoing Ease In/Out, Incoming Ease In/Out, Dissolve Duration, OSC Enable, View Ease Curve, GPU Rendering). No formulas, defaults or ranges are published; numeric values here are MainFX clean-room choices.

### Clean-room model

1. **Inputs / output**: implicit `source` is the outgoing clip, required input `to` is the incoming clip (premultiplied RGBA). Output is premultiplied RGBA8 at source dimensions.
2. **Early-outs**: `completion` 0 returns source unchanged; `completion` 100 returns `to` unchanged (zoom, blur and grade bypassed) using nearest taps.
3. **Underlying dissolve**: `t = completion/100`; `d = clamp(0.5 + (t - 0.5)/max(Dissolve Duration/100, 0.0001), 0, 1)`. The final image is `mix(outgoingSample, incomingSample, d)`.
4. **Overlap timing**: with `o = Zoom Overlap/100`, `span = 0.5 + 0.5o`. The outgoing phase `po_raw = clamp(t/span, 0, 1)` spans `[0, span]`; the incoming phase `pi_raw = clamp((t - 0.5(1-o))/span, 0, 1)` spans `[0.5(1-o), 1]`. At Zoom Overlap 0 the outgoing zoom completes over the first half and the incoming zoom runs over the second half (consecutive); at 100 both span the full transition (simultaneous).
5. **Eases**: each phase is shaped by its own pair: `p = mix(p, p*p, EaseIn)`, then `p = mix(p, 1-(1-p)^2, EaseOut)`. With Lock Ease to Outgoing on, the incoming phase uses the outgoing ease values.
6. **Zoom scales**: `ao = Master Zoom * Outgoing Zoom`, `ai = Master Zoom * Incoming Zoom`; outgoing scale `so = 1 + ao * po` (grows from 1 to 1+ao), incoming scale `si = 1 + ai * (1 - pi)` (resolves from 1+ai down to 1).
7. **Centers and aspect**: centers are normalized picture coordinates mapped with `n * (size - 1)`; incoming center mirrors the outgoing center when Lock Centers to Outgoing is on. Area-preserving aspect `a = 1 + Aspect/100` maps outgoing `(qx, qy) = (ocx + (x-ocx)/(so*a), ocy + (y-ocy)*a/so)` and identically for incoming with `si` and `ai`.
8. **Edge Mode**: Transparent drops zoom samples whose nearest coordinate falls outside `[-0.5, size-0.5]` (transparent borders); Repeat clamps to edge pixels; Reflect uses mirrored sampling (host wrap 2).
9. **Motion blur**: when Enable Motion Blur is on and Shutter Angle > 0, each clip takes 5 nearest taps along the radial direction from its own zoom center at the zoomed coordinate, with offsets `t_k * R`, `t_k = -0.4..0.4`, weights 0.1, 0.2, 0.4, 0.2, 0.1, and `R = (Shutter Angle/360) * 0.08 * min(width,height) * a/(1+a)` using that clip's zoom amount `a`. Otherwise one zoom tap per clip is used.
10. **Color Correct**: Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta and Red/Green/Blue gains apply to the unpremultiplied blended result only while the transition is active and only when non-neutral. Constants match the rest of the MainFX suite.
11. **Premultiplication**: RGB is clamped to alpha at the output.

### Clean-room approximations

- Zoom scales interpolate linearly with eased phase; they are not a physical lens/depth simulation.
- Motion blur is a compact 5-tap radial smear, not a true shutter accumulation; fast zooms may show discrete ghost taps. When Enable Motion Blur is off, Shutter Angle has no effect.
- The aspect control is modeled as an area-preserving horizontal stretch around each clip's own center rather than an arbitrary per-layer scale.
- Defaults/ranges (Master/Outgoing/Incoming Zoom 0..10, Aspect -90..100, Zoom Overlap 0..100, Shutter Angle 0..360) are MainFX choices. OSC Enable, View Ease Curve and GPU Rendering are host/UI-only controls and are not exposed.

## Parameters

| Name | Type | Default | Range / options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. |
| `master_zoom` | float | 1 | 0..10 x | Cross Zoom Group | Overall multiplier applied to both the outgoing and incoming zoom amounts. |
| `outgoing_zoom` | float | 3 | 0..10 x | Cross Zoom Group | Zoom amount for the outgoing shot: outgoing scale grows from 1 to 1 + Master Zoom * Outgoing Zoom. |
| `incoming_zoom` | float | 3 | 0..10 x | Cross Zoom Group | Zoom amount for the incoming shot: incoming scale resolves from 1 + Master Zoom * Incoming Zoom down to 1. |
| `outgoing_aspect` | float | 0 | -90..100 percent | Cross Zoom Group | Area-preserving aspect stretch applied while the outgoing shot zooms: positive widens horizontally, negative narrows. |
| `incoming_aspect` | float | 0 | -90..100 percent | Cross Zoom Group | Area-preserving aspect stretch applied while the incoming shot zooms: positive widens horizontally, negative narrows. |
| `zoom_overlap` | float | 60 | 0..100 percent | Cross Zoom Group | 0 makes the zooms consecutive (outgoing over the first half, incoming over the second half); 100 makes both span the whole transition simultaneously. |
| `lock_centers_to_outgoing` | bool | false | x, y in 0..1 | Cross Zoom Group | Forces the incoming zoom center to follow the outgoing zoom center; Incoming Zoom Center is ignored. |
| `outgoing_zoom_center` | vec2 | [0.5,0.5] | x, y in 0..1 | Cross Zoom Group | Zoom center of the outgoing shot in normalized picture coordinates (0..1). |
| `incoming_zoom_center` | vec2 | [0.5,0.5] | x, y in 0..1 | Cross Zoom Group | Zoom center of the incoming shot in normalized picture coordinates (0..1), ignored when Lock Centers to Outgoing is on. |
| `edge_mode` | enum | "Repeat" | Transparent / Repeat / Reflect | Cross Zoom Group | How zoom samples outside the frame are handled: Transparent drops them (transparent borders), Repeat clamps to edge pixels, Reflect mirrors edge pixels. |
| `enable_motion_blur` | bool | false | x, y in 0..1 | Cross Zoom Group | Turns on a 5-tap radial motion smear for both zooming shots. |
| `shutter_angle` | float | 180 | 0..360 deg | Cross Zoom Group | Shutter opening in degrees controlling the radial smear length when Enable Motion Blur is on (360 = longest smear). |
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
| `lock_ease_to_outgoing` | bool | false | x, y in 0..1 | Animation Tuning Group | Links the incoming ease settings to the outgoing ease settings; Incoming Ease In/Out are ignored. |
| `outgoing_ease_in` | float | 0 | 0..100 percent | Animation Tuning Group | Slows the start of the outgoing zoom by blending its phase toward a quadratic ease-in. |
| `outgoing_ease_out` | float | 0 | 0..100 percent | Animation Tuning Group | Slows the end of the outgoing zoom by blending its phase toward a quadratic ease-out. |
| `incoming_ease_in` | float | 0 | 0..100 percent | Animation Tuning Group | Slows the start of the incoming zoom by blending its phase toward a quadratic ease-in. |
| `incoming_ease_out` | float | 0 | 0..100 percent | Animation Tuning Group | Slows the end of the incoming zoom by blending its phase toward a quadratic ease-out. |
| `dissolve_duration` | float | 100 | 0..100 percent | Animation Tuning Group | Width of the underlying cross-dissolve in transition-progress units; 100 spans the whole transition, smaller values concentrate the dissolve in the middle. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `classic_cross` | Halfway cross zoom with equal 3x zoom amounts and 60% overlap. | `{"completion":50,"master_zoom":1,"outgoing_zoom":3,"incoming_zoom":3,"zoom_overlap":60}` |
| `simultaneous_motion` | Halfway fully overlapping 3.75x zooms with 180 degree shutter motion blur. | `{"completion":50,"master_zoom":1.5,"outgoing_zoom":2.5,"incoming_zoom":2.5,"zoom_overlap":100,"enable_motion_blur":true,"shutter_angle":180}` |
| `consecutive` | Halfway consecutive 4x zooms with symmetric ease on each half. | `{"completion":50,"master_zoom":1,"outgoing_zoom":4,"incoming_zoom":4,"zoom_overlap":0,"outgoing_ease_out":40,"incoming_ease_in":40}` |
| `dual_centers` | Halfway cross zoom from an upper-left outgoing center into a lower-right incoming center with opposing aspect stretches. | `{"completion":50,"master_zoom":1.2,"outgoing_zoom":3,"incoming_zoom":3,"outgoing_zoom_center":[0.3,0.35],"incoming_zoom_center":[0.7,0.65],"outgoing_aspect":25,"incoming_aspect":-15,"zoom_overlap":75}` |
| `soft_transparent` | Halfway 2x zooms with transparent edges, 75% overlap and symmetric ease on both clips. | `{"completion":50,"master_zoom":0.8,"outgoing_zoom":2.5,"incoming_zoom":2.5,"zoom_overlap":75,"edge_mode":"Transparent","outgoing_ease_in":25,"outgoing_ease_out":25,"incoming_ease_in":25,"incoming_ease_out":25}` |
| `warm_motion` | Halfway 1.3x master zoom with 240 degree shutter motion blur and a warm, saturated grade. | `{"completion":50,"master_zoom":1.3,"outgoing_zoom":3.2,"incoming_zoom":2.8,"enable_motion_blur":true,"shutter_angle":240,"hue":8,"saturation":120,"temperature":35,"contrast":110}` |
| `full` | 100%: output is the to image only. | `{"completion":100}` |

## Fuel budget and verification

SDK 1.8.0 gives `min(2,000,000,000, 200,000,000 + width*height*1024)` fuel per call. Exact completion 0 returns the source immediately; exact completion 100 performs four nearest `to` taps and nothing else. The active path is a single pass with no extra passes. Without motion blur it reads 4 nearest source channels plus 4 nearest `to` channels (8 reads); with Enable Motion Blur and Shutter Angle > 0 it runs a fixed 5-iteration loop reading 5 taps x 4 channels x 2 clips = 40 nearest reads (fewer in Transparent mode near borders). The grade block runs only when non-neutral and adds arithmetic only. Fuel is constant per pixel for fixed parameters. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.

License MIT.
