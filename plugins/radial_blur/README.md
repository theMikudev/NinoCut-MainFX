# Radial Blur

NinoCut MainFX effect `com.themikudev.mainfx.radial_blur` (After Effects 27.0.1 Blur & Sharpen, catalog `fx-native-radial-blur`).

Radial Blur creates motion-blur streaks around a Center point, simulating a rotating camera (**Spin**) or a zooming camera (**Zoom**). Each output pixel is the average of a fixed number of premultiplied RGBA samples spread across the sweep. Output format is `rgba8`, dimensions unchanged.

## Formula (explicit NinoCut definition)
Adobe documents Type (Spin/Zoom), Center and Amount (degrees of rotation for Spin, length of blur for Zoom) but not the sampling formula, default values, Zoom length unit, or fixed sample count. NinoCut uses:

- **Center**: `(cx, cy) = (center.x * width, center.y * height)` pixels (same normalized-center convention as Twirl).
- **Samples**: `N = clamp(round(Quality), 4, 64)`, default 16. Sample index `k = 0 .. N-1`, normalized `u_k = k / (N - 1) - 0.5` spanning `[-0.5, +0.5]` inclusive (endpoints included, uniformly spaced).
- **Amount**: clamped to 0..360 in the manifest (default 10). At Amount 0 (or below 0.0001) the exact source pixel is returned with no loop.
- **Spin**: `sweep = radians(clamp(Amount, -360, 360))`. For each sample the offset `(x - cx, y - cy)` is rotated by `u_k * sweep` (standard rotation matrix, positive angle rotates clockwise on screen because y points down) and sampled at `(cx, cy) + R(u_k * sweep) * (x - cx, y - cy)`. The symmetric sweep `[-sweep/2, +sweep/2]` averages along the circular arc around Center. A full 360 degree sweep averages the whole ring around Center.
- **Zoom**: `L = clamp(Amount, 0, 360)` pixels. Let `d = (x - cx, y - cy)`, `dist = hypot(d)`, `radial = d / max(dist, 0.0001)`. Each sample is taken at `(x, y) + radial * u_k * L`, i.e. along the radial line through Center with total sweep length `L` pixels centered on the pixel (L/2 toward the center and L/2 away from it). Amount is therefore a pixel length, resolution-independent only in the sense that it is measured in layer pixels. At the exact center `radial = (0, 0)`, so the center pixel remains sharp, which is natural for zoom blur.
- **Sampling**: each sample uses bilinear filtering with clamped edges (`input_*(..., 1.0, 0.0)`) from the premultiplied source; the N premultiplied RGBA samples are averaged and output as premultiplied RGBA. RGB and alpha are blurred together, so semi-transparent edges blur correctly.
- **Quality / Antialiasing**: the int sample count replaces After Effects' Draft/Best quality switch and its internal sample count. Lower values (4-8) are fast and show visible discrete stepping (similar in spirit to AE's grainy Draft quality); 16-32 is the normal range; 64 is the bounded maximum for the render budget. Cost is N x 4 bilinear channel samples per pixel (at most 256 channel samples per pixel).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_type | enum | "Spin" | Spin, Zoom | Spin blurs in arcs around Center; Zoom blurs along radial lines through Center. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Blur center in normalized layer coordinates (0..1 = layer; multiplied by layer width/height). |
| amount | float | 10 | 0..360 (degrees (Spin) / pixels (Zoom)) | Spin: full rotation sweep in degrees around Center. Zoom: full radial blur length in pixels along the line through Center (0 at the exact center). |
| quality | int | 16 | 4..32 (samples) | Number of uniformly spaced samples averaged across the sweep (4..32). Lower values are faster and show discrete steps; higher values are smoother. |

Defaults are NinoCut choices: Type Spin, Center [0.5, 0.5], Amount 10 (10 degrees for Spin or 10 pixels for Zoom), Quality 16 samples. Adobe does not publish numeric defaults or ranges.

## Presets
| Preset | Description |
| --- | --- |
| soft_spin | Light rotational blur around the layer center (15 degrees, 16 samples). |
| motion_spin | Camera-rotation style 60 degree spin blur with 32 samples. |
| extreme_spin | Full 360 degree rotational average around the center at maximum quality (32 samples). |
| zoom_punch | Radial zoom streak of 40 pixels around the center. |
| zoom_offcenter | Off-center zoom blur radiating from the upper-left area. |

## Notes and limitations
- Amount is a single float (0..360) shared by both types: degrees for Spin, pixels for Zoom. Values for Zoom are clamped to 0..360 px in the shader.
- Spin is symmetric around the pixel, so the sign of Amount does not change the result; it is bounded to non-negative values in the manifest.
- Samples outside the layer clamp to edge pixels (no transparent outside), consistent with other NinoCut blur plugins.
- Center is animatable (vec2) and Amount is animatable (float), so the blur can follow a tracked point or ramp in/out.
- Single pass, one bounded loop of at most 64 iterations, no extra passes or buffers.

## Build
`Build.exe --dir plugins\radial_blur --check --json` then `Build.exe --dir plugins\radial_blur --json`.
License MIT. Original NinoCut DSL v3 implementation.
