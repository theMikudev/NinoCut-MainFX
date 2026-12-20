# BCC Edge Grunge

NinoCut MainFX effect `com.themikudev.mainfx.bcc_edge_grunge` (category BCC Stylize, clean-room remake). Clean-room remake of the documented Boris FX Continuum 2027 **BCC Edge Grunge** filter (BCC Stylize category). Built only from the public control list in `research/parts/third_continuum.md`; no vendor source code was used. The public documentation does not publish defaults, ranges or internal formulas, so every concrete range, default and formula below is an explicit clean-room definition.

## Function

BCC Edge Grunge makes stylized titles and alpha objects glow, burn and vanish: alpha edges erode through a noisy four-color burn band, optionally emit a soft tinted glow, and fade away as Burn Progression approaches 100.

## Behavior and formulas (explicit NinoCut definition)

- **Erosion pass (`grunge`):** reads center source alpha `a0` and four nearest alpha neighbors on a cross at radius `R = max(1, Burn Width + Burn Progression/100 * 1.25 * hypot(width, height))` px. Outside-frame neighbors follow Layer Border Options: Repeat (wrap index), Mirror (reflected wrap), Transparent (alpha 0) or Opaque (alpha 1); inside-frame neighbors use nearest sampling. `nb_min` is the minimum of the four neighbor alphas.
- **Texture:** deterministic 2-octave value noise `tex = fbm2(x / GrainSize + 3.17, y / GrainSize + 7.41, 13.7, 2)` (fixed seed, no temporal state). `nb_eff = clamp(nb_min + (tex - 0.5) * 1.4 * Texture Amount/100, 0, 1)` roughens the erosion boundary and can create burn speckles inside the alpha. Eroded alpha `er = clamp(a0 - nb_eff, 0, 1)`; burn amount `burn = clamp(a0 - er, 0, 1)`.
- **Matte input (optional):** when Use Matte is on, matte alpha `mm` is sampled nearest at (x, y) from declared input `matte`; `er = mix(a0, er, mm)`, `burn = mix(0, burn, mm)` (recomputed as `a0 - er`). If no matte is provided it samples as 0, so the grunge bypasses (source unchanged); leave Use Matte off unless `--effect-input matte=<image>` is supplied.
- **Fade Width:** `f = Fade Width/100`; if `f > 0`, `burnVis = smoothstep(0.5 - f/2, 0.5 + f/2, burn)`, else `burnVis = burn`. This shapes how strongly burn colors replace source RGB.
- **Burn color bands:** `bt = clamp(1 - burn, 0, 1)`: bt = 0 at the outer consumed edge (Color 1), rising to 1 toward the unburned interior (Color 4). A piecewise-linear gradient through Color 1 -> Color 2 -> Color 3 -> Color 4 is mixed with a hard nearest-band-center palette (boundaries at bt = 1/6, 1/2, 5/6) by Color Blend/100. With Burn Intensity `bi` and Add Original `ao`: `burnRGB = clamp(band * (0.35 + 0.65*bi) + sourceRGB * ao * (1 - bi), 0, 1)`; at bi = 1 the band color replaces the source, at bi = 0 and ao = 0 35% of the band color remains as required by the documented "burn colors still present at low intensity" behavior. RGB = `mix(sourceRGB, burnRGB, burnVis)`.
- **Alpha output:** start `oa = er`. If Conform Alpha is off, add texture growth `clamp((1 - nb_min) * tex * Texture Amount/100 * 0.5, 0, 0.8)`. If Disappearing Edge is off, `oa = max(oa, a0)` (original alpha footprint never shrinks; RGB still burns). If Disappearing Edge is on, `oa *= 1 - smoothstep(0.97, 1.0, Burn Progression/100)`, so progression 100 vanishes the alpha completely even when Conform Alpha is off.
- **Glow seed (`glow_prep`):** reads grunge RGB/alpha, desaturates RGB toward Rec.709 luma by Glow Desaturation/100, takes the brightest channel, applies threshold `clamp((seed - Threshold/100) / (1 - Threshold/100), 0, 1)`, then takes `max` with grunge alpha if Glow From Alpha is on. The seed is also multiplied by `1 - smoothstep(0.97, 1.0, progression)` so glow vanishes at progression 100.
- **Glow blur (`glow_h`, `glow_v`):** two separable 3-tap kernels `[0.25, 0.5, 0.25]` with bilinear pass taps at radius `Glow Radius * 0.5` px; radius < 0.5 px early-outs to a center copy.
- **Glow layer:** `GlowRGB = clamp(GlowColor.rgb * glowSeed * Glow Intensity/100 * GlowColor.a, 0, 1)`; `GlowA = max(GlowRGB.r, g, b)`. With Avoid Clipping off, glow RGB and alpha are multiplied by `step(0.0001, grungeAlpha)` so the glow is confined to the grunge footprint; when on (default) it can spread over transparent pixels anywhere in the same-size frame.
- **Output view:** with Source Opacity `so`: premultiplied source = `grungeRGB * oa * so`, sourceAlpha = `oa * so`. Normal composite alpha `Na = spa + GlowA(1 - spa)`; Over result = glow over source `Glow + sp*(1 - GlowA)`; Under result = source over glow `sp + Glow*(1 - spa)`. Glow Under Source `u` blends Over (0) to Under (100). Non-Normal Apply Modes blend straight grunge RGB with Glow Color, multiply by Na, and mix with the Normal premultiplied result by Apply Mix/100. Other views: **Glow** outputs the glow layer alone; **Threshold** outputs the pre-blur glow seed as opaque grayscale; **Threshold w Boost + Desat** outputs `clamp(seed * (1 + Glow Intensity/100), 0, 1)` as opaque grayscale.
- **Mix with Original:** premultiplied `out = mix(filtered, source, Mix with Original/100)`; 0 = full effect, 100 = original.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `burn_width` | float | 12 | 0..64 px | Effect Controls | Base erosion cross radius at Burn Progression 0. |
| `conform_alpha` | bool | true | on / off | Effect Controls | Erosion conforms to original alpha (on) or texture can grow soft alpha outside edges (off). |
| `disappearing_edge` | bool | true | on / off | Effect Controls | Eroded alpha replaces original and vanishes at 100 (on), or alpha shape is preserved (off). |
| `fade_width` | float | 30 | 0..100 % | Effect Controls | Smoothstep width applied to burn amount for color coverage. |
| `color_1` | color | #1a0d07 | color | Effect Controls | Outer burn band color. |
| `color_2` | color | #ff5a14 | color | Effect Controls | Second band color. |
| `color_3` | color | #ffd36b | color | Effect Controls | Third band color. |
| `color_4` | color | #fff4d6 | color | Effect Controls | Inner band color. |
| `color_blend` | float | 70 | 0..100 % | Effect Controls | Stepped (0) vs smooth gradient (100) band interpolation. |
| `burn_progression` | float | 0 | 0..100 % | Effect Controls | Expands erosion radius; 100 vanishes alpha/glow when Disappearing Edge is on. |
| `texture_amount` | float | 45 | 0..100 % | Effect Controls | Grunge noise amplitude added to neighbor alpha. |
| `texture_grain_size` | float | 8 | 0.5..64 px | Effect Controls | Noise grain cell size. |
| `burn_intensity` | float | 100 | 0..100 % | Effect Controls | Strength of band color vs source contribution. |
| `layer_border_options` | enum | "Transparent" | Repeat, Mirror, Transparent, Opaque | Effect Controls | Outside-frame neighbor alpha handling. |
| `add_original` | float | 25 | 0..100 % | Effect Controls | Adds remaining original colors to burn colors at low Burn Intensity. |
| `use_matte` | bool | false | on / off | Effect Controls | Masks grunge by optional matte alpha (off unless supplied). |
| `avoid_clipping` | bool | true | on / off | Glow Group | Let glow spread over transparent pixels (on) or confine to grunge alpha (off). |
| `view` | enum | "Output" | Output, Glow, Threshold, Threshold w Boost + Desat | Glow Group | Viewer output. |
| `glow_intensity` | float | 100 | 0..400 % | Glow Group | Glow brightness/alpha scale. |
| `glow_color` | color | #ffffff | color | Glow Group | Glow tint and alpha scale. |
| `glow_radius` | float | 12 | 0..64 px | Glow Group | Glow blur diameter. |
| `glow_desaturation` | float | 0 | 0..100 % | Glow Group | Desaturates grunge RGB before glow threshold. |
| `glow_from_alpha` | bool | true | on / off | Glow Group | Include grunge alpha in the glow seed. |
| `glow_threshold` | float | 30 | 0..95 % | Glow Group | Threshold on desaturated brightest color. |
| `glow_under_source` | float | 100 | 0..100 % | Glow Group | 0 = glow over source, 100 = glow under source. |
| `source_opacity` | float | 100 | 0..100 % | Glow Group | Opacity of grunge source layered with glow. |
| `apply_mode` | enum | "Normal" | Normal, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference | Glow Group | Apply mode blended with Normal by Apply Mix. |
| `apply_mix` | float | 100 | 0..100 % | Glow Group | Normal vs Apply Mode blend. |
| `mix_with_original` | float | 0 | 0..100 % | Glow Group | 0 = effect, 100 = original source. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `matte` | matte | no | Optional alpha matte for Use Matte: white = full erasure/burn, black = untouched. Absent matte samples as 0 (keep Use Matte off). Pass with `--effect-input matte=<image>`. |

