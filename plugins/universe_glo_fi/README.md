# Glo Fi

NinoCut MainFX effect `com.themikudev.mainfx.universe_glo_fi` - a clean-room remake of Maxon/Red Giant **Universe - Glo Fi** (catalog `fx-rg-universe-glo-fi`, category Blurs and Glows, original/legacy glow engine), implemented only from public documentation notes in `research/parts/redgiant_u01.md` / `research/docs/maxon/Blurs-and-Glows-glo-fi.md`. No third-party source code, binaries or presets were used.

## Behavior

A self-animating, fractal-based glow intended for titles and text on alpha or dark footage. Output is premultiplied RGBA8 at source dimensions.

1. **`gf_prep` (rgba32f) - Source Pattern + emission.** Phase `phase = 2*pi*mod(time * speed / loop_duration, 1)` moves the lookup of `fbm2(x * freq + 0.8 cos(phase), y * freq + 0.8 sin(phase), seed 11, 4 octaves)` on a closed circle (seamless loop), `freq = 0.012 * pattern_scale/100` per px. Scale 0 yields a constant 0.5 noise. Pattern: `pat = clamp((0.5 + (n - 0.5)*(1 + pattern_contrast/250)) * pattern_amplitude/100, 0, 1)` (-500 inverts, 500 triples contrast; amplitude raises white levels). Glow Brightness `b` gates the source: `lo = 1 - b/10`, `gate = smoothstep(lo, lo+0.2, pat)` when `pat > lo` and `b > 0` (brightness near 1 -> only the brightest pattern spots; 0 -> no glow). Output = premultiplied source RGB * gate, alpha = max channel. `show_pattern` in the shader recomputes and outputs the grayscale pattern instead.
2. **`gf_blur_h` / `gf_blur_v` (rgba32f) - directional 5-tap blur.** Weights `0.06, 0.24, 0.40, 0.24, 0.06` at offsets `k * step`, `k = -2..2`, `step = blur_radius * 0.5` px (kernel std ~= step ~= sigma). Blur Direction: **Vertical** applies only the V pass, **Horizontal** only the H pass, **Gaussian** (default) both. `step < 0.01` copies the pixel (early-out).
3. **`gf_diffuse` (rgba32f) - secondary diffuse glow source.** 5-tap cross blur (center 0.36, axial 0.16 at +/- diffuse_radius*0.5 px) of `gf_blur_v` RGB; alpha stores its luminance. `diffuse_radius = 0` copies the input.
4. **`shader`**:
   - **Primary glow**: P = `gf_blur_v` RGB; if Glow Size > 0.5, a 5-tap cross halo (center 0.36, axial 0.16 at +/- glow_size*0.6 px) is mixed into P by glow_size/100. `lum = luma(P)`; `inner = smoothstep(0.03, 0.45, lum)`; color = mix(First Color, Second Color, inner); primary = color * lum * boost * 2.0 (lum and boost 0 -> none).
   - **Diffuse**: `dl` = luminance of `gf_diffuse`; `dcol = mix(white, source straight RGB, diffuse_color_from_main/100)`; diffuse = dcol * dl * (diffuse_mix/100) * 2.0.
   - **Mask**: optional parametric mask spanning Point A and Point B (normalized, default [0.25,0.25]-[0.75,0.75]): half extents `|B-A|/2 + radius/200`; ellipse distance `1 - hypot((u-cx)/hx, (v-cy)/hy)` or rectangle distance `min((hx-|u-cx|)/hx, (hy-|v-cy|)/hy)`; `f = feather_size/100*0.5`, shift `(feather_direction/100)*f*0.5`, mask = `smoothstep(-f, f, d+shift)` (sharp `step(0,d)` at f=0); Invert flips. `show_masked_area` outputs the matte (white if Use Mask is off).
   - **Composite**: G = (primary + diffuse) * mask, glow alpha Ag = clamp(max(G)); backdrop = source premultiplied RGBA (alpha As). Output uses standard premultiplied blend compositing `(1-As)G + (1-Ag)S + As*Ag*B(S/As, G/Ag)` with Normal, Add (default), Screen, Overlay, Soft Light, Multiply, Lighten, Darken; alpha = `Ag + As - Ag*As`; RGB clamped to alpha.

