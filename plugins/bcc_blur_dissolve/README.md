# BCC+ Blur Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_blur_dissolve` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Blur Dissolve** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming clip. Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source; `completion >= 100` returns `to`. Both early-outs bypass blur and grading.
2. **Pass `bd_mix` (rgba32f).** Mixes source and `to` with the dissolve timed by Dissolve Duration: `d = clamp(0.5 + (t-0.5)/max(dissolve_duration/100, 0.0001), 0, 1)`. This intermediate is for pass lookups only, so lookups can use nearest sampling.
3. **Blur envelope.** `u` blends toward `t^2` (Ease In), `1-(1-u)^2` (Ease Out), then smoothstep (Ease Mid); `env = (4u(1-u))^(1 + Ease Mid)` is 0 at both ends and peaks mid-transition, so blur automatically rises and falls to obscure the dissolve.
4. **Pass `bd_blur` (rgba32f).** Bounded cross blur of `bd_mix` with per-channel radii:
   - Base radii: `rx = min(0.0035 * Blur * Blur X * env * width, 0.12*width)`, `ry = min(0.0035 * Blur * Blur Y * env * height, 0.12*height)`. Each channel multiplies by its own Blur Red/Green/Blue/Alpha.
   - Blur Quality selects the tap weights: **Box** 5-tap cross (center 1, +/-1 axial 1; far weights 0); **Pyramid** 9-tap cross (center 2, +/-1 axial 2, +/-2 axial 1); **Pyramid Smoother** 9-tap cross (4, 2, 1); **Gaussian** 9-tap cross (0.30, 0.13, 0.045). Weights are normalized.
   - Edge Mode: **Transparent** zeroes taps rounding outside the frame; **Repeat** clamps taps to edge pixels (wrap 0); **Reflect** mirrors pixels (wrap 2). Taps are nearest.
5. **Final shader.** Reads `bd_blur`, then applies the Color Correction group when non-neutral: channel gains, Temperature (+/-20% red/blue), Cyan/Magenta (+/-10% red/blue vs green), Rec.709 saturation, hue rotation, brightness offset, contrast around 0.5 and gamma `pow(x, 1/gamma)`. RGB is clamped and limited to alpha.

### Clean-room approximations and limits

- The research notes confirm 30 controls in 3 groups (Channel Blur Group: Blur Quality Box/Pyramid/Pyramid Smoother/Gaussian, Blur, Blur X/Y, Blur Red/Green/Blue/Alpha, Edge Mode Transparent/Repeat/Reflect; Color Correction Group: Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green, Blue; Animation Tuning: Glow Ease In/Mid/Out, Dissolve Duration, View Ease Curve, OSC Enable, GPU Rendering), but publish no kernels, defaults or ranges. Default Pyramid, radius scaling, cross tap weights, ease hull, color-correct constants and numeric defaults/ranges are clean-room choices.
- Instead of a large separable Gaussian/pyramid pyramid, the blur is a single bounded 5/9-tap cross applied to the mixed dissolve; per-channel radii sample each channel at its own tap offsets. Strong horizontal/vertical ratios keep a cross (not rotated) footprint.
- HUD-only View Ease Curve, OSC Enable, GPU Rendering and shared host controls are omitted.
- **Taps / fuel:** three passes (mix, blur, shader); the blur pass performs at most 9 taps x 4 channels = 36 nearest pass reads per pixel (fewer for Box, since far weights are zero). Constant bounded work, comparable to other MainFX blur transitions and inside the host fuel budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 | Main |
| blur_quality | enum | Pyramid | Box, Pyramid, Pyramid Smoother, Gaussian | Channel Blur Group |
| blur | float | 10 | 0..100 | Channel Blur Group |
| blur_x | float | 1 | 0..4 | Channel Blur Group |
| blur_y | float | 1 | 0..4 | Channel Blur Group |
| blur_red | float | 1 | 0..4 | Channel Blur Group |
| blur_green | float | 1 | 0..4 | Channel Blur Group |
| blur_blue | float | 1 | 0..4 | Channel Blur Group |
| blur_alpha | float | 1 | 0..4 | Channel Blur Group |
| edge_mode | enum | Repeat | Transparent, Repeat, Reflect | Channel Blur Group |
| hue | float | 0 | -180..180 | Color Correction Group |
| saturation | float | 100 | 0..400 | Color Correction Group |
| brightness | float | 0 | -100..100 | Color Correction Group |
| contrast | float | 100 | 0..400 | Color Correction Group |
| gamma | float | 1 | 0.1..4 | Color Correction Group |
| temperature | float | 0 | -100..100 | Color Correction Group |
| cyan_magenta | float | 0 | -100..100 | Color Correction Group |
| red | float | 100 | 0..400 | Color Correction Group |
| green | float | 100 | 0..400 | Color Correction Group |
| blue | float | 100 | 0..400 | Color Correction Group |
| ease_in | float | 0 | 0..100 | Animation Tuning Group |
| ease_mid | float | 0 | 0..100 | Animation Tuning Group |
| ease_out | float | 0 | 0..100 | Animation Tuning Group |
| dissolve_duration | float | 100 | 0..100 | Animation Tuning Group |

Full descriptions live in `marketplace.json`.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip blurred and dissolved in. |

## Presets

`pyramid_half`, `gauss_heavy`, `box_soft`, `vertical_smoother`, `rgb_split`, `transparent_edges`, `warm_soft`, `full`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_blur_dissolve --check --json
Build.exe --dir plugins/bcc_blur_dissolve --out dist/bcc_blur_dissolve.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_blur_dissolve --effect-preset gauss_heavy --effect-params '{"completion":50}' --effect-input to=shot2.png`. MIT license.
