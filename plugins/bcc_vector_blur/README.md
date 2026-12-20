# BCC+ Vector Blur

NinoCut MainFX clean-room remake of Boris FX Continuum 2027 **BCC+ Vector Blur** (catalog BCC Blur), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source, presets or internal formulas were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

The documented filter moves pixels along a vector field to create complex directional blur and streaking; direction and length can vary independently through the image. This plugin generates that field per pixel from an optional `vector_map` image (or the source itself) and averages 9 nearest taps along the vector.

## Behavior and formulas (clean-room)

- **Map probes.** The scalar map comes from `vector_map` (resampled nearest to the source grid, clamped) or, if that optional input is absent, from the source. Base Map On selects the scalar channel `m` in 0..1: **Red, Green, Blue, Alpha, Luminance** (Rec.709 luma), **Hue** (0..1 HSV hue), **Saturation** (HSV `(max-min)/max`). Probes are nearest with clamped wrap.
  - **Value** type with Map Softness = 0: one probe at the current pixel. With Map Softness > 0: a 5-tap cross average `m = (m_center + m_left + m_right + m_up + m_down)/5`, neighbours at offset `1 + 0.5*Map Softness` px.
  - **Gradient** type: five probes at center and `(+/-step, 0)`, `(0, +/-step)` with `step = 1 + Map Softness` px. Central differences `gx = (m_right - m_left)/(2*step)`, `gy = (m_down - m_up)/(2*step)`, gradient magnitude `g = hypot(gx, gy)`. Wider step approximates a softer map.
- **Vector direction and base magnitude.**
  - **Value:** angle `theta = radians(Angular Offset) + 2*pi*Cycles*m`; base magnitude 1.
  - **Gradient:** `theta = atan2(gy, gx) * Cycles + radians(Angular Offset)`; gradient flattening `g_eff = g / (1 + 8*Flattening*g)`, base magnitude `clamp(8*g_eff, 0, 1)`. Cycles = 1 is the pure gradient direction; larger values wrap direction more often. Flattening compresses strong gradient peaks so displacement is more uniform.
- **Bias and Falloff (both types).** Peak value `peak = 0.5*(1 + Bias)` (Bias -1..1 shifts peak from map value 0 to 1), normalization `den = max(peak, 1-peak)`, distance `d = |m - peak| / den`. Attenuation `a = clamp(1 - Falloff*d, 0, 1)`. For Gradient, `m` is the center map value. Final vector strength `s = clamp(base_magnitude * a, 0, 1)` and displacement length `L = Blur Length * s` pixels.
- **Vector sampling (Output view).** Vector `(vx, vy) = (L*cos(theta), L*sin(theta))`. Nine taps at `u = k/8 - 0.5` for `k = 0..8` sample the premultiplied source nearest (`filter = 0`) at `(x + vx*u, y + vy*u)`. Output is the unweighted average over counted taps.
- **Edge Mode.**
  - **Transparent:** out-of-frame taps contribute zero, but each still increments the denominator (9), so RGB and alpha fade toward transparent at borders.
  - **Repeat** (default): out-of-frame coordinates clamp to the edge pixel (extends edges).
  - **Reflect:** sample coordinates mirror at edges.
  - **Wrap:** sample coordinates tile from the opposite edge.
  - **Ignore:** out-of-frame taps are dropped and the average is renormalized over the remaining in-frame taps.
