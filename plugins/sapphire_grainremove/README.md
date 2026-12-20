# GrainRemove

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_grainremove`. Clean-room implementation of the Boris FX Sapphire 2027 Blur+Sharpen effect **GrainRemove** (`S_GrainRemove`) from public documentation only (official GrainRemove page, summary index, general info). No Sapphire code, presets or binaries were used. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Documented Sapphire behavior
- Smooths the source clip while preserving edges. Recommended tuning: select Show: Edges to see which edges will be kept, adjust Edges Threshold, Edges Width and Edges Scale until key edges are sharp and bright without becoming jagged, then switch back to Show: Result and set the smoothing controls to remove the desired grain.
- Inputs: Source (current layer) and optional **Mask** (white areas use the result, black areas use the Source; affected by Invert Mask and Mask Use).
- Controls: **Smooth**, **Smooth Luma**, **Smooth Chroma**, **Edges Width**, **Edges Scale**, **Edges Threshold**, **Show** (Result / Edges), **Mask Use** (Luma / Alpha), **Blur Mask**, **Invert Mask**.

## NinoCut clean-room model
Public docs list controls, not formulas. The shader is a single fuel-bounded pass:
- **Working domain:** source RGB is un-premultiplied by its alpha (straight Rec.709 RGB), converted to Y/Cb/Cr with `Y = 0.2126 R + 0.7152 G + 0.0722 B`, `Cb = B - Y`, `Cr = R - Y`. Output is reconstructed (`R = Y + Cr`, `B = Y + Cb`, `G = (Y - 0.2126 R - 0.0722 B) / 0.7152`, clamped) and re-premultiplied by the original source alpha, which is preserved unchanged.
- **Edge image:** two luma-difference probes across Edges Width: `ex = round(Edges Width * 0.5 * width)`, `ey = round(Edges Width * 0.5 * height)`; `gradient = |L(x+ex, y) - L(x-ex, y)| + |L(x, y+ey) - L(x, y-ey)|` using nearest clamped samples of the straight source luma. Retained edge `eret = clamp((gradient - Edges Threshold) * Edges Scale * 4, 0, 1)`. Show: Edges outputs `eret` as opaque grayscale (R = G = B = eret, A = 1) and skips all smoothing taps. The `* 4` gain is a NinoCut calibration so the documented defaults (Threshold 0.3, Scale 0.25) give visible, tunable edge retention.
- **Smoother (9 fixed taps):** center plus 8 taps at rounded nearest offsets: 4 axial taps (`±R, 0`, `0, ±R`) with spatial weight 0.5 and 4 diagonal taps (`±R*0.7071, ±R*0.7071`) with spatial weight 0.25, where `R = 0.5 * Smooth * min(width, height)` (Smooth capped 0..2). Coordinates are clamped to the frame (wrap 0, filter 0 nearest).
- **Range gates (edge preservation inside the smoother):** per tap `dY = |Y_tap - Y_center|`; luma gate `clamp(1 - dY / max(Edges Threshold * 0.5, 0.02), 0, 1)`, chroma gate `clamp(1 - dY / max(Edges Threshold, 0.05), 0, 1)`. Luma-weighted taps accumulate `Y`; chroma-weighted taps accumulate `Cb` and `Cr`; each is normalized by its weight sum.
- **Smoothing amounts:** `ay = clamp(Smooth * Smooth Luma * 2, 0, 1) * (1 - eret)`, `ac = clamp(Smooth * Smooth Chroma * 2, 0, 1) * (1 - eret)`. Output `Y = mix(Y_center, Y_smooth, ay)`, `Cb/Cr = mix(center, smooth, ac)`; pixels on retained edges (`eret -> 1`) keep the source.
- **Early-out:** when `R <= 0.05` or both effective mix amounts are zero, the smoother loop is skipped and the source passes through (mask blending still applies).
- **Mask input:** when connected, mask = Rec.709 luma of mask RGB or mask alpha (`mask_use`), optionally inverted; the final premultiplied output is interpolated between the stored source and the GrainRemove result (white = result, black = source). Blur Mask is stored for parity only; the mask is not blurred.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| smooth | float | 0.088 | 0..2 | Smoothing amount: tap radius 0.5*Smooth*min(w,h) and mix scaling; 0 skips the loop. |
| smooth_luma | float | 0.5 | 0..4 | Scales the luma smoothing mix. |
| smooth_chroma | float | 1 | 0..4 | Scales the chroma smoothing mix. |
| edges_width | float | 0.0224 | 0..2 | Width of retained edges; edge probe distance. |
| edges_scale | float | 0.25 | 0..4 | Brightness/strength of retained edges. |
| edges_threshold | float | 0.3 | 0..4 | Subtracted from the edge gradient; also sets range-gate tolerances. |
| show | enum | Result | Result, Edges | Result or retained-edge preview (grayscale). |
| mask_use | enum | Luma | Luma, Alpha | Mask channel selection. |
| blur_mask | float | 0.05 | 0..4 | Parity only; mask is not blurred in this compact build. |
| invert_mask | bool | false | bool | Inverts the mask. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Premultiplied RGBA8 layer to process. |
| mask | matte | no | Optional mask image (`--effect-input mask=<image>`): white = smoothed result, black = source. |

## Presets
| Preset | Description |
| --- | --- |
| gentle_denoise | Default gentle grain removal. |
| strong_chroma_clean | Heavy chroma smoothing with light luma smoothing. |
| luma_preserve | Mostly luma smoothing with stronger edge retention. |
| edges_preview | Show Edges preview. |
| heavy_smooth | Large-radius smoothing for heavily grainy footage. |
| speckle_clean | Higher Edges Threshold removes speckle edges. |

## Fuel and clean-room notes (SDK 1.8.0)
- Single shader, no passes; edge map uses 4 luma probes (4 reads each); smoother uses 9 fixed taps at rounded whole-pixel offsets with nearest clamped sampling (no bilinear reads).
- Early-outs: Show: Edges skips the smoother; Smooth = 0 (or zero effective mix amounts) skips the 9-tap loop; optional mask reads only when a mask input is connected.
- Approximations versus the undocumented Sapphire implementation: luma-gradient edge map (no chroma/alpha edges), 9-tap cross+diagonal smoother instead of a full multi-pass edge-preserving filter, constant spatial weights (0.5 axial / 0.25 diagonal), Blur Mask parity-only.
