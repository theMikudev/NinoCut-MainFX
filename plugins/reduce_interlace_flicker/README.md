# Reduce Interlace Flicker

NinoCut MainFX effect `com.themikudev.mainfx.reduce_interlace_flicker`, ported from After Effects 27.0.1 -> Obsolete -> Reduce Interlace Flicker (catalog `fx-native-reduce-interlace-flicker`).

## Behavior
The effect applies a slight **vertical** blur to reduce flicker in interlaced or finely detailed high-contrast footage. Horizontal detail is untouched.

The single shader implements a fuel-bounded 5-tap Gaussian approximation:
- `sigma = clamp(Softness, 0, 20)` (in pixels).
- Taps `k = -2, -1, 0, +1, +2` sample the premultiplied source at `(x, y + k * sigma)` with bilinear filtering and clamped border addressing.
- Weights `w(k) = exp(-0.5 * k^2)`, normalized by their sum (≈ 2.5066), so the output is `sum(w(k) * P(x, y + k*sigma)) / sum(w(k))` for all four premultiplied RGBA channels.
- `Softness = 0` copies the source exactly. Higher values increase vertical blending and flicker reduction, but also soften vertical resolution.

Because RGBA is filtered together in premultiplied form, alpha edges stay premultiplied-correct.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| softness | float | 1 | 0..20 (pixels (Gaussian sigma)) | Strength of the vertical anti-flicker blur, used as the Gaussian sigma in pixels. 0 leaves the source unchanged; higher values blend more vertical neighbors. |

## Notes, defaults and limits
- Adobe documents only **Softness** ("applies a slight vertical blur"; higher values give greater flicker reduction) and does not publish the algorithm, default, range or units. NinoCut defaults Softness to 1.0 with allowed range 0..20 px, interpreting Softness directly as the Gaussian sigma of a 5-tap vertical kernel.
- Fixed 5 taps per pixel regardless of Softness keeps rendering cheap (one shader, no passes). It is an approximation of a Gaussian, not an exact recursive/wide kernel.
- Border samples clamp to edge pixels (no edge darkening). Only vertical blur is applied; there is no horizontal component.
- Alpha is blurred along with RGB (premultiplied); no matte or temporal information is used.

## Presets
| Preset | Softness | Description |
| --- | --- | --- |
| light | 0.75 | Gentle vertical softening. |
| standard | 1.0 | Default anti-flicker softening. |
| strong | 2.5 | Stronger blend for high-contrast interlaced detail. |
| very_strong | 5.0 | Heavy vertical smoothing. |

## Build
`Build.exe --dir plugins\reduce_interlace_flicker --check --json` ; `Build.exe --dir plugins\reduce_interlace_flicker --json`.

License MIT. Original NinoCut DSL v3 implementation.
