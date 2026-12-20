# Directional Blur

NinoCut MainFX effect com.themikudev.mainfx.directional_blur.

Averages bilinear samples placed uniformly along a line through each pixel. blur_length = 0 is a zero-sample early-out passthrough. For non-zero lengths the tap count adapts to layer area: <=5,000 px uses clamp(floor(blur_length)+1, 2, 17); >5,000 px caps at 5; >20,000 px caps at 3; >50,000 px caps at 2 (fuel-bounded). Direction is in degrees (0/180 horizontal, 90 vertical) and Blur Length is the full line length in pixels (0..100; NinoCut bound 100). Samples outside the layer clamp to edges. Premultiplied RGBA is blurred together; alpha is blurred.

## After Effects reference
After Effects 27.0.1 -> Blur & Sharpen -> Directional Blur (catalog fx-native-directional-blur). Adobe documents Direction (degrees, 0 and 180 produce the same result); the Blur Length control is the standard AE companion control and is implemented with NinoCut bounds 0..100. Default blur_length 10 is a NinoCut choice (Adobe does not state the default in the consulted page).

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| direction | float | 0.0 | -360..360 (degrees) | Blur angle. |
| blur_length | float | 10.0 | 0..100 (pixels) | Full length of blur line. |

## Fuel budget and verified region limits (NinoCut SDK 1.7.0 / 1.8.0)
- **NinoCut SDK 1.8.0** scales the per-call image fuel budget to `min(2,000,000,000, 200,000,000 + source_pixels * 1024)` (1080x1080 = 1,394,393,600; 1920x1080 = 2,000,000,000). Zero-sample passthroughs now pass full-frame HD.
- **Verified failures with SDK/CLI 1.8.0:** default `directional_blur` and `vertical_25` at 1080x1080 exhaust the 1.394B budget; a nearest-filter-only variant (2 taps x 4 channels) also exhausted 1.394B (MainFX issue #4, upstream NinoCut issue #20).
- **blur_length: 0** is a zero-sample early-out passthrough; it now passes full-frame 1920x1080 under 1.8.0.
- Non-zero tap count adapts to layer area: <=5,000 px uses up to 17 samples; >5,000 px caps at 5; >20,000 px caps at 3; >50,000 px caps at 2 samples per pixel.
- SDK 1.7.0 verified maximum square layer at `blur_length: 22`: **224x224 ok; 256x256 fails** at 200M fuel. These maxima remain safe lower bounds under 1.8.0; larger regions (e.g. ~880x180 + padding / ~1060x360) still exceed the budget — use a smaller padded region or NinoCut's built-in blur for full-frame motion.
- Output format `rgba8`, dimensions same; premultiplied RGBA is averaged together.
