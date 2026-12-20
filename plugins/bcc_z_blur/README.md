# BCC Z-blur

Clean-room NinoCut remake of the documented **BCC Z-blur** effect (Boris FX Continuum 2027, category BCC Blur). The official docs describe a Z-map driven rack-focus blur ("moves the focal plane through the source image"), a channel from the source clip that can drive the effect, and the controls listed below; the internal formulas, numeric ranges and defaults are not documented and are clean-room choices of this plugin, marked as such.

## Behavior

1. **Depth extraction.** Choose the depth source with `z_layer`: `Z Map` (default) samples the optional `z_map` input when it is connected and falls back to the source clip otherwise; `Source` always reads the source clip. `z_channel` selects the extracted value: `Alpha`, `Red`, `Green`, `Blue` (stored premultiplied channel values 0..1), `Luminance` (Rec.709: 0.2126 R + 0.7152 G + 0.0722 B), `Lightness` ((max + min) / 2) or `Brightness` (max(R, G, B)).
2. **Smooth Z Channel** (optional): averages the extracted channel with a 3x3 binomial kernel `[1 2 1] x [1 2 1] / 16` over nearest-clamped taps at integer offsets (9 taps per pixel; 1 nearest tap when off).
3. **Invert Z Channel**: `z = 1 - z`. **Z Channel Gamma**: `z = clamp(z, 0, 1) ^ z_channel_gamma` (clamped to 0.1..4; default 1).
4. **Focus model.** Depth is mapped to the 0..10 scale (`z10 = z * 10`) and compared with `focal_point` (0..10, default 5):
   - `maxd = max(focal_point, 10 - focal_point)` (largest reachable distance from the focal plane)
   - `h = maxd * depth_of_field / 10` (in-focus half-width)
   - `ramp = maxd - h`
   - `dist = |z10 - focal_point|`
   - `w = smoothstep(h, h + ramp, dist)` when `ramp > 0.0005`, else `w = 0`.
   So `w = 0` inside the in-focus zone (at depth_of_field 10 the whole image is in focus) and `w` rises smoothly to 1 at the farthest depth. Animate `focal_point` to rack focus.
5. **Blur.** `sigma = max_blur * w`. **Blur Aspect Ratio** `a` in -1..1: `rx = sigma * (1 + max(a, 0))`, `ry = sigma * (1 + max(-a, 0))` (positive stretches horizontally, negative vertically; 0 is isotropic). Two bounded kernels are used on premultiplied RGBA with bilinear, clamp-wrapped taps:
   - **Faster** (5-tap cross): center weight 0.4, axial taps (+/-spx, 0) and (0, +/-spy) weight 0.15, with `spx = rx * 1.8257419`, `spy = ry * 1.8257419`. Variance per axis = 0.3 * sp^2, so the Gaussian-equivalent sigma equals `rx` / `ry`.
   - **Smoother** (9-tap 3x3 binomial): center 0.25, edges 0.125, corners 0.0625, with `spx = rx * 1.41421356`, `spy = ry * 1.41421356`. Variance per axis = sp^2 / 2, so the sigma again equals `rx` / `ry`.
6. **Mix With Original**: in Normal view `out = mix(blurred, source, mix_with_original / 100)`; 0 = fully filtered, 100 = source.

## View modes

- `Normal`: final render (steps 1-6).
- `In-Focus Zone`: displays only pixels with `w = 0`; defocused pixels become transparent black `(0, 0, 0, 0)`. Ignores Max Blur and Mix With Original.
- `Z Map`: shows the final depth `z` as opaque grayscale `(z, z, z, 1)`; pixels with `w = 0` (no blur) are colored dark blue `(0, 0, 0.25, 1)`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Normal" | Normal, In-Focus Zone, Z Map | Output mode. |
| blur_type | enum | "Faster" | Faster, Smoother | 5-tap cross vs 9-tap 3x3 binomial blur kernel. |
| z_layer | enum | "Z Map" | Z Map, Source | Depth-map source (optional z_map input with source fallback, or source clip). |
| z_channel | enum | "Luminance" | Alpha, Red, Green, Blue, Luminance, Lightness, Brightness | Channel extracted as depth. |
| max_blur | float | 12 | 0..80 (px) | Gaussian-equivalent sigma at full defocus. 0 = no blur. |
| blur_aspect_ratio | float | 0 | -1..1 | Positive stretches blur horizontally, negative vertically. |
| focal_point | float | 5 | 0..10 (Z) | Center of the focal plane on the 0..10 depth scale. |
| depth_of_field | float | 5 | 0..10 (Z) | In-focus zone width fraction; 0 = razor-thin plane, 10 = all in focus. |
| invert_z_channel | bool | false | bool | Invert depth (z = 1 - z). |
| smooth_z_channel | bool | false | bool | 3x3 binomial smoothing of the Z channel. |
| z_channel_gamma | float | 1 | 0.1..4 | Gamma applied to the depth value. |
| mix_with_original | float | 0 | 0..100 (%) | 0 = filtered, 100 = original source (Normal view). |

## Inputs and output

- Optional input `z_map` (role `map`): RGBA8 image sampled nearest at source pixel coordinates (x, y); if it has different dimensions it is not rescaled (use a source-sized Z map). When absent, or when `z_layer` is `Source`, the source clip drives the depth.
- Output: `"formats": ["rgba8"], "dimensions": "same"`. Single shader pass, premultiplied RGBA.

## Caps, approximations and fuel

- **Z Layer** is simplified to the optional `z_map` input or the source clip (the vendor menu lists timeline layers; NinoCut plugins only see declared inputs and source).
- **Blur kernels** are bounded 5-tap / 9-tap approximations of the vendor's Faster/Smoother blurs, variance-matched to `max_blur` as Gaussian-equivalent sigma. Taps use bilinear sampling with clamp wrapping.
- **Depth channels** are read from stored premultiplied RGBA values; for translucent Z maps RGB-channel depths are therefore premultiplied (opaque maps are unaffected).
- **Smoothing** is a single 3x3 binomial pass (not an unbounded Z-map blur).
- **Caps**: `max_blur` 0..80, `blur_aspect_ratio` -1..1, `focal_point`/`depth_of_field` 0..10, `z_channel_gamma` 0.1..4, `mix_with_original` 0..100.
- **Fuel**: depth extraction costs 1 nearest 4-channel fetch (or 9 when `smooth_z_channel` is on). In Normal view, pixels with defocus sigma <= 0.001 (in focus or `max_blur = 0`) early-out to zero extra samples and return the source. Defocused pixels use 5 (Faster) or 9 (Smoother) bilinear taps = 20 or 36 channel fetches, plus Mix With Original only inside that branch. The diagnostic views cost no blur taps.

## Presets

- `shallow_near`: Focal Point 2.5, Depth of Field 2, Max Blur 20, Smoother.
- `shallow_far`: Focal Point 7.5, Depth of Field 2, Max Blur 20, Smoother.
- `smooth_rack`: Focal Point 4, Depth of Field 6, Max Blur 14, Smoother, Smooth Z Channel on.
- `horizontal_bokeh`: Blur Aspect Ratio 0.6, Max Blur 24, Focal Point 5, Depth of Field 4.
- `vertical_bokeh`: Blur Aspect Ratio -0.6, Max Blur 24, Focal Point 5, Depth of Field 4.
- `z_map_view`: View Z Map.
- `in_focus_view`: View In-Focus Zone.
- `invert_focus`: Invert Z Channel on, Focal Point 5, Depth of Field 3, Max Blur 16, Smoother.
- `half_mix`: Mix With Original 50, Max Blur 16.
