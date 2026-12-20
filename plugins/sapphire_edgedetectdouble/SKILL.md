---
name: mainfx-sapphire-edgedetectdouble
description: mainfx-sapphire-edgedetectdouble usage notes for the NinoCut MainFX suite.
---

# EdgeDetectDouble

Use `com.themikudev.mainfx.sapphire_edgedetectdouble` (Sapphire 2027 EdgeDetectDouble, clean-room remake) to run edge detection twice and create double-stranded paired outlines.

- **Smoothing:** `edge_smooth1` (default 0.088, 0..4) and `edge_smooth2` (default 0, 0..4) set stencil reach `d = max(1, 1 + smooth * min(W,H))` px for first/second detect; `subpixel_smooth` (default true) selects bilinear fractional reach vs rounded nearest reach.
- **First stage:** `brightness1` (0..10, default 1) scales and `threshold1` (0..4, default 0) subtracts from first-pass RGB edge magnitudes.
- **Second stage:** detects edges of the first-pass edge field; `brightness2` (0..10, default 1.5) scales, `saturation` (0..10, default 1; 0 = mono) scales chroma around Rec.709 luma, then `threshold2` (0..4, default 0) subtracts.
- **Show:** `Result` (default) = double-edge result; `Edges1 Only` = first-pass edges only (second pass early-outs, Brightness2/Saturation/Threshold2 not applied).
- **Opacity:** Normal (default: straight RGB detection, premultiplied output), All Opaque (alpha 1), As Premult (stored RGB detection, result clamped to alpha).
- **Mask:** enable `use_mask` with `--effect-input mask=<image>`; `mask_use` Luma/Alpha, `blur_mask` (default 0.05, 0..4, 5-tap cross), `invert_mask`. White = effect, black = source; missing mask = black.
- **Presets:** `double_edges_default`, `edges1_only`, `bold_double`, `crisp_mono`, `neon_double`, `premult_double`, `masked_alpha_double` (needs mask input).
- **Limits:** RGBA8 premultiplied, same dimensions. Clean-room chained 4-tap diagonal RGB gradient detectors; caps edge_smooth 0..4, brightness 0..10, saturation 0..10, thresholds 0..4. Fuel: ~31 channel reads/px unmasked Result (~46 with Luma mask); Edges1 Only skips second-pass taps; no loops, under SDK 1.8.0 fuel.