- **Prism Enable.** When enabled, each tap RGB is multiplied by a distance tint for `d = 2*|u|` in 0..1: short weight `clamp(1 - 2d, 0, 1)`, long weight `clamp(2d - 1, 0, 1)`, mid weight `clamp(1 - short - long, 0, 1)`; tint = Short Color*short + Mid Color*mid + Long Color*long. The center tap (d = 0) therefore gets Short Color, taps at d = 0.5 get Mid Color, and the two end taps (d = 1) get Long Color; alpha is never tinted. Colors are clamped 0..1. Tinting is applied without brightness compensation (dark colors darken the streak).
- **Blend Mode / Blend Mix.** Filtered RGB (top) is composited with the source RGB (base) via 12 clean-room modes (Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Difference, Soft Light, Hard Light, Color Dodge, Color Burn): `mix(filtered, blend(source, filtered, mode), blend_mix)`. Alpha stays filtered alpha. Normal or Blend Mix 0 leaves filtered RGB unchanged.
- **Mix with Original.** Final RGBA `mix(result, source, mix_with_original/100)`. Output RGB is clamped to `[0, output_alpha]`; alpha and RGB clamped 0..1 for RGBA8.
- **Views.** **Output** (default) renders the blur. **Processed Map** outputs opaque gray = vector strength `s` (0..1). **Vectors** outputs an opaque RGB direction wheel `(0.5+0.5*cos(theta), 0.5+0.5*cos(theta-120deg), 0.5+0.5*cos(theta+120deg)) * s`. Views ignore Blend Mode/Blend Mix/Mix with Original and Prism.
- **Early-outs.** Output view with `blur_length < 0.001` or `mix_with_original >= 99.999%` returns the source with zero map probes and zero blur taps. If vector length `L < 0.001` (zero strength) output returns source after probes with zero blur taps.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Processed Map, Vectors | Effect controls |
| vector_type | enum | Value | Value, Gradient | Effect controls |
| blur_length | float | 16 px | 0..100 | Effect controls |
| angular_offset | float | 0 deg | -180..180 | Effect controls |
| bias | float | 0 | -1..1 | Effect controls |
| falloff | float | 0.5 | 0..1 | Effect controls |
| cycles | float | 1 | 0.125..8 | Effect controls |
| gradient_flattening | float | 0.25 | 0..1 | Effect controls |
| edge_mode | enum | Repeat | Transparent, Repeat, Reflect, Wrap, Ignore | Effect controls |
| base_map_on | enum | Luminance | Red, Green, Blue, Alpha, Luminance, Hue, Saturation | Vector Map |
| map_softness | float | 0 px | 0..20 | Vector Map |
| prism_enable | bool | false | bool | Prism Group |
| short_color | color | #ff5a5a | RGBA color | Prism Group |
| mid_color | color | #ffffff | RGBA color | Prism Group |
| long_color | color | #4aa8ff | RGBA color | Prism Group |
| blend_mode | enum | Normal | Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Difference, Soft Light, Hard Light, Color Dodge, Color Burn | Prism Group |
| blend_mix | float | 0 | 0..100 | Prism Group |
| mix_with_original | float | 0 | 0..100 | Prism Group |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Prism Group |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| vector_map | map | no | Optional RGBA8 vector map read through Base Map On. Resampled nearest to the source grid with clamped sampling; supply with `--effect-input vector_map=<image>`. When absent, the source image is analyzed. |

## Presets

`value_swirl`, `gradient_streak`, `prism_trails`, `soft_value`, `gradient_wrap`, `transparent_blur`, `screen_composite`, `processed_map_view`, `vectors_view`.

## Defaults, approximations and limits

- The official page lists 20 controls across 3 groups and states the Value/Gradient semantics only qualitatively. All numeric defaults, ranges and formulas above are clean-room choices: the vendor does not document how a scalar channel becomes a Vector Type Value vector, how Cycles modulates gradient direction, or the units of Bias/Falloff/Gradient Flattening/Length. This plugin defines them explicitly as above.
- **Vendor Vector Map / Base Map On** layer selection maps to the optional `vector_map` input; if omitted, the source is analyzed (so the filter remains usable standalone). The Prism Enable option is implemented as a distance tint across the blur taps, not as optical channel separation; alpha is untinted.
- **Blend Mode** is a clean-room 12-mode subset of the vendor's 24 modes; the vendor mode names are not published. GPU Rendering is accepted as a host-only no-op. Mocha/PixelChooser/Compare host controls are not declared.
- **Sparse sampling:** only 9 taps span the vector, so large Blur Length can show discrete ghost taps; keep Blur Length moderate (roughly 8-40 px) or use low-gradient maps for smooth streaks. Gradient is a nearest central difference at stride 1+Map Softness, not a full pre-blur; Value smoothing is a 5-tap cross when Map Softness > 0. Edge modes use nearest sampling only; no bilinear filtering.
- **Fuel:** probe loop = 1 sample (Value, Map Softness 0) or 5 samples (Gradient or Value softness > 0), each 4 channel reads = 4 or 20 reads; channel selection uses branches. Active Output adds 9 nearest source taps x 4 channels = 36 reads (40 or 56 total). Processed Map/Vectors views use only probes (4 or 20 reads) and no blur taps. Early-outs: Output blur_length ~0 or Mix 100% = 0 probes, 0 taps; zero vector length = probes only. Transparent/Ignore skip out-of-frame tap accumulation but still iterate 9 times.
