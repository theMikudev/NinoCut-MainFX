# Gaussian Blur (Legacy)

NinoCut MainFX effect `com.themikudev.mainfx.gaussian_blur_legacy` (After Effects 27.0.1 Obsolete, catalog `fx-native-gaussian-blur-legacy`).

Gaussian Blur (Legacy) blurs and softens an image. NinoCut implements it with the same fuel-bounded 5-tap separable Gaussian approach as `com.themikudev.mainfx.gaussian_blur`: two rgba32f passes over premultiplied RGBA with sigma = blurriness / 2, **Blur Dimensions** (Horizontal and Vertical, Horizontal, Vertical) and **Repeat Edge Pixels**.

## After Effects reference
After Effects 27.0.1 -> Obsolete -> Gaussian Blur (Legacy) (catalog `fx-native-gaussian-blur-legacy`). Adobe documents that it is the earlier version of Gaussian Blur, produces a slightly different render result, is retained for compatibility with older projects, is unaffected by layer quality, supports 8/16/32-bpc and multi-frame rendering with no GPU flag. The consulted official sources do **not** enumerate its individual parameters, defaults, ranges, alpha or edge handling.

## NinoCut controls and formulas
- Because Adobe does not individually document Legacy's controls, NinoCut exposes the classic Gaussian Blur control set and documents it as the NinoCut behavior: **Blurriness** (0..30, default 10), **Blur Dimensions** (Horizontal and Vertical default, Horizontal, Vertical) and **Repeat Edge Pixels** (default on).
- **Shared 5-tap bound**: sigma = blurriness / 2; each axis uses a 5-tap Gaussian kernel at offsets `-2*sigma, -sigma, 0, +sigma, +2*sigma` with normalized Gaussian weights `[0.1353, 0.6065, 1.0, 0.6065, 0.1353]` and bilinear sampling. This is the same approximation and the same **blurriness cap of 30** as `com.themikudev.mainfx.gaussian_blur`, chosen to stay inside the NinoCut SDK fuel budget (200M per frame). Blurriness 0 (sigma < 0.001) is an exact identity.
- **Blur Dimensions**: Horizontal and Vertical runs the horizontal then vertical pass; Horizontal only runs the horizontal pass (vertical pass copies); Vertical only runs the vertical pass (horizontal pass copies).
- **Repeat Edge Pixels**: on clamps out-of-frame taps to edge pixels (wrap 0) and keeps their weight; off skips out-of-range taps while leaving their weights in the denominator, so outside pixels contribute zero and edges fade toward transparent black.
- **Alpha**: alpha is blurred together with premultiplied RGB (premultiplied-correct). Intermediate passes are rgba32f; output is RGBA8 clamped 0..1. No extra inputs. 2 compute passes + shader (max 8). NinoCut defaults: blurriness 10, Horizontal and Vertical, Repeat Edge Pixels on.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blurriness | float | 10 | 0..30 (px input (sigma=blurriness/2)) | Blur amount. Gaussian sigma = blurriness / 2. NinoCut caps blurriness at 30 for bounded per-pixel sampling (Adobe does not document legacy ranges). |
| blur_dimensions | enum | "Horizontal and Vertical" | Horizontal and Vertical, Horizontal, Vertical | Axis or axes to blur: Horizontal and Vertical, Horizontal only, or Vertical only. |
| repeat_edge_pixels | bool | true | bool | Clamp out-of-range samples to edge pixels; when off, outside pixels contribute zero and edges fade/darken. |

## Presets

| Preset | Description |
| --- | --- |
| soft_5 | Light blur (blurriness 5, sigma 2.5). |
| strong_20 | Heavy blur within the NinoCut bound (blurriness 20, sigma 10). |
| horizontal_8 | Horizontal-only softening (blurriness 8, sigma 4). |
| vertical_8 | Vertical-only softening (blurriness 8, sigma 4). |
| edge_fade | Blur with Repeat Edge Pixels off so outside pixels contribute zero (blurriness 12). |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/gaussian_blur_legacy' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/gaussian_blur_legacy' --json
```

License MIT. Original NinoCut DSL v3 implementation.
