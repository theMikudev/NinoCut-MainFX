# BCC Glow Edges

NinoCut MainFX effect `com.themikudev.mainfx.bcc_ice_halos` - a clean-room remake of the documented Boris FX Continuum 2027 **BCC+ Glow Edges** (category BCC Lights), implemented only from public research notes (`research/parts/third_continuum.md`) and the published control list. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Singles out lines and edges in an image, then applies glow only there for a stylized look. A 4-neighbour luminance gradient builds an **Edge** matte (**Edge Group Brightness**, **Edge Group Blur**); the blurred matte is bloomed by **Blur X / Blur Y / Blur Gang** and multiplied by the local edge/source color, then tinted by **Color** and **Brightness**, blended with **Add** or **Screen**, optionally placed **under the source**, blended back with **Mix with Original**, or inspected raw via **View = Edge**.

### Documented controls (research basis)

The research notes list 15 controls/notes in 4 groups: **Effect controls** - View (Output, Edge); **The Glow Group** - Blend (Add, Screen), Brightness, Blur X, Blur Y, Blur Gang, Color; **The Edge Group** - Brightness, Blur; **The Alpha Group** - Glow From Alpha, Glow Under Source, Mix with Original, GPU Rendering (Default, 16 Bit Float, 32 Bit Float, Disabled). Numeric defaults, ranges, edge detector and blur kernels are not documented; every default, range, formula and preset below is an explicit clean-room choice.

### Clean-room formulas and defaults

1. **Edge matte** (`ge_edge`, rgba32f). Premultiplied Rec.709 luminance `L = 0.2126 R + 0.7152 G + 0.0722 B`. Central differences from 4 neighbour samples (`dx = ±1, dy = ±1`): `gx = 0.5*(L(x+1,y) - L(x-1,y))`, `gy = 0.5*(L(x,y+1) - L(x,y-1))`, `mag = hypot(gx, gy)`. Scalar matte `m = clamp((mag*3.2 - 0.004) * EdgeBrightness/100, 0, 1)`, stored in r/g/b (a = 1). Using premultiplied luminance makes alpha cut-out silhouettes count as edges and transparent pixels emit no edges.
2. **Edge Group Blur** (`ge_eb_h`, `ge_eb_v`, rgba32f). Single-channel separable 3-tap Gaussian blur of the matte with target sigma `s = EdgeBlur/2` px, implemented as nearest-pass taps with weights 0.25/0.50/0.25 at offsets `±s*sqrt(2)` (exact variance s^2). When `s <= 0.25` px both passes copy the previous pass with a single zero-offset tap. Only the scalar matte travels through these two passes.
3. **Horizontal glow and emission color** (`ge_glow_h`, rgba32f). The blurred edge matte is sampled at 3 nearest taps along x (weights 0.25/0.50/0.25, offsets `±BlurX/2*sqrt(2)`) with a single-tap copy when sigma <= 0.25 px. At the current pixel, emission color = mix(source straight RGB, source alpha, GlowFromAlpha/100); on non-opaque pixels it is further blended toward white by `1 - sourceAlpha`, so glows that spill outside alpha cut-outs stay visible and are tinted by the Glow Color parameter. Pass output: RGB = emission color * blurred matte, alpha = blurred matte.
4. **Vertical glow blur** (`ge_glow_v`, rgba32f). RGBA 3-tap nearest Gaussian blur of `ge_glow_h` with sigma = BlurY/2 px; Blur Gang substitutes Blur X for the vertical axis. Copied through when sigma <= 0.25 px. Blurring premultiplied RGB and matte together keeps colors weighted by the edge matte.
5. **Tint and energy.** Blurred glow RGB `G` is multiplied by `Color.rgb * Color.a * Brightness/100` and clamped to E (0..1 per channel). Glow coverage `aG = max(E.r, E.g, E.b)`; straight glow color = `E / max(aG, eps)`.
6. **Front composite.** Blend source straight RGB with straight glow per **Blend**: Add `base+glow`, Screen `1-(1-base)(1-glow)`. Combined alpha `outA = clamp(srcA + aG*(1-srcA), 0, 1)`; front premultiplied result = blended straight RGB * outA.
7. **Under-source composite.** Behind premultiplied result = `srcStraight*srcA + E*(1-srcA)`; Glow Under Source U/100 interpolates premultiplied front and behind results, then divides by outA to get straight color. At U = 100 the glow is hidden behind opaque source pixels and only shows through transparent/low-alpha areas.
8. **Mix with Original & alpha.** `mx = MixWithOriginal/100`; final alpha = `mix(outA, srcA, mx)`, straight RGB = `mix(resultStraight, srcStraight, mx)`, output premultiplied RGBA8. At 100 the original input is restored exactly.
9. **Edge view.** Outputs the edge matte after Edge Group Blur (`ge_eb_v`) as grayscale premultiplied by source alpha (`matte * srcA`, alpha = srcA).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Edge | Effect controls |
| blend_mode | enum | Screen | Add, Screen | The Glow Group |
| brightness | float | 150 | 0..500 (%) | The Glow Group |
| blur_x | float | 24 | 0..200 (px) | The Glow Group |
| blur_y | float | 24 | 0..200 (px) | The Glow Group |
| blur_gang | bool | true | bool | The Glow Group |
| color | color | #ffffff | color | The Glow Group |
| edge_brightness | float | 150 | 0..500 (%) | The Edge Group |
| edge_blur | float | 2 | 0..100 (px) | The Edge Group |
| glow_from_alpha | float | 0 | 0..100 (%) | The Alpha Group |
| glow_under_source | float | 0 | 0..100 (%) | The Alpha Group |
| mix_with_original | float | 0 | 0..100 (%) | The Alpha Group |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | The Alpha Group |

