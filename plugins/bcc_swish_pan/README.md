# BCC+ Swish Pan

NinoCut MainFX effect `com.themikudev.mainfx.bcc_swish_pan` — a clean-room remake of the Boris FX Continuum 2027 **BCC+ Swish Pan** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming clip (`--effect-input to=shot2.png`). Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source unchanged and `completion >= 100` returns nearest `to` unchanged. Both are early-outs that bypass easing, blur, geometry and grading.
2. **Eased ramp.** `t = completion / 100`. Ease In blends `t` toward `t²`; Ease Out then blends toward `1 - (1 - u)²`. The blur envelope is `max(sin(pi * u), 0)`, peaking at the midpoint.
3. **Swish pan geometry.** Outgoing `source` is sampled at `x + u*width` (the clip slides out to the left) and incoming `to` at `x - (1-u)*width` (the clip slides in from the right). A 1-pixel anti-aliased ownership handoff across the moving seam `(1-u)*width` blends the two blurred layers (premultiplied), so the incoming clip takes over the frame as the outgoing clip leaves.
4. **Directional + perpendicular blur.** Peak horizontal sigma is `min(0.0008 * blur * env * width, 0.12*width)`; peak vertical sigma is `min(0.0005 * perpendicular_blur * env * height, 0.08*height)`. The kernel is a bounded 9-tap cross: center, horizontal offsets `±sigma_x` and `±2*sigma_x`, vertical offsets `±sigma_y` and `±2*sigma_y`. Quality selects the 5-tap weights: **Box** 0.2/0.2/0.2 (uniform), **Pyramid** 0.333334/0.222222/0.111111 (2-2-1 cross), **Pyramid Smoother** 0.30/0.25/0.10 (spread), **Gaussian** 0.402619/0.244203/0.054487 (Gaussian-decaying). Total weight is 1; the vertical share is `sigma_y / (sigma_x + sigma_y)` and the horizontal share is the remainder. When both sigmas are zero only one center tap per clip is read. All taps are nearest samples (filter 0).
5. **Edge Mode.** Applies to out-of-frame blur taps: **Transparent** drops outside taps (zero), **Repeat** clamps taps to the nearest edge pixel, **Reflect** mirrors taps back into the frame.
6. **Color Correct Group.** The active composited transition is un-premultiplied, graded (channel gains, temperature warm/cool, cyan/magenta, luma-weighted saturation, hue rotation, brightness/contrast around 0.5, gamma) and re-premultiplied. Neutral defaults skip grading entirely.

### Clean-room approximations and limits

- The public research documents 19 controls across Blur Group (Blur Quality, Blur, Edge Mode, Perpendicular Blur), Color Correct (10 controls) and Animation Tuning (Ease In, Ease Out). Defaults, ranges, formulas and presets are not published by the research; every numeric default, bound, the horizontal-only pan direction, sigma mappings, 5-tap quality weights, perpendicular axis interpretation and 1-pixel seam handoff are original clean-room choices.
- Research labels "Perpendicular Blur" as controlling the horizontal blur amount; because the swish pan itself is horizontal in this implementation, main blur runs along the pan axis and Perpendicular Blur softens vertically (across the pan axis).
- Host-only controls **OSC Enable**, **View Ease Curve** and **GPU Rendering** are omitted, as are shared host features not in the documented control list (Mocha/Pixel Chooser masks, Compare Mode, Preserve Alpha, Mix with Original).
- **Taps / fuel:** single shader, no passes. Mid-transition worst case is 9 taps × 2 clips × 4 channels = 72 nearest reads per pixel; with Perpendicular Blur = 0 only the center plus four horizontal taps can be non-zero (40 reads before zero-weight skips). Endpoints cost one source copy, and zero blur collapses to two center samples. Constant bounded per-pixel work, well inside the host budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 % | Main | Transition progress; exact 0 = source, 100 = to. |
| blur_quality | enum | Pyramid | Box / Pyramid / Pyramid Smoother / Gaussian | Blur Group | 5-tap weight family. |
| blur | float | 35 | 0..100 % | Blur Group | Horizontal swish blur along the pan axis. |
| edge_mode | enum | Repeat | Transparent / Repeat / Reflect | Blur Group | Out-of-frame blur tap handling. |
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
- Output: `rgba8`, same dimensions. Animate `completion` from 0 to 100 and pass `--effect-input to=shotB.png`.

## Presets

`classic_swish` (defaults), `hard_box` (Box blur, longer streak, snappier ease-in), `gaussian_soft` (Gaussian main blur, perpendicular softening), `warm_broadcast` (Pyramid Smoother, warm/punchy grade), `cool_whip` (long cool whip pan), `chroma_pop` (saturated hue-twisted swish).

## Build and test

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_swish_pan' --check --no-package --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_swish_pan' --out 'D:\fx\ninocut-fx-test\wave19\bcc_swish_pan\plugin.wasm' --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_swish_pan --effect-preset classic_swish --effect-params '{"completion":50}' --effect-input to=shot2.png`. MIT license.
