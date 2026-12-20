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

## Fuel budget and verified region limits (NinoCut SDK 1.7.0 / 1.8.0)
- **NinoCut SDK 1.8.0** scales the per-call image fuel budget to `min(2,000,000,000, 200,000,000 + source_pixels * 1024)` (1920x1080 = 2,000,000,000; 1080x1080 = 1,394,393,600; 320x320 = 304,857,600). Zero-sample passthroughs (`blurriness: 0`, `invert`) now pass full-frame 1920x1080.
- **Sampling kernels remain fuel-limited under 1.8.0:** verified failures with SDK/CLI 1.8.0: default blurriness 10 at 1920x1080 (budget 2B) and `strong_20` at 320x320 (budget 304.9M). Multitap RGBA sampling costs more than the scaled 1024 fuel/px (upstream NinoCut issue #20; MainFX issue #3).
- **blurriness: 0** is a zero-sample early-out passthrough (passes full-frame 1920x1080 under 1.8.0).
- Kernel: **5-tap** Gaussian per axis for layers with width*height <= 10,000 pixels; **3-tap** Gaussian per axis for larger layers (>10,000 pixels).
- SDK 1.7.0 verified maximum square layer at blurriness 5, both axes, repeat edges on: **128x128 ok; 144x144 fails** at 200M fuel. These maxima remain safe lower bounds under 1.8.0 (which only raises the budget); for larger/HD layers use NinoCut's built-in `node effect add --type blur` or render smaller regions. Re-measure for exact 1.8.0 boundaries if needed.
- Output format `rgba8`, dimensions same; alpha is blurred together with premultiplied RGB.
