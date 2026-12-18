# BCC+ Sepia

NinoCut MainFX effect `com.themikudev.mainfx.bcc_sepia` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Sepia** (catalog `fx-bcc-bcc-grads-and-tints-bcc-sepia`, category BCC Grads and Tints), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, gradient files or presets were used.

## Behavior

Creates a warm brown sepia tone with a gradient map driven by image luminance, optional highlight preservation, exposure compensation, an optional graduated (ND-style) region that limits where the sepia is applied, and a final Mix with Original. Every pixel is processed independently with closed-form math (no neighborhood taps, only a 6-iteration Newton inverse-bilinear solve when the grad is enabled).

### Documented controls (research basis)

The official Continuum documentation page lists: **View** (Output, Grad), **Color Group** — Amount, Opacity, Preserve Highlights, Exposure Compensation; **Grad Group** — ND Brightness, Type (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip), Size, Angle, Corner Pin (Upper-Left, Upper-Right, Lower-Right, Lower-Left); **Mix with Original**; and **GPU Rendering** (Default, 16 Bit Float, 32 Bit Float, Disabled). Ranges, defaults and formulas are not published in the consulted docs, so the clean-room choices below are exact for this plugin.

### Clean-room formulas and defaults

1. **Input**: straight RGB `(sr, sg, sb)` recovered by dividing premultiplied RGB by alpha (0 when alpha = 0), clamped 0..1.
2. **Luminance**: `luma = clamp(0.2126*sr + 0.7152*sg + 0.0722*sb, 0, 1)` (Rec.709).
3. **Sepia gradient**: 3-stop linear gradient sampled at `t = luma`:
   - t = 0.0: `#1a0d05` = (0.10196, 0.05098, 0.01961) dark espresso brown
   - t = 0.5: `#8c5a2b` = (0.54902, 0.35294, 0.16863) warm mid sepia
   - t = 1.0: `#fff1d4` = (1.0, 0.94510, 0.83137) cream highlight
   For `t <= 0.5`: `S = mix(c0, c1, 2t)`; above 0.5: `S = mix(c1, c2, 2t - 1)`. This gives `S = (sep_r, sep_g, sep_b)`.
4. **Amount** (0..100%, default 100): tint strength via `T = mix((luma, luma, luma), S, amount/100)`. At 0 the output is neutral luminance grayscale; at 100 it is the full sepia gradient color.
5. **Preserve Highlights** (default on): `hl = smoothstep(0.65, 1.0, luma)`; when enabled `T = mix(T, (sr, sg, sb), hl)`, so highlights (and pure white) return to the original source color and white stays white.
6. **Exposure Compensation** (-2..+2 EV, default 0): `T = T * 2^EV` (computed in the sRGB-encoded working space), compensating the brightness loss of the dark sepia gradient.
7. **Grad** (clean-room model): the grad restricts the tint to a colored portion and fades to the original image toward the far end. It is disabled when **Size** = 0 (default).
   - **Corner Pin**: the normalized pixel `(u, v) = ((x+0.5)/width, (y+0.5)/height)` is mapped into the quad `(Upper-Left, Upper-Right, Lower-Right, Lower-Left)` (defaults (0,0), (1,0), (1,1), (0,1) = identity) by inverting the bilinear map `P(s,t) = P0 + (P1-P0)s + (P3-P0)t + (P0-P1+P2-P3)st` with 6 Newton iterations starting at `(u, v)` (singular Jacobian steps are skipped). The result `(s, t)` is clamped to 0..1.
   - **Angle** (-180..180 degrees, default 0): pixel offsets from the quad center `(px, py) = ((s-0.5)*width, (t-0.5)*height)` are un-rotated by Angle: `nx = (px*cos + py*sin)/width + 0.5`, `ny = (-px*sin + py*cos)/height + 0.5`. Positive angles rotate the gradient clockwise on screen.
   - **Type**: directional coordinate `gp`: Top-to-bottom `ny`; Bottom-to-top `1-ny`; Left-to-right `nx`; Right-to-left `1-nx`; Horizontal Strip `2*abs(ny-0.5)` (colored center band, original near top/bottom edges); Vertical Strip `2*abs(nx-0.5)`.
   - **Size** (0..100%, default 0): `d = Size/100`; for `d > 0`, `gradMask = 1 - smoothstep(0, 1, clamp((gp - (1-d)) / d, 0, 1))`; for `d = 0`, `gradMask = 1`. The colored portion is `gp <= 1-d`; the tint fades out across the last `d` of the grad region.
   - **ND Brightness** (-100..+100%, default 0): `ndGain = clamp(1 - (ND/100)*gradMask, 0, 4)`, multiplied onto the tinted color `T` (positive darkens the colored portion, negative brightens).
