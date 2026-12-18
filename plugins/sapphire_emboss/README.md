# Emboss

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_emboss` (catalog `fx-sapphire-emboss`, vendor Boris FX Sapphire 2027, category Embossing, plugin id S_Emboss). Clean-room remake implemented only from public documentation and paraphrased research notes (borisfx.com Sapphire AE documentation for Emboss, general info and summary index; documentation revision dated 9 November 2026). No Boris FX source code, binaries, presets or assets were copied or used.

## Behavior
Embosses the source clip using the brightness of the Bumps input as a relief map, shaded by a directional light. The effect-specific documented controls are Light Dir, Brightness, Light Color, Bumps Scale, Bumps Threshold, Bumps Smooth, Subpixel Smooth, Blur Matte, Invert Matte, Matte Use, Opacity and the four Crop Input parameters. The shared host-UI controls (Load/Save Preset, Mocha mask suite, Show Light Dir on-screen widget) are not implemented because they are host application features; see the notes below.

## Research basis and clean-room choices
The official documentation describes the controls, defaults and modes, but not the internal lighting formulas. The following math is exact for this plugin and chosen clean-room (approximations of the original, not pixel-identical):

1. **Bump height** (`emb_bump_prep` pass). With **Use Bumps Input** off (Sapphire Bumps = None) the bump map is the source's own straight Rec.709 luminance; with **Use Bumps Input** on it is the straight Rec.709 luminance of the `bumps` image (`0.2126 R + 0.7152 G + 0.0722 B`). **Bumps Threshold** is subtracted and the result is floored at zero: `h = max(luma - bumps_threshold, 0)`.
2. **Bumps Smooth** (`emb_smooth_h` and `emb_smooth_v` passes). If `bumps_smooth` is positive, `h` is blurred with a separable 5-tap Gaussian with sigma = `bumps_smooth` pixels: positions `k*sigma` and weights `exp(-0.5*k^2)` for `k = -2..2`, normalized, clamped edges. **Subpixel Smooth** on samples those positions with bilinear filtering; off rounds each offset to an integer pixel and uses nearest sampling (so very small sigma values then snap to the center tap). At 0 the passes copy `h` unchanged.
3. **Slope and normal** (final shader). Central differences of the smoothed height `h`:
   `bx = 0.5 * (h(x+1,y) - h(x-1,y))`, `by = 0.5 * (h(x,y+1) - h(x,y-1))`, `nx = -bx * bumps_scale * 4.0`, `ny = -by * bumps_scale * 4.0`, `n = normalize(nx, ny, 1)` in image coordinates (x right, y down). The constant relief gain 4.0 is a clean-room choice so the default Bumps Scale of 1 gives visible relief from 0..1 luminance maps; negative Bumps Scale inverts bumps into dents.
4. **Light and shading**. Light vector `L = normalize(light_dir.x, light_dir.y, 0.35)`; the constant 0.35 elevation is a clean-room choice. `shade = clamp(dot(n, L) / Lz, 0, 2)`, where `Lz` is the z component of L. A flat surface therefore has `dot(n, L) = Lz` and `shade = 1` (source unchanged), light-facing slopes brighten up to 2x and away-facing slopes darken toward 0. Light Dir X positive means light from the right, Y positive from below (image coordinates); [0, 0] still yields a valid straight-on light.
5. **Color and brightness**. `out_rgb = clamp(straight_source_rgb * shade * brightness * light_color, 0, 1)`, per channel. Light Color defaults to white, Brightness to 1.
6. **Matte** (when Use Matte is on). Coverage `m` is Rec.709 luminance of the matte RGB (Matte Use = Luma) or the matte alpha (Matte Use = Alpha). If **Blur Matte** is positive, a 5-tap cross Gaussian with sigma `blur_matte` is evaluated at the pixel and offsets (±sigma, 0), (0, ±sigma) with weights 1 and exp(-0.5). **Invert Matte** replaces `m` by `1 - m`. Output is `mix(source_premult_rgba, embossed_premult_rgba, clamp(m))`.
7. **Opacity modes**. **Normal** (default): unpremultiply source RGB, light it, clamp, re-premultiply by source alpha. **All Opaque**: assume an opaque plate, light the stored RGB directly and output alpha 1 (with matte, alpha mixes from source alpha toward 1). **As Premult**: light the stored premultiplied RGB directly, keep source alpha and clamp lit RGB to alpha so the output stays valid premultiplied RGBA.
8. **Crop**. Pixels outside `[crop_left, width-1-crop_right] x [crop_top, height-1-crop_bottom]` are output as transparent black; inside the rectangle processing is unchanged. (The shared Sapphire Wrap modes are not part of the documented Emboss control list, so cropped borders are always transparent, equivalent to Wrap = No.)

### NinoCut-only switches and omitted shared controls
- `use_bumps_input` (default false) and `use_matte` (default false) exist because the host samples omitted optional inputs as transparent black, which is indistinguishable from a black image. Leave them off for the Sapphire defaults (bumps from source, no matte) or turn them on together with `--effect-input bumps=<png>` / `--effect-input matte=<png>`.
- Not implemented (host/UI features, no image-processing effect here): Load/Save Preset buttons, Mocha Project and the Mocha mask controls (Blur/Opacity/Invert/Resize/Shift/Dilate Mocha, Combine Masks), and the Show Light Dir on-screen widget. No Mocha input exists in this plugin.
- Documented ranges of "any" or "0 or greater" are clamped by the manifest for slider/validation safety: Brightness 0..10, Bumps Scale -10..10, Bumps Threshold 0..4, Bumps Smooth 0..50, Blur Matte 0..50, Crop 0..4096 px.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| light_dir | vec2 | [-0.5,0.361] | normalized vec2 (0..1 = layer) | Light direction vector (X right, Y down in image coordinates). The shader normalizes (X, Y, 0.35 elevation) to get the light vector; default [-0.5, 0.361] is the documented Sapphire default. |
| brightness | float | 1 | 0..10 (x) | Scales the brightness of the embossed result. Documented default 1, range 0 or greater (capped at 10). |
| light_color | color | "#ffffff" | color | Color of the light source that creates the embossed result. Documented default rgb [1 1 1]. |
| bumps_scale | float | 1 | -10..10 (x) | Scales the amplitude of the bump map (slope gain = bumps_scale * 4.0). Documented default 1, range any (capped at -10..10). |
| bumps_threshold | float | 0 | 0..4 | Subtracted from the Bumps luminance before use; values below the threshold are flattened to zero height. Documented default 0, range 0 or greater (capped at 4). |
| bumps_smooth | float | 0 | 0..50 (px) | If positive, Gaussian blur sigma in pixels applied to the Bumps luminance before lighting (5-tap separable blur). Documented default 0, range 0 or greater (capped at 50). |
| subpixel_smooth | bool | true | bool | If enabled, Bumps Smooth samples at subpixel positions with bilinear filtering; if disabled, blur taps snap to integer pixel offsets. No effect unless Bumps Smooth is positive. Documented default on. |
| use_bumps_input | bool | false | bool | NinoCut switch: off (default) derives the bump map from source luminance (Sapphire Bumps = None); on uses the optional bumps input (--effect-input bumps=<image>). Missing optional inputs sample as transparent black, so a switch is required. |
| use_matte | bool | false | bool | NinoCut switch: on applies the emboss only where the optional matte input (--effect-input matte=<image>) is white, mixing with the original elsewhere. Missing optional inputs sample as 0, so a switch is required. |
| matte_use | enum | "Luma" | Luma, Alpha | How the Matte input channels form the monochrome matte: Luma = Rec.709 luminance of RGB, Alpha = alpha channel only. Documented default Luma. |
| blur_matte | float | 0 | 0..50 (px) | Blurs the Matte input by this Gaussian sigma (5-tap cross blur) before use. Documented default 0, range 0 or greater (capped at 50). No effect unless Use Matte is on. |
| invert_matte | bool | false | bool | Inverts the matte so the emboss is applied where the matte is black. Documented default off. No effect unless Use Matte is on. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity/transparency handling. Normal: unpremultiply, emboss straight RGB, re-premultiply by source alpha. All Opaque: assume opaque input, light stored RGB directly and output alpha 1. As Premult: light stored premultiplied RGB directly and keep source alpha (result clamped to alpha). Documented default Normal. |
| crop_top | float | 0 | 0..4096 (px) | Number of top rows excluded from processing; pixels outside the remaining rectangle output transparent black. Documented default 0, range 0 or greater. |
| crop_bottom | float | 0 | 0..4096 (px) | Number of bottom rows excluded from processing; pixels outside the remaining rectangle output transparent black. Documented default 0, range 0 or greater. |
| crop_left | float | 0 | 0..4096 (px) | Number of left columns excluded from processing; pixels outside the remaining rectangle output transparent black. Documented default 0, range 0 or greater. |
| crop_right | float | 0 | 0..4096 (px) | Number of right columns excluded from processing; pixels outside the remaining rectangle output transparent black. Documented default 0, range 0 or greater. |

## Inputs
| Name | Role | Required | Used when | Description |
| --- | --- | --- | --- | --- |
| bumps | map | no | `use_bumps_input` = true | Bump/relief map; only its Rec.709 luminance is used. Omitted with the switch off: bumps come from source luminance. |
| matte | matte | no | `use_matte` = true | Coverage matte (Luma or Alpha). Omitted with the switch off: coverage is 1. |

Both inputs are expected at layer dimensions and are sampled 1:1 in layer pixel coordinates. Supply them with `--effect-input bumps=<path>` and `--effect-input matte=<path>`.

## Alpha
Input and output are premultiplied RGBA8. In Normal mode straight RGB is recovered as `rgb / alpha` (0 when alpha is 0), embossed, clamped and re-premultiplied; alpha is unchanged unless matte or All Opaque mode changes it. All Opaque writes alpha 1; As Premult keeps source alpha and clamps lit RGB to alpha. Outside the crop rectangle the output is (0, 0, 0, 0).

## Performance and limits
- 4 passes total (3 named rgba32f buffer passes + final shader), closed-form bounded loops only.
- Texture taps per pixel: default (`bumps_smooth` = 0, no matte) about 13 (bump prep 4, two copy taps, 4 gradient taps, 3 source taps); with smoothing on about 21; matte Luma adds up to 3 taps, Blur Matte adds up to 15 more in that branch. No dynamic loop counts, so fuel use is far below the 200M/frame budget even at 64x64.
- The 5-tap smoothing kernel is a fixed approximation of a Gaussian; very large Bumps Smooth values relative to the image size behave like a heavily blurred height map. Crop bounds are not rasterized or resampled.
- Deterministic, non-temporal, output rgba8, same dimensions.

## Presets
- `default_relief` - documented defaults (source luminance bumps, light dir [-0.5, 0.361], white light, brightness 1, bumps scale 1).
- `smooth_bumps` - 3 px Bumps Smooth with subpixel sampling, bumps scale 1.5, brightness 1.05.
- `deep_emboss` - bumps scale 3, threshold 0.15, brightness 1.15, light dir [-0.6, 0.5].
- `warm_gold_light` - gold light #ffd27f, brightness 1.25, 1.5 px smoothing, bumps scale 2.
- `cool_side_light` - cool light #bfd8ff from [0.8, -0.6], bumps scale 2.5, brightness 0.95.
- `bumps_map_relief` - uses the `bumps` input (--effect-input bumps=...), 2 px smoothing, bumps scale 2, brightness 1.1.
- `matte_luma_soft` - uses the `matte` input Luma with 2 px Blur Matte (--effect-input matte=...), bumps scale 1.5.
- `matte_alpha_inverted` - uses the `matte` input Alpha, inverted, 1 px bump smoothing, bumps scale 1.5.
- `premult_opacity` - As Premult opacity mode, bumps scale 2, brightness 1.1.
- `opaque_fast` - All Opaque opacity mode, bumps scale 1.5, brightness 1.05.
- `cropped_center` - 8 px crop on every edge, bumps scale 2.
- `smooth_intense_gold` - 6 px smoothing with Subpixel Smooth off, bumps scale 4, threshold 0.05, light dir [-0.4, 0.6], gold light #ffcc88, brightness 1.2.

## Build
`Build.exe --dir plugins\sapphire_emboss --check --json` then `Build.exe --dir plugins\sapphire_emboss --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public research documentation.
