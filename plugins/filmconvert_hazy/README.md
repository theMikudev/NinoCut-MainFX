# Hazy

NinoCut MainFX clean-room effect com.themikudev.mainfx.filmconvert_hazy (catalog fx-filmconvert-hazy, vendor FilmConvert, category FilmConvert, type effect).

## Research and clean-room note

The public FilmConvert Hazy product page/FAQ (as recorded in the research parts) documents only behavior, not implementation:

- It is a mist-filter diffusion plug-in: blooms strong light sources, softens bright areas, smooths uneven skin tones, diffuses highlights into surrounding areas (reducing contrast and shiny areas), slightly softens the image and adds a brightening glow.
- **Strength** controls spread and intensity of the effect.
- **Filter size**: a smaller size gives a bloom tightly concentrated around bright sources; a larger size gives a softer glow across the whole image.
- **Input gamma**: selects the color space being worked in (ACES, Linear, DWG, HDR workflows) instead of camera packs.
- **Custom response graph**: determines the rolloff of the effect and adapts to the chosen filter style so the user can carve out where the effect is most prominent.
- Presets are based on the vendor's favorite filter styles; no preset names, parameter labels, defaults, ranges or formulas are published. Alpha handling and bit depth are undocumented.

This plugin is a 1:1 clean-room remake of that documented behavior. Every formula, constant, style table entry, default and preset below is a clean-room choice made for this remake (no vendor code or vendor parameter data was used), and is documented here honestly.

## Pipeline (5 rgba32f passes + final RGBA8 shader)

1. **hazy_prep** (rgba32f): unpremultiply source RGB, decode from input_gamma to linear, compute luma L = 0.2126 R + 0.7152 G + 0.0722 B, tonal coordinate u = L / (1 + L), style-warped u_s = u ^ style_gamma, response weight w = clamp(curve_eval("response", u_s), 0, 1). Stores premultiplied highlight energy RGB_lin * w * alpha.
2. **hazy_blur_h1 / hazy_blur_v1** (rgba32f): separable 5-tap sampled Gaussian, taps at k * sigma_wide for k = -2..2, weights exp(-0.5 k^2) normalized by their sum (2.483732), bilinear sampling with clamped edges -> wide glow.
3. **hazy_blur_h2 / hazy_blur_v2** (rgba32f): same Gaussian with sigma_tight = max(0.30 * sigma_wide, 0.45) -> tight bloom around bright sources.
4. **shader**: combines both scales, composites in linear and re-encodes.

## Formulas

- sigma_wide = (0.01 + 0.0014 * filter_size) * min(width, height) * (0.6 + 0.4 * strength) (filter_size 0..100 %, strength 0..4; strength therefore controls both spread and intensity).
- sigma_tight = max(0.30 * sigma_wide, 0.45).
- glow = wide_weight * blur_wide + (1 - wide_weight) * blur_tight (premultiplied linear highlight energy).
- Contrast scatter k = clamp(scatter * strength, 0, 0.85); veiling lift = style_lift * strength.
- Output premultiplied linear: out = base_lin * alpha * (1 - k) + (glow * strength + lift * alpha) * style_tint.
- Final: rgb8 = alpha * clamp(encode_gamma(out / alpha), 0, 1), alpha = source alpha.

### Transfer functions (decode to linear / encode back)

| input_gamma | Decode | Encode |
|---|---|---|
| sRGB | v <= 0.04045 ? v/12.92 : ((v+0.055)/1.055)^2.4 | l <= 0.0031308 ? 12.92 l : 1.055 l^(1/2.4) - 0.055 |
| Linear | identity | identity |
| ACEScct | v <= 0.155251141552511 ? (v-0.0729055341958355)/10.5402377416545 : 2^(17.52 v - 9.72) | l <= 0.0078125 ? 10.5402377416545 l + 0.0729055341958355 : (log2(l)+9.72)/17.52 |
| DaVinci WG | max(v,0)^2.4 (clean-room power approximation) | max(l,0)^(1/2.4) |
| PQ HDR | ST 2084 EOTF (m1=0.1593017578125, m2=78.84375, c1=0.8359375, c2=18.8515625, c3=18.6875), scaled x100 so reference white = 100 nits = 1.0 linear | inverse ST 2084 OETF of clamp(l/100, 0, 1) |

### Clean-room filter styles

| mist_style | wide_weight | tight_weight | response gamma | scatter | lift | tint (R,G,B) |
|---|---|---|---|---|---|---|
| Mist (default) | 0.65 | 0.35 | 1.00 | 0.10 | 0.00 | 1.0, 1.0, 1.0 |
| Black Mist | 0.75 | 0.25 | 1.35 | 0.05 | 0.00 | 1.0, 0.985, 0.96 |
| White Mist | 0.55 | 0.45 | 0.80 | 0.16 | 0.03 | 1.0, 0.995, 0.98 |
| Glow | 0.20 | 0.80 | 1.10 | 0.06 | 0.00 | 1.0, 0.97, 0.92 |
| Dream | 0.75 | 0.25 | 0.70 | 0.18 | 0.02 | 1.0, 0.96, 0.98 |

