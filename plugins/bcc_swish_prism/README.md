# BCC+ Swish Prism

NinoCut MainFX effect `com.themikudev.mainfx.bcc_swish_prism` — a clean-room remake of the Boris FX Continuum 2027 **BCC+ Swish Prism** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming clip (`--effect-input to=shot2.png`). Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source unchanged and `completion >= 100` returns nearest `to` unchanged via early-outs that bypass all prism, blur and grade work.
2. **Eased ramp.** `t = completion / 100`; Ease In blends `t` toward `t²`, Ease Out blends toward `1 - (1 - u)²`; envelope `env = max(sin(pi*u), 0)`.
3. **Swish pan.** Outgoing `source` is sampled at `x + u*width` (exits left) and incoming `to` at `x - (1-u)*width` (enters from the right). A fixed 5-tap binomial pan blur (offsets `-2, -1, 0, +1, +2` times `sigma`; weights `1/16, 4/16, 6/16, 4/16, 1/16`) with `sigma = min(0.022 * env * width, 0.06 * width)` softens the motion. A 1-pixel anti-aliased ownership handoff across the moving seam `(1-u)*width` blends the two blurred layers.
4. **Prism field.** The prism centre is `((0.5 + 0.5*shift_x) * width, (0.5 + 0.5*shift_y) * height)`. In shortest-side normalized coordinates `(vx, vy)` around that centre, radial distance `rr = hypot(vx, vy)` and angle `ang = atan2(vy, vx)`. Radial weight is `pow(clamp(rr/0.85, 0, 1), 1 + 1.5*falloff)`; the swirl angle is `ang + (0.35 + 1.3*falloff) * 2 * (u - 0.5) * env * clamp(rr, 0, 1.5)`. **Smooth Mode = Automatic** leaves both continuous. **Manual** quantizes radial weight to `steps = mix(3, 24, smoothness/100)` steps (80% blend) and swirl to the same angular step count (55% blend), so low Smoothness produces stepped offsets and high Smoothness approaches a continuous prism.
5. **Chromatic dispersion.** Displacement magnitude is `depth_delta/100 * 0.26 * env * weight/100 * radial * shortest_side` pixels. Red is sampled at `+disp * (cos swirl, sin swirl)`, green and alpha at the undisplaced pan position, and blue at `-disp * (cos swirl, sin swirl)`, each tap using nearest sampling and Edge Mode (Transparent = drop outside taps, Repeat = clamp edge pixels, Reflect = mirror).
6. **Prism Colors Group.** Radial phase `fp = clamp(rr*(0.9 + 0.6*env)/0.85 + abs(depth_delta)/100*0.15*env, 0, 1)` selects a Short -> Mid -> Long colour gradient. Fringe tint strength `t = clamp(abs(depth_delta)/100 * 2 * env * weight/100 * (0.25 + 0.75*radial), 0, 1)` scales per-channel gains `1 + t*(1.7*colour - 0.45)` on the swished result. Falloff biases both radial falloff and angular shear.
7. **Color Correct Group.** Un-premultiplies the active transition, applies channel gains, temperature, cyan/magenta, luma saturation, hue rotation, brightness/contrast and gamma, then re-premultiplies. Neutral defaults skip grading.

### Clean-room approximations and limits

- The public research documents 25 controls across Prism Group (Depth Delta, Prism Shift, Smooth Mode, Smoothness, Weight), Prism Colors Group (Short/Mid/Long Color, Falloff, Edge Mode), Color Correct (10 controls) and Animation Tuning (Ease In, Ease Out). Defaults, ranges, formulas and presets are not published; all numeric defaults, bounds, the horizontal-only swish direction, fixed 5-tap blur, radial/swirl formulas, quantization rules, fringe tint math and 1-pixel seam handoff are original clean-room choices.
- The prism is a 3-tap channel split plus radial fringe tint, not a physical spectral renderer; with Depth Delta or Weight at 0 the prism contribution (displacement and tint) disappears and the result is the swished pan.
- Host-only controls **OSC Enable**, **View Ease Curve** and **GPU Rendering** are omitted, as are shared host features not in the documented control list (Mocha/Pixel Chooser masks, Compare Mode, Preserve Alpha, Mix with Original).
- **Taps / fuel:** single shader, no passes. Mid-transition worst case is 5 taps × 2 clips × 4 channels = 40 nearest reads per pixel (R and B use the displaced prism coordinates, G and A the undisplaced tap); endpoints cost one copy. Constant bounded per-pixel work, well inside the host budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 % | Main | Transition progress; exact 0 = source, 100 = to. |
| depth_delta | float | 35 | -100..100 % | Prism Group | Signed prism depth / dispersion. |
| prism_shift | vec2 | [0, 0] | -1..1 per axis (clamped) | Prism Group | XY prism centre offset from frame centre. |
| smooth_mode | enum | Automatic | Automatic / Manual | Prism Group | Continuous or stepped prism sampling. |
| smoothness | float | 60 | 0..100 % | Prism Group | Manual step count (3..24). |
| weight | float | 60 | 0..100 % | Prism Group | Prism dispersion and fringe strength. |
| short_color | color | #3366ff | color | Prism Colors Group | Short-distance fringe colour. |
| mid_color | color | #33cc66 | color | Prism Colors Group | Mid-distance fringe colour. |
| long_color | color | #ff4433 | color | Prism Colors Group | Long-distance fringe colour. |
| falloff | float | 50 | 0..100 % | Prism Colors Group | Radial exponent / angular shear bias. |
| edge_mode | enum | Repeat | Transparent / Repeat / Reflect | Prism Colors Group | Out-of-frame tap handling. |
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

`classic_prism` (defaults), `dissolve_chroma` (subtle prism, Reflect edges), `stepped_prism` (Manual low Smoothness), `smooth_glass` (fine steps, shifted centre), `edge_shift` (centre shifted lower-right, transparent edges), `warm_prism_grade` (warm saturated grade).

## Build and test

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_swish_prism' --check --no-package --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_swish_prism' --out 'D:\fx\ninocut-fx-test\wave19\bcc_swish_prism\plugin.wasm' --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_swish_prism --effect-preset classic_prism --effect-params '{"completion":50}' --effect-input to=shot2.png`. MIT license.
