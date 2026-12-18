# Unsharp Mask

NinoCut MainFX effect `com.themikudev.mainfx.unsharp_mask` (After Effects 27.0.1 Blur & Sharpen, catalog `fx-native-unsharp-mask`).

Two rgba32f Gaussian passes (horizontal then vertical, sigma = Radius, 5-tap kernel at offsets -2*sigma..+2*sigma with normalized Gaussian weights [0.1353, 0.6065, 1.0, 0.6065, 0.1353]) produce a blurred copy of the premultiplied image. For each RGB channel:
`diff = original - blurred`; if `|diff| > threshold/255`, add `(Amount/100) * diff`.
Alpha is preserved; sharpened RGB is clamped to 0..alpha to stay premultiplied-valid.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 50 | 0..500 (percent) | Amount |
| radius | float | 1 | 0..30 (pixels (Gaussian sigma)) | Radius |
| threshold | float | 0 | 0..255 (luma 0-255) | Minimum absolute difference (0..255 scale) before sharpening a channel. |

## Notes
Adobe's page names Radius and Threshold and describes their roles; Amount is exposed as the standard unsharp strength control (0..500%, default 50%). Threshold is on a 0..255 scale (default 0). Radius is capped at 30 px for bounded sampling; default 1.0.