# Layer

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_layer` (clean-room remake of Boris FX Sapphire 2027 Layer, Composite category). Primary source: public Sapphire documentation (`https://borisfx.com/documentation/sapphire/ae/layer/`).

Layer places the Foreground image (implicit source) over the Background image (optional `background` input) using one of 24 documented blending operations. Each input's colors can be tweaked with Lights, Darks, Saturation, Hue Shift and Blur; the blended result with Result Lights/Darks/Saturation/Hue Shift. Swap Inputs exchanges the clips, an optional Matte supplies Foreground opacities, and Soft Borders / Blur Subpixel / Comp Premult / Opacity control alpha and edge behavior. Output is premultiplied RGBA8 at the same dimensions.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source (implicit) | Foreground | yes | Current layer; the clip to use as foreground. RGBA8 premultiplied. |
| `background` | background | no | Background clip. Sampled 1:1 at `(x, y)` (bilinear, clamp wrap); omitted = transparent black (zeros). |
| `matte` | matte | no | Specifies the opacities of the Foreground (or of the original Background clip when `swap_inputs` is on). If omitted, the Foreground alpha is used. Scaled by `fg_opacity`. Monochrome value chosen by `matte_use`: Luma = Rec.709 luma of matte RGB, Alpha = matte alpha, All Opaque = 1.0. |

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `mode` | enum | Normal | 24 modes (see below) | Blending method. |
| `swap_inputs` | bool | false | | Swaps Background and Foreground; Fg* parameters (including Fg Blur, Fg Opacity and the Matte) then affect the original Background clip and Bg* parameters affect the original source. |
| `fg_opacity` | float | 1 | 0..1 | Scales Foreground opacity; 0 leaves the Background unchanged. |
| `fg_lights` | float | 1 | -8..8 | Scales Foreground RGB. |
| `fg_darks` | float | 0 | -8..8 | Adds gray to dark regions: `c + darks * max(1 - c, 0)`. |
| `fg_saturation` | float | 1 | 0..8 | Saturation around Rec.709 luma. |
| `fg_hue_shift` | float | 0 | -4..4 (revolutions) | YIQ hue rotation by 360deg * value. |
| `fg_blur` | float | 0 | 0..4 (x short side) | Foreground Gaussian blur sigma = value * min(width, height) px. |
| `bg_lights` | float | 1 | -8..8 | Scales Background RGB. |
| `bg_darks` | float | 0 | -8..8 | Dark-region offset for Background. |
| `bg_saturation` | float | 1 | 0..8 | Background saturation. |
| `bg_hue_shift` | float | 0 | -4..4 (revolutions) | Background YIQ hue rotation. |
| `bg_blur` | float | 0 | 0..4 (x short side) | Background Gaussian blur sigma. |
| `result_lights` | float | 1 | -8..8 | Scales the blended result. |
| `result_darks` | float | 0 | -8..8 | Dark-region offset for the result. |
| `result_saturation` | float | 1 | 0..8 | Result saturation. |
| `result_hue_shift` | float | 0 | -4..4 (revolutions) | Result YIQ hue rotation. |
| `matte_use` | enum | Alpha | Luma, Alpha, All Opaque | Matte channel conversion. |
| `blur_subpixel` | bool | true | | On = fractional blur sigma; off = sigma rounded to whole pixels. |
| `soft_borders` | bool | false | | On = transparent borders outside the frame before blurring; off = clamp edge samples. |
| `comp_premult` | bool | true | | On = Foreground RGB treated as premultiplied by a separate Matte; off = treated as straight. |
| `opacity` | enum | Normal | All Opaque, Normal, As Premult | Opacity handling (see below). |

All documented defaults are kept (Mode Normal, Swap Inputs off, Fg Opacity 1, Lights 1, Darks 0, Saturation 1, Hue Shift 0, Blur 0, Matte Use Alpha, Blur Subpixel on, Soft Borders off, Comp Premult on, Opacity Normal). Where Sapphire lists "any" or "0 or greater", practical NinoCut caps apply (Lights/Darks -8..8, Saturation 0..8, Hue -4..4 revolutions, Blur 0..4 short side).

