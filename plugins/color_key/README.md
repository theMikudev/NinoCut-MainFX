# Color Key

NinoCut MainFX effect `com.themikudev.mainfx.color_key` (After Effects 27.0.1 Obsolete/Keying, catalog `fx-native-color-key`).

Converts each pixel to straight RGB, computes normalized RGB distance `dist = |rgb - key_color| / sqrt(3)` (0..1), and converts Color Tolerance (0..255) to `tol = tolerance/255`. The matte is `smoothstep(tol, tol + soft, dist)` where `soft = max(1/255, tol/4)`: pixels within tolerance become transparent, then fade to opaque. Only alpha is keyed; color is preserved. **Edge Thin** erodes (positive) or dilates (negative) the matte with a 16-direction circular sample of radius |edge_thin| up to 10 px; **Edge Feather** applies a 5-tap separable Gaussian blur of the matte (sigma = feather/2, 0..20 px). RGB is re-premultiplied by the final alpha.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| key_color | color | "#00ff00" | color | Color made transparent. |
| color_tolerance | float | 20 | 0..255 (0-255) | RGB distance radius around Key Color that becomes transparent. |
| edge_thin | float | 0 | -10..10 (pixels) | Positive chokes/shrinks the opaque matte, negative spreads/dilates it. |
| edge_feather | float | 0 | 0..20 (pixels (Gaussian sigma = value/2)) | Edge Feather |

## Notes
Adobe does not publish numeric defaults/ranges or the exact distance formula; NinoCut defaults are green #00FF00, tolerance 20 and the documented normalized RGB distance. Edge Thin/Feather are bounded to 10 px and 20 px for batch-safe neighborhood sampling.