Response graph default (x = style-warped tonal coordinate u_s, y = diffusion weight): [[0,0],[0.15,0.08],[0.35,0.35],[0.5,0.7],[0.7,0.95],[1,1]] (u = 0.5 corresponds to linear 1.0 / reference white, so midtones receive little diffusion and highlights the most). Style gamma shapes the curve input per filter style: values > 1 (Black Mist, Glow) restrict diffusion to stronger highlights; values < 1 (White Mist, Dream) let it reach further into midtones.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| mist_style | enum | "Mist" | Mist, Black Mist, White Mist, Glow, Dream | Mist-filter diffusion style. Changes the tight/wide bloom balance, the highlight response shaping, the contrast scatter, the veiling lift and the glow tint. |
| strength | float | 1 | 0..4 (x) | Diffusion strength: scales glow intensity, contrast scatter, veiling lift and bloom spread factor (0.6 + 0.4*strength). 0 disables the effect. |
| filter_size | float | 40 | 0..100 (%) | Mist filter size: sigma_wide = (0.01 + 0.0014*filter_size) * min(width,height). Smaller values concentrate the bloom around highlights; larger values spread a softer glow over the image. |
| input_gamma | enum | "sRGB" | sRGB, Linear, ACEScct, DaVinci WG, PQ HDR | Input color space / gamma. RGB is decoded to linear for diffusion and re-encoded with the same curve. |
| response | curve | [[0,0],[0.15,0.08],[0.35,0.35],[0.5,0.7],[0.7,0.95],[1,1]] | curve 2..16 [x,y] pairs (x 0..1) | Custom response graph: maps the style-warped tonal coordinate u_s = (luma_lin/(1+luma_lin))^style_gamma to the diffusion weight 0..1. Carves out where the effect is most prominent. |

## Presets

| Preset | mist_style | strength | filter_size | Intent |
|---|---|---|---|---|
| black_mist_1_4 | Black Mist | 1 | 35 | Restrained highlight-only diffusion with tight-to-medium spread. |
| mist_1_2 | Mist | 0.7 | 45 | Balanced mist-filter glow with medium spread. |
| white_mist_1_4 | White Mist | 1.2 | 55 | Brighter veiling glow with broader spread. |
| glow_1_2 | Glow | 1 | 25 | Tight bloom concentrated around strong light sources. |
| dream_4 | Dream | 1.6 | 80 | Wide, soft, low-contrast dream diffusion. |

Presets set only mist_style, strength and filter_size; input_gamma and response keep their defaults unless overridden with --effect-params.

## Alpha behavior

- Source alpha is preserved exactly (a_out = a_in); RGB is processed straight (unpremultiplied, decoded, diffused, re-encoded) and re-premultiplied.
- The highlight energy stored by hazy_prep is multiplied by source alpha, so fully transparent pixels contribute no glow and cannot bleed light into visible pixels.
- Pixels with alpha 0 output RGB 0. Lift is multiplied by alpha, so it never colors transparent regions.

## Caps, approximations and limitations

- No extra inputs are required or used; only the implicit source RGBA8 input. Output is RGBA8, same dimensions ({"formats":["rgba8"],"dimensions":"same"}).
- Sampling cost is fixed: 10 bilinear taps per pixel in the wide blur (5 horizontal + 5 vertical) and 10 in the tight blur = 20 bilinear taps per pixel, plus a handful of nearest reads; at 64x64 it is far below the 200M fuel budget for every preset.
- The 5-tap sampled Gaussian (taps at +/-2 sigma) is a bounded approximation of an infinite Gaussian kernel; its sigma is not hard-capped but grows at most to 0.15 * min(width, height) * 2.2 = 0.33 * min(width, height) at filter_size 100 and strength 4, so tap offsets stay proportional to the frame and loop counts stay fixed.
- Output is clamped to [0,1] after re-encoding in the selected gamma (RGBA8 target), so linear energy above reference white is clipped rather than rolled off.
- DaVinci WG is approximated as a 2.4 power curve (the vendor documents only the color-space name); PQ HDR uses the public ST 2084 curve referenced to 100 nits; ACEScct uses the public ACEScct log curve.
- Filter style names, the style table, defaults, sigma mapping and preset names are clean-room inventions; the vendor does not publish its filter list, parameter labels, defaults or formulas.
- The effect is spatial only (single frame, no temporal accumulation or motion behavior). response is a curve and therefore not keyframable; all other parameters are animatable.
