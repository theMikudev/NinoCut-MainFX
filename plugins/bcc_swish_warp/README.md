# BCC+ Swish Warp

NinoCut MainFX effect `com.themikudev.mainfx.bcc_swish_warp` — a clean-room remake of the Boris FX Continuum 2027 **BCC+ Swish Warp** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming clip (`--effect-input to=shot2.png`). Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source unchanged and `completion >= 100` returns nearest `to` unchanged via early-outs that bypass warp, blur and grade work.
2. **Eased ramp.** `t = completion / 100`; Ease In blends `t` toward `t²`, Ease Out blends toward `1 - (1 - u)²`; envelope `env = max(sin(pi*u), 0)`.
3. **Swish pan.** Outgoing `source` is sampled at `x + u*width` (exits left) and incoming `to` at `x - (1-u)*width` (enters from the right); a 1-pixel anti-aliased ownership handoff across the moving seam `(1-u)*width` blends the two warped/blurred layers (premultiplied).
4. **Blur Group.** Peak horizontal sigma `min(0.0008 * blur * env * width, 0.12*width)`, peak vertical sigma `min(0.0005 * perpendicular_blur * env * height, 0.08*height)`. A bounded 9-tap cross kernel (center, horizontal `±sigma_x`, `±2*sigma_x`, vertical `±sigma_y`, `±2*sigma_y`) uses 5-tap quality weights: **Box** 0.2/0.2/0.2, **Pyramid** 0.333334/0.222222/0.111111, **Pyramid Smoother** 0.30/0.25/0.10, **Gaussian** 0.402619/0.244203/0.054487. The vertical share of the side weights is `sigma_y/(sigma_x+sigma_y)`; with both sigmas zero only the center tap runs (which still receives the warp). **Blur Edge Mode** handles tap coordinates outside the clip frame before warping: Transparent drops the tap, Repeat clamps to edge pixel coordinates, Reflect mirrors coordinates back into the frame.
5. **Warp Group.** Every surviving tap coordinate `(px, py)` passes through the radial lens map. With frame centre `c = ((width-1)/2, (height-1)/2)`, half-diagonal `hd`, correction `corr` clamped to 0.25..4 and `k = distortion/100 * 0.65 * env`: normalized radius² `r2 = clamp(((px-cx)*corr_x/hd)² + ((py-cy)*corr_y/hd)², 0, 4)`; radial factor `f = max(1 + k*r2, 0.25)`; warped sample `s = c + (p - c) * corr / f`. Positive Distortion moves content outward toward the corners; negative moves it inward. **Warp Edge Mode** handles the warped sample coordinate: Transparent drops out-of-frame samples, Repeat clamps (wrap 0), Reflect mirrors (wrap 2). All reads are nearest (filter 0).
6. **Color Correct Group.** Un-premultiplies the active transition, applies channel gains, temperature, cyan/magenta, luma saturation, hue rotation, brightness/contrast and gamma, then re-premultiplies. Neutral defaults skip grading.

### Clean-room approximations and limits

- The public research documents 22 controls across Warp Group (Distortion, X and Y Correction, Edge Mode), Blur Group (Blur Quality, Blur, Edge Mode, Perpendicular Blur), Color Correct (10 controls) and Animation Tuning (Ease In, Ease Out). Defaults, ranges, formulas and presets are not published; all numeric defaults, bounds, horizontal-only swish direction, sigma mappings, 5-tap quality weights, radial lens formula, correction interpretation, 1-pixel seam handoff and warp-before-blur order are original clean-room choices.
- Both Edge Modes are implemented separately: Blur Edge Mode remaps/blocks the blur tap in layer space before warping, while Warp Edge Mode handles the warped sample in frame space.
- Host-only controls **OSC Enable**, **View Ease Curve** and **GPU Rendering** are omitted, as are shared host features not in the documented control list (Mocha/Pixel Chooser masks, Compare Mode, Preserve Alpha, Mix with Original).
- **Taps / fuel:** single shader, no passes. Mid-transition worst case is 9 taps × 2 clips × 4 channels = 72 nearest reads per pixel; with Perpendicular Blur = 0 only the center plus four horizontal taps can be non-zero, and with Blur = 0 only the warped center tap per clip runs. Each active tap adds a handful of warp arithmetic ops. Constant bounded per-pixel work, well inside the host budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 % | Main | Transition progress; exact 0 = source, 100 = to. |
| distortion | float | 35 | -100..100 % | Warp Group | Signed radial lens distortion, peaking mid-transition. |
| x_and_y_correction | vec2 | [1, 1] | 0.25..4 per axis (clamped) | Warp Group | Centered X/Y compensation scale. |
| warp_edge_mode | enum | Repeat | Transparent / Repeat / Reflect | Warp Group | Warped-sample edge handling (Edge Mode). |
| blur_quality | enum | Pyramid | Box / Pyramid / Pyramid Smoother / Gaussian | Blur Group | 5-tap blur weight family. |
| blur | float | 35 | 0..100 % | Blur Group | Horizontal swish blur along the pan axis. |
| blur_edge_mode | enum | Repeat | Transparent / Repeat / Reflect | Blur Group | Blur-tap edge handling before warping (Edge Mode). |
| perpendicular_blur | float | 0 | 0..100 % | Blur Group | Vertical blur across the pan axis. |
| hue | float | 0 | -180..180 deg | Color Correct Group | Hue rotation. |
| saturation | float | 100 | 0..400 % | Color Correct Group | Saturation about luma. |
| brightness | float | 0 | -100..100 % | Color Correct Group | Additive brightness. |
| contrast | float | 100 | 0..400 % | Color Correct Group | Contrast around mid-gray. |
| gamma | float | 1 | 0.1..4 | Color Correct Group | Gamma exponent. |
| temperature | float | 0 | -100..100 % | Color Correct Group | Cool to warm balance. |
| cyan_magenta | float | 0 | -100..100 % | Color Correct Group | Cyan (negative) to magenta (positive). |
| red | float | 100 | 0..400 % | Color Correct Group | Red gain. |
| green | float | 100 | 0..400 % | Color Correct Group | Green gain. |
| blue | float | 100 | 0..400 % | Color Correct Group | Blue gain. |
| ease_in | float | 20 | 0..100 % | Animation Tuning Group | Quadratic ease-in blend. |
| ease_out | float | 20 | 0..100 % | Animation Tuning Group | Quadratic ease-out blend. |

## Inputs and output

- Inputs: implicit `source` (outgoing clip A); **`to`** (role `image`, required) = incoming clip B.
- Output: `rgba8`, same dimensions. Animate `completion` 0 -> 100 and pass `--effect-input to=shotB.png`.

## Presets

`classic_swish` (defaults), `fisheye_whip` (Gaussian blur, stronger outward warp), `squash_wide` (wide correction), `squeeze_tall` (tall correction), `transparent_box` (Box blur, transparent Edge Modes), `warm_cine` (inward warp, warm grade).

## Build and test

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_swish_warp' --check --no-package --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_swish_warp' --out 'D:\fx\ninocut-fx-test\wave19\bcc_swish_warp\plugin.wasm' --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_swish_warp --effect-preset classic_swish --effect-params '{"completion":50}' --effect-input to=shot2.png`. MIT license.
