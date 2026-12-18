# Gaussian Blur

NinoCut MainFX effect com.themikudev.mainfx.gaussian_blur.

Separable two-pass Gaussian blur (rgba32f intermediate passes) on premultiplied RGBA. Sigma = blurriness / 2; each axis uses a fuel-bounded 5-tap Gaussian kernel at offsets -2*sigma, -sigma, 0, +sigma, +2*sigma with normalized Gaussian weights [0.1353, 0.6065, 1.0, 0.6065, 0.1353] and bilinear sampling (NinoCut SDK fuel budget 200M per frame; 5 taps keep the effect inside budget at test resolution). Blur Dimensions selects Horizontal and Vertical, Horizontal only, or Vertical only. Repeat Edge Pixels clamps out-of-range samples to edge pixels; when off, out-of-range samples contribute zero, darkening/fading edges. Output alpha is blurred with RGB (premultiplied-correct).

## After Effects reference
After Effects 27.0.1 -> Blur & Sharpen -> Gaussian Blur (catalog fx-native-gaussian-blur). Adobe documents Blurriness, Blur Dimensions and Repeat Edge Pixels; NinoCut caps blurriness at 30 and uses a 5-tap approximation for its per-pixel fuel budget (documented implementation choice; see SDK_GAPS_V3.md for the host fuel budget gap at larger resolutions). Defaults: blurriness 10, Horizontal and Vertical, Repeat Edge Pixels on.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| blurriness | float | 10.0 | 0..30 | Gaussian sigma = blurriness/2. |
| blur_dimensions | enum | Horizontal and Vertical | Horizontal and Vertical, Horizontal, Vertical | Blur axis selection. |
| repeat_edge_pixels | bool | true | bool | Clamp edge samples vs zero outside. |

## Build
Build.exe --dir plugins\\gaussian_blur --check --json ; Build.exe --dir plugins\\gaussian_blur --json
License MIT. Original NinoCut DSL v3 implementation.
