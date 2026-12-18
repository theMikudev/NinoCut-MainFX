# Channel Blur

NinoCut MainFX effect `com.themikudev.mainfx.channel_blur` (After Effects 27.0.1 Channel / Blur & Sharpen, catalog `fx-native-channel-blur`).

Two rgba32f Gaussian passes blur each channel independently: horizontal then vertical. Each channel's sigma is `blurriness / 2` (blurriness 0..30 per channel, default 0). Each axis uses a 5-tap Gaussian at offsets -2*sigma..+2*sigma (weights 0.1353, 0.6065, 1.0, 0.6065, 0.1353) with bilinear sampling; in each pass active channels share one 5-iteration loop. Blur Dimensions selects Horizontal and Vertical, Horizontal only, or Vertical only.
- **Repeat Edge Pixels on**: out-of-range samples clamp to edge pixels.
- **Repeat Edge Pixels off**: out-of-range samples contribute zero while kernel weight is retained, softening/fading edges.

Because channels are blurred independently, channels can separate at edges by design (this is the effect's purpose). Alpha uses its own blurriness; RGB channels are premultiplied channels. Final output is clamped to RGBA8.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| red_blurriness | float | 0 | 0..30 (px input (sigma=value/2)) | Red Blurriness |
| green_blurriness | float | 0 | 0..30 (px input (sigma=value/2)) | Green Blurriness |
| blue_blurriness | float | 0 | 0..30 (px input (sigma=value/2)) | Blue Blurriness |
| alpha_blurriness | float | 0 | 0..30 (px input (sigma=value/2)) | Alpha Blurriness |
| blur_dimensions | enum | "Horizontal and Vertical" | Horizontal and Vertical, Horizontal, Vertical | Blur Dimensions |
| repeat_edge_pixels | bool | true | bool | Repeat Edge Pixels |

## Notes
NinoCut caps blurriness at 30 per channel for bounded per-pixel sampling. Defaults are 0 (no blur).