# Luma Key

NinoCut MainFX effect `com.themikudev.mainfx.luma_key` (After Effects 27.0.1 Obsolete/Keying, catalog `fx-native-luma-key`).

Uses Rec.709 luminance of straight RGB on a 0..255 scale. Threshold and Tolerance are 0..255.

| Key Type | Keyed out (alpha becomes 0) | Formula |
| --- | --- | --- |
| Key Out Brighter | bright pixels | tolerance 0: hard at `luma >= threshold`; tolerance > 0: `matte = 1 - smoothstep(thr - tol/2, thr + tol/2, luma)` |
| Key Out Darker | dark pixels | tolerance 0: hard at `luma <= threshold`; tolerance > 0: `matte = smoothstep(thr - tol/2, thr + tol/2, luma)` |
| Key Out Similar | pixels close to threshold | `d = |luma - threshold|`; matte = 0 for d <= tolerance and ramps to 1 over `max(tolerance/4, 1)` luma units |
| Key Out Dissimilar | pixels far from threshold | matte = 1 for d <= tolerance and ramps to 0 over `max(tolerance/4, 1)` luma units |

**Edge Thin** (-10..10 px): positive values erode the matte (minimum), negative values dilate it (maximum), sampled in 16 directions around a circle of radius |edge_thin| using bilinear matte samples plus the center pixel. **Edge Feather** (0..20 px): 5-tap separable Gaussian blur of the matte with sigma = edge_feather/2. Color stays straight and is premultiplied by the final alpha.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| key_type | enum | "Key Out Brighter" | Key Out Brighter, Key Out Darker, Key Out Similar, Key Out Dissimilar | Key Type |
| threshold | float | 128 | 0..255 (luma 0-255) | Threshold |
| tolerance | float | 10 | 0..255 (luma 0-255) | Tolerance |
| edge_thin | float | 0 | -10..10 (pixels) | Positive chokes/shrinks the opaque matte, negative spreads/dilates it. |
| edge_feather | float | 0 | 0..20 (pixels (Gaussian sigma = value/2)) | Edge Feather |

## Notes
Adobe does not publish numeric defaults, ranges or exact keying formulas for this obsolete effect; NinoCut uses threshold 128, tolerance 10, edge thin/feather 0 and the formulas above. Edge Thin/Feather and tolerance band semantics are documented NinoCut choices.