## Clean-room algorithm

### 1. Layers, blur passes, alpha decode

- Passes `la_srch`/`la_srcv` blur the stored source and `la_bgh`/`la_bgv` blur the stored background input: 5-tap separable Gaussian, weights `exp(-0.5 k^2)`, k = -2..2, taps at `k * sigma` with `sigma = blur * min(width, height)` px (rounded to whole pixels when `blur_subpixel` is off). Passes skip sampling and copy the single pixel when sigma rounds to 0. With `soft_borders` on, samples outside `[0, width-1]` / `[0, height-1]` read 0 (transparent black); with it off, input sampling clamps to the edge pixel. Blur sigma follows the effective role: with `swap_inputs` on, the source pass uses Bg Blur and the background pass uses Fg Blur.
- Shader selects raw (or blurred) stored RGBA per role: unswapped fg = source, bg = `background`; swapped fg = `background`, bg = source. Missing background reads zeros.
- **Matte:** `A_f_raw` = matte monochrome value (Luma / Alpha / 1.0 for All Opaque) when `matte` is available; otherwise `1` in All Opaque or the Foreground stored alpha. Effective Foreground weight `W = clamp(A_f_raw * fg_opacity, 0, 1)`. Backdrop alpha `A_b = 1` in All Opaque, else Background stored alpha.
- **Straight colors:** `Normal` unpremultiplies: Background RGB / `A_b` (0 if alpha 0); Foreground RGB / source alpha, or when a Matte is supplied and not blurred: / `A_f_raw` if `comp_premult` is on, else kept straight if off (blurred Foreground always unpremultiplies by its blurred alpha). `All Opaque` and `As Premult` use stored RGB directly (All Opaque sets `A_f_raw = 1` without a Matte and `A_b = 1`; As Premult keeps matte/alpha).

### 2. Tone (Foreground, Background, Result)

Order per layer: **Saturation** `l + (c - l) * sat` with `l = 0.2126r + 0.7152g + 0.0722b` -> **Hue Shift** (YIQ rotation: Y/I/Q, rotate I/Q by `2*pi*hue_shift`, convert back) -> **Lights** `c * lights` -> **Darks** `c + darks * max(1 - c, 0)`; clamped 0..1. Same order for Fg*, Bg* and Result* groups.

### 3. Blend

Let `Cf`, `Cb` be tone-adjusted straight Foreground / Background colors, `W` Foreground weight, `A_b` Background alpha. Except Dissolve, the result uses the W3C source-over-with-blend-function formula in premultiplied space:
`alpha_r = W + A_b * (1 - W)`; `co = W*(1 - A_b)*Cf + W*A_b*B(Cb, Cf) + (1 - W)*A_b*Cb`; straight result = `co / alpha_r` (0 if alpha 0). B(Cb, Cf) is the blend function with Background as backdrop `b` and Foreground as source `s` (inputs clamped 0..1, result clamped 0..1):

| Mode | Formula |
| --- | --- |
| Normal | s |
| Dissolve | `h = hash2(x*0.731 + 4.37, y*0.917 + 9.13)`; if `h < W` use Foreground (alpha `A_f_raw`), else Background (alpha `A_b`). Probability rises with W; pattern is fixed in pixel space. |
| Multiply | b*s |
| Screen | b + s - b*s |
| Overlay | b < 0.5 ? 2bs : 1 - 2(1-b)(1-s) |
| Soft Light | s <= 0.5 ? b - (1-2s)b(1-b) : b + (2s-1)(D(b)-b), D(b) = b<=0.25 ? ((16b-12)b+4)b : sqrt(b) |
| Hard Light | s < 0.5 ? 2bs : 1 - 2(1-b)(1-s) |
| Color Dodge | b <= 0 ? 0 : (s >= 1 ? 1 : min(1, b/(1-s))) |
| Color Burn | b >= 1 ? 1 : (s <= 0 ? 0 : 1 - min(1, (1-b)/s)) |
| Darken / Lighten | min(b, s) / max(b, s) |
| Add | b + s |
| Subtract | b - s |
| Difference | abs(b - s) |
| Exclusion | b + s - 2bs |
| Hue | `SetLum(SetSat(Cf, Sat(Cb)), Lum(Cb))`: hue of Foreground with saturation and luminance of Background |
| Saturation | `SetLum(SetSat(Cb, Sat(Cf)), Lum(Cb))`: saturation of Foreground with hue and luminance of Background |
| Chroma | `SetLum(Cf, Lum(Cb))`: hue and saturation of Foreground with luminance of Background |
| Luminance | `SetLum(Cb, Lum(Cf))`: luminance of Foreground with hue and saturation of Background |
| Linear Dodge | b + s (clamped at 1) |
| Linear Burn | b + s - 1 |
| Linear Light | b + 2s - 1 |
| Vivid Light | s < 0.5 ? ColorBurn(b, 2s) : ColorDodge(b, 2s - 1) |
| Pin Light | s < 0.5 ? min(b, 2s) : max(b, 2s - 1) |

