# EdgeDetect

NinoCut MainFX clean-room remake of Boris FX Sapphire 2027 **EdgeDetect** (catalog `fx-sapphire-edgedetect`, Sapphire S_EdgeDetect, Edge Effects; plugin id `com.themikudev.mainfx.sapphire_edgedetect`).

Detects edges in the source clip. Raising **Edge Smooth** makes edges thicker and smoother; **Mode** picks full color edges (RGB Edges), chroma-only edges that ignore luminance changes (Chroma Edges), or monochrome luminance edges (Mono Edges).

> **Clean-room note.** Public documentation lists the controls, defaults and qualitative behavior but not the internal algorithm. Everything below (Gaussian pre-smoothing, 3x3 Sobel gradients, chroma projection, gradient normalization, mask blur mapping, opacity math) is an original clean-room choice documented so results are predictable.

## Pipeline and formulas

Input is NinoCut's premultiplied RGBA8 source with alpha `a` in 0..1; `W` and `H` are the frame dimensions; `s = min(W, H)`.

### 1. Weighted source field

Per sample, straight color depends on **Opacity**:

- **Normal:** `C = RGB / a` when `a > 0.00001`, else `(0,0,0)`. (Sapphire's Normal assumes straight input; NinoCut input is premultiplied, so it is unpremultiplied first.)
- **All Opaque:** `C = RGB` (alpha ignored; opaque mode).
- **As Premult:** `C = RGB` (treated as already premultiplied).

Channel weights are applied: `F = (Wr * Cr, Wg * Cg, Wb * Cb)` with `Wr, Wg, Wb` = Weight Red/Green/Blue (default 1).

### 2. Smoothing (passes ed_h, ed_v)

- Edge sigma: `sigma_e = Edge Smooth * s`. With **Subpixel Smooth** on, the fractional sigma is used directly; off, `sigma_e = round(sigma_e)` (whole-pixel snapping; this is the clean-room interpretation of "smoothing by subpixel amounts").
- 5-tap Gaussian weights `G(k) = exp(-k^2 / 2)` for `k = -2..2` (normalized sum `S = 2.4837`), applied horizontally at offsets `k * sigma_e` (pass `ed_h`) then vertically at offsets `k * sigma_e` (pass `ed_v`), bilinear sampling with clamped edges. At `sigma_e = 0` the taps collapse to the pixel itself and the blur is an identity.
- At 64x64 the documented default 0.0224 gives `sigma_e = 1.4336 px`; at 1920x1080 it gives 24.19 px.

### 3. Edge gradients and modes

3x3 Sobel kernels (divided by 8) on the smoothed field give per-channel gradients `(gx_c, gy_c)`. Let `comp = max(1, sqrt(2*pi) * sigma_e)` be the gradient normalization: a unit step edge blurred at scale `sigma_e` peaks near `0.4 / sigma_e`, so multiplying by `sqrt(2*pi) * sigma_e` keeps edge brightness roughly constant while **Edge Smooth** widens edges. At `sigma_e = 0` (no blur) `comp = 1` and a hard step peaks around 0.5 before Brightness.

Let `Y = 0.2126 F_r + 0.7152 F_g + 0.0722 F_b` (Rec.709 luma of the weighted field) and `gx_Y, gy_Y` its gradients.

| Mode | Output straight color `(e_r, e_g, e_b)` |
| --- | --- |
| RGB Edges | `e_c = comp * hypot(gx_c, gy_c)` for c = R,G,B (full color edges) |
| Mono Edges | `e_r = e_g = e_b = comp * hypot(gx_Y, gy_Y)` (monochrome) |
| Chroma Edges | `C_c = F_c - Y`; `e_c = comp * hypot(gx_c - gx_Y, gy_c - gy_Y)` (luminance edges cancel: gray input yields zero) |

### 4. Appearance

`lum = 0.2126 e_r + 0.7152 e_g + 0.0722 e_b`

1. **Saturation** `sat`: `e' = lum + (e - lum) * sat` (0 = monochrome, 1 = unchanged, >1 boosts color, negative inverts chroma).
2. **Brightness** `b`: `e'' = e' * b`.
3. **Threshold** `t`: `e''' = clamp(e'' - t, 0, 1)`.

### 5. Opacity output and alpha

Let `a` be the source alpha (clamped 0..1) and `P` the original premultiplied source pixel.

| Opacity | Result RGB | Output alpha |
| --- | --- | --- |
| Normal | `e''' * a` (premultiplied straight edge color) | `a` |
| All Opaque | `e'''` | `1` |
| As Premult | `min(e''', a)` (edges detected on premultiplied RGB, kept valid premultiplied) | `a` |

The shared Sapphire technical notes list EdgeDetect under effects whose alpha is copied unchanged from the first input; that holds for Normal and As Premult. All Opaque follows Sapphire's documented Opacity behavior ("ignores input alpha, treats the input as fully opaque and sets output alpha to 1").

### 6. Mask

Sapphire's Mask input (default **None**) interpolates between the result and the Source clip: white areas use the effect result, black areas use the Source clip.

- **NinoCut port switch `use_mask` (default off):** omitted optional NinoCut image inputs sample as black, which cannot be distinguished from a real black mask. With `use_mask` off the mask input is ignored and the effect covers the full frame (Sapphire Mask = None). Turn `use_mask` on and pass `--effect-input mask=<image>` to enable the matte. This switch is a NinoCut extension, not a Sapphire control.
- **Mask Use**: Luma = `0.2126*m_r + 0.7152*m_g + 0.0722*m_b` of the stored mask RGB; Alpha = mask alpha.
- **Blur Mask**: Gaussian sigma `sigma_m = Blur Mask * s` pixels, the same 5-tap separable Gaussian as Edge Smooth, applied to the monochrome mask (horizontal in `ed_h` alpha, vertical in `ed_v` alpha). `Blur Mask = 0` is an identity.
- **Invert Mask**: `m = 1 - b` after blurring when on, otherwise `m = b`.
- Final mask weight `m` in 0..1: `outRGB = mix(sourceRGB, resultRGB, m)`, output alpha from the Opacity table (mask does not alter alpha).

## Defaults and parameters

`edge_smooth` default 0.0224, `brightness` 1, `saturation` 1, `threshold` 0, `weight_red/green/blue` 1, `opacity` Normal, `mask_use` Luma, `blur_mask` 0.05, `invert_mask` off, `subpixel_smooth` on, `mode` RGB Edges (all documented Sapphire defaults). `use_mask` defaults off (NinoCut extension).

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| mode | enum | "RGB Edges" | RGB Edges, Chroma Edges, Mono Edges | RGB Edges: full color edges (per-channel gradient magnitude). Chroma Edges: luminance edges are ignored and only edges in the source chrominance are found. Mono Edges: luminance edges only, monochrome result. |
| edge_smooth | float | 0.0224 | 0..4 (x short side) | Increase for thicker and smoother edges. Gaussian sigma = Edge Smooth * min(width, height) pixels (default 0.0224 -> 1.43 px at 64x64, 24.2 px at 1080p). Sapphire documented default 0.0224; max 4 is a NinoCut practical cap. |
| subpixel_smooth | bool | true | bool | On: Edge Smooth is used as a fractional sigma with bilinear taps for smooth animation. Off: sigma is rounded to whole pixels. |
| brightness | float | 1 | 0..10 (x) | Scales the brightness of the result. Applied after Saturation and before Threshold. Max 10 is a NinoCut cap. |
| saturation | float | 1 | -2..10 (x) | Scales the color saturation of the result around Rec.709 luminance. 1 = unchanged, 0 = monochrome, above 1 = more intense colors, negative = complementary chroma. |
| threshold | float | 0 | 0..4 (x) | Subtracts this value from the result to remove unwanted noise from minor edges; negative results clamp to 0. Max 4 is a NinoCut cap. |
| weight_red | float | 1 | 0..10 (x) | Scales the red source channel (and therefore its edges) before smoothing and edge detection. 0 removes the red contribution. Max 10 is a NinoCut cap. |
| weight_green | float | 1 | 0..10 (x) | Scales the green source channel before smoothing and edge detection. 0 removes the green contribution. Max 10 is a NinoCut cap. |
| weight_blue | float | 1 | 0..10 (x) | Scales the blue source channel before smoothing and edge detection. 0 removes the blue contribution. Max 10 is a NinoCut cap. |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Normal: unpremultiply input RGB by alpha, detect edges on straight color, output premultiplied by source alpha. All Opaque: ignore alpha, process RGB as opaque, output alpha = 1. As Premult: detect edges on premultiplied RGB (no unpremultiply) and output premultiplied edges clamped to alpha. |
| mask_use | enum | "Luma" | Luma, Alpha | How the Mask input is made monochrome (only used when use_mask is on). Luma: Rec.709 luminance of the mask RGB channels. Alpha: only the mask alpha channel. |
| blur_mask | float | 0.05 | 0..4 (x short side) | Blurs the Mask input by Gaussian sigma = Blur Mask * min(width, height) pixels before use. No effect unless use_mask is on and a Mask input is supplied. Sapphire documented default 0.05; max 4 is a NinoCut cap. |
| invert_mask | bool | false | bool | If on, inverts the blurred Mask input so the effect is applied where the mask is black instead of white. No effect unless use_mask is on. |
| use_mask | bool | false | bool | NinoCut port switch for Sapphire Mask = None: off (default) ignores the optional mask input and applies the effect to the whole frame; on enables the optional mask matte (white = effect result, black = source clip). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| mask | matte | no | Optional matte for masked application; white = effect result, black = source clip. Used only when `use_mask` is on (otherwise ignored). Pass with `--effect-input mask=<image>`. If `use_mask` is on without a mask supplied, the mask samples as black (source output, unless Invert Mask is on). |

## Presets

| Preset | Description |
| --- | --- |
| `rgb_edges` | Documented defaults: RGB Edges, Edge Smooth 0.0224, Subpixel Smooth on, Brightness/Saturation 1, Threshold 0, unit weights, Normal opacity, no mask. |
| `mono_thick` | Mono Edges, Edge Smooth 0.045, Brightness 1.3, Threshold 0.04. |
| `chroma_pop` | Chroma Edges, Edge Smooth 0.03, Brightness 1.5, Saturation 2. |
| `crisp_mono` | Mono Edges, Edge Smooth 0.008, Subpixel Smooth off (sigma snaps to 0), Brightness 1.8, Saturation 0, Threshold 0.04. |
| `warm_channel_edges` | RGB Edges, Edge Smooth 0.04, Brightness 1.4, Saturation 1.25, Threshold 0.01, Weight Red 2.0 / Green 0.8 / Blue 0.3. |
| `premult_edges` | RGB Edges with Opacity As Premult, Edge Smooth 0.0224, Brightness 1.2. |
| `masked_alpha_edges` | Mono Edges, Use Mask on, Mask Use Alpha, Blur Mask 0.03, Edge Smooth 0.03, Brightness 1.4, Threshold 0.01; pass a mask image with `--effect-input mask=<image>`. |

## Caps, approximations and differences from Sapphire

- **Algorithm is clean-room.** Sapphire does not publish EdgeDetect's internal math. This plugin uses a 5-tap separable Gaussian pre-smoothing plus 3x3 Sobel gradients with a `sqrt(2*pi)*sigma_e` normalization; exact pixel values will not match Sapphire 1:1.
- **Edge Smooth / Blur Mask scale:** interpreted as a fraction of the shorter frame side (`value * min(width, height)` pixels). Sapphire's exact scaling unit is undocumented.
- **Subpixel Smooth:** on = fractional Gaussian sigma; off = sigma rounded to whole pixels. This is a clean-room interpretation of "smoothing the edges by subpixel amounts... for smoother animation of Edge Smooth".
- **5-tap Gaussian** (offsets `k*sigma`) is an approximation to a true continuous Gaussian kernel; at very small sigma (< ~0.4 px) it under-blurs smoothly toward identity.
- **Chroma Edges** uses channel-minus-luma gradients per RGB channel (zero for neutral gray); the exact chroma space used by Sapphire is undocumented.
- **Operation order** is Saturation -> Brightness -> Threshold, following the documented control order; threshold clamps negative values to 0.
- **NinoCut parameter caps** (Sapphire lists "0 or greater" for Edge Smooth, Brightness, Threshold, weights, Blur Mask): Edge Smooth and Blur Mask 0..4, Brightness 0..10, Threshold 0..4, weights 0..10; these caps only bound UI/CLI values.
- **Not implemented:** Mocha mask/tracking suite (Mocha Project, Blur Mocha, Resize/Shift/Dilate Mocha, Combine Masks, etc.), Load/Save Preset buttons, motion blur, and OCIO color management are host/suite shared controls and are not part of this NinoCut effect. `use_mask` gates the optional matte as explained above.
- **Alpha:** Normal/As Premult preserve source alpha; All Opaque sets alpha to 1. Output is premultiplied RGBA8, same dimensions, clamped to 0..1.

## Performance

Closed-form, fixed tap count: 5 horizontal + 5 vertical Gaussian taps and 9 Sobel taps (plus 5 mask taps per axis only when `use_mask` is on); 19 bilinear sample positions/pixel unmasked and 29 with mask (each position reads its R/G/B/A channels through separate builtin calls, ~67 channel loads unmasked and ~87 with a Luma mask). All presets and the default render pass at 64x64 within the 200M fuel budget.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_edgedetect' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_edgedetect' --json
```

License MIT. Original NinoCut DSL v3 implementation; EdgeDetect is a trademark of Boris FX, used only to identify the documented effect.
