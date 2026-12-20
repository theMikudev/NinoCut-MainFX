# EmbossDistort

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_embossdistort` (Sapphire 2027 **EmbossDistort**, S_EmbossDistort, Embossing). Clean-room remake from public documentation and paraphrased research notes only.

Embosses the Source and simultaneously warps it using **Bumps** as both a relief map and a lens-like displacement field. **Light Dir** sets the illumination angle, **Bumps Scale/Smooth/Threshold** shape the relief, **Hilight Brightness/Size** add specular glints, and **Distort Amount** controls lens warping. Output is premultiplied RGBA8, same dimensions.

> **Clean-room note.** The documented controls/defaults are matched, but the internal height-to-normal, lighting and lens formulas are original. They are specified exactly below so output is predictable; not 1:1 with Sapphire.

## Pipeline and formulas

`W`, `H` are frame dimensions; coordinates are `x` right, `y` down.

### Pass 1 `eod_bump` — height field

- With **Use Bumps Input** on, height comes from the optional `bumps` input (straight Rec.709 luminance = supplied RGB divided by its alpha; 0 when alpha <= 0.00001). Off (default, Sapphire Bumps = None) uses straight source luminance.
- `h = max(luma - Bumps Threshold, 0)`. External bump values and source luminance are clamped 0..1 before subtraction. Missing bumps input with the switch on gives transparent black => flat height 0.

### Pass 2 `eod_smooth` — 5-tap cross smoothing

- If `Bumps Smooth <= 0.0001`, copy `h`.
- Otherwise `sigma = Bumps Smooth` pixels, centre weight 1, four cardinal neighbours at `±sigma` weight `exp(-0.5) ≈ 0.6065`, total 3.4260, divided by the weight sum.
- **Subpixel Smooth** on samples the four neighbours bilinearly at fractional `±sigma`; off rounds the offsets to whole pixels and uses nearest sampling. Raised smoothing widens/softens relief; `sigma = 0` is exact identity.

### Final shader

1. **Crop early-out.** Bounds `cl = clamp(crop_left, 0, W-1)`, `cr = max(W-1 - clamp(crop_right, 0, W-1), cl)`, and similarly `ct`, `cb`. Pixels outside `[cl, cr] x [ct, cb]` output transparent black (0,0,0,0) without further sampling.
2. **Slopes.** Four taps of the smoothed height: `hx = 0.5*(h(x+1,y) - h(x-1,y))`, `hy = 0.5*(h(x,y+1) - h(x,y-1))`. Unnormalized normal components `nx = -hx * gain`, `ny = -hy * gain`, `gain = clamp(Bumps Scale, -10, 10) * 4`; `n = normalize(nx, ny, 1)`. Negative Bumps Scale inverts relief and warp.
3. **Diffuse light.** Light vector `L = normalize(Light Dir X, Light Dir Y, 0.35)` (0.35 elevation is a clean-room constant), `shade = clamp(dot(n, L) / Lz, 0, 2)`. A flat surface has `shade = 1`. `Light Dir = [0, 0]` gives straight-on light.
4. **Specular highlight.** Blinn-Phong half vector `H = normalize(L + (0, 0, 1))`, exponent `8 / max(Hilight Size, 0.1)` (16 at the 0.5 default; larger Hilight Size gives broader highlights, smaller gives tighter glints). `spec = Hilight Brightness * pow(max(dot(n, H), 0), exponent)`; `illum = shade + spec`.
5. **Lens warp.** The unnormalized normal drives source resampling displacement `(dx, dy) = (nx, ny) * Distort Amount * 6`. Because `nx, ny` already include `gain = 4 * Bumps Scale`, this equals 24 px per unit height slope at Bumps Scale 1 / Distort Amount 1 (6 px for a typical hard edge slope ~0.25). Sample coordinates are `(x + dx, y + dy)`.
6. **Wrap and Filter.** Per-axis **Wrap X** and **Wrap Y**: `No` outputs black when the sample coordinate leaves `[0, W-1] x [0, H-1]`; `Tile` maps `q -> mod(q, size)`; `Reflect` mirrors pixel centres with period `2*(size-1)`: `m = mod(q, 2*(size-1)); mapped = m <= size-1 ? m : 2*(size-1) - m` (size 1 maps to 0). **Filter** on uses bilinear sampling (filter 1), off uses nearest (filter 0), both with clamp wrap 0 after mapping. Tile seam blending across the wrap edge is approximated by edge clamp (not true cyclic bilinear); No mode treats coordinates outside pixel-centre bounds as transparent black, and bilinear taps at the inner border clamp rather than fading.
7. **Opacity handling on the warped sample** (RGBA sampled at the warped coordinates; missing/No-outside gives zeros):
   - **Normal:** unpremultiply by warped alpha (0 if alpha <= 0.00001), emboss straight RGB, multiply result by warped alpha; output alpha = warped alpha.
   - **All Opaque:** ignore alpha, emboss stored RGB directly, output alpha 1.
   - **As Premult:** emboss stored premultiplied RGB directly, clamp RGB to warped alpha, output alpha = warped alpha.
   - Emboss straight/lit RGB = `warpedRGB * illum * Brightness * Light Color`, clamped 0..1.
8. **Matte (optional, Use Matte).** Off => coverage 1. On: coverage from `matte` input, **Matte Use** Luma (Rec.709 straight RGB luminance) or Alpha. `Blur Matte <= 0.0001` samples only the centre nearest tap; positive values use a 5-tap cross (centre weight 1, four cardinal neighbours at `±Blur Matte` pixels weight `exp(-0.5)`, bilinear filter 1). **Invert Matte** replaces coverage by `1 - m`. Final premult RGBA = `mix(original centre source pixel, warped/embossed result, m)` (RGB and alpha both mixed). Missing matte with switch on gives coverage 0 => original source unchanged.
9. **Show Light Dir** is the Sapphire on-screen widget toggle (AE/Premiere only); accepted as a no-op compatibility switch.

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
| `default_emboss_distort` | Documented defaults: Light Dir [-0.5, 0.361], white light, Brightness 1, Bumps Scale 1, Threshold 0, Smooth 0.1, Hilight Brightness 0.5, Hilight Size 0.5, Distort Amount 1, Filter on, Wrap Reflect/Reflect, Normal opacity, no crop. |
| `soft_lens` | Soft, pronounced lens warping: Bumps Smooth 4 px, Bumps Scale 2, Distort Amount 2, Brightness 1.05, bilinear Filter on. |
| `deep_liquid` | Deep liquid relief: Bumps Smooth 1.5 px, Bumps Scale 3, Distort Amount 3.5, stronger specular (Hilight Brightness 0.8, Hilight Size 0.35), Light Dir [-0.6, 0.5], Brightness 1.1. |
| `gold_specular` | Warm gold key light [1, 0.8, 0.45], Brightness 1.2, pronounced specular (Hilight Brightness 0.9, Hilight Size 0.3), Bumps Scale 2 and Distort Amount 1.5. |
| `crystal_sharp` | Crisp low-smoothing distortion: Bumps Smooth 0, Subpixel Smooth off, Bumps Scale 2.5, Distort Amount 2, Filter off (nearest sampling) and Tile wrapping on both axes. |
| `bumps_map_refract` | Uses the external bumps input as relief/lens map (--effect-input bumps=<image>): Use Bumps Input on, Bumps Smooth 2 px, Bumps Scale 2, Distort Amount 1.8. Without a bumps input the bump map is flat black. |
| `matte_luma_lens` | Applies the emboss and lens warp through the optional matte Luma (--effect-input matte=<image>) with 2 px Blur Matte, Bumps Scale 2 and Distort Amount 1.5. |
| `premult_crop` | As Premult opacity handling with 8 px crop on every edge (transparent border), Bumps Scale 1.5 and Distort Amount 1.2. |

## Caps, approximations and differences from Sapphire

- **Clean-room formulas:** 5-tap cross Gaussian bump smoothing, central-difference slopes with relief gain 4, fixed 0.35 light elevation, Blinn-Phong exponent `8/Hilight Size`, and 24 px/unit-slope lens displacement are original choices. The doc summary says raising Bumps Smooth makes bumps more pronounced while the control table says it blurs/softens the bumps before use; this plugin follows the control table (blur/soften/widen).
- **Wrap mapping** is pixel-centre based and implemented manually for independent X/Y modes. Tile cyclic filtering at the seam and No border bilinear fading are approximated as described above (built-in wrap 0 is used after mapping).
- **Lighting shading** is clamped to 0..2 before adding specular; final RGB is clamped 0..1 in RGBA8. Brightness default 1, Hilight Brightness 0.5, Hilight Size 0.5.
- **Caps:** Brightness 0..10, Bumps Scale -10..10, Bumps Threshold 0..4, Bumps Smooth 0..50 px, Hilight Brightness 0..1, Hilight Size 0.1..4, Distort Amount -10..10, Blur Matte 0..50 px, Crop 0..4096 px. Wrap X/Y options No, Tile, Reflect (default Reflect/Reflect). Opacity Normal/All Opaque/As Premult.
- **Not implemented:** Mocha suite, preset UI, OCIO colour management, motion blur and the drawn Light Dir widget. Crop replaces the Sapphire Crop Input parameters' rectangular region; outside is transparent black.
- **Alpha/output:** RGBA8 premultiplied, same dimensions, clamped 0..1. Normal follows the warped alpha; matte mixes original and result; crop outside is transparent.

## Performance and fuel

Two named rgba32f passes plus final shader, closed-form fixed taps, no dynamic loops. Default (Bumps Smooth 0.1, no matte): Pass 1 reads 4 source channels (alpha + RGB) or bumps input; Pass 2 reads 5 height taps (centre + four neighbours); shader reads 4 smoothed-height slope taps, 4 warped source channels, and 4 original source channels for matte mixing (crop outside skips all shader taps). Optional matte adds 5 taps (5 alpha reads or 15 Luma channel reads). Total ~22–37 channel reads/pixel, well below the SDK 1.8.0 fuel budget `min(2,000,000,000, 200,000,000 + W*H*1024)`; no preset or extreme parameter changes the tap count (Bumps Smooth 0 copies only 1 tap).

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_embossdistort' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_embossdistort' --out 'D:\fx\ninocut-fx-test\wave3\sapphire_embossdistort\plugin.wasm' --no-package --json
```

License MIT. Clean-room NinoCut DSL v3 implementation; Sapphire and EmbossDistort are trademarks of Boris FX, used only to identify the documented effect.
