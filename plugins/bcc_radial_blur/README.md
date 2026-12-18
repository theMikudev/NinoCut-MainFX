# BCC+ Radial Blur

NinoCut MainFX effect `com.themikudev.mainfx.bcc_radial_blur` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Radial Blur** (catalog `fx-bcc-bcc-blur-bcc-radial-blur`, category BCC Blur), implemented only from public research notes and control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior
Creates a blur around a specific point, simulating a zooming (**Radial Amount**) or rotating (**Rotation Amount**) camera. Each pixel averages bilinear premultiplied samples taken along a combined zoom + rotation trajectory around **Center**, weighted by the selected **Blur Type** kernel, modulated by **Falloff**, sampled according to **Edge Mode**, then optionally composited through **Blend Mode** / **Apply Mix** and faded with **Mix with Original**. Everything is computed in one closed-form shader pass with at most 24 bilinear taps per pixel.

### Research basis and clean-room choices
The official documentation documents 12 controls (Blur Type, Center, Radial Amount, Rotation Amount, Falloff, Smooth Mode, Smoothness, Edge Mode, Blend Mode, Apply Mix, Mix with Original, GPU Rendering) and the mode names listed below, but not the internal formulas, numeric defaults, ranges, units or ordering. The following clean-room math and defaults are exact for this plugin:

1. **Geometry** — `C = (cx * W, cy * H)` with `(cx, cy) = center`; pixel relative vector `d = (x - cx, y - cy)`, radius `r = hypot(d)`; `Rmax` = distance from `C` to the farthest frame corner (at least 1 px).
2. **Falloff weight** — `F = falloff / 100`, `t = clamp(r / Rmax, 0, 1)`. If `F > 0.001`: `wf = 1 - smoothstep(1 - F, 1, t)`, else `wf = 1`. The interior up to radius `(1 - F) * Rmax` gets full blur strength and the outer band fades smoothly to zero at `Rmax`; larger Falloff widens the transition and therefore softens the edge. Where `wf = 0` every sample equals the pixel itself.
3. **Tap count** — Automatic: `N = clamp(round(6 + 0.18 * E), 6, 24)` with blur extent `E = max(radial_amount, radians(rotation_amount) * Rmax)` in pixels. Manual: `N = clamp(round(4 + 0.20 * smoothness), 4, 24)`. Smoothness is ignored in Automatic mode. The hard cap is 24 taps.
4. **Trajectory** — midpoint nodes `u_i = (2*i + 1 - N) / N` for `i = 0..N-1` (all inside `(-1, 1)`), scaled strength `s_i = u_i * wf`. Radial zoom shift `radial_amount * s_i` pixels along the unit radial direction `d / r` (zero at `r < 1e-4`, so the exact center has no radial displacement). Rotation angle `theta_i = radians(rotation_amount) * s_i` (positive = clockwise on screen in y-down pixel coordinates). Sample coordinate:
   `Q_i = C + R(theta_i) * (d + (d / r) * radial_amount * s_i)`.
   Rotation is advanced with the exact angle recurrence `cs' = cs*cos(step) - sn*sin(step)`, `sn' = cs*sin(step) + sn*cos(step)` (only two cos/sin pairs per pixel).
5. **Blur Type kernels** (all normalized by the sum of weights; all taps use bilinear source sampling):
   - **Box** — `w = 1`.
   - **Pyramid** (default) — tent kernel `w = 1 - |u|`.
   - **Pyramid Smoother** — cubic B-spline on `|u| <= 1` (a tent convolved with a tent, i.e. an extra smoothing pass over Pyramid): `w = 2/3 - u^2 + 0.5 * |u|^3`.
   - **Gaussian** — truncated Gaussian `w = exp(-0.5 * (u / 0.45)^2)`.
6. **Edge Mode** — **Repeat** (default): out-of-frame samples wrap (wrap = 1). **Reflect**: out-of-frame samples mirror (wrap = 2). **Transparent**: samples whose bilinear coordinates fall outside the pixel-center rectangle `[0, W-1] x [0, H-1]` contribute zero (transparent black); weights are not renormalized, so borders fade toward transparent.
7. **Blend Mode + Apply Mix** — filtered and source colors are unpremultiplied, the per-channel separable blend `B(source, filtered)` is computed, and the composite is `mix(filtered, B * filtered_alpha, apply_mix / 100)` in premultiplied RGB with filtered alpha kept. **Normal** (default) uses the filtered image alone; Apply Mix has no effect when Blend Mode is Normal and Blend Mode has no effect when Apply Mix is 0. Blend functions: Add `min(1, s + f)`, Multiply `s * f`, Screen `s + f - s * f`, Overlay `s < 0.5 ? 2*s*f : 1 - 2*(1-s)*(1-f)`, Soft Light (Pegtop) `(1 - 2*f)*s^2 + 2*f*s`, Darken `min(s, f)`, Lighten `max(s, f)`, Difference `|s - f|`, Exclusion `s + f - 2*s*f` (with `s` = straight source, `f` = straight filtered).
8. **Mix with Original** — `k = mix_with_original / 100`, output = `mix(composite, source, k)` applied to premultiplied RGB and alpha: 0 = full filtered effect, 100 = untouched original source.
9. **Order** — blur samples → divide by weight sum → Blend Mode / Apply Mix → Mix with Original → premultiplied RGBA8 clamp.
10. **GPU Rendering** — accepted for control parity only: NinoCut executes all effects as deterministic RGBA8 WASM, so Default, 16 Bit Float, 32 Bit Float and Disabled render identically.

