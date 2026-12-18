# Mosaic

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_mosaic` (catalog `fx-sapphire-mosaic`).

Clean-room remake of the documented controls and behavior of **Boris FX Sapphire 2027 S_Mosaic** (Sapphire Stylize / Other Stylize category), built only from public documentation (Boris FX Sapphire 2027 Mosaic page, summary index and shared technical notes). No vendor source code, internal shaders or factory presets were copied. Boris FX does not document the internal block-sampling rule, frequency reference, falloff kernels or crop units, so those parts are explicit clean-room NinoCut definitions listed below.

## Documented behavior

- Mosaic creates a pixelated version of the source clip. **Pixel Frequency** and **Pixel Rel Height** control the size and shape of the blocks; increasing **Smooth Colors** blurs the source before pixelating so the colors of nearby pixel blocks become more consistent and less flickery over time.
- Inputs: **Source** (the clip to be processed) and optional **Matte**. When a matte is provided the effect is applied only where the matte specifies; gray matte values mix the pixel blocks with the original source so the blocks fade but remain whole. **Blur Matte**, **Invert Matte** and **Matte Use** (Luma / Alpha) adjust the matte.
- Sapphire documents Mosaic alpha as processed like another color channel. **Opacity** selects All Opaque, Normal (straight) or As Premult processing.
- The Sapphire preset browser and Mocha mask/tracking controls are host UI features and are not reproduced. The optional Matte input replaces the Mocha mask, and the NinoCut-specific `use_matte` switch activates it.

## Clean-room algorithm (explicit NinoCut definition)

All processing is closed-form per pixel with a fixed number of bilinear taps (no unbounded loops).

1. **Opacity normalization.** Input is premultiplied RGBA.
   - **Normal** (default): convert each source tap to straight channels `rgb' = clamp(rgb / a, 0, 1)`, alpha channel `a`. RGB and alpha are then processed identically. Final output is re-premultiplied: `outRGB = straightRGB * outA`, `outA = clamp(outA, 0, 1)`.
   - **As Premult**: use the supplied premultiplied RGBA values directly for all four channels (alpha is pixelated/blurred like RGB) and write premultiplied RGBA.
   - **All Opaque**: ignore input alpha, treat channels as `(r, g, b, 1)`, and force output alpha to 1 (exposed crop borders become black).
2. **Crop input parameters (pixels).** Crop rectangle: `x0 = clamp(crop_left, 0, width-1)`, `x1 = max(width-1 - clamp(crop_right, 0, width-1), x0)`, `y0 = clamp(crop_top, 0, height-1)`, `y1 = max(height-1 - clamp(crop_bottom, 0, height-1), y0)`; spans `cw = max(x1 - x0, 0.0001)`, `ch = max(y1 - y0, 0.0001)`. Every source tap coordinate `q` is first clamped to the source frame `[0, fmax]`. For **No**, the tap is transparent (0) when that clamped coordinate lies outside the crop rectangle `[lo, lo + span]`, otherwise it maps to `clamp(q, lo, lo + span)` (so with zero crop the normal frame-edge clamp applies). **Tile** maps `lo + mod(q - lo, span + 1)` (period = inclusive pixel span). **Reflect** maps `lo + abs(mod(q - lo + span, 2*span) - span)`. Crop affects the Source input (including the original-source mix); Matte is sampled in layer space without crop.
3. **Smooth Colors (pre-blur).** Two separable passes (`sm_h` then `sm_v`, rgba32f) convolve the normalized RGBA channels with a 5-tap Gaussian: offsets `k * sigma` for `k = -2..2`, weights `exp(-0.5 k^2)` normalized by their sum, with `sigma = smooth_colors` pixels. Sigma below 0.001 bypasses the blur (identity).
4. **Pixelation.** `f = max(pixel_frequency, 1)`; block width `bw = max(width / f, 0.0001)` px (Pixel Frequency = block columns across the frame width); block height `bh = max(bw * max(pixel_rel_height, 0.01), 0.0001)` px. With shift `(sx, sy) = pixel_shift` in pixels: cell indices `ix = floor((x - sx) / bw)`, `iy = floor((y - sy) / bh)`; block center `(cx, cy) = ((ix + 0.5) * bw + sx, (iy + 0.5) * bh + sy)`. Every pixel in the block is replaced by one bilinear sample of the (optionally smoothed, crop-mapped) normalized RGBA at `(cx, cy)`, clamped at frame edges. Alpha is pixelated the same way.
5. **Matte.** If `use_matte` is off, matte weight `m = 1`. If on, the monochrome matte is evaluated at the block center `(cx, cy)`, so each block gets a single weight and fades as a whole block. Base matte value: **Luma** `clamp(0.2126 r + 0.7152 g + 0.0722 b, 0, 1)` on the supplied matte channels (premultiplied RGBA; an opaque gray matte gives the same value); **Alpha** `clamp(a, 0, 1)`. **Blur Matte** uses a 3x3 separable Gaussian: offsets `(i * sm, j * sm)` for `i, j in -1..1`, weights `exp(-0.5 (i^2 + j^2))` normalized, `sm = blur_matte` pixels (bypassed below 0.001). **Invert Matte** replaces `m` by `1 - m`.
6. **Mixing.** `k = clamp(mix_with_source, 0, 1)`; combined weight `w = m * (1 - k)`. Each normalized channel becomes `mix(original_pixel, block_color, w)`, where `original_pixel` is the unblurred source sampled at `(x, y)` through the crop mapping. Mix With Source 0 keeps the full mosaic/matte result; 1 returns the original source.
7. **Opacity output.** Normal premultiplies (`rgb * a`); As Premult writes the channels directly; All Opaque writes alpha 1. Output is clamped RGBA8, same dimensions.

