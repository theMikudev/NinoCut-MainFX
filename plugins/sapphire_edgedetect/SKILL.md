---
name: mainfx-sapphire-edgedetect
description: mainfx-sapphire-edgedetect usage notes for the NinoCut MainFX suite.
---

# EdgeDetect

Use `com.themikudev.mainfx.sapphire_edgedetect` to detect edges in the source clip (clean-room Sapphire EdgeDetect remake).

- **Mode** (`mode`): RGB Edges (default, per-channel color edges), Chroma Edges (chroma-only gradients; neutral gray gives zero), Mono Edges (Rec.709 luminance gradient, monochrome).
- **Smoothing:** Gaussian sigma_px = `edge_smooth` * min(width, height) (default 0.0224), 5-tap separable blur passes then 3x3 Sobel gradients normalized by max(1, sqrt(2*pi)*sigma_px). `subpixel_smooth` on = fractional sigma; off = round(sigma_px) whole pixels.
- **Look:** Saturation around Rec.709 luma (default 1, range -2..10, 0 = mono) -> Brightness (default 1, >=0) -> subtract Threshold (default 0, >=0, clamp 0..1). Channel weights `weight_red/green/blue` (default 1) scale source channels before detection.
- **Opacity:** Normal (default) unpremultiplies input RGB, detects on straight color, writes premultiplied edges with source alpha; All Opaque ignores alpha and outputs alpha 1; As Premult detects on premultiplied RGB and writes min(edge, alpha) with source alpha.
- **Mask:** optional matte input `mask` is only used when `use_mask` is on (default off = full frame). `mask_use` Luma/Alpha, `blur_mask` sigma = value * min(width, height) (default 0.05), `invert_mask` flips it. White = effect result, black = source clip. Pass `--effect-input mask=<image>`; with use_mask on and no mask, output stays source (unless inverted).
- **Presets:** rgb_edges (defaults), mono_thick, chroma_pop, crisp_mono, warm_channel_edges, premult_edges, masked_alpha_edges (needs a mask image; e.g. `--effect-preset masked_alpha_edges --effect-input mask=mask.png`).
- **Limits:** RGBA8 premultiplied output, same dimensions, ~19 bilinear taps/px (29 with mask); caps: edge_smooth/blur_mask 0..4, brightness/weights 0..10, threshold 0..4. Mocha/tracking and host preset UI are not included; Edge Smooth/Blur Mask use short-side normalized pixels (clean-room choice, not 1:1 with Sapphire internals).