Mocha/Pixel Chooser masking, Matte Assist/Refine ML, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented here; the plugin declares no extra inputs (use the host's masking/compositing tools instead).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_type | enum | "Pyramid" | Box, Pyramid, Pyramid Smoother, Gaussian | Style of blur and overall quality: Box (fastest, least smooth), Pyramid (default, smooth tent kernel), Pyramid Smoother (extra smoothing pass over Pyramid), Gaussian (smoothest, truncated Gaussian kernel). |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | X/Y center of the radial blur in normalized layer coordinates (0..1 = layer; multiplied by layer width and height). |
| radial_amount | float | 20 | 0..200 (px) | Zoom-style radial blur length in pixels along the line through Center (symmetric around each pixel, scaled by Falloff). 0 disables radial streaking. |
| rotation_amount | float | 10 | 0..180 (degrees) | Rotation-style swirl blur sweep in degrees around Center (symmetric around each pixel, scaled by Falloff). Positive sweeps clockwise on screen (y-down pixels). 0 disables rotation. |
| falloff | float | 0 | 0..100 (%) | Soft transition between the blurred interior and the unblurred outer frame rim. 0 = uniform blur to the frame corners; higher values widen the smooth fade band near Rmax, giving a softer edge. |
| smooth_mode | enum | "Automatic" | Automatic, Manual | Automatic derives the tap count from the blur extent; Manual derives it from Smoothness. Both are capped at 24 bilinear taps per pixel. |
| smoothness | float | 50 | 0..100 (%) | Sample smoothness used in Manual Smooth Mode: tap count = clamp(round(4 + 0.20 * smoothness), 4, 24). Ignored in Automatic mode. |
| edge_mode | enum | "Repeat" | Transparent, Repeat, Reflect | Handling of samples outside the frame: Transparent (out-of-frame samples contribute zero, borders fade), Repeat (edge pixels wrap outward, default), Reflect (edge pixels mirror). |
| blend_mode | enum | "Normal" | Normal, Add, Multiply, Screen, Overlay, Soft Light, Darken, Lighten, Difference, Exclusion | How the filtered image is composited with the source image. Normal (default) uses the filtered image alone; Apply Mix weights the selected mode against Normal. |
| apply_mix | float | 0 | 0..100 (%) | Blends Blend Mode with Normal: 0 = Normal (filtered image only), 100 = full Blend Mode composite with the source; has no effect when Blend Mode is Normal. |
| mix_with_original | float | 0 | 0..100 (%) | Blends source and filtered images: 0 = full filtered result, 100 = original source unchanged. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility control matching the documented BCC control. No effect on NinoCut WASM rendering, which is deterministic RGBA8. |

All defaults and ranges are clean-room choices because the official documentation lists no numeric defaults, ranges or units.

## Alpha
Input and output are premultiplied RGBA. All bilinear taps sample premultiplied RGBA, so RGB and alpha are blurred together. In Transparent edge mode out-of-frame taps contribute zero, so border pixels fade toward transparent; Repeat and Reflect keep borders opaque by wrapping/mirroring edge pixels. Blend Mode unpremultiplies source and filtered colors, blends them, and re-premultiplies by the filtered alpha. Mix with Original crossfades the premultiplied filtered composite with the premultiplied source, including alpha. Output values are clamped to 0..1 and quantized to 8-bit RGBA.

## Performance and limits
- Single shader pass, one user function, no buffers, no while loops, bounded `for` loop of `N = 4..24` taps per pixel: at most 24 bilinear taps x 4 channels = 96 bilinear channel reads per pixel, plus closed-form kernel weights and a 2-trig angle recurrence.
- Fits inside the 200M fuel/frame budget; the default and every preset are verified at 64x64.
- Output format rgba8, same dimensions, deterministic and non-temporal.
- Sampling is bilinear only (no bicubic or mip pyramid); Blur Type changes the kernel shape and tap count rather than using multi-pass box/pyramid decomposition filters.
- Smoothness in Manual mode affects only the tap count, not the Gaussian width or kernel support.
- Clean-room approximations: results are not pixel-identical to Boris FX Continuum, and blending is performed in the host's gamma-encoded 8-bit values without linear-light conversion.

## Presets
- `zoom_pyramid` — 32 px Pyramid zoom blur around the center, Rotation 0.
- `rotate_pyramid` — 28 degree Pyramid rotation swirl, Radial Amount 0.
- `zoom_spin_soft` — 24 px zoom + 16 degree spin with 25% Falloff.
- `gaussian_soft` — Gaussian, 48 px zoom + 12 degree spin, Falloff 40, Manual Smoothness 85.
- `box_fast` — Box, 20 px zoom + 18 degree spin, Falloff 20, Manual Smoothness 20.
- `pyramid_smoother` — Pyramid Smoother, 40 px zoom, Falloff 30, Manual Smoothness 60.
- `transparent_edges` — off-center [0.4, 0.45], 30 px zoom + 24 degree spin, Transparent edges.
- `reflect_screen_blend` — Reflect edges, Screen Blend Mode at 65% Apply Mix, 28 px zoom + 10 degree spin, Falloff 20.
- `offcenter_twist` — off-center [0.3, 0.35], 40 degree rotation + 12 px zoom, Falloff 50.

## Build
`Build.exe --dir plugins\bcc_radial_blur --check --json` then `Build.exe --dir plugins\bcc_radial_blur --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation.