No extra inputs.

## Presets

`neon_contours`, `hot_add`, `soft_screen`, `under_source`, `wide_bloom`, `razor_lines`, `mono_pencil`, `edge_view`.

## Alpha

Input/output are premultiplied RGBA8 at source dimensions. Output alpha is source alpha plus glow coverage (reduced by Mix with Original); RGB is always premultiplied by final alpha. Glow Under Source uses a physically ordered behind-composite when 100 and blends premultiplied front/behind results in between. Edge view keeps source alpha and premultiplies the grayscale matte by it. Transparent source pixels receive a white emission fallback tinted by Color, so glow spreads outside cut-outs instead of vanishing.

## Fuel and limits

Five rgba32f passes plus shader (limit 8), compact nearest taps only (no bilinear filtering): `ge_edge` 12 source channel reads (4 neighbours x 3 channels; centre RGBA is free); `ge_eb_h` and `ge_eb_v` 3 single-channel nearest pass reads each; `ge_glow_h` 3 single-channel nearest pass reads plus the centre source channels; `ge_glow_v` 3 nearest taps x 4 channels; shader either 4 source + 1 edge matte read (Edge view) or 4 source + 4 glow reads. Every blur pass early-copies with one zero-offset tap when its sigma <= 0.25 px (Edge Blur <= 0.5 px, Blur X or Blur Y <= 0.5 px with gang). No loops, buffers, state or extra inputs. Designed for the SDK 1.8.0 fuel budget `min(2,000,000,000, 200,000,000 + pixels*1024)`; fuel was not measured in a render because this wave used build-only validation (no CLI renders were run).

## Approximations

- The gradient edge detector, coefficient 3.2, 3-tap nearest-sampled Gaussian blurs (sigma = slider/2), brightness/tint equations, under-source compositing and Glow From Alpha interpretation are clean-room choices; the real BCC Glow Edges kernel is undocumented and results are not pixel-identical.
- Edge Group Blur blurs the scalar edge matte before emission color is assigned, so the glow inherits the local source color at each bloomed pixel rather than exact per-edge color; transparent regions use a white fallback tinted by Glow Color.
- `gpu_rendering` is parity-only.

## Build

`Build.exe --dir plugins\bcc_glow_edges --check --json` then `Build.exe --dir plugins\bcc_glow_edges --out D:\fx\ninocut-fx-test\wave9\bcc_glow_edges\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
