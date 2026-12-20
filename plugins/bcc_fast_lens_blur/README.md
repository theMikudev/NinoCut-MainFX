# BCC Fast Lens Blur

NinoCut MainFX clean-room remake of Boris FX Continuum 2027 **BCC Fast Lens Blur** (catalog BCC Blur), built only from the public control descriptions in `research/parts/third_continuum.md`. No Boris FX source, presets, binaries or internal formulas were used; Boris FX and Continuum are trademarks of Boris FX, Inc. and this plugin is not affiliated with or endorsed by Boris FX.

The original filter uses OpenCL to reproduce a lens-blur / rack-focus bokeh look: out-of-focus highlights adopt the diaphragm's shape (round wide open, multi-sided when stopped down) with adjustable highlight boost, optional depth-map focus and highlight noise. This implementation uses a compact 9-tap nearest-neighbour iris kernel designed for NinoCut 1.8.0 fuel limits.

## Behavior and formulas (clean-room)

- **Kernel.** For every pixel, one center tap plus 8 taps at 45-degree steps on the iris boundary are sampled with `filter = 0` (nearest) and clamped edges. Direction `k = 1..8` has fixed angle `(k-1)*45 deg`, rotated by Iris Rotation.
- **Iris shape.** Circle gives radius factor 1. For N sides (3..16), `P(ang) = cos(pi/N) / cos(mod(ang, 2*pi/N) - pi/N)` (inscribed regular polygon, factor between `cos(pi/N)` and 1). With Curvature `c = iris_curvature/100`:
  - `c >= 0`: `mix(P, 1, c)` (positive values round the polygon toward a circle; 100 = circle).
  - `c < 0`: `P * max(0.2, 1 + 0.45*c*cos(N*ang))` (sharpens corners and bulges edge midpoints for a diamond-like iris).
- **Radius and scale.** `radius = iris_scale * defocus_scale`, with horizontal extent `radius * scale_x` and vertical extent `radius * scale_y`. Without Z Map (or below 0.25 px) the filter is a zero-tap passthrough.
- **Bokeh weights.** Let `b = bokeh/100` (-1..1) and `s = bokeh_shading/100` (0..1). Base center weight `clamp(0.2 + 0.25*b - 0.18*s, 0, 0.55)` is multiplied by Quality: Normal 1.0, Sharp 0.55, Sharper 0.2. The remaining weight is split equally over the 8 perimeter taps: `w_center + 8*w_perimeter = 1`. At `bokeh = -100` with shading 0 the center tap is skipped, producing ring bokeh.
- **Highlight boost (applied per tap before convolution).** With tap luma `L = 0.2126 R + 0.7152 G + 0.0722 B` (premultiplied), threshold mask `o = smoothstep(T - f, T + f, L)` where `T = highlight_threshold/100` and `f = 0.25 * boost_soften/100` (minimum 0.0001), `k = (highlight_boost/100) * o^gamma * nmod`. Boost/Sup Mode:
  - **RGB Max:** `c' = c * (1 + k)`.
  - **RGB Glow:** `c' = c + k * (1.15*c + 0.35*(c - L))` (brighter and more saturated).
  - **Luma Boost to White:** `c' = mix(c, 1, clamp(k, 0, 0.98))`.
  - **Luma:** `c' = c * (1 + k * L)`.
  Suppress Threshold `S` > 0 first damps shadows: `damp = 1 - 0.35 * (1 - smoothstep(0, S, L))`.
