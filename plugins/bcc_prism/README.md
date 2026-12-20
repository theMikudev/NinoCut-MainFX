# BCC Prism

NinoCut MainFX effect `com.themikudev.mainfx.bcc_prism` — a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC Prism / BCC+ Prism** (BCC Stylize), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented effect produces prismatic color aberrations in the source and includes transforms that smear pixels forward and backward along the Z axis in a straight and/or spiral direction. This remake implements the non-AE-only artistic controls from the documented 28-row control table (excluding Allow Resizing, an Adobe After Effects-only host feature, and GPU Rendering, a shared host control): Smooth Mode (Automatic/Manual), Smoothness, Weight, Short/Mid/Long Color, Global Transform, Lock Center Start/End, Center Start/End, Scale Start/End, Angle Start/End, Offset Start/End, Falloff, Blend Mode, Apply Mix, Edge Mode and Mix with Original.

### Clean-room model

Single direct shader, no passes, no buffers, no extra inputs.

1. **Input normalization**: the premultiplied source is un-premultiplied to straight RGB; alpha is preserved separately. Output RGB is premultiplied by the prism alpha and clamped, then mixed with the original premultiplied source.
2. **Parameters**: centers are normalized vec2 `[0..1]` mapped to pixel coordinates `(width-1, height-1)`. `center_end` is replaced by `center_start` when Lock Center Start/End is on. Scale is clamped 0.1..4, angles -360..360°, offsets -128..128 px, Global Transform 0..200%, Falloff -100..100, Weight 0..100%.
3. **Global Transform** `g = global_transform/100` scales all dynamic deviations from neutral:
   - center at depth `u`: `c(u) = c_start + g * (c_end - c_start) * u`;
   - scale: `1 + g * (mix(scale_start, scale_end, u) - 1)`;
   - angle: `radians(g * mix(angle_start, angle_end, u))`;
   - radial offset: `g * mix(offset_start, offset_end, u)`.
   At g = 0 every depth collapses to the identity sample (no-tap early-out). The transform is considered identity when the estimated displacement `D` below is ≤ 0.0001: the shader skips the sampling loop entirely.
4. **Depth bias (Falloff)**: each layer uses uniform `t = (k+0.5)/N`; falloff maps it to `u = t^(2^(-falloff/100))`. Positive Falloff moves samples toward the End of the path, negative toward Start, 0 is linear.
5. **Tap / layer count**:
   - Automatic Smooth Mode estimates displacement `D = |g*(scale_end-scale_start)|*diag/2 + |radians(g*(angle_end-angle_start))|*diag/2 + |g*(offset_end-offset_start)| + |g*(c_end-c_start)*pixel_size|` where `diag = hypot(width-1, height-1)`. Taps = `clamp(3 + floor(D/12), 3, 9)` (3..9).
   - Manual Smooth Mode uses `clamp(round(smoothness), 2, 17)` taps.
   - **Weight** `w = weight/100` sets effective layers `N = min(taps, max(2, round(mix(3, taps, w))))`. Weight 0 collapses to 3 stepped layers (short/mid/long zones), producing visible stepped offsets; Weight 100 uses all available taps for the smoothest prism. Intermediate weights interpolate the layer count.
6. **Per-layer sample** for output pixel `p = (x, y)`:
   - vector from depth center: `v = p - c(u)`; radius `d = hypot(vx, vy)`; radial unit `e = v / d` (zero at the exact center).
   - rotate and scale: `r = (vx*cos(angle(u)) - vy*sin(angle(u)), vx*sin(angle(u)) + vy*cos(angle(u))) * scale(u) + e * offset(u)`; sample coordinate `s = c(u) + r`.
   - Scale > 1 fans samples outward from the center, < 1 inward; Angles create spiral twist; Offsets add a straight radial smear even when Scale is 1 and Angle is 0; Center Start ≠ Center End (with Lock off) travels the rotation/scaling center across depth. Together these implement the documented straight and/or spiral Z smear.
   - Each layer is sampled with bilinear filtering. **Edge Mode**: Transparent zeroes layers whose sample lies outside `[-0.5, width-0.5] x [-0.5, height-0.5]` (lowering output alpha near edges), Repeat wraps coordinates, Reflect mirrors coordinates.
7. **Prism Colors Group**: depth `u` selects triangular band weights `ws = clamp(1 - 2u, 0, 1)`, `wl = clamp(2u - 1, 0, 1)`, `wm = 1 - ws - wl` (peaks at u=0 Short, u=0.5 Mid, u=1 Long; sum = 1). Tint `T(u) = ws*short_color + wm*mid_color + wl*long_color`; each sampled layer's RGB is multiplied by T(u) and accumulated premultiplied, then averaged over `1/N`. Default tints are deliberately subtle (#ffd7c2 → #dcffe2 → #c7dcff); presets use vivid red/green/blue bands.
8. **Apply Mode / Apply Mix**: the prism straight color `P` (top) is blended with the original source straight color `B` (backdrop) using one of 24 modes:
   - Separable: Normal, Darken, Multiply, Color Burn, Linear Burn, Lighten, Screen, Color Dodge, Add, Overlay, Soft Light, Hard Light, Vivid Light, Linear Light, Pin Light, Difference, Exclusion, Subtract, Divide, Hard Mix.
   - Non-separable (Photoshop-style Lum/ClipColor/SetSat/SetLum): Hue = SetLum(SetSat(P, Sat(B)), Lum(B)); Saturation = SetLum(SetSat(B, Sat(P)), Lum(B)); Color = SetLum(P, Lum(B)); Luminosity = SetLum(B, Lum(P)).
   - `out = mix(P, blend(B, P, mode), apply_mix/100)`; Apply Mix 0 skips all blend math (early-out).
