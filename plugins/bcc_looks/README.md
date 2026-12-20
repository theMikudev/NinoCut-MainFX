# BCC+ Looks

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_looks` (BCC Film Style/Lights clean-room remake, catalog slug `bcc_looks`, type effect).

## Clean-room note and fuel

BCC+ Looks (Continuum 2027, BCC Film Style category) simulates a range of color and black-and-white photographic and film looks, diffusion and color-grad camera filters, lighting gels, film stocks and optical lab processes. The public documentation page lists View (Output, Diffusion Matte, Grad) and shared BCC controls; preset/look internals, formulas, defaults and ranges are not published. All nine look profiles, gradients, filter behavior, tuning bounds and presets here are clean-room choices.

Public vendor documentation (Boris FX Continuum 2027 effect list and documentation pages, as recorded in `third_continuum.md`) was consulted only for documented controls and intended behavior. No vendor code, presets, stock data, sprite art, formulas, or parameter defaults were used; every formula, constant, palette/profile entry, default and preset below is a clean-room choice. See the fuel/cost note at the end.

## Behavior and formulas

**Pipeline**: unpremultiply source -> optional source sharpen -> look grade (saturation, gamma + S-curve contrast, RGB cast, lift) -> optional B&W (Rec.709 luma) -> highlight diffusion -> flat color filter -> graduated gradient ramp -> color correct (RGB offsets, hue rotation, saturation, brightness, contrast, gamma, temperature, cyan/magenta) -> Mix with Original -> premultiply by source alpha. Every stage in Output mode is scaled by `effective amount = amount/100 * matte_mask` (matte mask = 1 if no matte input), so `amount = 0` or a zero matte leaves the source unchanged.
**Look profiles** (`look` enum): each entry supplies saturation multiplier, S-curve contrast, gamma, lift and RGB cast multipliers:
| # | Look | Saturation | Contrast | Gamma | Lift | Cast R,G,B |
|---|---|---|---|---|---|---|
| 0 | Neutral | 1.00 | 1.00 | 1.00 | 0.000 | 1.00, 1.00, 1.00 |
| 1 | Warm Portrait | 1.04 | 1.03 | 0.96 | 0.010 | 1.06, 1.00, 0.94 |
| 2 | Cool Cinema | 0.88 | 1.14 | 1.07 | 0.015 | 0.93, 1.00, 1.08 |
| 3 | Vintage Fade | 0.78 | 0.82 | 1.14 | 0.085 | 1.04, 1.00, 0.94 |
| 4 | Golden Hour | 1.08 | 1.05 | 0.97 | 0.012 | 1.12, 1.02, 0.86 |
| 5 | Moonlight | 0.72 | 1.12 | 1.12 | 0.028 | 0.86, 0.96, 1.16 |
| 6 | Tropical Punch | 1.38 | 1.16 | 0.97 | 0.008 | 1.05, 1.02, 0.96 |
| 7 | Noir | 0.15 | 1.35 | 1.08 | 0.020 | 0.94, 0.98, 1.06 |
| 8 | Cross Process | 1.32 | 1.22 | 1.00 | 0.040 | 0.95, 1.03, 0.93 |
**Grade formulas**: `L = luma(S)`; saturation `mix(L, S, sat)`; `t = clamp(S,0,1)^gamma`; S-curve `fs(t, con) = mix(t, t^2*(3-2t), clamp((con-1)*2.5,0,1))` for con >= 1, otherwise `mix(t, 0.5+(t-0.5)*con, clamp((1-con)*2,0,1))`; cast `clamp(t*cast,0,1)`; lift `lift + (1-lift)*graded`; final look value `mix(S, graded, effective amount)`.
**Black and White**: when enabled, converts the graded straight RGB to `0.2126 R + 0.7152 G + 0.0722 B`, mixed by effective amount, so later filter/gradient/color-correct stages can tone the monochrome image.
**Diffusion**: `lk_prep` (rgba32f) stores premultiplied straight RGB weighted by `w = smoothstep(pos - rng, pos + rng, L)` with `pos = diffusion_position/100`, `rng = 0.03 + 0.45*diffusion_range/100`. Two rgba32f passes blur it with a separable 5-tap sampled Gaussian (`k = -2..2`, weights `exp(-0.5 k^2)`, sigma `max((0.0015 + 0.022*blur/100)*min(w,h), 0.35)` px). In the shader, `G_c = blurred_c * diffusion_color_c * 1.35 * d` with `d = diffusion_amount/100 * effective amount`. Blend: `Add = S + G`; `Normal = G + S*(1 - clamp(luma(G_unscaled),0,1)*d)`; `Screen = 1 - (1-S)*(1-clamp(G,0,1))`.
**Sharpen**: optional (only when sharpen amount > 0). Samples 4 source neighbors at radius `round(sharpen_radius)` px, averages them, and if `abs(luma(S) - luma(avg))*100 >= sharpen_threshold`, adds `(S - avg) * 2 * (sharpen_amount/100) * effective amount` to each channel. Neighbor samples are premultiplied source values.
**Color filter**: flat `filter_color` mixed over RGB by `filter_opacity/100 * effective amount` (camera filter / lighting gel approximation). **Graduated filter**: `p = u_n*cos(a) + v_n*sin(a)` for `u_n,v_n in [-1,1]` frame coordinates, `a = gradient_angle` (90 = top-to-bottom, stop 0 at top), center `(gradient_position/100 - 0.5)*2`, half-width `0.03 + 1.05*gradient_width/100`; `t = smoothstep(center-hw, center+hw, p)` samples the `grad` gradient (linear between stops), mixed by `gradient_opacity/100 * effective amount`.
**Color Correct**: RGB offsets `0.25*value/100`; hue rotation via YIQ-style I/Q axes; saturation `mix(L, S, 1+sat)`; brightness `+0.35*b`; contrast gain `1 + 1.2*c` (c>=0) or `1 + 0.8*c` (c<0) around 0.5; gamma exponent `1 + (1/gamma - 1)*effective amount`; temperature scales R by `1-0.22t`, G by `1-0.04t`, B by `1+0.22t` (positive = cooler); cyan/magenta scales R/B by `1+0.12m`, G by `1-0.18m` (positive = magenta). Manual controls are scaled by effective amount and matte mask.
**Views**: `Diffusion Matte` outputs `clamp(luma(blurred energy),0,1)` as premultiplied grayscale; `Grad` outputs the gradient ramp at the same projection as a premultiplied color. Views are not gated by amount or matte.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Diffusion Matte, Grad | Effect Controls | Viewer output: Output = final look; Diffusion Matte = grayscale blurred highlight-weighted diffusion energy; Grad = the graduated filter ramp alone (premultiplied by source alpha). |
| amount | float | 100 | 0..100 (%) | Effect Controls | Amount of the selected look preset and filter treatment: scales the look grade, Black and White conversion, diffusion, sharpen, filters, gradient and color corrections. 0 is an exact pass-through in Output view. |
| look | enum | "Warm Portrait" | Neutral, Warm Portrait, Cool Cinema, Vintage Fade, Golden Hour, Moonlight, Tropical Punch, Noir, Cross Process | Look | Clean-room look family: Neutral, Warm Portrait, Cool Cinema, Vintage Fade, Golden Hour, Moonlight, Tropical Punch, Noir or Cross Process. Each selects saturation, contrast, gamma, lift and RGB cast profile values. |
| black_and_white | bool | false | bool | Black and White | Enables Rec.709 luminance black-and-white conversion after the look grade. Color-correct and filter stages after it can still tone the monochrome image. |
| filter_color | color | "#ffb36b" | color | Filter | Color-grad camera filter or lighting gel color; Output mixes toward this color by Color filter opacity. |
| filter_opacity | float | 0 | 0..100 (%) | Filter | Opacity of the flat color filter layer. 0 disables the filter; the layer is mixed toward filter_color in straight RGB. |
| grad | gradient | [{"position":0,"color":"#ffd7a8"},{"position":1,"color":"#2a4f7a"}] | gradient | Filter | Color ramp of the graduated filter: stop 0 is sampled at the negative side of the Gradient Angle projection, stop 1 at the positive side. Default runs from warm peach to deep blue. |
| gradient_opacity | float | 0 | 0..100 (%) | Filter | Opacity of the graduated filter layer mixed over the image. 0 disables the gradient; View Grad displays the ramp regardless of opacity. |
| gradient_angle | float | 90 | -180..180 (degrees) | Filter | Direction in which the gradient progresses: 0 = left to right, 90 = top to bottom, 180 = right to left, -90 = bottom to top. |
| gradient_position | float | 50 | 0..100 (%) | Filter | Position of the gradient transition center along the angle projection: 0 = fully at the start side, 50 = frame center, 100 = fully at the end side. |
| gradient_width | float | 50 | 0..100 (%) | Filter | Feather width of the gradient transition. 0 gives a narrow blend, 100 spreads the ramp across the whole projection range. |
| diffusion_blend | enum | "Screen" | Add, Normal, Screen | Diffusion | Blend of the tinted highlight diffusion glow: Add = source + glow; Normal = alpha-over of the glow layer (glow + source*(1 - glow_luma)); Screen = 1 - (1 - source)*(1 - glow). |
| diffusion_amount | float | 0 | 0..100 (%) | Diffusion | Amount of highlight diffusion/glow. 0 disables diffusion. |
| diffusion_blur | float | 35 | 0..100 (%) | Diffusion | Softness of the diffusion. Drives separable 5-tap Gaussian sigma = (0.0015 + 0.022*blur/100) * min(width,height) pixels. |
| diffusion_color | color | "#fff2df" | color | Diffusion | Color of the diffusion/glow layer (white leaves highlight colors untouched). |
| diffusion_position | float | 60 | 0..100 (%) | Diffusion | Highlight selection center: higher values restrict glow emission to brighter image values, lower values include darker values. |
| diffusion_range | float | 45 | 0..100 (%) | Diffusion | Width of the highlight selection around Position. Higher values include more tonal values in the glow source. |
| sharpen_amount | float | 0 | 0..100 (%) | Sharpen | Amount of edge contrast added by unsharp masking on the source luminance/RGB. 0 disables sharpen (no neighbor samples are taken). |
| sharpen_radius | float | 1 | 1..8 (pixels) | Sharpen | Edge sampling radius in whole pixels (rounded 1..8). Larger radii sharpen broader detail. |
| sharpen_threshold | float | 10 | 0..100 (%) | Sharpen | Minimum source/neighbor luma difference (in percent, 0..100) required before sharpening is applied at a pixel, leaving subtle texture untouched. |
| hue | float | 0 | -180..180 (degrees) | Color Correct | Rotates hue around the luma axis using a YIQ-style rotation; 0 is neutral, positive and negative angles rotate in opposite directions. |
| saturation | float | 0 | -100..100 (%) | Color Correct | Saturation relative to Rec.709 luma: -100 = fully desaturated, 0 = unchanged, +100 = doubled chroma (clamped). |
| brightness | float | 0 | -100..100 (%) | Color Correct | Additive brightness offset: 0.35 * value/100 is added to straight RGB (clamped 0..1). |
| contrast | float | 0 | -100..100 (%) | Color Correct | Contrast around mid-gray: positive steepens with gain 1 + 1.2*c, negative flattens with gain 1 + 0.8*c (c = value/100). |
| gamma | float | 1 | 0.1..3 | Color Correct | Midtone gamma curve leaving black and white endpoints fixed: output = input^(1/gamma). 1 = neutral, above 1 brightens midtones, below 1 darkens them. |
| temperature | float | 0 | -100..100 (%) | Color Correct | Warm/cool balance: positive values make the image cooler/bluer, negative values warmer/redder (red gain 1-0.22t, green 1-0.04t, blue 1+0.22t). |
| cyan_magenta | float | 0 | -100..100 (%) | Color Correct | Adds cyan (negative) or magenta (positive): red/blue gain 1+0.12m, green gain 1-0.18m. |
| cc_red | float | 0 | -100..100 (%) | Color Correct | Adds (positive) or subtracts (negative) red: offset 0.25 * value/100 added to the red channel. |
| cc_green | float | 0 | -100..100 (%) | Color Correct | Adds (positive) or subtracts (negative) green: offset 0.25 * value/100 added to the green channel. |
| cc_blue | float | 0 | -100..100 (%) | Color Correct | Adds (positive) or subtracts (negative) blue: offset 0.25 * value/100 added to the blue channel. |
| mix_with_original | float | 0 | 0..100 (%) | Composite | Blends the filtered result back toward the original source: 0 = full effect, 100 = original untouched. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility | Documented BCC+ compatibility control. NinoCut WASM renders one deterministic f32 RGBA8 path for every option. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| warm_portrait | Warm portrait look with gentle screened highlight diffusion and slight saturation. | `{"look":"Warm Portrait","amount":100,"diffusion_blend":"Screen","diffusion_amount":22,"diffusion_blur":35,"diffusion_color":"#fff0dc","diffusion_position":55,"diffusion_range":50,"saturation":4,"contrast":4}` |
| cool_cinema | Cool steel-blue cinema grade with soft diffusion and a cool temperature trim. | `{"look":"Cool Cinema","amount":100,"contrast":10,"saturation":-5,"temperature":8,"diffusion_blend":"Screen","diffusion_amount":15,"diffusion_blur":40,"diffusion_color":"#dcecff","diffusion_position":60,"diffusion_range":45}` |
| vintage_fade | Lifted, low-contrast faded look with warm diffusion and a soft graduated filter overlay. | `{"look":"Vintage Fade","amount":100,"saturation":-6,"diffusion_blend":"Screen","diffusion_amount":30,"diffusion_blur":45,"diffusion_color":"#ffe7c4","diffusion_position":55,"diffusion_range":55,"gradient_opacity":15,"gradient_angle":90,"gradient_position":45,"gradient_width":70}` |
| golden_hour | Warm golden hour grade with amber filter gel and additive highlight bloom. | `{"look":"Golden Hour","amount":100,"temperature":-4,"filter_color":"#ffcf8a","filter_opacity":15,"diffusion_blend":"Add","diffusion_amount":28,"diffusion_blur":45,"diffusion_color":"#ffdca8","diffusion_position":60,"diffusion_range":50}` |
| noir_diffusion | High-contrast near-monochrome Noir look converted to B&W with cool screened diffusion. | `{"look":"Noir","amount":100,"black_and_white":true,"contrast":12,"diffusion_blend":"Screen","diffusion_amount":26,"diffusion_blur":40,"diffusion_color":"#f4f6ff","diffusion_position":50,"diffusion_range":55}` |
| tropical_punch | Bold saturated Tropical Punch grade with an orange filter accent and graduated split tone. | `{"look":"Tropical Punch","amount":100,"saturation":8,"contrast":6,"filter_color":"#ff9a5c","filter_opacity":10,"gradient_opacity":20,"gradient_angle":90,"gradient_position":65,"gradient_width":55}` |
| cross_process | Cross Process color shift with a cooler graduated overlay and moderate contrast. | `{"look":"Cross Process","amount":100,"contrast":8,"gradient_opacity":18,"gradient_angle":90,"gradient_position":55,"gradient_width":60}` |

## Inputs and output

Implicit `source` plus optional `matte` (`role: matte`, `required: false`, bilinear clamped alpha). In Output view matte alpha multiplies effective Amount for every stage including B&W, sharpen, diffusion, filters and color correct. Omitted means full-frame; View modes are not masked.

`rgba8`, `dimensions: same`, premultiplied RGBA. Source alpha is preserved and RGB is premultiplied by it; transparent pixels stay transparent.

## Caps, approximations, and fuel

- **Controls approximated**: vendor BCC+ Looks exposes a huge preset library and shared BCC controls not fully published on the short documentation page; this remake exposes a compact clean-room equivalent: nine look profiles, diffused highlight bloom, unsharp sharpen, flat color filter, 2-stop-default gradient param, full color-correct basics, diffusion/grad views, matte input and mix. Look names are descriptive clean-room families, not vendor preset data.
- **Look profiles**: S-curve contrast is a smoothstep-style polynomial blend, not a measured film negative/print curve. `Noir` is a high-contrast desaturated cool profile and can be combined with `black_and_white` for pure monochrome.
- **Diffusion**: 5-tap sampled Gaussian blur is an approximation of an infinite Gaussian; the glow source is threshold-weighted before blurring. `Position`/`Range` use a symmetric smoothstep band; `Range` maps to `0.03 + 0.45*range/100`.
- **Sharpen**: 4-neighbor unsharp mask on premultiplied source samples with integer pixel radius 1..8 and a luma-difference threshold; it is intentionally simple and evaluated only when sharpen_amount > 0.
- **Filter/Gradient**: flat filter and gradient layers blend in straight RGB by Normal mix; hue rotation is YIQ-style (not exact CIELAB/OKLab); gamma is endpoint-preserving. Temperature direction follows the BCC+ Haze/Bleach Bypass convention (positive = cooler).
- **Alpha**: source alpha is preserved unchanged; diffusion matte and gradient views are premultiplied by source alpha. Matte input gates Output only.
- **GPU Rendering**: documented compatibility enum only; every option uses the same deterministic RGBA8 f32 shader path.
- **Fuel**: 3 rgba32f passes (prep + 10 bilinear source taps per pixel for separable blur, constant cost) plus the final RGBA8 shader. Extra neighbor taps occur only inside sharpen when sharpen_amount > 0. No loops in the shader; fixed-parameter cost is constant per pixel and bounded within the SDK 1.8.0 budget.
