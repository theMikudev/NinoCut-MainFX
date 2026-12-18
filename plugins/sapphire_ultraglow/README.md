# UltraGlow

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_ultraglow` (catalog `fx-sapphire-ultraglow`), a 1:1 feature remake of **Boris FX Sapphire 2027 — UltraGlow** (Glow Effects category) built only from public documentation (https://borisfx.com/documentation/sapphire/ae/ultraglow/ and the shared Sapphire 2027 general user info). No Sapphire source code, binaries, presets or assets were used or copied; this project is not affiliated with or endorsed by Boris FX.

## Behavior (clean-room pipeline)

Inputs: implicit `source` (premultiplied RGBA8), optional `background` (role `background`), optional `matte` (role `matte`). All passes are linear RGBA32F; final output is premultiplied RGBA8 with RGB clamped to alpha.

1. **Threshold prep (`ug_prep`)**: source is un-premultiplied (unless Opacity = As Premult / All Opaque); Glow From Alpha interpolates each channel from straight RGB (0) to source alpha (1). With **Use Matte** on, straight Matte RGB (or 1 - RGB when **Invert Matte**) scales the source glow colors before thresholding. With Atmosphere + Apply Pre-Glow, the source is first multiplied by the atmosphere factor. Then per channel: `thr_c = Threshold + ThresholdAddColor_c`; `x_c = clamp(max(v_c - thr_c, 0) / max(1 - thr_c, 0.01), 0, 1)`; **Glow Bias** remaps outskirts with `x_c ^ exp2(-GlowBias)`.
2. **Primary glow (`ug_ph`, `ug_pv`)**: separable 5-tap Gaussian (offsets -2σ, -σ, 0, +σ, +2σ; fixed normalized weights 0.0544887, 0.2442013, 0.4026193, 0.2442013, 0.0544887). Per-channel sigma: `σx_c = GlowWidth * exp2(0.75*GlowFalloff) * 0.5 * width * WidthX * WidthC` and `σy_c = GlowWidth * exp2(0.75*GlowFalloff) * 0.5 * height * WidthY * WidthC` (C = Red/Green/Blue). **Subpixel** off rounds each sigma to whole pixels. **Glow Width** 0 still passes the thresholded bright areas.
3. **After glow (`ug_ah`, `ug_av`)**: a second separable 3-tap Gaussian of the primary glow (offsets -σ, 0, +σ; weights 0.25, 0.5, 0.25) with `σx_c = AfterGlowWidth * exp2(0.75*GlowFalloff) * 0.5 * width * AfterGlowStretchX * WidthC` (and height / StretchY vertically). `AfterGlowWidth = 0` disables the after glow.
4. **Streaks (`ug_sh`, `ug_sv`)**: 3-tap trail sampler along X (or Y) on the primary glow, offsets -step, 0, +step with weights 0.3, 0.4, 0.3, `step = max(GlowWidth, 0.05) * 0.5 * frameDim * max(axisWidth, 0.05) * (0.35 + streakParam) * 0.6`. Contributions are scaled by Horizontal/Vertical Streaks in the final shader and colored by Color.
5. **Coloring**: `glowRGB = Brightness * ((primary + hStreak + vStreak) * Color + afterGlow * AfterGlowColor)`. With Atmosphere on and Apply Pre-Glow off, the glow is multiplied by the atmosphere factor.
6. **Base & Combine**: base = Source * SourceOpacity over Background * BgBrightness (when no Background input is supplied it samples as zero, so base is Source * SourceOpacity). Straight base RGB is combined with the glow using **Combine** (Screen: b+g-bg, Add: b+g, Mult: b*g, Difference: |b-g|, Overlay) and re-premultiplied; glow also shows through transparent base areas. **Light Background** blends toward `straight = clamp(b + g*(0.35+b), 0, 1)`. **Glow Under Source** composites the Source over the result by its 0..1 factor.
7. **Alpha**: `ga = clamp(max(glowRGB) * AffectAlpha, 0, 1)`; `outA = baseA + ga * (1 - baseA)` (All Opaque forces 1). RGB is clamped to outA. **Show = Threshold** outputs the prep RGB as an opaque image instead.
8. **Edge Detect** (optional): luminance central difference at offset `1 + EdgeSmooth*0.5` px using Edge Mode sampling (Reflect mirrors the border, Transparent gives 0 outside), magnitude `clamp(sqrt(gx²+gy²) - EdgeThin, 0, 1)` times straight base color; combine Screen / Add / Edges Only. Edge Fill is approximated by raising alpha toward the edge magnitude.

## Formulas & clean-room choices

The official page documents controls, defaults and ranges but not internal formulas. The following are explicit clean-room choices made for NinoCut v3:

- Primary glows use a normalized 5-tap separable kernel per channel and the after glow a 3-tap kernel; the filter is capped (no unbounded radius) to respect the 200M fuel budget. Widths are relative to frame size (0.5 * width / height) with sigma multiplier exp2(0.75 * Glow Falloff), so positive falloff extends glow distance and negative cuts it.
- Threshold uses the per-channel soft remap shown above; Glow Bias uses exponent exp2(-bias).
- Atmosphere uses deterministic `fbm2` value noise at `(x/width*freq + seed*13.1, y/height*freq + time*speed*0.35 + seed*7.7)` with octaves `1 + floor(detail*3.99)`, factor `max(0, 1 + amp*(lights*(n-0.5) + darks*0.25))`. The two-layer dusty scattering model is approximated by this multiplicative modulation.
- Light Background, Edge Fill and Edge Smooth are clean-room approximations of the documented descriptions.
- Highlights (Plasma/Micro texture patterns and their group of controls) and the AE-only UI toggle "Show Glow Width" are **not implemented**: Highlights requires a separate procedural texture library that is out of scope for this clean-room shader, and Show Glow Width only shows an on-screen widget.
- **Use Matte** is a NinoCut helper parameter: the DSL cannot query whether an optional input was supplied, so the Matte input is applied only when Use Matte is on (off by default; Invert Matte only applies then).
- Border handling: `Expand Borders` on + Edge Mode Reflect uses mirror sampling; Transparent (or Expand Borders off) zeroes out-of-frame taps (clamped sampling with bounds checks).
- Optional Background and Matte inputs read as 0 when not supplied (background therefore contributes nothing and Source is used as base).

## Alpha & color

- RGBA8 input is premultiplied. Passes are linear float RGBA32F; final output is premultiplied RGBA8 with RGB clamped to final alpha.
- `affect_alpha` (default 1) adds glow opacity from max RGB glow; set to 0 to keep source/background alpha only.
- Opacity: Normal (default) processes premultiplied input; All Opaque ignores input alpha and outputs alpha 1; As Premult skips un-premultiplication when extracting glow source colors.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| brightness | float | 1.8 | 0..10 | Scales the brightness of all glows (primary, after glow and streaks). |
| color | color | "#ffffff" | color | Scales the color of the primary glow (including streak contributions). |
| threshold | float | 0.4 | 0..2 | Glows are generated where source channel values exceed this threshold; higher values limit glows to the brightest areas. |
| threshold_add_color | color | "#000000" | color | Per-channel additive threshold (RGB, 0..1): raises the threshold on colors present here and reduces glows generated from them. |
| glow_width | float | 0.371 | 0..2 | Scales the glow distance. Base sigma = Glow Width * exp2(0.75 * Glow Falloff) * 0.5 * frame dimension; a zero width still passes the thresholded bright areas through. |
| glow_falloff | float | 0.35 | -2..2 | Boosts or cuts the distance the glow extends via sigma multiplier exp2(0.75 * Glow Falloff). |
| glow_bias | float | 0 | -3..3 | Grows (positive) or shrinks (negative) the outskirts of the thresholded result via x^exp2(-Glow Bias). |
| width_x | float | 1 | 0..4 | Scales horizontal glow width; set to 0 for vertical-only glow. |
| width_y | float | 1 | 0..4 | Scales vertical glow width; set to 0 for horizontal-only glow. |
| width_red | float | 1 | 0..4 | Scales the red glow width independently; unequal RGB widths make glow color vary with distance. |
| width_green | float | 1 | 0..4 | Width Green |
| width_blue | float | 1 | 0..4 | Width Blue |
| subpixel | bool | true | bool | On: fractional glow widths for smooth animation. Off: width sigmas rounded to whole pixels. |
| show | enum | "Result" | Result, Threshold | Result shows the final composite; Threshold shows the thresholded glow source as an opaque image. |
| after_glow_width | float | 0.808 | 0..2 | Glow distance of the secondary glow; 0 turns the after glow off. |
| after_glow_color | color | "#ffffff" | color | Scales the color of the secondary glow. |
| after_glow_stretch_x | float | 0.3 | 0..4 | Horizontal width multiplier of the secondary glow. |
| after_glow_stretch_y | float | 0.1 | 0..4 | Vertical width multiplier of the secondary glow. |
| horizontal_streaks | float | 0.25 | 0..2 | Strength of narrow horizontal trail sampling added from the primary glow; 0 disables it. |
| vertical_streaks | float | 0.25 | 0..2 | Strength of narrow vertical trail sampling added from the primary glow; 0 disables it. |
| atmosphere | bool | false | bool | Modulates the result with evolving fbm dust noise (approximation of the dusty atmosphere light/shadow model). |
| atmosphere_amp | float | 1 | 0..4 | Atmosphere Amp |
| atmosphere_freq | float | 11.6 | 0.1..20 | Atmosphere Freq |
| atmosphere_detail | float | 0.506 | 0..1 | Maps to 1..4 fbm octaves (1 + floor(detail * 3.99)). |
| atmosphere_speed | float | 1 | -10..10 | Evolution rate of the dust noise over time; 0 is static. |
| atmosphere_lights | float | 0.5 | 0..4 | Atmosphere Lights |
| atmosphere_darks | float | 0 | -2..2 | Offsets the dark regions of the atmosphere layer; negative increases contrast. |
| atmosphere_seed | float | 0.123 | 0..10 | Atmosphere Seed |
| apply_pre_glow | bool | false | bool | On: atmosphere modulates the source before thresholding; Off: atmosphere modulates the combined glow. |
| edge_detect | bool | false | bool | Adds a luminance gradient (Sobel-style central difference) of the source to the result. |
| edge_combine | enum | "Screen" | Screen, Add, Edges Only | Edge Combine |
| edge_smooth | float | 0 | 0..20 | Widens the gradient sampling offset (1 + Edge Smooth * 0.5 pixels). |
| edge_mode | enum | "Reflect" | Reflect, Transparent | Outside-frame access: Reflect mirrors the image border; Transparent treats outside samples as zero. |
| edge_fill | bool | true | bool | Approximation: raises output alpha toward detected edge magnitude. |
| edge_thin | float | 0 | 0..1 | Subtracts from the detected edge magnitude to remove minor noise edges. |
| combine | enum | "Screen" | Screen, Add, Mult, Difference, Overlay | How the glow is combined with the Source/Background base. |
| affect_alpha | float | 1 | 0..4 | Max RGB glow brightness scaled by this value and screen-combined into the background alpha. |
| glow_from_alpha | float | 0 | 0..1 | Interpolates glow source from RGB (0) to the alpha channel (1, producing brighter untinted glows). |
| glow_under_source | float | 0 | 0..1 | Composites the Source input over the glows by this factor. |
| light_background | float | 0 | 0..1 | Blends toward a look where the glow casts light onto the background; at 1 Combine has no effect. |
| source_opacity | float | 1 | 0..1 | Scales the Source input opacity when combined with the glows; does not affect glow generation. |
| bg_brightness | float | 1 | 0..4 | Scales the brightness of the optional Background input. |
| use_matte | bool | false | bool | NinoCut helper: turns on the optional Matte input scaling of source glow colors (the DSL cannot query optional-input presence). |
| invert_matte | bool | false | bool | Inverts the Matte input when Use Matte is on. |
| expand_borders | bool | true | bool | On: borders sample per Edge Mode (reflect/transparent). Off: outside-frame samples are zero (frame-edge retained). |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Normal processes premultiplied input; All Opaque ignores input alpha and outputs alpha 1; As Premult treats source colors as already premultiplied. |

## Presets

- **soft_glow**: Subtle bloom: lower brightness, higher threshold and tighter widths.
- **dreamy_bloom**: Strong wide bloom with long falloff and stronger after glow and streaks.
- **anamorphic_streaks**: Cool horizontal anamorphic streak look with tight vertical width.
- **spectral_falloff**: Per-channel RGB widths spread warm and cool halos with distance.
- **dusty_atmosphere**: Glow shining through a dusty atmosphere layer.
- **alpha_glow_under**: Untinted glow generated from alpha composited under the source.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| background | background | no | Optional clip combined with the glows; when omitted Source acts as background. |
| matte | matte | no | Optional matte scaling source glow colors before thresholding; used when use_matte is on. |

## Limits

- 7 passes + final shader (8 total, the DSL maximum). Unrolled closed-form work per pixel: up to 2 input tap sets in prep, 15+15 primary Gaussian taps, 9+9 after-glow taps, 9+9 streak taps (streak passes execute but the final shader skips their contributions when the streak params are 0), plus 1 source/background tap set and optional 4-direction edge taps in the final shader.
- Width, falloff, frequency and atmosphere parameters are clamped to their declared ranges; large widths are sampled by the same fixed 5-tap primary / 3-tap after-glow and streak kernels (may show discrete lobes on very large frames). The fixed kernels keep the default, every preset and the 64x64 test renders within the 200M host fuel budget.
