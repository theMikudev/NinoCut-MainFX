# Offset

NinoCut MainFX effect com.themikudev.mainfx.offset.

Pans the image inside the layer with wrap-around. Shift Center To is a normalized vec2 (0..1 across width/height; default [0.5,0.5] = identity). Each output pixel samples the premultiplied source at x - dx, y - dy using bilinear filtering and repeat wrapping, so content pushed off one side appears on the opposite side. Blend With Original mixes the shifted result with the original (0 = shifted, 100 = original). Alpha moves with the image.

## After Effects reference
After Effects 27.0.1 -> Distort -> Offset (catalog fx-native-offset). Adobe documents Shift Center To and Blend With Original and wrap-around/subpixel Best-quality behavior. NinoCut exposes Shift Center To as normalized vec2 (AE uses pixel coordinates); bilinear wrap sampling is always used.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| shift_center_to | vec2 | [0.5, 0.5] | any finite (normalized) | New center position. |
| blend_with_original | float | 0.0 | 0..100 (%) | 0 = shifted result, 100 = original. |