### Clean-room approximations and limitations

- Docs list the controls and examples (4 s loop, Speed 3.0/20.0, Scale 100/1000%, Contrast -500/0/500, Blur Radius 0..200, Boost default 1.8 with 0.5/3.5 examples, Feather Direction -100..100, Diffuse Color from Main 0=white/100=source) but publish no algorithm, noise, defaults or color values. The fractal pattern, threshold mapping of Glow Brightness, 5-tap kernels, 5-tap Glow Size halo, 5-tap diffuse cross, luminance colorization, gradient positions (inner 0.03..0.45), energy factor 2.0, mask geometry, default colors and blend-mode list are original clean-room choices.
- Blur Direction reuses a single 5-tap pass per axis; Vertical/Horizontal are one-directional blurs, Gaussian uses both.
- Diffuse is computed from the blurred primary emission (not raw source), so it glows with the pattern; the source only drives its color (Diffuse Color from Main).
- Show Pattern recomputes the fractal in the shader, so it is mutually exclusive with the glow/glow-mask previews (pattern wins).
- The mask is purely parametric (Point A/B); there is no external matte input.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| loop_duration | float | 4 | 0.1..60 | Source Pattern |
| speed | float | 3 | 0..50 | Source Pattern |
| pattern_scale | float | 100 | 0..1000 | Source Pattern |
| pattern_amplitude | float | 100 | 0..300 | Source Pattern |
| pattern_contrast | float | 0 | -500..500 | Source Pattern |
| show_pattern | bool | false | bool | Source Pattern |
| glow_brightness | float | 4 | 0..10 | Modify the Effect |
| glow_size | float | 30 | 0..100 | Modify the Effect |
| blur_radius | float | 20 | 0..200 | Modify the Effect |
| blur_direction | enum | Gaussian | Vertical / Horizontal / Gaussian | Modify the Effect |
| first_color | color | #ff7a3d | bool | Modify the Effect |
| second_color | color | #fff4d6 | bool | Modify the Effect |
| boost | float | 1.8 | 0..10 | Modify the Effect |
| diffuse_radius | float | 12 | 0..100 | Modify the Effect |
| diffuse_mix | float | 30 | 0..100 | Modify the Effect |
| diffuse_color_from_main | float | 50 | 0..100 | Modify the Effect |
| blend_mode | enum | Add | Normal / Add / Screen / Overlay / Soft Light / Multiply / Lighten / Darken | Modify the Effect |
| use_mask | bool | false | bool | Mask |
| show_masked_area | bool | false | bool | Mask |
| mask_shape | enum | Elliptical | Elliptical / Rectangular | Mask |
| invert_mask | bool | false | bool | Mask |
| point_a | vec2 | [0.25,0.25] | bool | Mask |
| point_b | vec2 | [0.75,0.75] | bool | Mask |
| mask_radius | float | 10 | 0..100 | Mask |
| feather_size | float | 25 | 0..100 | Mask |
| feather_direction | float | 0 | -100..100 | Mask |

## Inputs and output

- Implicit `source` RGBA8 premultiplied only; no extra inputs.
- Output: `rgba8`, same dimensions as the source; premultiplied RGBA8.

## Presets

`default_glow`, `nostalgic_shift`, `neon_pulse`, `vertical_beams`, `clean_title`, `masked_halo`.

## Fuel and performance

5 passes total (`gf_prep`, `gf_blur_h`, `gf_blur_v`, `gf_diffuse`, `shader`). Per pixel: 1 `fbm2` (4 octaves) in prep; 5 bilinear taps x 4 channels in each active blur pass; 5 bilinear taps x 3 channels in diffuse (radius > 0); shader adds 5 halo taps x 3 channels when Glow Size > 0.5. Early-outs: empty horizontal/vertical blur copies instead of sampling, zero radius copies, Glow Size <= 0.5 skips halo, brightness 0 gates emission off in prep. All kernels are <= 5 taps (H, V, diffuse cross, glow-size halo).

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_glo_fi' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_glo_fi' --out 'D:\fx\ninocut-fx-test\wave8\universe_glo_fi\plugin.wasm' --no-package --json
```

License MIT.
