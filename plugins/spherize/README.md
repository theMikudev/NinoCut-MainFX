# Spherize

NinoCut MainFX effect `com.themikudev.mainfx.spherize` (After Effects 27.0.1 Distort, catalog `fx-native-spherize`).

Spherize wraps a circular region of the layer onto a sphere, magnifying the center of the region and compressing content toward its rim. Output is `rgba8` with unchanged dimensions; premultiplied RGBA is resampled together (alpha is wrapped with RGB).

## Formula (explicit NinoCut definition)
Adobe documents only the qualitative behavior: a region is wrapped onto a sphere, and the layer quality setting decides whether displaced pixels are sampled to subpixel precision (Best) or to the nearest whole pixel (Draft). Adobe's page does not list individual Spherize controls, defaults or ranges. NinoCut defines:

- **Controls**: `radius` in pixels (the spherical region radius), `center` as a normalized vec2, and `quality` (`Draft` / `Best`) to replace the host layer-quality dependency. Defaults: radius 50 px, center [0.5, 0.5], quality Best.
- **Center**: `c = (center.x * width, center.y * height)` (the same normalized-center convention as Twirl and Optics Compensation; [0.5, 0.5] is the layer midpoint).
- **Inverse mapping**: for output pixel `p`, `dx = p.x - c.x`, `dy = p.y - c.y`, `d = hypot(dx, dy)`. If `d >= Radius`, the pixel is unchanged. Otherwise `u = d / Radius` in `[0, 1)` and:
  - source radial fraction `s(u) = (2 / pi) * asin(u)` (orthographic projection of a hemisphere; `s(0) = 0`, `s(1) = 1`);
  - `q = c + (dx, dy) * (s(u) / u)`, with the limit `s(u) / u -> 2 / pi` at `u -> 0` (so the exact center samples the source center).
  - Because `s(u) <= u` on `[0, 1]`, the sampled source point always stays inside the output spherical region, producing center magnification (about 1.57x at the very center) that falls smoothly to zero radial magnification at the rim.
- **Sampling**: `Best` uses Catmull-Rom bicubic filtering (`filter = 2`), matching the documented subpixel-precision Best quality; `Draft` uses nearest-neighbor sampling (`filter = 0`), matching whole-pixel Draft quality. Addressing is clamped (`wrap = clamp`), source coordinates clamped to `[0, width - 1] x [0, height - 1]`. RGB and alpha are premultiplied and sampled together.

## Defaults and limits (NinoCut choices)
Adobe's Spherize page does not document parameter names, defaults or ranges. NinoCut defaults are Radius 50 px, Center [0.5, 0.5], Quality Best; manifest range radius 1..4000 px; center accepts any finite vec2 and is multiplied by width/height. There is no sphere strength/amount control: the mapping is the full hemisphere (100%) inside Radius and identity outside. The layer bounds never change; no transparent pixels are introduced by the mapping itself because `s(u) <= u`. Bicubic Catmull-Rom can overshoot slightly near high-contrast edges; RGBA8 output clamps the result.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| radius | float | 50 | 1..4000 (pixels) | Radius in pixels of the spherical region; pixels at or beyond this distance from Center are unchanged. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Sphere center in normalized layer coordinates (multiplied by layer width/height; [0.5, 0.5] is the layer midpoint). |
| quality | enum | "Best" | Draft, Best | Draft: nearest-whole-pixel sampling, matching Adobe Draft quality. Best: Catmull-Rom bicubic sampling to subpixel precision, matching Adobe Best quality. |

## Presets
| Preset | Description |
| --- | --- |
| globe | Default 50 px sphere centered in the layer, Best bicubic sampling. |
| small_lens | Small 20 px spherical lens, Best sampling. |
| draft_preview | Fast Draft nearest-neighbor preview of a 32 px sphere. |
| offcenter_globe | 24 px globe placed off-center in the upper-left quadrant. |
| wide_sphere | Large 36 px sphere, Best sampling, centered. |

## Notes and limitations
- Draft quality is nearest-neighbor (pixelated) by design, mirroring Adobe's Draft quality note; use Best for final renders.
- Radius defines a pixel-space circle; for a sphere that covers the whole layer, radius must be at least the distance from Center to the farthest layer corner.
- Animate `radius` or `center` with keyframes for a lens moving across or swelling within the layer. `quality` is not animatable.
- Single pass, 4 channel samples per pixel (one bicubic or one nearest sample per channel), no loops beyond the filter kernel inside the host sampler.

## Build
`Build.exe --dir plugins\spherize --check --json` then `Build.exe --dir plugins\spherize --json`.
License MIT. Original NinoCut DSL v3 implementation.
