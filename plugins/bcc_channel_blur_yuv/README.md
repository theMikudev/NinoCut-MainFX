# BCC+ Channel Blur YUV

Clean-room NinoCut remake of the documented **BCC+ Channel Blur YUV** effect (Boris FX Continuum 2027, category BCC Blur). The official documentation describes independent blur control for each YUV channel (luma Y, chroma U and V) and Alpha, plus Blur, Blur X/Y, Blur Quality, Edge Mode, Mix with Original and the shared host controls. The internal YUV matrix, kernels, ranges and defaults are not documented and are clean-room choices of this plugin, marked below.

## Behavior

1. **YUV pass** (`rgba32f` pass `yuv`): converts the premultiplied RGBA source to full-range **BT.709** YUV plus an independent alpha channel, stored as pass channels `(Y, U, V, A)`:
   - `Y = 0.2126 R + 0.7152 G + 0.0722 B`
   - `U = (B - Y) / 1.8556` (blue projection)
   - `V = (R - Y) / 1.5748` (red projection)
   - `A = source alpha`
2. **Horizontal pass** (`blur_h`, `rgba32f`): blurs each of Y, U, V and A along X with its own sigma:
   - `sigma_c = min(Blur * Blur X * m_c, 240)` px, where `m_c` is `blur_luma_y` / `blur_u` / `blur_v` / `blur_alpha`.
   - Channel sigma <= 0.001 passes through unblurred.
3. **Vertical pass** (`blur_v`, `rgba32f`): the same kernel along Y with `sigma_c = min(Blur * Blur Y * m_c, 240)`.
4. **Final shader**: converts `(Y, U, V)` back to RGB with the exact inverse:
   - `R = Y + 1.5748 V`
   - `G = Y - 0.187324 U - 0.468124 V`
   - `B = Y + 1.8556 U`
   - RGB is clamped to `[0, A]` to keep the output valid premultiplied RGBA. Then `out = mix(filtered, original, mix_with_original / 100)` and, when `use_matte` is on and a matte input is available, the result is restricted per pixel by the matte luminance times its alpha (white = full effect, black = original).

## Blur Quality kernels

All kernels are separable and sampled with bilinear taps (filter 1). Weights and spacing are variance-matched so the effective Gaussian-equivalent sigma equals `sigma_c`:

| Quality | Taps | Weights (center, |k|=1, |k|=2) | Spacing factor | Variance per axis |
| --- | --- | --- | --- | --- |
| Box | 3 | 1/3, 1/3 | 1.2247449 | sigma^2 |
| Pyramid (default) | 3 | 0.5, 0.25 | 1.4142136 | sigma^2 |
| Pyramid Smoother | 5 | 0.375, 0.25, 0.0625 | 1.0 | sigma^2 |
| Gaussian | 5 | 0.4026199, 0.2442013, 0.0544887 | 1.040138 | sigma^2 |

Tap positions are `idx * factor * sigma_c` for `idx = -2..2` (outer taps skipped for the 3-tap Box/Pyramid kernels). Pyramid Smoother is the 5-tap quadratic B-spline approximation ("extra smoothing over Pyramid"); Gaussian uses five variance-matched Gaussian weights.

## Edge modes