Non-separable helpers follow W3C: `Lum = 0.3r + 0.59g + 0.11b`; `Sat = max - min`; SetSat maps min channel to 0, max channel to s and rescales the middle; SetLum adds `l - Lum` then ClipColor pulls out-of-range channels back via the luminance. Dissolve uses `hash2` (deterministic, no frame dependence).

### 4. Result tone and output

Straight blend result receives Result Saturation -> Result Hue Shift -> Result Lights -> Result Darks, is clamped 0..1 and premultiplied: `rgb = result * alpha_r`, `a = alpha_r`. All Opaque always gives `alpha_r = 1`. RGBA8 clamped, same dimensions.

## Clean-room approximations and limitations

- Sapphire internals are undocumented. This port defines explicit, bounded math: 5-tap Gaussian blur on premultiplied inputs applied **before** per-layer tone (so Blur + Lights/Hue do not commute with Sapphire's internal ordering), YIQ hue rotation for Hue Shift, W3C non-separable blends with 0.3/0.59/0.11 luma, and a deterministic per-pixel hash for Dissolve (no frame jitter parameter exists on Sapphire Layer).
- Hue Shift is a linear RGB rotation, so it slightly changes perceived luminance for saturated colors and can push channels out of gamut before clamping.
- Blur is applied to premultiplied stored values; with a separate Matte and `comp_premult` off plus Blur on, Foreground is unpremultiplied by its blurred alpha (documented limitation).
- A missing Background is transparent black: Normal mode then shows only the Foreground (weighted by its alpha), Multiply with a missing Background yields black, etc. Supply `--effect-input background=<file>` for real compositing.
- Mocha/tracking and host preset UI are not included.

## Limits and fuel

- Output RGBA8 premultiplied, same dimensions. 4 named passes + shader = 5 passes.
- Cost per pixel: each active blur pass uses 5 taps x 4 channels (inactive sigma rounds to 0 -> single sample); the shader uses 8 pass loads when any blur is active, or 4 background loads when neither blur is, plus constant arithmetic (no loops, 22 helper functions, 24-way blend dispatch).

## Presets

| Preset | Description |
| --- | --- |
| `normal_default` | Documented defaults. |
| `screen_blend` | Screen, bg_lights 0.9, result_saturation 1.05. |
| `multiply_tint` | Multiply, fg_saturation 0.6, bg_lights 1.05. |
| `soft_light_glow` | Soft Light, fg_lights 1.15, fg_blur 0.02, bg_saturation 1.15. |
| `linear_dodge_pop` | Linear Dodge, fg_opacity 0.85, result_lights 0.95. |
| `hue_blend` | Hue, bg_saturation 1.2, result_saturation 1.1. |
| `dissolve_50` | Dissolve, fg_opacity 0.5. |
| `swapped_subtract` | Subtract, swap_inputs true, bg_darks 0.02. |
| `blurred_foreground` | Normal, fg_blur 0.03, blur_subpixel true, soft_borders true, fg_opacity 0.85. |
| `luminance_bw` | Luminance, fg_lights 1.1, result_saturation 1.05. |

## Build

`Build.exe --dir . --check --json` then `Build.exe --dir . --out <path>/plugin.wasm --no-package --json` (SDK 1.8.0).
