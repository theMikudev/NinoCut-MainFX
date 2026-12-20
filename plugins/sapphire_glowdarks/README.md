# GlowDarks

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_glowdarks` (catalog `fx-sapphire-glowdarks`, vendor Boris FX Sapphire 2027, category Glow Effects, plug-in id S_GlowDarks, Lighting submenu). Built from the public Boris FX documentation summary, documented inputs and documented control table; internal formulas are clean-room definitions below.

## Behaviour

Regions in the source darker than a threshold are blurred and combined with the input clip to give a deep, smoky look.

### 1. Dark-area emission (`gd_prep`)

- **Opacity** mode defines working colors: `Normal` unpremultiplies source RGB by alpha; `All Opaque` uses stored RGB as opaque (generation alpha 1); `As Premult` uses stored premultiplied RGB. Generation alpha = source alpha (1 in All Opaque).
- **Matte** (optional `matte` input, sampled 1:1): `m = clamp(rgb)`, optionally inverted (`1 - m`); omitted = identity (1,1,1).
- **Glow color**: with `gfa = Glow From Alpha`, `c = mix(sourceRGB, generationAlpha, gfa) * m` per channel. At gfa = 1 all channels equal the (matte-scaled) alpha, so glows pick up no source color and are typically brighter.
- **Darkness weight**: source brightness `v = Rec.709 luma(source RGB)` (before alpha mixing); `e = clamp((Threshold - v) / max(Threshold, 0.001), 0, 1)`. Threshold 0.1 glows only at the darkest areas (v < 0.1); Threshold 1 glows at every non-white area. Threshold 0 disables glow generation.
- Emission stored: RGB = `c * e`, alpha = `e`. **Show: Threshold** outputs this unblurred RGB map (opaque alpha 1).

### 2. Blur (`gd_blur_h`, `gd_blur_v`)

- Fixed 9-tap separable Gaussian per axis: tap offsets `k * s` (k = -4..4), weights `exp(-0.5*k^2)`, bilinear clamped pass sampling, weights normalised.
- Tap spacing: `s_x = 0.175 * GlowWidth * WidthX * max(width, height)` pixels horizontally, `s_y = 0.175 * GlowWidth * WidthY * max(width, height)` vertically (so the effective Gaussian sigma equals the spacing). Zero Glow Width (or the respective Width axis) collapses that axis to a copy, so zero glow width still affects dark areas without spreading. With **Subpixel** off each tap offset is rounded to whole pixels.
- The vertical pass outputs blurred RGB (color * weight) and blurred alpha = density `D`.

### 3. Glow grade, atmosphere and composite (final shader)

- **Glow color** `T = blurredRGB / max(D, 1e-5)` clamped 0..1. **Glow Saturation** scales chroma around Rec.709 luma (-2..8). **Darkness** scales density: `ga = clamp(D * Darkness, 0, 1)`. Glow layer is premultiplied `T * ga` with alpha `ga`.
- **Atmosphere** (when Atmosphere Amp > 0): two value-noise octaves `n1, n2` at coordinates `(x/width * Freq * 6, y/height * Freq * 6)`, drifting in opposite directions at `AtmosphereSpeed * time`; `n = mix(n1, 0.67*n1 + 0.33*n2, Detail)`; density multiplier `max(0, 1 + Amp * (n - 0.5) * 1.4)`, clamped density 0..1.
- **Layers**: Source S = straight Source color * (source alpha * Source Opacity) (alpha 1 in All Opaque); Background BG = optional background input, else the Source, scaled by Bg Brightness. Opacity modes interpret both inputs as in step 1.
- **Glow Under Source = 0 (Result A)**: base = S over BG, then dark glow over base: `out = glow + base * (1 - ga)` (premultiplied; alpha `ga + base_a * (1 - ga)`). Dark regions bleed dark/smoky color over the background.
- **Glow Under Source = 1 (Result B)**: dark glow combined with BG first, then Source composited over it: `out = S + (glow + BG*(1-ga)) * (1 - S_a)`.
- Final result is `mix(A, B, GlowUnderSource)`, alpha forced to 1 in All Opaque, RGB clamped to `[0, alpha]` (premultiplied RGBA8).
- **Show Glow Width** is a documented AE/Premiere widget toggle, kept as an inert parameter.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| darkness | float | 0.5 | 0..8 | Magnitude of the dark glows; scales the blurred darkness density. Set to 0 to pass the Source through unchanged. Default 0.5; documented range 0 or greater, clean-room cap 8. |
| threshold | float | 0.5 | 0..4 | Dark glows are generated from locations whose source brightness (Rec.709 luma) is darker than this value: weight e = clamp((Threshold - luma)/max(Threshold, 0.001), 0, 1). 0.1 glows only at the darkest areas, 1.0 glows at every non-white area. Default 0.5; documented range 0 or greater, clean-room cap 4. |
| glow_saturation | float | 1 | -2..8 | Scales saturation of the dark glow colors around Rec.709 luma; increase for more intense colors, 0 for neutral smoke, negative inverts chroma. Default 1, range -2..8. |
| glow_width | float | 1 | 0..4 | Scales the glow distance. Clean-room: Gaussian tap spacing = 0.175 * Glow Width * Width X/Y * max(width, height) pixels, fixed 9-tap separable kernel (k=-4..4, weights exp(-0.5k^2)). Zero glow width still affects dark areas (no spread); set Darkness to 0 to pass the Source through unchanged. Default 1; cap 4. |
| width_x | float | 1 | 0..8 | Scales the horizontal glow width; set to 0 for vertical-only glow. Default 1; documented range 0 or greater, cap 8. |
| width_y | float | 1 | 0..8 | Scales the vertical glow width; set to 0 for horizontal-only glow. Default 1; documented range 0 or greater, cap 8. |
| subpixel | bool | true | bool | When on (default), blur taps use continuous sub-pixel offsets for smoother animation; when off, tap offsets are rounded to whole pixels. |
| glow_from_alpha | float | 0 | 0..1 | 0 generates glow colors from source RGB; 1 generates them from source alpha instead (glows pick up no source color and are typically brighter); intermediate values interpolate between the two glow colors. Darkness thresholding still uses source RGB brightness. Default 0. |
| glow_under_source | float | 0 | 0..1 | 0 composites the dark glow over the Source-over-Background base; 1 composites the Source over the glows; intermediate values blend the two layer orders. Default 0. |
| source_opacity | float | 1 | 0..1 | Scales the opacity of the Source input when combined with the glows; does not affect glow generation. Default 1. |
| bg_brightness | float | 1 | 0..8 | Scales the brightness of the Background input clip (when no background input is supplied, the Source is also the Background). Default 1; cap 8. |
| show | enum | "Result" | Result, Threshold | Result shows the final composite; Threshold shows the unblurred thresholded dark-area emission map used to generate the glow (RGB = glow color * weight, opaque). Default Result. |
| invert_matte | bool | false | bool | Inverts the optional Matte input (1 - m per channel) so glows are scaled where the matte is black. No effect unless a matte input is supplied. Default off. |
| atmosphere_amp | float | 0 | 0..8 | Amount of dusty atmospheric modulation on the dark glow density (multiplicative noise factor max(0, 1 + Amp * (n - 0.5) * 1.4)); 0 gives a smooth glow. Default 0; cap 8. |
| atmosphere_freq | float | 1 | 0.1..20 | Spatial frequency of the atmospheric noise (6 * Freq noise cells across the frame). Default 1, range 0.1..20. |
| atmosphere_detail | float | 0.6 | 0..1 | Fine-detail amount of the atmosphere: blends between one smooth noise octave (0) and a two-octave mix with 0.33 weight on the double-frequency octave (1). Default 0.6. |
| atmosphere_seed | float | 0.123 | 0..10000 | Seed for the deterministic atmospheric noise; different values give different dust patterns. Default 0.123. |
| atmosphere_speed | float | 1 | -16..16 | Speed at which the cloudy atmosphere noise evolves over time (two noise layers drift in opposite directions); 0 is static. Default 1; documented range any, cap -16..16. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity handling: All Opaque treats Source/Background as opaque and outputs alpha 1; Normal processes alpha normally; As Premult uses stored premultiplied RGB. Default Normal. |
| show_glow_width | bool | true | bool | Documented host on-screen width widget toggle (AE/Premiere only). Kept for parameter parity; it has no visual effect in NinoCut. |

Animatable: all float parameters except `show`, `invert_matte`, `opacity` and `show_glow_width`.

## Inputs

- **background** (optional, `--effect-input background=<png>`): Background clip combined with the glows; defaults to the Source.
- **matte** (optional, `--effect-input matte=<png>`): RGB scales the source glow colors before glow generation; Invert Matte flips it.

## Presets

- `classic_smoke`: Documented Sapphire defaults: Darkness 0.5, Threshold 0.5, Glow Saturation 1, Glow Width 1, Width X/Y 1, Subpixel on, Glow Under Source 0.
- `deep_shadow`: Stronger, wider smoky darkness with slightly desaturated glow colors.
- `red_haze`: Saturated dark red haze stretched horizontally.
- `under_source`: Dark glow placed under the Source with a tighter width.
- `dusty_atmosphere`: Dusty, cloudy smoke with animated two-octave atmospheric noise.
- `threshold_preview`: Shows the thresholded dark-area emission map instead of the composite.
- `matte_smoke`: Scales glow colors with the optional matte input (supply --effect-input matte=...).
- `background_smoke`: Combines the smoke over the optional background input with slightly raised background brightness (supply --effect-input background=...).
- `alpha_glow`: Generates bright neutral glows from source alpha instead of source RGB colors.

`matte_smoke` expects `--effect-input matte=<png>`; `background_smoke` expects `--effect-input background=<png>`.

## Cost, fuel and limits

- 3 rgba32f passes + final shader: prep (source + optional matte RGB reads), horizontal 9-tap blur (36 channel reads), vertical 9-tap blur (36 channel reads). The final shader has no loops; only Atmosphere > 0 adds two `noise2` calls per pixel.
- Fixed 9-tap kernels are bounded; very large Width values sample sparsely (taps far apart) and rely on bilinear pass sampling. Zero Width axes copy.
- **Verified fuel limits (NinoCut 1.8.0: 200M + 1024 fuel/pixel)**: all 10 renders (default + 9 presets) pass at 64x64 (fuel budget 204,194,304); default additionally verified at 80x80 (budget 206,553,600) and 96x54, and measured fuel exhaustion at 128x72 (budget 209,437,184).
- Clean-room approximations: the dark-area glow model (blurred dark color over background weighted by a darkness weight), emission weight formula, tap spacing, Glow Saturation handling, Atmosphere noise construction and Show Threshold representation are explicit clean-room definitions, not Boris FX internals. Mocha/tracking, host widgets and preset browser are not implemented. Output is RGBA8 premultiplied at source dimensions.