- `Repeat` (default): host bilinear wrap = repeat (wrap 1); edge pixels extend outward.
- `Reflect`: host bilinear wrap = mirror (wrap 2); edge pixels mirror back.
- `Transparent`: taps whose center coordinate lies outside `[0, width - 1]` (horizontal pass) or `[0, height - 1]` (vertical pass) contribute zero, while their weights remain in the normalization, so the frame border fades toward transparent.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| allow_resizing | bool | false | bool | Documented as Adobe After Effects only (automatic resize to avoid cropping). Host-only no-op: NinoCut output dimensions are always the same as the source. |
| blur_quality | enum | "Pyramid" | Box, Pyramid, Pyramid Smoother, Gaussian | Kernel style (see table). |
| blur | float | 10 | 0..60 (px) | Main Gaussian-equivalent sigma before axis and channel multipliers. Clean-room default 10. |
| blur_x | float | 1 | 0..2 (x) | Horizontal blur multiplier. |
| blur_y | float | 1 | 0..2 (x) | Vertical blur multiplier. |
| blur_luma_y | float | 1 | 0..2 (x) | Luma Y channel blur multiplier. |
| blur_u | float | 1 | 0..2 (x) | U chroma channel blur multiplier. |
| blur_v | float | 1 | 0..2 (x) | V chroma channel blur multiplier. |
| blur_alpha | float | 1 | 0..2 (x) | Alpha channel blur multiplier. |
| edge_mode | enum | "Repeat" | Transparent, Repeat, Reflect | How taps beyond the frame edge are handled. |
| mix_with_original | float | 0 | 0..100 (%) | 0 = fully filtered, 100 = original source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented host renderer preference. Host-only no-op in NinoCut (shader math is f32, output RGBA8). |
| use_matte | bool | false | bool | Enables the optional matte input restriction (simplified Pixel Chooser stand-in). |

## Inputs and output

- Optional input `matte` (role `matte`): RGBA8 premultiplied, sampled nearest; matte mask = luminance(un-premultiplied matte RGB) * matte alpha, used only when `use_matte` is true.
- Output: `"formats": ["rgba8"], "dimensions": "same"`. Premultiplied RGBA in and out.

## Caps, approximations and fuel

- **Color model**: full-range BT.709 YUV (the classic YUV model with one luma and two chroma components). The vendor matrix is undocumented; BT.601 or studio-swing ranges are not used. YUV is computed from **premultiplied** RGB, so alpha stays an independent channel (RGB is clamped to `[0, A]` after reconstruction).
- **Allow Resizing** and **GPU Rendering** are accepted for control parity but are no-ops in NinoCut.
- **Pixel Chooser** is approximated by the optional matte input + `use_matte` switch.
- **Caps**: Blur 0..60 px, Blur X/Y and all channel multipliers 0..2, effective channel sigma capped at 240 px, Mix with Original 0..100.
- **Kernels** are limited to 3 taps (Box/Pyramid) or 5 taps (Pyramid Smoother/Gaussian); very large sigmas can alias or band compared with a wide true Gaussian.
- **Fuel**: pass `yuv` uses 4 nearest reads; when at least one channel sigma is > 0.001, `blur_h` and `blur_v` each cost up to 4 channels x 5 bilinear taps = 20 taps (12 taps for Box/Pyramid; 0 taps for a channel whose sigma is 0, which passes through with a single nearest read). The final shader adds 4 pass reads, 4 source reads for mixing, and 4 nearest matte reads only when `use_matte` is enabled. If all channel sigmas and `blur_y` are zero the passes degenerate to nearest copies.

## Defaults (clean-room choices)

blur_quality = Pyramid, blur = 10 px, blur_x = blur_y = 1, blur_luma_y = blur_u = blur_v = blur_alpha = 1, edge_mode = Repeat, mix_with_original = 0, use_matte = false, allow_resizing = false, gpu_rendering = Default. Numeric defaults and ranges are not stated in the consulted official documentation.

## Presets

- `soft_pyramid`: Pyramid, Blur 8, Repeat.
- `fast_box`: Box, Blur 8, Repeat.
- `smooth_pyramid`: Pyramid Smoother, Blur 12, Repeat.
- `gaussian_soft`: Gaussian, Blur 12, Repeat.
- `chroma_blur`: Gaussian, Blur 10, Blur Luma Y 0, Blur U 1.5, Blur V 1.5, Blur Alpha 0.
- `luma_only`: Gaussian, Blur 8, Blur Luma Y 2, Blur U 0, Blur V 0, Blur Alpha 0.
- `horizontal_streak`: Box, Blur 14, Blur X 2, Blur Y 0, Repeat.
- `transparent_edges`: Pyramid, Blur 10, Transparent.
- `reflect_mix`: Pyramid, Blur 10, Reflect, Mix with Original 50.
- `u_only_chroma`: Pyramid, Blur 12, Blur Luma Y 0, Blur U 1, Blur V 0, Blur Alpha 0.
