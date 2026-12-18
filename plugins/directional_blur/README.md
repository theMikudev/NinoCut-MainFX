# Directional Blur

NinoCut MainFX effect com.themikudev.mainfx.directional_blur.

Averages clamp(floor(blur_length)+1, 2, 17) bilinear samples placed uniformly along a line through each pixel (sample count capped at 17 to stay inside the SDK fuel budget). Direction is in degrees (0/180 horizontal, 90 vertical) and Blur Length is the full line length in pixels (0..100; NinoCut bound 100). Samples outside the layer clamp to edges. Premultiplied RGBA is blurred together; alpha is blurred.

## After Effects reference
After Effects 27.0.1 -> Blur & Sharpen -> Directional Blur (catalog fx-native-directional-blur). Adobe documents Direction (degrees, 0 and 180 produce the same result); the Blur Length control is the standard AE companion control and is implemented with NinoCut bounds 0..100. Default blur_length 10 is a NinoCut choice (Adobe does not state the default in the consulted page).

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| direction | float | 0.0 | -360..360 (degrees) | Blur angle. |
| blur_length | float | 10.0 | 0..100 (pixels) | Full length of blur line. |
