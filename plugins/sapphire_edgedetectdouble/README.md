# EdgeDetectDouble

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_edgedetectdouble` (Sapphire 2027 **EdgeDetectDouble**, S_EdgeDetectDouble, Edge Effects). Clean-room remake from public Boris FX documentation and paraphrased research notes only.

Runs edge detection twice so that each original edge becomes a pair of thin bright strands. **Edge Smooth1** widens/softens the initial edge field, **Edge Smooth2** widens/softens the second detection, **Brightness1/Threshold1** shape the first stage, **Brightness2/Saturation/Threshold2** shape the final result, and **Show** can output just the first stage. Output is premultiplied RGBA8, same dimensions.

> **Clean-room note.** The official docs describe controls, defaults and the qualitative "double-stranded edge" behaviour, not the kernel. This implementation chains two identical four-tap diagonal RGB gradient detectors; numbers below are exact for this plugin, not 1:1 with Sapphire.

## Pipeline and formulas

Coordinates are `x` right, `y` down; `s = min(W, H)`. Both edge-detect stages share the same detector shape:

- Reach `d = max(1, 1 + Edge Smooth * s)`; **Subpixel Smooth** on uses fractional `d` with bilinear taps (filter 1), off uses `max(1, round(d))` with nearest taps (filter 0).
- Four diagonal taps NW, NE, SW, SE at `(x±d, y±d)`.
- Per-channel gradients `gx = 0.25*((NE+SE)-(NW+SW))`, `gy = 0.25*((SW+SE)-(NW+NE))` and magnitude `M_c = hypot(gx_c, gy_c) * 2` for c = R,G,B. A unit step gives normalized magnitude 1.

### Pass `edd_first` (initial edges)

1. Colours are straight RGB in **Normal** opacity (each tap RGB divided by its alpha, 0 when alpha <= 0.00001). **All Opaque** and **As Premult** use stored RGB (alpha taps are skipped).
2. Per-channel magnitude `M_c`, then `E1_c = clamp(M_c * Brightness1 - Threshold1, 0, 1)`.
3. The pass stores RGB = `E1` (straight edge colour), alpha = 0.

### Pass `edd_second` (double edges)

1. If **Show = Edges1 Only**, the pass writes zeros immediately (no second-stage taps). The final shader then selects the first pass.
2. Otherwise samples four diagonal neighbours of the `edd_first` RGB field at reach `d2` and computes per-channel magnitude `M2_c = hypot(gx2_c, gy2_c) * 2 * Brightness2`.
3. `L = 0.2126*M2_R + 0.7152*M2_G + 0.0722*M2_B`; each channel becomes `clamp(L + (M2_c - L) * Saturation - Threshold2, 0, 1)`. Saturation 0 gives monochrome strands; Threshold2 clamps weak second derivative responses away.
4. The second derivative of the first edge field produces two positive ridges flanking each original edge — the paired strands. X and Y edges give different ridge spacing because the same diagonal stencil is used in both directions; this is the clean-room double-edge effect.

### Final shader

- Select `edd_second` for **Result** or `edd_first` for **Edges1 Only**.
- **Opacity:** Normal outputs edge RGB * source alpha with source alpha (pass 1 was detected on straight colour); All Opaque outputs edge RGB with alpha 1; As Premult detects on stored premultiplied RGB and outputs `min(edge RGB, source alpha)` with source alpha.
- **Mask (optional, Use Mask):** exactly as EdgeDetect. Off ignores the mask. On samples mask at the pixel and four cardinal offsets `±Blur Mask * s` with weights centre 1, neighbours `exp(-0.5)` (~0.6065); `sigma_m <= 0.0001` reads only the centre. Luma = Rec.709 luminance of stored mask RGB, Alpha = mask alpha; Invert flips it. Final stored RGB = `mix(source_stored_RGB, premult_result_RGB, m)`; output alpha from Opacity, unchanged by mask. Missing mask = black.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| edge_smooth1 | float | 0.088 | 0..4 (x short side) | Increase for smoother, wider edges in the first edge-detect. Reach d1 = max(1, 1 + Edge Smooth1 * min(width, height)) pixels. Documented default 0.088, range 0 or greater (NinoCut cap 0..4). |
| edge_smooth2 | float | 0 | 0..4 (x short side) | Increase for smoother, wider edges in the second edge-detect. Reach d2 = max(1, 1 + Edge Smooth2 * min(width, height)) pixels; 0 gives a crisp one-pixel paired strand. Documented default 0, range 0 or greater (NinoCut cap 0..4). |
| subpixel_smooth | bool | true | — | On: both reaches are fractional and diagonal taps use bilinear filtering for smooth animation. Off: each reach is rounded to whole pixels and sampled with nearest filtering. |
| brightness1 | float | 1 | 0..10 (x) | Scales the brightness of the initial first-pass edges before Threshold1. Documented default 1, range 0 or greater (NinoCut cap 0..10). |
| brightness2 | float | 1.5 | 0..10 (x) | Scales the brightness of the second-pass result before Saturation and Threshold2. Documented default 1.5, range 0 or greater (NinoCut cap 0..10). |
| saturation | float | 1 | 0..10 (x) | Scales colour saturation of the second-pass result around Rec.709 luminance. 0 gives monochrome strands, 1 unchanged, above 1 more intense colours. Documented default 1, range 0 or greater (NinoCut cap 0..10); applied to the Result only, not Edges1 Only. |
| threshold1 | float | 0 | 0..4 (x) | Subtracted from the initial first-pass edges to remove weak gradients; negative values clamp to 0. Documented default 0, range 0 or greater (NinoCut cap 0..4). |
| threshold2 | float | 0 | 0..4 (x) | Subtracted from the second-pass result to remove unwanted noise from minor edges; negative values clamp to 0. Documented default 0, range 0 or greater (NinoCut cap 0..4). |
| show | enum | "Result" | Result, Edges1 Only | Output selection. Result: full double edge-detect result. Edges1 Only: show just the first-pass edges (after Brightness1/Threshold1) without second-stage processing. |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Opacity/transparency handling. Normal: unpremultiply stored RGB, detect or colour straight colour, output premultiplied by source alpha. All Opaque: ignore alpha, process stored RGB as opaque, output alpha 1. As Premult: process stored premultiplied RGB directly and clamp the premultiplied result to source alpha. |
| mask_use | enum | "Luma" | Luma, Alpha | How the optional mask input is reduced to monochrome (used only when Use Mask is on). Luma: Rec.709 luminance of mask RGB. Alpha: mask alpha only. Documented default Luma. |
| blur_mask | float | 0.05 | 0..4 (x short side) | Softens the optional mask input with a 5-tap cross Gaussian whose tap offset is Blur Mask * min(width, height) pixels. Documented default 0.05, range 0 or greater (NinoCut cap 0..4). No effect unless Use Mask is on. |
| invert_mask | bool | false | — | Inverts the blurred mask so the effect applies where the mask is black instead of white. Documented default off. No effect unless Use Mask is on. |
| use_mask | bool | false | — | NinoCut port switch for Sapphire Mask = None: off (default) ignores the optional mask input and processes the whole frame; on enables the optional matte (white = effect result, black = source clip). Missing optional inputs sample as black, so enable only together with --effect-input mask=<image>. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| mask | matte | no | Optional Matte/Mask input (Sapphire Mask layer). White areas use the effect result, black areas use the Source clip. Read only when Use Mask is on; pass with --effect-input mask=<image>. When omitted while enabled it samples as black (source output unless Invert Mask is on). |

## Presets

| Preset | Description |
| --- | --- |
| `double_edges_default` | Documented defaults: Edge Smooth1 0.088, Edge Smooth2 0, Subpixel Smooth on, Brightness1 1, Brightness2 1.5, Saturation 1, thresholds 0, Show Result, Normal opacity. |
| `edges1_only` | Shows only the first edge-detect stage (Show Edges1 Only) with a 0.06 Edge Smooth1 and Brightness1 1.2; the second stage is skipped. |
| `bold_double` | Bolder, wider paired strands: Edge Smooth1 0.12, Edge Smooth2 0.02, Brightness2 2.0 and slight saturation boost. |
| `crisp_mono` | Monochrome double edges: Saturation 0, Edge Smooth1 0.05, Edge Smooth2 0 (crisp second stage), Brightness1 1.2, Brightness2 1.8, Threshold2 0.02. |
| `neon_double` | Vivid amplified double lines with Saturation 2.0, Edge Smooth1 0.1, Edge Smooth2 0.01, Brightness1 1.4 and Brightness2 2.2. |
| `premult_double` | As Premult opacity handling with Edge Smooth1 0.08, Brightness2 1.7 and saturation 1.1 for already-premultiplied plates. |
| `masked_alpha_double` | Double edges gated by the optional mask Alpha (--effect-input mask=<image>): Use Mask on, Blur Mask 0.03, Saturation 1.2, Brightness2 1.7. Without a mask input the black matte leaves the source unchanged. |

## Caps, approximations and differences from Sapphire

- **Clean-room detector:** four-tap diagonal gradient stencil instead of a 3x3 Sobel/Gaussian; Edge Smooth controls the stencil reach `d = 1 + Edge Smooth * min(W,H)`. Edge Smooth1 default 0.088 gives reach ~6.6 px at 64x64 and ~96 px at 1080p; Edge Smooth2 0 gives reach 1 px.
- **Second stage order:** magnitudes are scaled by Brightness2, saturated around Rec.709 luminance, then Threshold2 is subtracted. The docs do not specify the internal order; this matches the suite's EdgeDetect convention (shape then threshold).
- **Show Edges1 Only** returns the first stage after Brightness1/Threshold1, without Brightness2/Saturation/Threshold2; the second pass early-outs.
- **Caps:** Edge Smooth1/2 0..4 (short-side fractions), Brightness1/2 0..10, Saturation 0..10, Threshold1/2 0..4, Blur Mask 0..4, thresholds clamp at 0. Show options Result, Edges1 Only. Opacity Normal, All Opaque, As Premult. Mask Use Luma, Alpha.
- **Not implemented:** Mocha/tracking, preset UI, OCIO, host widgets.
- **Alpha/output:** RGBA8 premultiplied, same dimensions, clamped 0..1.

## Performance and fuel

Two named rgba32f passes plus the final shader, no loops. Per pixel: pass `edd_first` reads 12 RGB channel taps plus 4 alpha taps only when Opacity = Normal (stored modes skip alpha); pass `edd_second` reads 12 pass channel taps in Result mode and zero in Edges1 Only; shader reads the 3 stored source RGB channels plus source alpha and, when Use Mask is on, 5 alpha or 15 Luma mask reads. Unmasked Result ≈ 31 channel reads/px; masked Luma ≈ 46; Edges1 Only skips the 12 second-stage taps. This is comfortably inside the SDK 1.8.0 fuel budget `min(2,000,000,000, 200,000,000 + W*H*1024)` for all presets.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_edgedetectdouble' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_edgedetectdouble' --out 'D:\fx\ninocut-fx-test\wave3\sapphire_edgedetectdouble\plugin.wasm' --no-package --json
```

License MIT. Clean-room NinoCut DSL v3 implementation; Sapphire and EdgeDetectDouble are trademarks of Boris FX, used only to identify the documented effect.
