# BCC Halftone

NinoCut MainFX effect `com.themikudev.mainfx.bcc_halftone` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Halftone** (BCC Art Looks), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented purpose of BCC Halftone is to emulate printed material by rendering an image as simulated halftone dots, placed at different per-ink angles to prevent moire, in B&W, RGB, CMY or CMYK color schemes, with paper, blur, scale/aspect, limit, origin and color/angle controls.

### Clean-room model

1. **Input**: premultiplied RGBA is un-premultiplied to straight RGB for screening; output is premultiplied RGBA8. With **Premultiply** on, premultiplied RGB is screened directly so low-opacity pixels count as darker.
2. **Pre Blur** (default 0 = early-out): compact 2-tap horizontal average with the right neighbour `(x+1, y)`, blended by `pre_blur/100`.
3. **Brightness / Contrast**: per channel `c' = clamp((c - 0.5) * (1 + contrast/100) + 0.5 + brightness/200, 0, 1)`.
4. **Rotated screen cell** per ink: with screen origin `O = (x_point*width, y_point*height)` and angle `a`, `u = ((x+0.5-Ox)*cos a + (y+0.5-Oy)*sin a) / (ht_scale*ht_aspect)`, `v = (-(x+0.5-Ox)*sin a + (y+0.5-Oy)*cos a) / ht_scale`; cell-local `fu = fract(u)-0.5`, `fv = fract(v)-0.5`.
5. **Dot mask** for effective coverage `eff` in 0..1 with anti-alias half-width `aa = 0.002 + 0.35 * ht_smoothing/100`:
   - **Square**: distance `d = 2*max(|fu|, |fv|)`, threshold radius `R = sqrt(eff)*(1+aa)`;
   - **Round**: `d = hypot(fu, fv)*sqrt(2)` (1 at the cell corner, 0.707 at the edge midpoint), `R = sqrt(eff)*(1+aa)`;
   - **Line**: `d = 2*|fv|`, `R = eff*(1+aa)`;
   - `mask = eff <= 0.0005 ? 0 : 1 - smoothstep(R-aa, R+aa, d)`.
6. **Ink coverage** per scheme (`span = high_limit/100 - low_limit/100`, `eff = clamp(low + span * coverage, 0, 1)`):
   - **B&W**: coverage = `1 - channel` where channel is Luminance (Rec.709), Red, Green or Blue; one plate using Black Color/Angle;
   - **RGB**: additive light dots, coverage = R, G, B per plate using Red/Green/Blue Color and Angle;
   - **CMY**: subtractive inks, coverage = 1-R (cyan), 1-G (magenta), 1-B (yellow);
   - **CMYK**: `K = 1 - max(R,G,B)`; `C = (max-R)/max`, `M = (max-G)/max`, `Y = (max-B)/max` (0 when max = 0); four plates using Cyan/Magenta/Yellow/Black Color and Angle.
7. **Paper and compositing**:
   - **Automatic**: black in RGB mode, white otherwise. **Color**: Paper Color. **Original Image**: straight source image. **Transparent**: empty paper with alpha 0.
   - Opaque paper, RGB: `out = paper + sum(mask_i * inkColor_i)` (additive, clamped). Opaque paper, B&W/CMY/CMYK: `out = paper * prod(1 - mask_i * (1 - inkColor_i))` (subtractive multiply).
   - Transparent paper: ink layers are over-composited in order Y, M, C, K (B&W: single ink; RGB: R, G, B), building RGB and alpha `a = a*(1-m) + m`.
8. **Alpha**: with **Preserve Alpha** on, output alpha = source alpha; otherwise opaque paper gives alpha 1 and Transparent paper gives ink coverage. Result RGB is premultiplied by output alpha.
9. **Mix with Original** `k = mix_with_original/100`: output (premultiplied RGB and alpha) = `mix(result, source, k)`.

