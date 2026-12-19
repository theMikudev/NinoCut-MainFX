# Gaussian Blur

NinoCut MainFX effect com.themikudev.mainfx.gaussian_blur.

Separable two-pass Gaussian blur (rgba32f intermediate passes) on premultiplied RGBA. Sigma = blurriness / 2. Each axis uses a 5-tap Gaussian for layers <=10,000 pixels (offsets -2*sigma..+2*sigma, weights [0.1353, 0.6065, 1.0, 0.6065, 0.1353]) and a 3-tap Gaussian for larger layers (>10,000 pixels, offsets -sigma, 0, +sigma, weights [0.6065, 1.0, 0.6065]), normalized and bilinearly sampled. blurriness = 0 is a zero-sample early-out passthrough. Blur Dimensions selects Horizontal and Vertical, Horizontal only, or Vertical only. Repeat Edge Pixels clamps out-of-range samples to edge pixels; when off, out-of-range samples contribute zero, darkening/fading edges. Output alpha is blurred with RGB (premultiplied-correct).

## After Effects reference
After Effects 27.0.1 -> Blur & Sharpen -> Gaussian Blur (catalog fx-native-gaussian-blur). Adobe documents Blurriness, Blur Dimensions and Repeat Edge Pixels; NinoCut caps blurriness at 30 and uses 5-tap/3-tap adaptive kernels for its per-pixel fuel budget. Defaults: blurriness 10, Horizontal and Vertical, Repeat Edge Pixels on.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| blurriness | float | 10.0 | 0..30 | Gaussian sigma = blurriness/2. |
| blur_dimensions | enum | Horizontal and Vertical | Horizontal and Vertical, Horizontal, Vertical | Blur axis selection. |
| repeat_edge_pixels | bool | true | bool | Clamp edge samples vs zero outside. |

## Build
Build.exe --dir plugins\\gaussian_blur --check --json ; Build.exe --dir plugins\\gaussian_blur --json
License MIT. Original NinoCut DSL v3 implementation.

## Fuel budget and verified region limits (NinoCut SDK 1.7.0)

- Host limit: **200,000,000 WASM fuel per image effect call**, fixed per call (does not scale with resolution). Even zero-sample passthrough fails above ~500k pixels (invert passes 800x450, fails 960x540), so full-frame 1920x1080/1080x1080 cannot run for any plugin under the current SDK (NinoCut issue #11, fuel scaling).
- blurriness 0: zero-sample early-out passthrough (verified 800x450 ok; fails 960x540+ due host pixel-loop fuel).
- Kernel: 5-tap per axis for width*height <= 10,000; 3-tap per axis for > 10,000. Horizontal-only uses one blur pass (cheaper); Vertical-only uses the vertical pass; both axes run both passes.
- Verified max square layer at blurriness 5, both axes, repeat edges on: **128x128 ok, 144x144 fails** at 200M fuel. Safe guidance: up to ~128x128 (3-tap) / ~96x96 (5-tap); larger layers require NinoCut built-in node blur or smaller regions.
