# Deband

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_deband` (catalog `fx-sapphire-deband`). Clean-room implementation of the Boris FX Sapphire 2027 Blur+Sharpen effect **Deband** (`S_Deband`) from public documentation only (official Deband page, summary index, general info). No Sapphire code, presets or binaries were used. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Documented Sapphire behavior
- Removes banding artifacts by diffusing pixels across banded areas while preserving original edges. Tune **Show: Edges** with **Edge Threshold** until banding edges vanish while real edges remain, then switch to **Result** and raise **Diffuse Threshold** and/or **Diffuse Radius** if banding persists.
- **Edge Threshold** (default 2, 0..255; 1.0 = smallest 8-bit difference), **Grow Edges** (default 0, approx. px), **Show** Result/Edges, **Diffuse Threshold** (default 1, automatically scaled by Edge Threshold), **Diffuse Radius** (default 12, approx. px), **Pre Blur** (0), **Post Blur** (0.5), **Opacity** Normal/All Opaque/As Premult.
- Optional **Mask** (white = result, black = source) with **Mask Use** Luma/Alpha, **Blur Mask** (0.05), **Invert Mask**.

## NinoCut clean-room model (public docs give controls, not formulas)
- **Working domain (pass `prep`):** Normal un-premultiplies source RGB (`rgb/a`, 0 when alpha <= 0); All Opaque uses stored RGB and work alpha 1; As Premult uses stored premultiplied RGB. If Pre Blur > 0.02 px, a 5-tap cross (center weight 2, four axial neighbours at `max(1, round(pre_blur))` px weight 1, nearest reads) is applied; otherwise the domain values pass through.
- **Edge detection (pass `edge_p`):** for each pixel the max absolute RGB channel difference to its 4 axial neighbours is compared to `Edge Threshold / 255`; larger differences produce edge = 1 (otherwise 0). Edge Threshold 0 marks every pixel with any non-zero neighbour difference.
- **Grow Edges (pass `edge_g`):** when Grow Edges >= 0.5 px a 9-tap max dilation samples `edge_p` at center, 4 axial and 4 diagonal offsets (`round(grow)`, `round(grow*0.7071)`), so diffusion stops near edges. Below 0.5 px the edge map is copied.
- **Diffusion (pass `diffuse`):** if Diffuse Radius >= 0.5 px and the center is not an edge, average the pixel with 8 neighbour taps of `prep` at offsets `round(radius)` (axial, weight 1) and `round(radius*0.7071)` (diagonal, weight 0.7071). A neighbour contributes only if it is not an edge and its max RGB channel difference from the center is <= `clamp(Diffuse Threshold, 0, 8) * max(Edge Threshold, 1) / 255`. Center weight is 1. On edges or at radius < 0.5 the pixel passes through unchanged.
- **Post Blur (passes `post_h`, `post_v`):** separable 5-tap Gaussian `w_k = exp(-0.5 k^2)`, offsets `k * 0.75 * post_blur` px (sigma ~ 0.75 * Post Blur px), bilinear pass reads. Skipped (< 0.02 px) with a center pass-through.
- **Opacity output:** Normal outputs `clamp(result, 0, 1) * source_alpha`; All Opaque outputs `clamp(result, 0, 1)` with alpha 1; As Premult outputs `clamp(result, 0, 1)` (already premultiplied domain) with source alpha. Source alpha is never diffused or blurred.
- **Show = Edges:** outputs the raw `edge_p` map before Grow Edges as grayscale RGB with alpha 1; mask and opacity are bypassed.
- **Optional mask (input `mask`):** auto-detected with `input_available("mask")`. `raw = clamp(Rec.709 luma of stored mask RGB, 0, 1)` for Luma or `clamp(mask alpha, 0, 1)` for Alpha. Blur Mask > 0.02 px softens it with a 5-tap cross (center weight 2 + 4 axial neighbours at `max(1, round(blur_mask))` px, nearest); Invert Mask replaces it by `1 - m`. Result = `mix(source, result, m)` in stored premultiplied space. Without a mask input the effect applies everywhere.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| edge_threshold | float | 2 | 0..255 (8-bit levels) | Adjacent-pixel difference needed to count as an edge. |
| grow_edges | float | 0 | 0..16 (px approx) | Dilates detected edges so diffusion stays away from real edges. |
| show | enum | "Result" | Result, Edges | Result or white-on-black edge preview (alpha 1). |
| diffuse_threshold | float | 1 | 0..8 (x edge threshold) | Max color difference for diffusion; scaled by max(Edge Threshold, 1)/255. |
| diffuse_radius | float | 12 | 0..64 (px approx) | Diffusion radius (8 neighbour taps); 0 disables diffusion. |
| pre_blur | float | 0 | 0..8 (px) | 5-tap cross blur before diffusion. |
| post_blur | float | 0.5 | 0..8 (px) | 5-tap Gaussian post blur per axis (sigma ~ 0.75 * value). |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Alpha/opacity processing model. |
| mask_use | enum | "Luma" | Luma, Alpha | Mask channel reduction. |
| blur_mask | float | 0.05 | 0..8 (px) | Softens the optional mask with a 5-tap cross. |
| invert_mask | bool | false | bool | Inverts the optional mask. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Premultiplied RGBA8 layer to process. |
| mask | matte | no | Optional mask (`--effect-input mask=<image>`): white = debanded result, black = source. |

## Presets
| Preset | Description |
| --- | --- |
| gentle_cleanup | Edge Threshold 2, Diffuse 0.8 @ radius 8, Post Blur 0.4. |
| strong_sky_bands | Edge Threshold 3, Diffuse 1.5 @ radius 24, Post Blur 0.8. |
| edges_preview | Show = Edges. |
| grow_edges_guard | Grows edges 4 px with default diffusion. |
| noisy_footage | Pre Blur 1, Post Blur 1.2, Edge Threshold 3, radius 10. |
| no_post_blur | Post Blur 0, radius 16, Diffuse Threshold 1.2. |
| premult_fast | As Premult, radius 10, Post Blur 0.4. |

## Caps, approximations and fuel
- Documented "0 or greater" ranges are capped to finite manifest bounds: Grow Edges 0..16 px, Diffuse Threshold 0..8, Diffuse Radius 0..64 px, Pre Blur/Post Blur/Blur Mask 0..8 px. Edge Threshold keeps the documented 0..255 range and Opacity/Mask Use/Invert Mask match the documented options.
- Public docs do not specify the edge operator, diffusion kernel, blur filters, or units of the "approximate pixels" controls. NinoCut uses 4-neighbour max-channel-difference edges, a 9-tap max dilation for Grow Edges, an 8-neighbour (4 axial + 4 diagonal) single-step edge-aware average at Diffuse Radius, a 5-tap cross for Pre Blur / Blur Mask, and a bounded 5-tap Gaussian per axis for Post Blur. Diffusion is one sparse pass, not iterative multi-scale propagation, so large radii are sparsely sampled; banding removal is therefore approximate.
- Per-pixel cost is fixed and independent of the parameter values (taps are at most 8 + blurs).
- **Fuel / passes:** 6 `rgba32f` passes + shader (7 of 8). `prep`: 0 extra reads at Pre Blur 0, else 4 neighbours x 3 channels nearest; `edge_p`: 4 x 3 pass reads; `edge_g`: 1 read at Grow Edges 0, else 9 pass reads; `diffuse`: 1 edge + 1 prep center read (edge/radius early-out skips the loop) or up to 8 edge + 8 x 3 prep pass reads; `post_h`/`post_v`: 5 x 3 bilinear pass reads each (skipped at Post Blur 0); shader: 4 pass reads, plus mask reads only when a mask input exists (1 luma tap = 3 reads or 1 alpha read; 5 taps when Blur Mask > 0.02 px).
