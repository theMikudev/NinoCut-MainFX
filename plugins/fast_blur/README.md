# Fast Blur

NinoCut MainFX effect `com.themikudev.mainfx.fast_blur` (After Effects 27.0.1 Obsolete, catalog `fx-native-fast-blur`).

Separable two-pass Gaussian-approximation blur over premultiplied RGBA. The horizontal pass (`fast_blur_h`, rgba32f) and the vertical pass (`fast_blur_v`, rgba32f) each convolve all four premultiplied channels (R, G, B, A) with a 1D Gaussian kernel:

- `sigma = blurriness / 2` (blurriness 0..30, default 10).
- Each axis uses a fuel-bounded 5-tap Gaussian kernel at offsets `-2*sigma, -sigma, 0, +sigma, +2*sigma` with normalized Gaussian weights `[0.1353, 0.6065, 1.0, 0.6065, 0.1353]` and bilinear source/pass sampling.
- Alpha is blurred together with premultiplied RGB, which is premultiplied-correct: transparent pixels carry zero RGB and do not bleed color, while partial-alpha edges average smoothly.
- `blur_dimensions`: **Horizontal and Vertical** runs both passes; **Horizontal** runs only the horizontal pass (the vertical pass copies its input); **Vertical** runs only the vertical pass (the horizontal pass copies its input).
- `repeat_edge_pixels` on (default): taps outside the frame clamp to the nearest edge pixel (wrap 0) and still contribute their weight, keeping edges opaque/bright. Off: out-of-range taps are skipped while their weights remain in the denominator, so outside pixels contribute zero and edges fade toward transparent black.
- `blurriness = 0` (sigma < 0.001) is an exact identity.

## After Effects reference

After Effects 27.0.1 -> Obsolete -> Fast Blur (catalog `fx-native-fast-blur`). Adobe describes Fast Blur as a close approximation of Gaussian Blur when the layer quality is Best and lists 8/16/32-bpc support. The consulted official sources do not enumerate Fast Blur's individual controls, defaults, ranges, alpha handling, or edge handling.

## NinoCut choices (Adobe does not document numeric details)

- NinoCut exposes the standard AE Fast Blur control set: **Blurriness**, **Blur Dimensions** (Horizontal and Vertical / Horizontal / Vertical) and **Repeat Edge Pixels**.
- Gaussian sigma = blurriness / 2; blurriness range 0..30 (default 10). The cap at 30 is a NinoCut bound for the per-pixel sampling budget.
- Kernel uses 5 taps per axis at -2*sigma..+2*sigma with normalized Gaussian weights [0.1353, 0.6065, 1.0, 0.6065, 0.1353] and bilinear taps; horizontal-only, vertical-only and both-axis blurs share the same normalization.
- Output is RGBA8 with channels clamped 0..1; intermediate passes are unclamped rgba32f. Input and output RGBA is premultiplied.
- Fast Blur is implemented as a true separable Gaussian approximation rather than the historical variable box-blur approximation; for still frames the visual result is a close Gaussian blur, matching the way NinoCut's other blur plugins are defined.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blurriness | float | 10 | 0..30 (px input (sigma=blurriness/2)) | Blur amount. Gaussian sigma = blurriness / 2. NinoCut caps blurriness at 30 (documented bound; Adobe does not document Fast Blur ranges) so per-pixel sampling stays bounded. |
| blur_dimensions | enum | "Horizontal and Vertical" | Horizontal and Vertical, Horizontal, Vertical | Axis or axes to blur: Horizontal and Vertical, Horizontal only, or Vertical only. |
| repeat_edge_pixels | bool | true | bool | Clamp out-of-range samples to edge pixels; when off, outside pixels contribute zero and edges fade/darken. |

## Presets

| Preset | Description |
| --- | --- |
| `soft_5` | Light blur (blurriness 5, sigma 2.5). |
| `strong_20` | Heavy blur within the NinoCut bound (blurriness 20, sigma 10). |
| `horizontal_8` | Horizontal-only softening (blurriness 8, sigma 4). |
| `vertical_8` | Vertical-only softening (blurriness 8, sigma 4). |

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\fast_blur' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\fast_blur' --json
```

License MIT. Original NinoCut DSL v3 implementation.
