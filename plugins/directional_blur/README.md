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

## Fuel budget and verified region limits (NinoCut SDK 1.7.0)

- Host limit: **200,000,000 WASM fuel per image effect call**, fixed per call. A zero-sample passthrough fails above ~500k pixels (invert passes 800x450, fails 960x540), so full-frame 1080x1080/1920x1080 cannot run for any plugin (NinoCut issue #11, fuel scaling).
- blur_length 0: zero-sample early-out (verified 800x450 ok; fails 960x540+ due host pixel loop only).
- Adaptive taps: <=5,000 px up to 17; >5,000 px <=5; >20,000 px <=3; >50,000 px <=2 samples/px.
- Verified max square layer at blur_length 22: **224x224 ok, 256x256 fails** at 200M fuel. Large regions (e.g. 880x180 + padding / 1060x360) exceed the budget; use smaller padded regions or built-in host blur for full-frame blur.