8. **Opacity** (0..100%, default 100): `out = mix(src, T, (Opacity/100) * gradMask)`.
9. **View = Grad**: diagnostic horizontal ramp `t = clamp((x+0.5)/width, 0, 1)` rendered as `S(t)` (dark stop at the left edge, highlight stop at the right edge). It ignores the color, grad and mix controls; alpha is still preserved.
10. **Mix with Original** (0..100%, default 0): `final = mix(out, src, Mix/100)` after clamping `out` to 0..1; 0 = full effect, 100 = original source. This applies to both View modes.
11. **Order**: unpremultiply → luma → gradient map → amount → preserve highlights → exposure compensation → ND brightness (× gradMask) → opacity (× gradMask) → mix with original → premultiply by alpha.

`gpu_rendering` is accepted for control parity only; NinoCut executes every option through the same deterministic RGBA8 WASM path, so all four options render identically. Mocha masks, Pixel Chooser, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented; use the host's masking/compositing tools instead.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Grad | Output = normal sepia result; Grad = diagnostic horizontal ramp of the raw sepia gradient (dark stop at left edge to highlight stop at right edge). |
| amount | float | 100 | 0..100 (percent) | Amount of sepia tinting: 0 = neutral Rec.709 grayscale, 100 = full sepia gradient color. |
| opacity | float | 100 | 0..100 (percent) | Opacity of the sepia tinting over the original image: 0 = original, 100 = full tinted result. |
| preserve_highlights | bool | true | bool | Blends the tint back toward the original source across luma 0.65..1.0 so white areas stay white. |
| exposure_compensation | float | 0 | -2..2 (EV) | Adds back brightness loss from the tint as a gain of 2^EV applied to the tinted color. |
| nd_brightness | float | 0 | -100..100 (percent) | Darkens (positive) or brightens (negative) the colored portion of the grad: gain = 1 - nd_brightness/100 * gradMask, clamped 0..4. |
| grad_type | enum | "Top-to-bottom" | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Direction of the optional grad fade from the colored portion toward the original image. |
| grad_size | float | 0 | 0..100 (percent) | Size of the grad fade region; 0 = grad disabled (full tint), 100 = fade spans the whole grad region from its colored start to the far end. |
| angle | float | 0 | -180..180 (degrees) | Rotates the grad around the quad center in physical pixel space; positive angles rotate clockwise. |
| upper_left | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Normalized Upper-Left corner of the grad bilinear quad. |
| upper_right | vec2 | [1,0] | normalized vec2 (0..1 = layer) | Normalized Upper-Right corner of the grad bilinear quad. |
| lower_right | vec2 | [1,1] | normalized vec2 (0..1 = layer) | Normalized Lower-Right corner of the grad bilinear quad. |
| lower_left | vec2 | [0,1] | normalized vec2 (0..1 = layer) | Normalized Lower-Left corner of the grad bilinear quad. |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the filtered result with the original source: 0 = full effect, 100 = original source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented BCC compatibility control; NinoCut WASM renders one deterministic RGBA8 path for every option. |

All defaults and ranges are clean-room choices because the official documentation lists no numeric defaults or ranges.

## Alpha

Input is premultiplied RGBA8. Straight RGB is recovered as `rgb / alpha` (0 when alpha = 0), processed, clamped to 0..1, and re-premultiplied by the original alpha. Alpha is never modified; fully transparent pixels stay transparent black.

## Performance and limits

Single shader pass, zero texture taps. The base path is closed-form; enabling the grad adds at most 6 fixed Newton iterations per pixel plus a few trig calls, independent of resolution. Fuel use is therefore far below the 200M/frame budget at 64x64 and at any resolution up to the host limit (16384). Output is RGBA8, dimensions same as source, deterministic per pixel and frame, not temporal.

## Approximations

- The real BCC+ Sepia gradient colors, gradient interpolation, highlight-protection curve, exposure response and exact grad semantics are not published; the 3-stop gradient, closed-form formulas and grad model above are NinoCut clean-room approximations and will not be pixel-identical to Boris FX Continuum.
- The inverse-bilinear corner pin uses 6 Newton iterations; degenerate quads (Jacobian near zero) skip the update and results are clamped to 0..1.
- View = Grad shows a horizontal diagnostic ramp of the gradient rather than the image mapped through the gradient.

## Presets

- `classic_sepia` — default look: full amount/opacity, highlights preserved, grad off.
- `warm_antique` — full sepia with +0.25 EV exposure compensation.
- `soft_fade` — Amount 75, Opacity 80, +0.35 EV.
- `deep_brown` — highlights not preserved, -0.2 EV.
- `gradient_top` — Top-to-bottom grad, Size 100, +0.25 EV.
- `gradient_left_nd` — Left-to-right grad, Size 70, ND Brightness +35.
- `center_strip` — Horizontal Strip grad, Size 100, ND Brightness +20.
- `corner_pin_grad` — skewed corner-pinned grad quad, Size 80, ND Brightness +25.
- `rotated_grad` — Bottom-to-top grad rotated +30 degrees, Size 60, ND Brightness +15.
- `half_mix` — classic sepia with Mix with Original 50.
- `gradient_view` — View = Grad diagnostic ramp.

## Build

`Build.exe --dir plugins\bcc_sepia --check --json` then `Build.exe --dir plugins\bcc_sepia --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
