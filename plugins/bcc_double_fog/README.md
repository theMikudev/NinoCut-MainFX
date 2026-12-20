# BCC+ Double Fog

NinoCut MainFX effect `com.themikudev.mainfx.bcc_double_fog` — a clean-room, single-file remake of the documented Boris FX Continuum 2027 effect **BCC+ Double Fog** (BCC Optical Diffusion), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs, presets or assets were used.

## Behavior

BCC+ Double Fog, in the BCC Optical Diffusion category, gives the image a soft, hazy mist. It first applies fog using a vanishing point along the direction of increasing distance, then blooms highlights in a second pass. The research notes list only the View control (Output / Matte); the Fog and Bloom controls below are clean-room choices that implement the documented two-stage behavior.

### Clean-room implementation

A single `rgba8` shader pass containing both stages:

1. Unpremultiplies the source RGB (alpha is preserved untouched).
2. **Fog matte**: for each pixel, `dist = sqrt(((u - vx)/0.5)^2 + ((v - vy)/0.5)^2) / sqrt(2)` in normalized frame coordinates, so `dist = 0` at the vanishing point and `1` at the frame corners when the vanishing point is centered. `fogMatte = fog/100 · smoothstep(0,1, clamp(dist / max(fog_range/100, 0.01), 0, 1))`. `Matte` view shows this matte as premultiplied grayscale.
3. **Fog stage**: `fogged = mix(source, fog_color, fogMatte)`.
4. **Bloom stage** (skipped entirely when `bloom = 0`): each of five nearest clamped taps (centre 0.36, four axis taps 0.16 at spacing `bloom_radius/100 · 0.06 · min(width,height)`, capped at 128 px) is unpremultiplied, measured with Rec.709 luma, thresholded with `clamp((luma - t)/(1 - t), 0, 1)`, shaped with `h²(3 - 2h)`, weighted by alpha and accumulated into a straight blurred highlight layer.
5. **Composite**: the bloom layer is tinted by `bloom_color`, scaled by `bloom/100 · 1.15`, screen-blended over the fogged image, mixed with the original source by `mix_with_original`, clamped and re-premultiplied.

### Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Matte | Effect controls |
| fog | float | 40 | 0..100 (%) | Fog Group |
| fog_color | color | #d6e0ea | color | Fog Group |
| vanishing_point | vec2 | [0.5, 0.5] | 0..1 per axis | Fog Group |
| fog_range | float | 70 | 0..100 (%) | Fog Group |
| bloom | float | 35 | 0..100 (%) | Bloom Group |
| bloom_radius | float | 30 | 0..100 (%) | Bloom Group |
| bloom_threshold | float | 55 | 0..100 (%) | Bloom Group |
| bloom_color | color | #ffffff | color | Bloom Group |
| mix_with_original | float | 0 | 0..100 (%) | Effect controls |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect controls |

### Presets

`neutral`, `light_mist`, `classic_double_fog`, `dense_fog`, `distant_vanishing_point`, `warm_sun_haze`, `cool_night_fog`, `subtle_bloom_only`, `off_center_fog`.

### Fuel / performance

- Neutral early-out: Output view with Fog 0 and Bloom 0 (or Mix = 100) is a zero-tap passthrough; Matte view is a zero-tap diagnostic.
- The bloom loop is skipped when Bloom is 0, so fog-only setups cost zero taps.
- At most 5 nearest taps per channel per pixel, one pass, no intermediate buffers, no persistent state; kernel spacing capped at 128 px.

### Clean-room approximations and limitations

- Only `View` (Output / Matte) is documented on the official page; Fog, Fog Color, Vanishing Point, Fog Range, Bloom, Bloom Radius, Bloom Threshold, Bloom Color and their defaults/bounds are clean-room controls. `Matte` shows the fog distance matte; the bloom stage does not add a second matte channel.
- The radial distance model is a clean-room closed-form ramp along the direction of increasing distance from the vanishing point; it is not depth-aware.
- Bloom is a single 5-tap cross kernel rather than a multi-pass Gaussian, and is computed from the unfogged source highlights before being screened over the fogged result.
- Masking (Mocha/Pixel Chooser), Compare Mode and GPU float rendering are not implemented; `gpu_rendering` is parity-only.
- Output is source-sized RGBA8; alpha is preserved and RGB is processed unpremultiplied.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