9. **Alpha and Mix with Original**: prism alpha = average sampled alpha (clamped). With `k = mix_with_original/100`: output premultiplied RGB = `mix(prism_rgb * prism_alpha, source_premul_rgb, k)`; output alpha = `mix(prism_alpha, source_alpha, k)`. At 100 the exact source is reproduced.

**Clean-room approximations**: tap placement, Automatic tap heuristic, Weight layer-count interpolation, triangular depth-color bands, radial-offset formulation (Offset Start/End), Falloff exponent, and Photoshop-style non-separable blend math are clean-room models because the public control descriptions do not document the vendor's internal prism sampling. Apply Mode order treats the source as backdrop and the prism as the top layer ("normal apply mode" = prism result). The 24 listed mode names are a standard set of apply modes; the research notes do not enumerate the vendor's 24. Shared controls GPU Rendering, PixelChooser/Mocha and Compare Mode are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| smooth_mode | enum | "Automatic" | Automatic, Manual | Effect Controls | Automatic picks 3..9 taps from displacement; Manual uses Smoothness. |
| smoothness | int | 9 | 2..17 samples | Effect Controls | Manual tap count; ignored in Automatic. |
| weight | float | 75 | 0..100 % | Effect Controls | Effective layers = round(mix(3, taps, weight/100)); low = stepped, high = smooth. |
| short_color | color | "#ffd7c2" | - | Prism Colors Group | Tint at depth start (u≈0). |
| mid_color | color | "#dcffe2" | - | Prism Colors Group | Tint at mid depth (u≈0.5). |
| long_color | color | "#c7dcff" | - | Prism Colors Group | Tint at depth end (u≈1). |
| global_transform | float | 100 | 0..200 % | Transformation Group | Scales all dynamic transformation deviations; 0 = identity early-out. |
| lock_center | bool | true | - | Transformation Group | Locks Center End to Center Start. |
| center_start | vec2 | [0.5, 0.5] | normalized 0..1 | Transformation Group | Start centre. |
| center_end | vec2 | [0.5, 0.5] | normalized 0..1 | Transformation Group | End centre (ignored while locked). |
| scale_start | float | 1 | 0.1..4 x | Transformation Group | Start radial scale around centre. |
| scale_end | float | 1.12 | 0.1..4 x | Transformation Group | End radial scale. |
| angle_start | float | -10 | -360..360° | Transformation Group | Start rotation around centre. |
| angle_end | float | 10 | -360..360° | Transformation Group | End rotation. |
| offset_start | float | -6 | -128..128 px | Transformation Group | Start radial offset in pixels. |
| offset_end | float | 6 | -128..128 px | Transformation Group | End radial offset. |
| falloff | float | 0 | -100..100 | Transformation Group | Positive moves depth samples toward End; negative toward Start. |
| blend_mode | enum | "Normal" | 24 modes (see text) | Transformation Group | Apply mode blending prism result with source. |
| apply_mix | float | 0 | 0..100 % | Transformation Group | 0 = Normal prism; 100 = full Blend Mode; 0 skips blend math. |
| edge_mode | enum | "Repeat" | Transparent, Repeat, Reflect | Transformation Group | Out-of-frame sampling behavior. |
| mix_with_original | float | 0 | 0..100 % | Transformation Group | 0 = prism, 100 = original source. |

### Inputs

None. The effect uses only the implicit `source` input.

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| classic_prism | Default smooth radial/spiral prism, subtle spectral tints. | Automatic, weight 75, scale 1→1.12, angle -10→10, offset -6→6, Repeat |
| rgb_split | Three-layer stepped RGB chromatic split. | weight 0, colors #ff4d4d/#4dff6a/#4d7dff, scale 0.98→1.16, angle 0, offset 0, Transparent |
| spiral_smear | Strong vivid spiral with zoom and falloff bias. | weight 100, vivid colors, scale 0.85→1.25, angle -70→70, offset -10→10, falloff 25, Reflect |
| directional_fan | Off-centre traveling center fan. | lock off, center [0.3,0.5]→[0.7,0.5], scale 0.9→1.15, angle -25→25, offset -4→8, Repeat |
| screen_glow | Screen-blended soft prism light-leak. | weight 90, warm/cool tints, scale 1→1.22, angle 0→18, offset 0→8, Screen, apply mix 85 |
| stepped_manual | Manual 13 taps at Weight 0 collapses to 3 crisp layers. | Manual, smoothness 13, weight 0, vivid colors, scale 1→1.18, Transparent |
| soft_ghost | Subtle low-global ghost blended 45% with source. | global 45, weight 100, scale 1→1.13, angle -12→12, offset -2→2, Lighten, apply mix 35, mix 45 |

## Fuel budget and verified limits

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Single shader, zero passes, zero buffers, zero state, zero extra inputs. **No-displacement early-out**: when Global Transform is 0 or the estimated displacement D ≤ 0.0001, the loop is skipped (0 texture taps; only the cheap apply-to-source/mix math remains). Otherwise each pixel runs N layers: Automatic 3..9 taps (default at 1080p: 9 taps), Manual 2..17 taps; Weight can reduce layers to as few as 3 (or 2 when taps=2). Each layer samples bilinear source RGBA: 4 scalar `input_*` bilinear fetches (R,G,B,A), so worst case Manual 17 taps = 68 bilinear channel fetches per pixel. Transparent edge mode skips all 4 fetches for out-of-frame layers. Apply Mix 0 early-outs all blend functions; non-separable modes 19..22 add a small closed-form Lum/SetSat/SetLum calculation with no texture taps. Build validation with SDK 1.8.0 `Build.exe --check` and build passes; rendering validation is performed by the suite harness.