All numeric curves (dot functions, anti-alias mapping, low/high limit interpolation, brightness/contrast, 2-tap horizontal pre-blur) are clean-room approximations. Shared/omitted controls: **Post Blur**, **Deflicker** (temporal taps), Mocha/PixelChooser, Compare Mode, Beat Reactor and GPU Rendering are intentionally not implemented (single-pass, deterministic, compact kernel).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| shape | enum | "Round" | Round, Square, Line | Dot shape. |
| paper_mode | enum | "Automatic" | Automatic, Color, Transparent, Original Image | Paper handling. |
| color_scheme | enum | "B&W" | B&W, RGB, CMY, CMYK | Ink set. |
| channel_bw | enum | "Luminance" | Luminance, Red, Green, Blue | Channel used by B&W. |
| pre_blur | float | 0 | 0..100 % | Compact 2-tap horizontal blur before screening. |
| ht_scale | float | 8 | 1.5..64 px | Halftone cell pitch. |
| ht_aspect | float | 1 | 0.25..4 | Dot aspect ratio (cell width multiplier). |
| ht_smoothing | float | 50 | 0..100 % | Edge anti-aliasing width. |
| low_limit / high_limit | float | 0 / 100 | 0..100 % | Minimum / maximum dot size. |
| brightness | float | 0 | -100..100 % | Adds brightness/200 to source channels. |
| contrast | float | 0 | -100..100 % | Gain 1 + contrast/100 around 0.5. |
| x_point / y_point | float | 0.5 / 0.5 | 0..1 | Screen origin as a fraction of the frame. |
| paper_color | color | "#ffffff" | - | Paper color in Color mode. |
| red_color / green_color / blue_color | color | #ff0000 / #00ff00 / #0000ff | - | RGB plate colors. |
| cyan_color / magenta_color / yellow_color / black_color | color | #00ffff / #ff00ff / #ffff00 / #000000 | - | CMY/CMYK/B&W plate colors. |
| red_angle / green_angle / blue_angle | float | 15 / 75 / 0 | 0..360 deg | RGB plate angles. |
| cyan_angle / magenta_angle / yellow_angle / black_angle | float | 105 / 75 / 0 / 45 | 0..360 deg | CMY/CMYK/B&W plate angles. |
| preserve_alpha | bool | false | - | Keep source alpha. |
| premultiply | bool | false | - | Screen premultiplied RGB (low opacity = darker). |
| mix_with_original | float | 0 | 0..100 % | 0 = halftone result, 100 = source. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| classic_bw | Default round B&W screen. | B&W, Round, scale 8, smoothing 50, black angle 45 |
| newsprint | Warm coarse newsprint. | scale 5, paper #f2e8d5, black #1c1a17, contrast 25 |
| comic_pop | Bold CMY comic dots. | CMY, scale 10, paper #fff8e7, smoothing 20, contrast 15 |
| cmyk_print | Four-plate process print. | CMYK, scale 6, smoothing 40 |
| rgb_light_screen | Additive RGB light dots on black. | RGB, scale 6, smoothing 35 |
| line_screen | Line/stripe screen. | Line, B&W, scale 10, smoothing 35 |
| square_matrix | Square dot-matrix. | Square, B&W, scale 8, contrast 20 |
| transparent_dots | Ink dots with alpha on empty paper. | Transparent paper, preserve_alpha false |

## Fuel budget and verified limits

The SDK 1.8.0 per-call fuel budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. The shader is single-pass and closed-form: zero texture taps by default, no loops, no buffers. Only the plates of the active scheme are evaluated (early-out `if` blocks): B&W 1 plate, RGB/CMY 3 plates, CMYK 4 plates, each with one sin/cos pair and one `ht_dot` evaluation. Pre Blur is early-outed at 0 and adds one nearest RGB neighbour fetch (4 scalar fetches) when active. No extra inputs or passes. Build validation with SDK 1.8.0 `Build.exe --check` / build passes; render validation is performed by the suite harness.
