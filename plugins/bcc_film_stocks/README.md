# BCC+ Film Stocks

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_film_stocks` (BCC Film Style/Lights clean-room remake, catalog slug `bcc_film_stocks`, type effect).

## Clean-room note and fuel

BCC+ Film Stocks (Continuum 2027, BCC Film Style category) simulates still photographic, motion-picture and historical film stocks/processes (294 documented stocks) with Black and White conversion, RGB/Red/Green/Blue film response curves, Color Correct, master/shadows/midtones/highlights tonal controls, Sharpen, Diffusion, Vignette, Grain and View modes. Public documentation lists the controls and groups but not the vendor stock database, curves, presets, defaults, ranges or formulas. This plugin is a clean-room remake of the documented control families using 12 hand-authored stock-family profiles with clean-room formulas, ranges, defaults and presets described below.

Public vendor documentation (Boris FX Continuum 2027 effect list and documentation pages, as recorded in `third_continuum.md`) was consulted only for documented controls and intended behavior. No vendor code, presets, stock data, sprite art, formulas, or parameter defaults were used; every formula, constant, palette/profile entry, default and preset below is a clean-room choice. See the fuel/cost note at the end.

## Behavior and formulas

**Pipeline**: unpremultiply -> optional source sharpen -> film response (per-channel gamma skew, stock S-curve, stock lift) -> color stock saturation/cast OR B&W channel-mixer conversion -> blend profile with source by `effective amount = amount/100 * matte_mask` -> Color Correct -> Tonal (brightness, contrast, shadows/midtones/highlights) -> Vignette -> Cinestill halation and highlight diffusion -> Grain -> Mix with Original -> premultiply by untouched alpha. `matte_mask` is the optional matte's bilinear alpha (1 when omitted). Manual stages after the profile blend are scaled by `effective amount` and matte mask.
**Stock profiles** (clean-room families; not vendor presets):
| Stock | Auto mode | Sat | Contrast | Gamma | Lift | Cast R,G,B | Halation |
|---|---|---|---|---|---|---|---|
| Kodachrome 64 | Color | 1.12 | 1.15 | 0.95 | 0.000 | 1.04, 1.00, 0.92 | 0 |
| Portra 400 (default) | Color | 0.95 | 0.96 | 1.02 | 0.010 | 1.03, 1.00, 0.96 | 0 |
| Ektar 100 | Color | 1.25 | 1.12 | 0.98 | 0.000 | 1.00, 1.00, 1.03 | 0 |
| Velvia 50 | Color | 1.42 | 1.25 | 0.92 | 0.000 | 1.02, 1.01, 0.98 | 0 |
| Cinestill 800T | Color | 1.05 | 1.08 | 1.06 | 0.020 | 0.90, 0.98, 1.14 | 1 |
| Tri-X 400 | B&W | 1.00 | 1.28 | 0.95 | 0.000 | 1.00, 1.00, 1.00 | 0 |
| HP5 Plus 400 | B&W | 1.00 | 1.12 | 1.04 | 0.015 | 1.00, 1.00, 1.00 | 0 |
| Superia 400 | Color | 1.12 | 1.08 | 1.00 | 0.000 | 0.97, 1.03, 1.00 | 0 |
| Agfa Vista 200 | Color | 1.15 | 1.10 | 0.98 | 0.000 | 1.04, 0.99, 0.97 | 0 |
| Ilford Delta 100 | B&W | 1.00 | 1.16 | 1.00 | 0.000 | 1.00, 1.00, 1.00 | 0 |
| Kodak Gold 200 | Color | 1.08 | 1.02 | 1.00 | 0.000 | 1.06, 1.00, 0.88 | 0 |
| Polaroid 600 | Color | 0.82 | 0.86 | 1.12 | 0.075 | 0.96, 1.00, 1.05 | 0 |
**Film Response**: `rsp = response/100`, `resp_c = response_<channel> * rsp`; `gamma_c = 1 + (stock_gamma * (1 - 0.004*resp_c) - 1) * rsp`; `con = 1 + (stock_contrast - 1) * rsp`. Tone `t = S-curve(clamp(S)^gamma_c, con)` where `S-curve(t,con) = mix(t, t^2*(3-2t), clamp((con-1)*2.5,0,1))` for con >= 1 and `mix(t, 0.5+(t-0.5)*con, clamp((1-con)*2,0,1))` below 1. Lift `l = stock_lift * rsp`; `U_c = l + (1-l)*t_c`. At `response = 0`, gamma and contrast are 1 and lift is 0 (linear tone); per-channel response is proportional to RGB Response.
**Color vs B&W**: `Auto` converts Tri-X 400, HP5 Plus 400 and Ilford Delta 100 to B&W; `Force Color` keeps them in color using saturation 1 and neutral cast; `Force B&W` converts any stock. Color path: `L = luma(U)`, `C_c = clamp(mix(L, U_c, stock_sat) * stock_cast_c, 0, 1)`. B&W path: `Y = clamp((U_r*bw_red + U_g*bw_green + U_b*bw_blue) / max(bw_red+bw_green+bw_blue, 0.0001), 0, 1)` with `bw_*` in 0..100 (defaults 30/59/11, normalized). The profile result is then blended with the unsharpened source by `effective amount`.
**Sharpen**: when `sharpen_amount > 0`, averages 4 source neighbors at `round(sharpen_radius)` px and, if `abs(luma(S) - luma(avg))*100 >= sharpen_threshold`, adds `(S - avg) * 2 * (sharpen_amount/100) * effective amount` to each channel. Samples are premultiplied source values.
**Color Correct**: RGB offsets `0.25*value/100`; temperature scales R by `1-0.22t`, G by `1-0.04t`, B by `1+0.22t` (positive = cooler); cyan/magenta scales R/B by `1+0.12m`, G by `1-0.18m` (positive = magenta). All scaled by effective amount.
**Tonal**: brightness adds `0.35*b`; contrast gain `1 + 1.2*c` (c>=0) or `1 + 0.8*c` (c<0) around 0.5; tonal bands compute `L = luma`, `w_sh = 1 - smoothstep(0,0.5,L)`, `w_hl = smoothstep(0.5,1,L)`, `w_mid = max(0, 1 - w_sh - w_hl)`, then add `0.30*(shadows*w_sh + midtones*w_mid + highlights*w_hl)`. All scaled by effective amount.
**Vignette**: frame coords `u,v in [-1,1]`, aspect shaping `u*(1+0.35*a)`, `v*(1-0.35*a)`, rotation by `vignette_rotation`, distance `d = mix(sqrt(u'^2+v'^2), max(|u'|,|v'|), roundness/100)` (0 circular .. 100 square). Threshold radius `0.25 + 0.95*size/100`, feather half-width `0.04 + 0.85*blur/100`, mask `vig = smoothstep(radius-hw, radius+hw, d)`. Output mixes toward `vignette_color` by `vignette_opacity/100 * effective amount * vig`. `Vignette Matte` view outputs `vig` as premultiplied grayscale.
**Diffusion**: `fs_prep` (rgba32f) stores premultiplied source RGB weighted by `w = smoothstep(pos-rng, pos+rng, luma)` with `pos = diffusion_position/100`, `rng = 0.03 + 0.45*diffusion_range/100`. Two rgba32f passes apply a separable 5-tap sampled Gaussian (`k = -2..2`, weights `exp(-0.5 k^2)` normalized; sigma `max((0.0015 + 0.022*blur/100)*min(w,h), 0.35)` px). With `d = diffusion_amount/100 * effective amount`, tinted glow `G_c = blurred_c * diffusion_color_c * 1.35 * d`. Blend: `Add = S + G`; `Normal = G + S*(1 - clamp(luma(blurred*color)*1.35, 0, 1)*d)`; `Screen = 1 - (1-S)*(1-clamp(G,0,1))`. `Diffusion Matte` view outputs `clamp(luma(blurred energy),0,1)` premultiplied grayscale.
**Cinestill 800T halation**: for the Cinestill 800T profile only, blurred highlight energy is added before diffusion: `R += 0.55*blur_r*halo`, `G += 0.16*blur_g*halo`, `B += 0.07*blur_b*halo`, where `halo = effective amount` (independent of diffusion_amount; the blur passes always run).
**Grain**: tonal weight uses graded luma `L`, `pos = grain_response_position/100`, `rng = 0.05 + 0.95*grain_response_range/100`, `w = 1 - smoothstep(rng/2, rng, |L - pos|)`, `gw = max(grain_response_minimum/100, w) * effective amount`. Cell size `cell = 1 + 0.14*grain_size` px; noise coords `gx = x/cell`, `gy = y/cell`; temporal seed `s = 13 + mod(frame,31)*1.37`; softness `sf = grain_softness/100`; noise `n = mix(hash2(floor(gx)+s*17.13, floor(gy)+s*29.71), noise2(gx, gy, s), sf)` and signed grain `(n-0.5)*2`. Monochrome mode: one field, amplitude `0.14 * (grain_red_amount/100) * gw` added equally to R, G, B. Color mode: three independent fields (seeds `s`, `s+17`, `s+29`) with amplitudes `0.14 * grain_<channel>_amount/100 * gw`.
**Mix with Original**: `O_c = mix(filtered_c, source_c, mix_with_original/100)`, clamped 0..1, premultiplied by untouched alpha. Early-outs (after View handling): transparent pixel, effective amount 0, or mix 100 return the source unchanged.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Diffusion Matte, Vignette Matte | Effect Controls | Viewer output: Output = final film-stock result; Diffusion Matte = grayscale blurred highlight-weighted diffusion energy; Vignette Matte = grayscale vignette mask (both mattes premultiplied by source alpha). |
| stock | enum | "Portra 400" | Kodachrome 64, Portra 400, Ektar 100, Velvia 50, Cinestill 800T, Tri-X 400, HP5 Plus 400, Superia 400, Agfa Vista 200, Ilford Delta 100, Kodak Gold 200, Polaroid 600 | Effect Controls | Clean-room film-stock profile family (12 of the 294 documented stocks/processes, grouped by look): Kodachrome 64, Portra 400, Ektar 100, Velvia 50, Cinestill 800T, Tri-X 400, HP5 Plus 400, Superia 400, Agfa Vista 200, Ilford Delta 100, Kodak Gold 200, Polaroid 600. Selects saturation, contrast, gamma, lift, RGB cast and halation profile values. |
| amount | float | 100 | 0..100 (%) | Effect Controls | Amount of the selected film stock: scales the response curve, color/B&W conversion, color correct, tonal controls, sharpen, vignette, diffusion and grain. 0 is an exact pass-through in Output view. |
| black_and_white | enum | "Auto" | Auto, Force Color, Force B&W | Black and White mode: Auto = Tri-X 400, HP5 Plus 400 and Ilford Delta 100 convert to B&W while the other stocks stay color; Force Color keeps color stocks in color; Force B&W converts any stock using the Red/Green/Blue channel mix. | undefined |
| bw_red | float | 30 | 0..100 (%) | Black and White | Red channel contribution to the B&W conversion luminance (weights are normalized by Red + Green + Blue). |
| bw_green | float | 59 | 0..100 (%) | Black and White | Green channel contribution to the B&W conversion luminance (weights are normalized by Red + Green + Blue). |
| bw_blue | float | 11 | 0..100 (%) | Black and White | Blue channel contribution to the B&W conversion luminance (weights are normalized by Red + Green + Blue). |
| response | float | 70 | 0..100 (%) | Film Response | How strongly the selected stock characteristic RGB tone curve (gamma, S-curve contrast and lift) is applied: 0 = linear tone, 100 = full stock response. |
| response_red | float | 0 | -100..100 (%) | Film Response | Per-channel response skew for red: positive lowers red gamma (brighter red midtones), negative raises it. Applied in proportion to RGB Response. |
| response_green | float | 0 | -100..100 (%) | Film Response | Per-channel response skew for green: positive lowers green gamma (brighter green midtones), negative raises it. Applied in proportion to RGB Response. |
| response_blue | float | 0 | -100..100 (%) | Film Response | Per-channel response skew for blue: positive lowers blue gamma (brighter blue midtones), negative raises it. Applied in proportion to RGB Response. |
| temperature | float | 0 | -100..100 (%) | Color Correct | Warm/cool balance: positive values make the image cooler/bluer, negative values warmer/redder (red gain 1-0.22t, green 1-0.04t, blue 1+0.22t). |
| cyan_magenta | float | 0 | -100..100 (%) | Color Correct | Adds cyan (negative) or magenta (positive): red/blue gain 1+0.12m, green gain 1-0.18m. |
| cc_red | float | 0 | -100..100 (%) | Color Correct | Adds (positive) or subtracts (negative) red: offset 0.25 * value/100 added to red after stock response. |
| cc_green | float | 0 | -100..100 (%) | Color Correct | Adds (positive) or subtracts (negative) green: offset 0.25 * value/100 added to green after stock response. |
| cc_blue | float | 0 | -100..100 (%) | Color Correct | Adds (positive) or subtracts (negative) blue: offset 0.25 * value/100 added to blue after stock response. |
| brightness | float | 0 | -100..100 (%) | Tonal | Master additive brightness offset: 0.35 * value/100 added to straight RGB. |
| contrast | float | 0 | -100..100 (%) | Tonal | Master contrast around mid-gray: positive steepens with gain 1 + 1.2*c, negative flattens with gain 1 + 0.8*c (c = value/100). |
| shadows | float | 0 | -100..100 (%) | Tonal | Additive tonal shift weighted to shadows (1 - smoothstep(0,0.5,L)): positive lifts deep tones, negative deepens them. |
| midtones | float | 0 | -100..100 (%) | Tonal | Additive tonal shift weighted to midtones (1 - shadow weight - highlight weight): positive brightens mids, negative darkens them. |
| highlights | float | 0 | -100..100 (%) | Tonal | Additive tonal shift weighted to highlights (smoothstep(0.5,1,L)): positive brightens bright tones, negative recovers/tones them down. |
| sharpen_amount | float | 0 | 0..100 (%) | Sharpen | Edge contrast added by unsharp masking on source RGB, gated by the luma threshold. 0 disables sharpen (no neighbor samples taken). |
| sharpen_radius | float | 1 | 1..8 (pixels) | Sharpen | Neighbor sampling radius in whole pixels (rounded 1..8). Larger values sharpen broader detail. |
| sharpen_threshold | float | 10 | 0..100 (%) | Sharpen | Minimum source/neighbor luma difference (percent, 0..100) needed before sharpening applies; subtle edges stay untouched. |
| diffusion_blend | enum | "Screen" | Add, Normal, Screen | Diffusion | Blend mode of the diffusion glow: Add = source + glow; Normal = glow + source*(1 - glow_luma); Screen = 1 - (1-source)*(1-glow). |
| diffusion_amount | float | 0 | 0..100 (%) | Diffusion | Amount of highlight diffusion glow. 0 disables diffusion (the blur passes still feed Cinestill 800T halation). |
| diffusion_blur | float | 35 | 0..100 (%) | Diffusion | Softness of the diffusion: separable 5-tap Gaussian sigma = max((0.0015 + 0.022*blur/100)*min(width,height), 0.35) pixels. |
| diffusion_color | color | "#fff0d8" | color | Diffusion | Tint color of the diffusion glow layer (white preserves highlight colors). |
| diffusion_position | float | 65 | 0..100 (%) | Diffusion | Highlight selection center: higher values restrict glow emission to the brightest pixels; lower values include darker tones. |
| diffusion_range | float | 45 | 0..100 (%) | Diffusion | Width of the highlight selection around Position: higher values include more tonal values in the glow source. |
| vignette_color | color | "#000000" | color | Vignette | Color blended into the frame edges by the vignette. |
| vignette_opacity | float | 0 | 0..100 (%) | Vignette | Opacity of the colored vignette. 0 disables the vignette in Output view (Vignette Matte still displays the mask). |
| vignette_blur | float | 40 | 0..100 (%) | Vignette | Feather width of the vignette edge: half-width = 0.04 + 0.85*blur/100 in normalized radial units. |
| vignette_roundness | float | 50 | 0..100 (%) | Vignette | Shape of the vignette distance field: 0 = circular (Euclidean radius), 100 = square (max of \|x\|,\|y\|), values in between morph between them. |
| vignette_size | float | 45 | 0..100 (%) | Vignette | Size of the clear central area: threshold radius = 0.25 + 0.95*size/100 (normalized coordinates where edge centers are 1.0). Larger values move the vignette outward. |
| vignette_aspect | float | 0 | -100..100 (%) | Vignette | Aspect shaping of the vignette: positive stretches the vignette taller (x scaled up, y down), negative wider (x scaled down, y up). |
| vignette_rotation | float | 0 | -180..180 (degrees) | Vignette | Rotates the vignette distance field around frame center in degrees. |
| grain_monochrome | bool | true | bool | Grain | When on, grain is a single monochrome noise field using grain_red_amount, grain_size and grain_softness. When off, red/green/blue grain amounts and separate per-channel noise seeds are used. |
| grain_size | float | 30 | 0..100 (%) | Grain | Grain cell size in pixels: cell = 1 + 0.14*size (1..15 px). Larger values make coarser grain clumps. |
| grain_red_amount | float | 28 | 0..100 (%) | Grain | Grain amplitude for the red channel (or the single mono grain amplitude when Monochrome is on). Peak amplitude = 0.14 * amount/100. |
| grain_green_amount | float | 24 | 0..100 (%) | Grain | Grain amplitude for the green channel in color-grain mode. Ignored when Monochrome is on. |
| grain_blue_amount | float | 20 | 0..100 (%) | Grain | Grain amplitude for the blue channel in color-grain mode. Ignored when Monochrome is on. |
| grain_softness | float | 30 | 0..100 (%) | Grain | Blends crisp per-cell hash grain (0) toward smooth value-noise grain clumps (100). |
| grain_response_position | float | 20 | 0..100 (%) | Grain | Tonal center (source/graded luma 0..1) where grain is strongest: low values favor dark areas, high values favor bright areas. |
| grain_response_range | float | 70 | 0..100 (%) | Grain | Width of the tonal region around Response Position receiving grain: width = 0.05 + 0.95*range/100, fading smoothly to zero at the edge. |
| grain_response_minimum | float | 5 | 0..100 (%) | Grain | Minimum grain weight always applied across the full tonal range regardless of Response Position/Range. |
| mix_with_original | float | 0 | 0..100 (%) | Amount | Blends the graded result back toward the original source: 0 = full effect, 100 = original untouched. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility | Documented BCC+ compatibility control. NinoCut WASM renders one deterministic f32 RGBA8 path for every option. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| portra_400 | Balanced warm portrait negative look with soft contrast and fine mono grain. | `{"stock":"Portra 400","amount":100,"response":70,"grain_monochrome":true,"grain_size":24,"grain_red_amount":18,"grain_softness":35,"diffusion_amount":0,"vignette_opacity":0}` |
| kodachrome_64 | Vivid warm Kodachrome palette with deeper contrast, light sharpen and fine grain. | `{"stock":"Kodachrome 64","amount":100,"response":85,"contrast":8,"sharpen_amount":12,"sharpen_radius":1,"sharpen_threshold":8,"grain_monochrome":true,"grain_size":18,"grain_red_amount":20,"grain_softness":20}` |
| cinestill_800t | Tungsten-balanced cool stock with red-orange halation and soft screened glow. | `{"stock":"Cinestill 800T","amount":100,"response":75,"diffusion_blend":"Screen","diffusion_amount":20,"diffusion_blur":30,"diffusion_color":"#ffd9c4","diffusion_position":70,"diffusion_range":40,"grain_monochrome":false,"grain_size":42,"grain_red_amount":22,"grain_green_amount":26,"grain_blue_amount":30,"grain_softness":35}` |
| tri_x_grit | Gritty B&W Tri-X with red-weighted channel mix, strong mono grain, contrast and soft vignette. | `{"stock":"Tri-X 400","amount":100,"black_and_white":"Auto","response":85,"bw_red":35,"bw_green":55,"bw_blue":10,"contrast":22,"sharpen_amount":18,"sharpen_radius":1,"sharpen_threshold":6,"grain_monochrome":true,"grain_size":32,"grain_red_amount":48,"grain_softness":20,"grain_response_position":20,"grain_response_range":65,"grain_response_minimum":8,"vignette_color":"#000000","vignette_opacity":15,"vignette_blur":45,"vignette_size":45}` |
| velvia_50 | Ultra-saturated high-contrast Velvia with a small cool trim, subtle glow and tight vignette. | `{"stock":"Velvia 50","amount":100,"response":90,"contrast":12,"temperature":-4,"diffusion_blend":"Screen","diffusion_amount":8,"diffusion_blur":25,"diffusion_position":70,"diffusion_range":35,"vignette_opacity":12,"vignette_blur":50,"vignette_size":42}` |
| polaroid_600 | Lifted washed Polaroid look with wide grain, strong rounded vignette and warm diffusion. | `{"stock":"Polaroid 600","amount":100,"response":85,"diffusion_blend":"Screen","diffusion_amount":18,"diffusion_blur":40,"diffusion_color":"#fff1dd","diffusion_position":55,"diffusion_range":55,"vignette_opacity":28,"vignette_blur":55,"vignette_roundness":35,"vignette_size":38,"grain_monochrome":true,"grain_size":48,"grain_red_amount":14,"grain_softness":50}` |
| golden_gold_200 | Warm Kodak Gold consumer look with gentle grain, light sharpen and a mild vignette. | `{"stock":"Kodak Gold 200","amount":100,"response":75,"temperature":-8,"highlights":6,"sharpen_amount":8,"sharpen_radius":1,"sharpen_threshold":10,"grain_monochrome":true,"grain_size":26,"grain_red_amount":18,"grain_softness":30,"vignette_opacity":10,"vignette_size":48}` |
| neutral_bypass | Pass-through: Amount 0 leaves the source unchanged. | `{"amount":0,"mix_with_original":0}` |

## Inputs and output

Implicit `source` plus optional `matte` (`role: matte`, `required: false`, bilinear clamped alpha). Matte alpha multiplies effective Amount for every Output-view stage; omitted means full-frame. View mattes are not masked.

`rgba8`, `dimensions: same`, premultiplied RGBA. Source alpha is preserved and RGB is premultiplied by it; transparent pixels stay transparent.

## Caps, approximations, and fuel

- **Stock coverage**: the vendor documents 294 stocks/processes; this clean-room plugin implements 12 hand-authored stock-family profiles (4 color negative/print-style, 3 slide/consumer color, 1 tungsten color with halation, 3 B&W films, 1 instant/faded look). No vendor stock database, LUTs, curves, names-as-presets or parameter defaults were used. Stock names are used only to identify the clean-room family.
- **Controls approximated**: RGB/per-channel Response, black-and-white channel mixer, Color Correct, Tonal bands, Sharpen, Diffusion, Vignette and Grain are clean-room formulas matching the documented control labels/intent, not vendor curves. Vignette Distortion, Distortion Size, Randomize and Softness X/Y gang are omitted; Vignette supports Color, Opacity, Blur, Roundness, Size, Aspect Ratio and Rotation. Film response is fixed in Rec.709-like display space with no input-gamma/color-space selector.
- **Halation**: Cinestill 800T uses the same highlight-weighted blur buffer as diffusion with fixed clean-room weights (0.55/0.16/0.07) and no separate halation controls. It is active whenever the stock is Cinestill 800T and Amount > 0, even with diffusion_amount = 0.
- **Diffusion/Grain**: 5-tap sampled Gaussian approximates a wider Gaussian tail; Position/Range map to symmetric luma smoothstep bands. Grain is deterministic per frame/seed from `hash2` + `noise2` (no persistent state), mono grain uses only Red Amount/Size/Softness per the documented Monochrome note; defaults produce subtle mono grain (~3.9% peak before tonal weighting). Sharpening uses simple 4-neighbor premultiplied samples and only runs when sharpen_amount > 0.
- **Alpha**: source alpha is preserved unchanged; Diffusion Matte and Vignette Matte views are premultiplied grayscale. Matte input gates Output only.
- **GPU Rendering**: documented compatibility enum only; every option uses the same deterministic RGBA8 f32 shader path.
- **Fuel**: 3 rgba32f passes (prep + 10 bilinear taps per pixel for separable 5-tap blur, constant cost) plus final RGBA8 shader. Sharpen adds 12 nearest source taps only when sharpen_amount > 0; grain evaluates 1 noise field (monochrome) or 3 fields (color) only when grain weight > 0. No loops in the shader; fixed-parameter cost is constant per pixel and bounded within the SDK 1.8.0 fuel budget.