### Caps and approximations vs. Sapphire 2027

- Documented ranges are open-ended ("1 or greater", "0 or greater"); NinoCut caps `pixel_frequency` at 4096, `pixel_rel_height` at 64, `smooth_colors` and `blur_matte` at 256 px, and crops at 4096 px. `pixel_shift` is unbounded.
- Clean-room choices where Boris FX publishes no formula: Pixel Frequency as block columns across the frame width; block color sampled at the block center; Smooth Colors as Gaussian sigma in source pixels with 5-tap separable passes; Blur Matte as a 3x3 separable Gaussian sigma; crop amounts in pixels with No/Tile/Reflect wrap axes; matte evaluated at block centers so blocks fade whole; Luma on the supplied channels.
- `use_matte` (default false) is a NinoCut-only switch: an unsupplied optional Matte input samples as 0, so the matte must be activated explicitly when `--effect-input matte=<image>` is passed.
- Not replicated: Mocha mask/tracking UI, Preset Browser, host motion blur, multi-GPU/OCIO framework.
- Fuel: fixed taps only. Smooth Colors uses 5 bilinear taps per pixel per pass in 2 passes when sigma > 0 (1 tap copy when 0). The final shader uses 1 bilinear block sample + 1 bilinear original sample + 1 matte tap (3 channel taps for Luma) or 9 matte taps (27 channel taps for Luma) when Blur Matte is active.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| pixel_frequency | float | 40 | 1..4096 (blocks across width) | Frequency of the pixel blocks: number of block columns across the frame width (block width = width / pixel_frequency). Increase for more numerous, smaller pixels. Sapphire default 40, range 1 or greater; NinoCut caps at 4096. |
| pixel_rel_height | float | 1 | 0.01..64 (x) | Relative height of the pixel blocks (block height = block width * pixel_rel_height). Increase for taller blocks, decrease for wider ones. Sapphire default 1, range 0.01 or greater; NinoCut caps at 64. |
| pixel_shift | vec2 | [0,0] | any finite vec2 (source pixels) | Translation of the pixel pattern in source pixels (x right, y down). Sapphire default [0, 0], range any. |
| smooth_colors | float | 0 | 0..256 (pixels (Gaussian sigma)) | Blurs the source before pixelating (separable 5-tap Gaussian, sigma = smooth_colors pixels). Increase to make neighboring block colors more consistent and less flickery over time. Sapphire default 0, range 0 or greater; NinoCut caps at 256. |
| mix_with_source | float | 0 | 0..1 (x) | Interpolates between the mosaic result (0) and the original unblurred source (1). Sapphire default 0, range 0 to 1. |
| use_matte | bool | false | bool | NinoCut-specific activation switch for the optional Matte input (default off). Turn on when a matte image is supplied with --effect-input matte=<image>; an unsupplied optional matte samples as 0 in NinoCut, which would otherwise conceal the effect everywhere. |
| blur_matte | float | 0 | 0..256 (pixels (Gaussian sigma)) | Blurs the Matte input before use (3x3 separable Gaussian sampled at the block center). No effect unless Use Matte is on. Sapphire default 0, range 0 or greater; NinoCut caps at 256. |
| invert_matte | bool | false | bool | Inverts the monochrome matte so the effect is applied where the matte is black. No effect unless Use Matte is on. |
| matte_use | enum | "Luma" | Luma, Alpha | How Matte input channels form the monochrome matte: Luma uses luminance of the RGB channels (0.2126 R + 0.7152 G + 0.0722 B on the supplied channels), Alpha uses only the alpha channel. Sapphire default Luma. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity handling. All Opaque: ignore input alpha, process as opaque, output alpha 1. Normal: process straight (unpremultiplied) RGBA and premultiply output. As Premult: process the supplied premultiplied RGBA directly and output premultiplied. Sapphire default Normal. |
| crop_top | float | 0 | 0..4096 (pixels) | Pixels removed from the top of the source before processing. Sapphire default 0, range 0 or greater; NinoCut caps at 4096. |
| crop_bottom | float | 0 | 0..4096 (pixels) | Pixels removed from the bottom of the source before processing. Sapphire default 0, range 0 or greater; NinoCut caps at 4096. |
| crop_left | float | 0 | 0..4096 (pixels) | Pixels removed from the left of the source before processing. Sapphire default 0, range 0 or greater; NinoCut caps at 4096. |
| crop_right | float | 0 | 0..4096 (pixels) | Pixels removed from the right of the source before processing. Sapphire default 0, range 0 or greater; NinoCut caps at 4096. |
| wrap_x | enum | "No" | No, Tile, Reflect | Horizontal wrap of the cropped source on exposed borders: No leaves them transparent (alpha 0), Tile repeats the cropped span, Reflect mirrors it. Sapphire default No. |
| wrap_y | enum | "No" | No, Tile, Reflect | Vertical wrap of the cropped source on exposed borders: No leaves them transparent (alpha 0), Tile repeats the cropped span, Reflect mirrors it. Sapphire default No. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Premultiplied RGBA8 source clip. |
| matte | matte | no | Optional matte; activate with `use_matte=true` and supply `--effect-input matte=<path>`. White = full pixelation, black = original source, gray = per-block fade. Missing input samples as 0. |

## Presets

| Preset | Description |
| --- | --- |
| classic | Classic square mosaic blocks (4 px blocks at 64 px width). |
| wide_tiles | Wide, flat blocks (rel height 0.5). |
| tall_bricks | Tall brick-like blocks (rel height 2). |
| soft_blocks | Pre-blurred source before pixelation for calmer, less flickery blocks. |
| shifted_bricks | Offset rectangular block pattern. |
| half_mix | Finer blocks, light pre-blur and partial blend back toward the original source. |
| crop_tile | Crops the source borders and tiles/reflects the remaining region around the pixelation. |

## Alpha notes

- Normal mode unpremultiplies, processes RGB and alpha identically (alpha is blurred and pixelated like a color channel), mixes with the original alpha and re-premultiplies at output, so the result is always valid premultiplied RGBA.
- As Premult mode treats the input as already premultiplied and outputs premultiplied values; All Opaque outputs alpha 1.
- With Wrap = No and a non-zero crop, pixels outside the crop rectangle sample as transparent (alpha 0).

## Build

`Build.exe --dir plugins\sapphire_mosaic --check --json` then `Build.exe --dir plugins\sapphire_mosaic --json`.

License MIT. Clean-room NinoCut DSL v3 implementation; no third-party assets.