- **Noise.** One deterministic `noise2` lookup per output pixel (skipped when Noise Intensity = 0): `nmod = 1 + 1.5 * (noise_intensity/100) * (noise - 0.5)`, evaluated at `(x+0.5)/width * noise_scale * noise_stretch`, `(y+0.5)/height * noise_scale`, seeded by Noise Seed. It modulates the highlight boost `k` across all taps.
- **Z Map.** The optional `z_map` input (resampled nearest to the source grid) or, if omitted, the source itself supplies the selected Z Channel: Luminance, Alpha, Red, Green, or Blue. With Smoothness > 0 a 5-tap cross (center + 4 cardinal neighbors, probe radius `1 + 6*smoothness/100` px) is averaged; Smoothness = 0 uses a single center read. Then `z = 1 - z` if Invert Z, and `z = z^z_gamma`. Let `F = focal_point`, `D = depth_of_field`, `maxd = max(F, 1-F)`, `band = D*maxd`. Focus weight `w = smoothstep(0, 1, clamp((|z-F| - band) / max(maxd - band, 0.001), 0, 1))`. Side scale is Near Scale when `z < F`, else Far Scale. `defocus_scale = w * (1 + side_scale)`; an in-focus pixel passes through with zero taps.
- **Diagnostic views.** `view_iris` renders a centered grayscale iris on black using `radius = max(4, iris_scale)` px and Quality-controlled edge width (0.07 / 0.035 / 0.015) plus Bokeh Shading/Bokeh core shading. When View Iris is off: **View Focus Map** outputs `1 - w` (white = in focus), **View Z Map** outputs processed `z` (opaque gray), **Mask Defocused Pixels** overlays ruby red `(1, 0.1, 0.2)` at `0.65*w` over the source. Diagnostic views ignore Mix with Original.
- **Alpha and mixing.** Taps are premultiplied RGBA. With Blur Alpha on, alpha accumulates with the same weights as RGB. With Blur Alpha off, source alpha is preserved and filtered RGB is clamped to it. Mix with Original blends filtered and source RGBA linearly (`mix_with_original/100`); RGB is always clamped to `[0, output_alpha]` and finally RGBA is clamped to 0..1 for RGBA8 output.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| quality | enum | Normal | Normal, Sharp, Sharper | Effect controls |
| iris_scale | float | 12 px | 0..100 | Effect controls |
| scale_x / scale_y | float | 1 / 1 | 0.1..4 | Effect controls |
| blur_alpha | bool | true | bool | Effect controls |
| gamma | float | 1 | 0.1..4 | Effect controls |
| view_iris | bool | false | bool | Effect controls |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect controls |
| iris_shape | enum | Circle | Circle, 3 Sides .. 16 Sides | Iris |
| iris_curvature | float | 0 | -100..100 | Iris |
| iris_rotation | float | 0 deg | -180..180 | Iris |
| bokeh | float | 0 | -100..100 | Iris |
| bokeh_shading | float | 0 | 0..100 | Iris |
| z_mode | enum | Off | Off, On, View Focus Map, View Z Map, Mask Defocused Pixels | Z Map |
| z_channel | enum | Luminance | Luminance, Alpha, Red, Green, Blue | Z Map |
| z_invert | bool | false | bool | Z Map |
| z_smoothness | float | 0 | 0..100 | Z Map |
| focal_point | float | 0.5 | 0..1 | Z Map |
| depth_of_field | float | 0.25 | 0..1 | Z Map |
| z_gamma | float | 1 | 0.1..4 | Z Map |
| near_scale / far_scale | float | 0.5 / 1 | 0..2 | Z Map |
| noise_intensity | float | 0 | 0..100 | Noise |
| noise_scale | float | 6 | 1..20 | Noise |
| noise_stretch | float | 1 | 0.25..4 | Noise |
| noise_seed | float | 0 | 0..100 | Noise |
| boost_mode | enum | RGB Max | RGB Max, RGB Glow, Luma Boost to White, Luma | Highlights |
| highlight_boost | float | 0 | 0..400 | Highlights |
| highlight_threshold | float | 70 | 0..100 | Highlights |
| suppress_threshold | float | 0 | 0..100 | Highlights |
| boost_soften | float | 20 | 0..100 | Highlights |
| mix_with_original | float | 0 | 0..100 | Blur Map |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| z_map | map | no | Optional depth map sampled nearest (resampled to the source grid). When absent, the selected Z Channel is read from the source. |

## Presets

`soft_circle`, `hex_bokeh`, `anamorphic_oval`, `ring_bokeh`, `iris_preview`, `z_focus_pull`, `noisy_bokeh`.

## Defaults, approximations and limits

- The official page describes 36 controls across 6 groups but publishes no numeric defaults, ranges or internal formulas. All numeric defaults/ranges and kernel formulas above are clean-room NinoCut choices.
- **Compact kernel:** the true lens convolution is replaced by 1 center + 8 perimeter nearest taps. Small iris radii can repeat the same nearest source pixel across taps; increase Iris Scale (roughly 8-40 px) or use Quality Sharp/Sharper for crisper ring energy. There is no full-resolution kernel integration; View Iris is a procedural shape preview, not a sample of the real bokeh convolution.
- **Omitted/simplified vendor controls:** Z Layer selection is represented by the optional `z_map` input (with source fallback); the Blur Map group's Blend Mode / Blend Mix are omitted (Mix with Original is implemented); Noise Blur is omitted (noise is sampled once per output pixel and applied to highlight boost). Show Iris Widget and Mocha/Pixel Chooser/Compare host controls are not declared. GPU Rendering is accepted as a host-only no-op.
- **Highlight noise** modulates the highlight boost amount per pixel, not individual tap colors inside the convolution.
- **Fuel:** default path (Z off, view off) is 9 nearest taps x 4 channels = 36 channel reads. If the center weight is zero, the center tap is skipped (32 reads). Early-outs: zero/tiny radius, Z focus weight 0, or Mix = 100% cost 4 source reads. Z Map On adds 4 reads (Smoothness 0) or 20 reads (5-tap cross). Noise adds one `noise2` when enabled. No bilinear/bicubic filtering is used.