## Presets

| Preset | Description |
| --- | --- |
| `classic_burn` | 10 px width, 20% progression, 45% texture, 8 px grain, white glow under source. |
| `ember_title` | Orange ember burn with 16 px band, 45% progression, coarse grain and strong warm glow. |
| `vanish` | Burn Progression 100; alpha and glow vanish (pair with animated Burn Progression). |
| `frost_erode` | Cool blue-white erosion, smooth 100% color blend, icy glow. |
| `video_edges` | Opaque border, Disappearing Edge off, 60% Add Original, moderate glow. |
| `glow_only` | View = Glow; warm gold glow alone. |
| `soft_fade` | Soft 80% fade width, 100% color blend, gentle texture. |

## Clean-room defaults, limits and approximations

- **Defaults** (undocumented officially, chosen here): Burn Width 12 px, Conform Alpha on, Disappearing Edge on, Fade Width 30%, Color 1..4 #1a0d07 / #ff5a14 / #ffd36b / #fff4d6, Color Blend 70%, Burn Progression 0%, Texture Amount 45%, Texture Grain Size 8 px, Burn Intensity 100%, Layer Border Options Transparent, Add Original 25%, Use Matte off, Avoid Clipping on, View Output, Glow Intensity 100%, Glow Color #ffffff, Glow Radius 12 px, Glow Desaturation 0%, Glow From Alpha on, Glow Threshold 30%, Glow Under Source 100%, Source Opacity 100%, Apply Mode Normal, Apply Mix 100%, Mix with Original 0%.
- **Ranges** (undocumented officially, chosen here): burn_width 0..64 px, fade_width/burn_progression/texture_amount/color_blend/burn_intensity/add_original/source_opacity/apply_mix/mix_with_original/glow_under_source/glow_desaturation/avoid values 0..100%, texture_grain_size 0.5..64 px, glow_intensity 0..400%, glow_radius 0..64 px, glow_threshold 0..95%.
- **Approximations:** erosion uses a single 5-tap alpha cross at radius R rather than a full distance transform, so burn bands follow a cross-shaped neighborhood and jump inward quickly at high Burn Progression; Burn Progression 100 is explicitly forced to vanish alpha and glow. The texture is a fixed 2-octave value-noise fbm (no Seed control is documented). Fade Width shapes only burn color coverage, not the alpha ramp. Color bands use bt = 1 - burn (outer = Color 1, inner = Color 4). Conform Alpha off adds texture growth near edges instead of a full unconstrained erosion simulation. Add Original is modeled as a percentage of original color added at low Burn Intensity. Glow is a compact 3-tap separable blur of thresholded desaturated grunge color/alpha, not the full documented multi-option glow (Blur Type/Triangle iterations/Mirror Edge/RGB Independent Glows/Glow Boost Alpha/Glow Alpha Mode/Threshold Color/Matte Type). Use Matte applies matte alpha as a clean-room mask; the documented Matte Type menu is omitted. Avoid Clipping off masks glow to grunge alpha; same-size output cannot grow bounds. Apply Mode options are not enumerated in the public table and follow sibling BCC/MainFX conventions.
- **Not implemented:** Mocha/Pixel Chooser beyond the optional matte input, Glow Threshold Color, Matte Type menu (Color/Color Inverted/Luma/Luma Inverted/Alpha/Alpha Inverted), Blur Type + Triangle Blur Iterations, Mirror Edge, RGB Independent Glows + scales, Glow Boost Alpha, Glow Alpha Mode, Compare Mode, Beat Reactor, Continuum factory presets. **Fidelity:** clean-room approximation; not pixel-identical to Boris FX Continuum.
- **Performance / fuel:** four passes + shader. `grunge`: 5 alpha taps (center + 4 cross neighbors at radius R) + current source RGB + 2-octave fbm2 noise (fixed cost, independent of R); optional matte adds 1 matte alpha tap only when Use Matte is on. `glow_prep`: 4 pass reads (grunge RGBA). `glow_h`/`glow_v`: 3-tap bilinear kernels, each early-outs to 1 tap when radius < 0.5 px. Shader: 2 pass reads (grunge RGBA + glow_v) and optional `glow_prep` for Threshold views. No loops over radius. Host budget: `min(2,000,000,000, 200,000,000 + width * height * 1024)`; no CLI renders were run in this wave, so validate fuel on target sizes. Titles on small/medium alpha regions are the intended use; for large opaque video frames consider disabling glow or lowering resolution.
- **State / determinism:** stateless, deterministic fbm seed 13.7, RGBA8 same-size output, 32-bit float math.
