# EmbossGlass

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_embossglass` (Sapphire 2027 **EmbossGlass**, S_EmbossGlass, Embossing). Clean-room remake from public documentation and paraphrased research notes only.

Embosses and warps the Source using **Bumps** as relief map and lens image, and separates the spectrum across the lens distortion for a prism/glass fringe: **Warp Red** and **Warp Blue** set the distortion magnitude at the red and blue ends, and **Steps** is the number of spectral colour samples. Output is premultiplied RGBA8, same dimensions.

> **Clean-room note.** Internal formulas are undocumented. The height/normal/lighting math matches the sibling EmbossDistort plugin in this suite; spectral dispersion is implemented as a triangular-weighted spectral average of warped source red/green/blue samples. Math below is exact for this plugin, not 1:1 with Sapphire.

## Pipeline and formulas

Coordinates are `x` right, `y` down; `W`, `H` are frame dimensions.

### Passes `eog_bump` and `eog_smooth`

- **Bumps:** use external `bumps` input when Use Bumps Input is on (straight Rec.709 luminance, unpremultiplied), else source luminance. `h = max(luma - Bumps Threshold, 0)`.
- **Bumps Smooth:** `sigma = max(Bumps Smooth, 0)` pixels. `sigma <= 0.0001` copies `h`. Otherwise a 5-tap cross Gaussian: centre weight 1, four cardinal neighbours at `±sigma` weight `exp(-0.5) ≈ 0.6065`, total 3.4260. Subpixel Smooth on uses fractional offsets with bilinear filtering; off rounds offsets to whole pixels with nearest sampling.

### Shader: relief, lighting, specular

1. **Crop early-out:** pixels outside `[crop_left, W-1-crop_right] x [crop_top, H-1-crop_bottom]` output transparent black immediately.
2. **Slopes/normal:** `hx = 0.5*(h(x+1,y)-h(x-1,y))`, `hy = 0.5*(h(x,y+1)-h(x,y-1))`; `gain = clamp(Bumps Scale,-10,10)*4`; `nx = -hx*gain`, `ny = -hy*gain`, `n = normalize(nx, ny, 1)`.
3. **Lighting:** `L = normalize(Light Dir X, Light Dir Y, 0.35)`; `shade = clamp(dot(n,L)/Lz, 0, 2)` (flat surface = 1). Specular half vector `Hv = normalize(L + (0,0,1))`; `spec = Hilight Brightness * pow(max(dot(n,Hv),0), 8/max(Hilight Size,0.1))`; `illum = shade + spec`.

### Shader: spectral lens warp

- Base lens displacement (warp factor 1): `(dx0, dy0) = (nx, ny) * Distort Amount * 6` = 24 px per unit height slope at Bumps Scale 1 / Distort Amount 1 (because `nx, ny` include `*4`).
- **No-dispersion early-out:** if `abs(Warp Blue - Warp Red) <= 0.0001` OR the base displacement is zero, sample the source once at `(x + dx0*Warp Red, y + dy0*Warp Red)`. This avoids the spectral loop entirely for equal warps, zero distortion, or flat bumps.
- **Spectral integration (dispersion active):**
  - Effective sample count `N = clamp(round(Steps), 3, 12)`; manifest Steps accepts 3..100, but values 13..100 act as 12 (documented fuel approximation).
  - For `i = 0..N-1`: `t_i = i/(N-1)`; warp factor `w_i = mix(Warp Red, Warp Blue, t_i)`; sample coordinate `(x + dx0*w_i, y + dy0*w_i)`; trapezoid weight `tw_i = 0.5` at i=0 and i=N-1, else `1.0`.
  - Triangular spectral response weights: red `wr(t) = max(1 - 2t, 0)`, green `wg(t) = max(1 - |2t - 1|, 0)`, blue `wb(t) = max(2t - 1, 0)`.
  - Each sample contributes `sample_R * wr * tw` to red accumulator (likewise G to green, B to blue); final channels are `sum(value * weight) / sum(weight)` independently per channel. Alpha is the plain trapezoid-weighted average of sampled alpha.
  - Result: with `N = 3`, output R is the source red channel at Warp Red, G at the midpoint warp, B at Warp Blue. With `N = 5`, R averages t=0/0.25, G averages t=0.25/0.5/0.75, B averages t=0.75/1. When all warps are equal, each channel averages the same values, so the throughput reconstructs the warped sample; different Warp Red/Warp Blue values pull R and B samples apart and create prism-like red/blue fringes around relief. Negative warps invert that end's displacement.
- **Wrap and Filter:** per-axis Wrap X/Wrap Y — No = black outside pixel-centre bounds `[0,W-1] x [0,H-1]`, Tile = `mod(q, size)`, Reflect = pixel-centre mirror with period `2*(size-1)`; Filter on = bilinear (1), off = nearest (0), both with clamp wrap 0 after mapping. Tile seam blending and No border fade are approximated as in EmbossDistort.
- **Opacity handling on the dispersed warped sample** (`sa` = averaged warped alpha):
  - **Normal:** straight RGB = channel / sa (0 when sa <= 0.00001), emboss straight RGB, multiply result by sa; output alpha = sa.
  - **All Opaque:** emboss stored dispersed RGB directly, ignore alpha, output alpha 1.
  - **As Premult:** emboss stored dispersed premult RGB directly, clamp RGB to sa, output alpha = sa.
  - Lit RGB = `workingRGB * illum * Brightness * Light Color`, clamped 0..1.
- **Matte (optional, Use Matte):** off => coverage 1. On: Luma or Alpha from optional `matte` input; Blur Matte > 0 applies a 5-tap cross (centre 1, four cardinal neighbours at `±Blur Matte` px weight `exp(-0.5)`, bilinear), else centre nearest. Invert flips coverage. Final RGBA = `mix(original centre source pixel, embossed/dispersed result, coverage)`. Missing matte => coverage 0 => source unchanged.
- **Show Light Dir** is an on-screen-widget toggle only; accepted as no-op compatibility parameter.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| light_dir | vec2 | [-0.5,0.361] | — | Light direction vector (X right, Y down in image coordinates). The shader normalizes (X, Y, 0.35 elevation) to get the light vector; default [-0.5, 0.361] is the documented Sapphire default. |
| brightness | float | 1 | 0..10 (x) | Scales the brightness of the embossed, warped result. Documented default 1, range 0 or greater (NinoCut cap 0..10). |
| light_color | color | [1,1,1] | — | Colour of the light source that creates the embossed result. Documented default rgb [1 1 1]. |
| bumps_scale | float | 1 | -10..10 (x) | Scales the amplitude of the bump map for both surface normals and lens warping; negative values invert bumps into dents and invert the warp direction. Documented default 1, range any (NinoCut cap -10..10). |
| bumps_threshold | float | 0 | 0..4 (x) | Subtracted from the Bumps input luminance before use; values below the threshold flatten to zero height. Documented default 0, range 0 or greater (NinoCut cap 0..4). |
| bumps_smooth | float | 0.1 | 0..50 (px) | Softens/widens the Bumps height field with a 5-tap cross Gaussian before slopes, emboss and lens warp are computed. Documented default 0.1, range 0 or greater (NinoCut cap 0..50 px). |
| subpixel_smooth | bool | true | — | On: Bumps Smooth taps use fractional offsets with bilinear filtering for smooth animation. Off: tap offsets snap to whole pixels with nearest sampling. Documented default on. No effect unless Bumps Smooth is positive. |
| hilight_brightness | float | 0.5 | 0..1 (x) | Scales the brightness of the specular highlights added to the diffuse emboss shading. Documented default 0.5, range 0..1. |
| hilight_size | float | 0.5 | 0.1..4 (x) | Adjusts the size of the specular highlights: specular exponent = 8 / Hilight Size (larger values give broader, softer highlights; smaller values give tighter glints). Documented default 0.5, range 0.1 or greater (NinoCut cap 4). |
| distort_amount | float | 1 | -10..10 (x) | Severity and direction of lens warping driven by the bump slopes. Negative values invert the warp direction. Documented default 1, range any (NinoCut cap -10..10). |
| filter | bool | true | — | On: warped source samples use bilinear filtering for smoother resampling. Off: nearest-neighbour sampling. Documented default on. |
| wrap_x | enum | "Reflect" | No, Tile, Reflect | Horizontal access outside the source image when warped sampling leaves the frame. No: black beyond the border. Tile: repeats the image. Reflect: mirrors pixel centres around the borders. Documented Wrap popup (X & Y) default [Reflect Reflect]. |
| wrap_y | enum | "Reflect" | No, Tile, Reflect | Vertical access outside the source image when warped sampling leaves the frame. No: black beyond the border. Tile: repeats the image. Reflect: mirrors pixel centres around the borders. Documented Wrap popup (X & Y) default [Reflect Reflect]. |
| warp_red | float | 0.5 | -4..4 (x) | Lens-distortion multiplier for the red end of the spectrum, applied to the bump-driven lens displacement. Negative values invert the red distortion direction. Documented default 0.5, range any (NinoCut cap -4..4). |
| warp_blue | float | 1 | -4..4 (x) | Lens-distortion multiplier for the blue end of the spectrum, applied to the bump-driven lens displacement. Negative values invert the blue distortion direction. Documented default 1, range any (NinoCut cap -4..4). |
| steps | int | 5 | 3..100 | Number of colour samples along the spectrum used to integrate the dispersed red/green/blue channels. More steps give smoother dispersion but require more taps; the clean-room shader clamps effective samples to 3..12 for the SDK 1.8.0 per-pixel fuel budget. Documented default 5, range 3..100. |
| blur_matte | float | 0 | 0..50 (px) | Blurs the optional Matte input with a 5-tap cross Gaussian of sigma = Blur Matte pixels before use. Documented default 0, range 0 or greater (NinoCut cap 0..50). No effect unless Use Matte is on. |
| invert_matte | bool | false | — | Inverts the matte so the effect is applied where the matte is black instead of white. Documented default off. No effect unless Use Matte is on. |
| matte_use | enum | "Luma" | Luma, Alpha | How the optional Matte input is reduced to monochrome (used only when Use Matte is on). Luma: Rec.709 luminance of RGB. Alpha: mask alpha only. Documented default Luma. |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Opacity/transparency handling. Normal: unpremultiply stored RGB, detect or colour straight colour, output premultiplied by source alpha. All Opaque: ignore alpha, process stored RGB as opaque, output alpha 1. As Premult: process stored premultiplied RGB directly and clamp the premultiplied result to source alpha. |
| use_bumps_input | bool | false | — | NinoCut switch for Sapphire Bumps = None: off (default) derives the bump map from source luminance; on uses the optional bumps input (--effect-input bumps=<image>). Missing optional inputs sample as transparent black, so enable only with a bumps image. |
| use_matte | bool | false | — | NinoCut switch for Sapphire Matte = None: off (default) applies the emboss to the whole frame; on applies it only where the optional matte input (--effect-input matte=<image>) is white, mixing with the original elsewhere. Missing optional inputs sample as 0. |
| crop_top | float | 0 | 0..4096 (px) | Number of top rows excluded from processing; pixels outside the remaining rectangle output transparent black. Documented default 0, range 0 or greater. |
| crop_bottom | float | 0 | 0..4096 (px) | Number of bottom rows excluded from processing; pixels outside the remaining rectangle output transparent black. Documented default 0, range 0 or greater. |
| crop_left | float | 0 | 0..4096 (px) | Number of left columns excluded from processing; pixels outside the remaining rectangle output transparent black. Documented default 0, range 0 or greater. |
| crop_right | float | 0 | 0..4096 (px) | Number of right columns excluded from processing; pixels outside the remaining rectangle output transparent black. Documented default 0, range 0 or greater. |
| show_light_dir | bool | true | — | Sapphire on-screen Light Dir widget switch (AE/Premiere only). Accepted for compatibility; it has no pixel effect in headless NinoCut and no widget is drawn. Documented default on. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| bumps | map | no | Optional bump/relief map (--effect-input bumps=<image>), used when Use Bumps Input is on. Only its straight Rec.709 luminance is used (unpremultiplied; opaque grayscale recommended) after subtracting Bumps Threshold. Sampled 1:1 at layer pixel coordinates; when omitted or when Use Bumps Input is off, bumps come from source luminance. |
| matte | matte | no | Optional coverage matte (--effect-input matte=<image>) used when Use Matte is on: effect applies where matte coverage is white and the original source elsewhere. Matte Use selects Luma (Rec.709 RGB luminance) or Alpha; Blur Matte softens with a 5-tap cross Gaussian; Invert Matte flips coverage. Sampled 1:1 in layer pixel coordinates. When omitted, coverage is 0 (source unchanged). |

## Presets

| Preset | Description |
| --- | --- |
| `default_emboss_glass` | Documented defaults: Light Dir [-0.5, 0.361], white light, Bumps Scale 1, Threshold 0, Smooth 0.1, Hilight Brightness 0.5, Hilight Size 0.5, Distort Amount 1, Warp Red 0.5, Warp Blue 1, Steps 5, Filter on, Wrap Reflect/Reflect, Normal opacity. |
| `prism_wide` | Wide prism dispersion: Warp Red 0.2, Warp Blue 2.0, Steps 9, Bumps Scale 2, Distort Amount 2, Brightness 1.05. |
| `crystal_prism` | Crystal-like inverted red dispersion: Warp Red -0.5, Warp Blue 1.5, Steps 7, Bumps Smooth 0.5 px, Bumps Scale 2.5, Distort Amount 2, bilinear Filter on. |
| `rainbow_glass` | Strong spectral spread: Warp Red 0, Warp Blue 2.5, Steps 11, Bumps Scale 2, Distort Amount 2.5, warm white light [1, 0.95, 0.9] and Hilight Brightness 0.8. |
| `gold_prism` | Warm gold light [1, 0.82, 0.5], Brightness 1.15, Warp Red 0.35, Warp Blue 1.4, Steps 5, Hilight Brightness 0.9, Hilight Size 0.35, Bumps Scale 2, Distort Amount 1.5. |
| `bumps_map_spectrum` | Uses the external bumps input as relief/lens map (--effect-input bumps=<image>): Use Bumps Input on, Bumps Smooth 2 px, Bumps Scale 2, Distort Amount 1.8, Warp Red 0.4, Warp Blue 1.6, Steps 7. Without a bumps input the bump map is flat black. |
| `matte_luma_glass` | Applies emboss and spectral lens warp through the optional matte Luma (--effect-input matte=<image>) with 2 px Blur Matte, Warp Red 0.3, Warp Blue 1.5, Steps 5, Bumps Scale 2 and Distort Amount 1.5. |
| `mono_lens_no_dispersion` | Single-warp fast path: Warp Red 1, Warp Blue 1 (equal warps trigger the no-dispersion early-out), Steps 5, Bumps Scale 2, Distort Amount 1.5, Filter on. |

## Caps, approximations and differences from Sapphire

- **Clean-room dispersion:** spectral prism behaviour is a triangular-weighted spectral average of the same RGB sample along warp factors from Warp Red to Warp Blue, not a physical wavelength simulation. A true spectral renderer would sample wavelength-specific intensities; here each output channel is a weighted average of that channel from its spectral band. Steps=3 cleanly isolates R/G/B warps.
- **Steps cap:** manifest allows documented 3..100; the shader clamps effective samples to 3..12 for the SDK 1.8.0 per-pixel fuel budget (values 13..100 render identically to 12). Default 5, presets use 5..11.
- **Early-out:** equal Warp Red/Warp Blue (within 0.0001), zero base displacement (flat bumps or Distort Amount 0) or crop-outside pixels skip the spectral loop.
- **Caps:** Warp Red/Blue -4..4, Steps 3..100 (effective 3..12), Brightness 0..10, Bumps Scale -10..10, Bumps Threshold 0..4, Bumps Smooth 0..50 px, Hilight Brightness 0..1, Hilight Size 0.1..4, Distort Amount -10..10, Blur Matte 0..50 px, Crop 0..4096 px. Wrap X/Y No/Tile/Reflect default Reflect/Reflect; Opacity Normal/All Opaque/As Premult.
- **Lighting/matte/wrap** approximations are shared with EmbossDistort (fixed 0.35 light elevation, gain 4, Blinn-Phong exponent 8/Hilight Size, manual wrap mapping with clamp bilinear at seams/borders, 5-tap cross blur).
- **Not implemented:** Mocha suite, preset UI, OCIO, host widgets, separate Warp Green (not a documented control).
- **Alpha/output:** RGBA8 premultiplied, same dimensions, clamped 0..1.

## Performance and fuel

Two named rgba32f passes plus final shader, no dynamic loop in the bump or matte kernels. Default spectral active (Steps 5): bump passes 4 + 5 reads, shader slopes 4, spectral loop 5×4 = 20 source channel reads, original 4 reads => ~37 channel reads/px without matte. Worst case effective N=12: 48 spectral reads => ~65 reads/px; mask adds at most 15 channel reads (Luma) or 5 alpha reads. No-dispersion early-out reduces to a single warped sample (4 reads). Crop outside skips all shader work. Effective sample clamp 3..12 keeps the worst-case preset inside the SDK 1.8.0 fuel budget `min(2,000,000,000, 200,000,000 + W*H*1024)`; the spectral loop count is bounded at 12 regardless of requested Steps 3..100.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_embossglass' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_embossglass' --out 'D:\fx\ninocut-fx-test\wave3\sapphire_embossglass\plugin.wasm' --no-package --json
```

License MIT. Clean-room NinoCut DSL v3 implementation; Sapphire and EmbossGlass are trademarks of Boris FX, used only to identify the documented effect.
