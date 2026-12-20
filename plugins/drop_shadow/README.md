# Drop Shadow

NinoCut MainFX effect `com.themikudev.mainfx.drop_shadow` (After Effects 27.0.1 Perspective, catalog `fx-native-drop-shadow`).

The shadow is generated from the layer's alpha channel only:
1. Shift alpha by `(-dx, -dy)` where `dx = sin(direction)*distance`, `dy = -cos(direction)*distance` (0 deg = up, 90 deg = right, 135 deg = down-right, matching AE's default down-right direction). Samples outside the layer are transparent.
2. Blur the shifted alpha with a separable Gaussian (sigma = Softness, 0..50 px), two rgba32f passes: 5-tap per axis for layers <=10,000 pixels (offsets -2*sigma..+2*sigma, normalized weights [0.1353, 0.6065, 1.0, 0.6065, 0.1353]) and 3-tap per axis for larger layers (>10,000 pixels, offsets -sigma, 0, +sigma).
3. Multiply shadow alpha by Opacity/100 and Shadow Color alpha; shadow RGB = Shadow Color RGB * shadow alpha.
4. Composite source OVER shadow: `out_rgb = src_rgb + shadow_rgb*(1-src_a)`, `out_a = src_a + shadow_a*(1-src_a)`.

**Shadow Only** outputs the premultiplied shadow alone. Because NinoCut output dimensions remain the layer size, shadows shifted beyond the frame are clipped. Softness is capped at 50 px; distance at 1000 px.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| shadow_color | color | "#000000" | color | Shadow Color |
| opacity | float | 50 | 0..100 (percent) | Opacity |
| direction | float | 135 | -360..360 (degrees) | 0 = up, 90 = right, 135 = down-right, 180 = down. |
| distance | float | 5 | 0..1000 (pixels) | Distance |
| softness | float | 5 | 0..50 (pixels (Gaussian sigma)) | Softness |
| shadow_only | bool | false | bool | Shadow Only |

## Notes
Adobe does not publish defaults/ranges; NinoCut uses color #000000, opacity 50%, direction 135, distance 5 px, softness 5 px, shadow_only false. Gaussian blur is a NinoCut implementation choice for the documented soft-edged alpha shadow.
## Fuel budget and verified region limits (NinoCut SDK 1.7.0 / 1.8.0)
- **NinoCut SDK 1.8.0** scales the per-call image fuel budget to `min(2,000,000,000, 200,000,000 + source_pixels * 1024)` (1920x1080 = 2,000,000,000). Zero-sample passthroughs now pass full-frame 1920x1080, but the separable alpha-sampling kernel still exceeds the scaled budget at full-frame HD.
- **Verified failures with SDK/CLI 1.8.0:** default `drop_shadow` at 1920x1080 exhausts the 2B budget; `soft_glow_shadow` at 1920x1080 exhausts the 2B budget (MainFX issue #2, upstream NinoCut issue #20).
- Kernel: **5-tap** separable alpha Gaussian per axis for layers with width*height <= 10,000 pixels; **3-tap** per axis for larger layers (>10,000 pixels).
- SDK 1.7.0 verified maximum square layer at softness 18: **224x224 ok; 256x256 fails** at 200M fuel. These maxima remain safe lower bounds under 1.8.0; larger layers (e.g. a 1100x178 card with padding 60, ~1220x298) still exhaust the budget — use NinoCut's built-in `node effect add --type shadow` or a smaller padded region.
- `softness = 0` uses a single-tap shadow alpha path (cheaper), but verified with SDK/CLI 1.8.0 it still exhausts the 2B budget at full-frame 1920x1080.
- Output format `rgba8`, dimensions same; shadow is generated from source alpha only.
