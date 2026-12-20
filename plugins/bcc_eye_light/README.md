# BCC Eye Light

NinoCut MainFX effect `com.themikudev.mainfx.bcc_eye_light` - a clean-room remake of the documented Boris FX Continuum 2027 **BCC+ Eye Light** (category BCC Lights), implemented only from public research notes (`research/parts/third_continuum.md`) and the published control list. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Creates a targeted light that can be positioned around a person's eyes. Four corner points define the local orientation and base extents of an oval light; **Position**, **Scale X/Y** (with **Gang Scale**), **Rotate**, **Blur X/Y** (with **Blur Gang**), **Gels**, **Color** and **Brightness** shape it. It is added with **Add** or **Screen** over a source whose unlit surroundings are controlled by **Shadow Brightness**, or isolated with **View = Light**. **Mix with Original** blends the finished result back to the input.

### Documented controls (research basis)

The research notes list 22 controls/notes in 4 groups: **Effect controls** - View (Output, Light); **The Light Group** - Blend (Add, Screen), Brightness, Blur X, Blur Y, Blur Gang, Gels, Color; **The Shadow Group** - Brightness; **The Transform Group** - Upper-Left, Upper-Right, Lower-Right, Lower-Left, Position, Scale X, Scale Y, Gang Scale, Rotate, Mix with Original, GPU Rendering. Defaults, ranges, gel names and formulas are not published in the notes; every numeric default, range, gel multiplier, profile and preset below is an explicit clean-room choice.

### Clean-room formulas and defaults

1. **Quad frame.** The four normalized corners are converted to pixels. Horizontal vector `h = 0.5*((UR-UL)+(LR-LL))`, vertical vector `v = 0.5*((LL-UL)+(LR-UR))`, base half extents `halfW = max(0.5*|h|, 0.5)`, `halfH = max(0.5*|v|, 0.5)`. Orientation `angle = atan2(h.y, h.x) + Rotate`. The four corners therefore steer the light's base width, height and tilt; Position independently places the light centre at `position*(W,H)`.
2. **Local scale.** Pixel offset from Position is rotated by `-angle` into local (lx, ly). `sx = ScaleX/100`; if Gang Scale is on `sy = sx`, else `sy = ScaleY/100`. Radii `rx = halfW*sx`, `ry = halfH*sy` (minimum 0.5 px).
3. **Softness.** `bx = BlurX`, `by = bx` when Blur Gang is on else `BlurY`. Sigma extents `sigx = rx + bx`, `sigy = ry + by`. The oval profile is a super-Gaussian `p = exp(-0.5 * q2^1.5)` with `q2 = (lx/sigx)^2 + (ly/sigy)^2`; q2 = 1 at the scaled quad boundary gives 0.607 and falls off smoothly outside.
4. **Gels and color.** Gel presets are clean-room multipliers: None (1,1,1), CTB (0.55,0.78,1.28), CTO (1.28,0.82,0.52), Plus Green (0.62,1.18,0.62), Minus Green (1.18,0.80,1.18), Red (1.32,0.34,0.30), Amber (1.28,0.96,0.44), Blue (0.40,0.55,1.38), Magenta (1.22,0.42,1.10), Cyan (0.40,1.12,1.22). Light color = gel * Color.rgb * Color.a * Brightness/100 * profile.
5. **Shadow Group Brightness.** `sh = ShadowBrightness/100` (100 = neutral). Coverage `cov = clamp(max(lightRGB), 0, 1)`; source straight RGB is multiplied by `mix(sh, 1, cov)` before adding the light. Values below 100 deepen unlit surroundings; values above 100 fill them; the lit area itself is unaffected.
6. **Blend.** Add: `base + light` (clamped). Screen: `1 - (1-base)*(1-light)`. Then Mix with Original blends the blended straight RGB toward the original straight source (0 = full effect, 100 = original). Output alpha is the source alpha; RGB is re-premultiplied.
7. **View = Light.** Outputs the isolated light as premultiplied RGB = clamped light channels, alpha = strongest light channel.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Light | Effect controls |
| blend_mode | enum | Add | Add, Screen | The Light Group |
| brightness | float | 160 | 0..400 (%) | The Light Group |
| blur_x | float | 24 | 0..200 (px) | The Light Group |
| blur_y | float | 12 | 0..200 (px) | The Light Group |
| blur_gang | bool | false | bool | The Light Group |
| gels | enum | None | None, CTB, CTO, Plus Green, Minus Green, Red, Amber, Blue, Magenta, Cyan | The Light Group |
| color | color | #fff6ea | color | The Light Group |
| shadow_brightness | float | 100 | 0..200 (%) | The Shadow Group |
| upper_left | vec2 | [0.36, 0.42] | normalized | The Transform Group |
| upper_right | vec2 | [0.64, 0.42] | normalized | The Transform Group |
| lower_right | vec2 | [0.64, 0.58] | normalized | The Transform Group |
| lower_left | vec2 | [0.36, 0.58] | normalized | The Transform Group |
| position | vec2 | [0.5, 0.5] | normalized | The Transform Group |
| scale_x | float | 100 | 10..400 (%) | The Transform Group |
| scale_y | float | 100 | 10..400 (%) | The Transform Group |
| gang_scale | bool | true | bool | The Transform Group |
| rotate | float | 0 | -180..180 (degrees) | The Transform Group |
| mix_with_original | float | 0 | 0..100 (%) | The Transform Group |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | The Transform Group |

No extra inputs.

## Presets

`catchlight_soft`, `glam_screen`, `cool_moon`, `warm_amber`, `wide_softbox`, `light_only`, `deep_contrast`, `tilted_catch`.

## Alpha

Input/output are premultiplied RGBA8 at source dimensions. Output view preserves source alpha and re-premultiplies straight RGB. Light view emits premultiplied light RGB with alpha equal to its strongest channel; zero brightness gives transparent alpha.

## Fuel and limits

Single shader pass, zero image taps, no loops, buffers, state or extra inputs. Work is closed-form trigonometry and a super-Gaussian; no blur passes are needed because softness is analytic. Designed for the SDK 1.8.0 fuel budget `min(2,000,000,000, 200,000,000 + pixels*1024)`. Build-only validation was used; no CLI renders were run.

## Approximations

- The four-corner quad is interpreted as an axis/extent frame rather than a perspective-pinned deformable quad; the super-Gaussian oval profile, gel multipliers, shadow-brightness law and Screen/Add equations are clean-room choices.
- Blur X/Y analytically widen the Gaussian sigma instead of blurring a rasterized light shape; Gang Scale uses Scale X for vertical and Blur Gang uses Blur X for vertical, mirroring the gang behavior documented as hiding/ganging the individual slider.
- `gpu_rendering` is parity-only. Results are not pixel-identical to Boris FX Continuum.

## Build

`Build.exe --dir plugins\bcc_eye_light --check --json` then `Build.exe --dir plugins\bcc_eye_light --out D:\fx\ninocut-fx-test\wave9\bcc_eye_light\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
