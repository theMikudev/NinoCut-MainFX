# BCC+ Vignette

NinoCut MainFX effect `com.themikudev.mainfx.bcc_vignette` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Vignette** (catalog `fx-bcc-bcc-film-style-bcc-vignette`, category BCC Film Style), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

Creates the familiar photographic vignette in which an image gradually fades into a background color, circular, rectangular or anything in between, with optional edge distortion, defocus and blend modes.

### Clean-room model and formulas

1. **Unpremultiply** the RGBA input; alpha is preserved.
2. **Neutral early-out** (View = Output): Opacity 0 or Mix with Original 100 returns the source untouched.
3. **Position** (vec2, default [0.5,0.5]): center in normalized layer coordinates. Centered coordinates `u = (x+0.5 - pos.x*W)/(W/2)`, `v = (y+0.5 - pos.y*H)/(H/2)` span -1..1 at the frame edges.
4. **Rotation** (-180..180°, default 0): rotates `(u,v)` clockwise on screen: `ru = u cos + v sin`, `rv = -u sin + v cos`.
5. **Aspect Ratio** (-100..100, default 0): negative is wider, positive taller (documented direction). `sx = 2^(-0.8a)`, `sy = 2^(0.8a)`, `au = ru/sx`, `av = rv/sy` with `a = aspect_ratio/100`.
6. **Roundness** (0..100, default 100): superellipse exponent `p = mix(8, 2, roundness/100)`; distance `d = (|au|^p + |av|^p)^(1/p)`. 100 = circle (p=2), 0 = square (p=8).
7. **Size** (0..100, default 55): clean-center radius `hole = 0.25 + 0.95*Size/100` in centered coordinates. Larger Size leaves more of the center untouched.
8. **Distortion** (0..100, default 0), **Distortion Size** (0..100, default 50), **Randomize** (0..100, default 0): periodic angular value noise `n = noise2(cos(theta)*freq + seed, sin(theta)*freq + seed*1.7, 11)` with `theta = atan2(av,au)`, `freq = 1.5 + 7.5*DistortionSize/100`, `seed = 0.2*Randomize`; `d *= 1 + (n-0.5)*0.65*Distortion/100`. The pattern is deterministic and periodic around the shape.
9. **Blur-Gang / Softness-Gang**: when a gang switch is on, Blur Y follows Blur X and Softness Y follows Softness X.
10. **Blur X/Y** (0..100, default 10) and **Softness X/Y** (0..100, default 35): directional ramp widths `wx = 0.02 + 0.45*SoftX + 0.60*BlurX`, `wy = 0.02 + 0.45*SoftY + 0.60*BlurY`; weighted by superellipse axis contributions `w = (|au|^p*wx + |av|^p*wy)/(|au|^p+|av|^p)`. Softness sets edge feather; Blur adds extra defocused reach.
11. **Vignette mask**: `mask = 1 - smoothstep(hole - w, hole + w, d)`; 1 = untouched source center, 0 = full vignette.
12. **View = Shape**: diagnostic matte output `RGB = mask * alpha`, `A = alpha` (white = clear source area, black = full vignette); ignores Color, Opacity, Blend Mode and Mix.
13. **Blend Mode** (View = Output): the vignette color is blended with the source per channel: Normal (color), Multiply (b*s), Screen (b+s-b*s), Overlay, Soft Light (Pegtop-style formula), Hard Light, Darken (min), Lighten (max), Add (min(1,b+s)). The official page does not enumerate the list; this set is a clean-room choice.
14. **Opacity** (0..100, default 80) and **mask**: `alphaMix = mask * Opacity/100`; `out = mix(src, blended, alphaMix)`.
15. **Mix with Original** (0..100, default 0): `final = mix(out, src, Mix/100)`; 100 = original source.
16. **Premultiply** by preserved source alpha and clamp to RGBA8.

`gpu_rendering` is accepted for control parity only; all options run the same deterministic RGBA8 WASM path. Mocha masks, Pixel Chooser, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Shape | Output = vignette result; Shape = diagnostic matte. |
| color | color | "#000000" | color | Vignette color (standard black by default). |
| opacity | float | 80 | 0..100 (percent) | Opacity of the colored vignette. |
| blur_x | float | 10 | 0..100 (percent) | Horizontal defocus softness. |
| blur_y | float | 10 | 0..100 (percent) | Vertical defocus softness (linked to Blur X when Blur-Gang is on). |
| blur_gang | bool | true | bool | Links Blur X and Blur Y. |
| position | vec2 | [0.5,0.5] | normalized vec2 | Center of the vignette. |
| roundness | float | 100 | 0..100 (percent) | 0 = square, 100 = circle. |
| size | float | 55 | 0..100 (percent) | Size of the clear center. |
| aspect_ratio | float | 0 | -100..100 (percent) | Negative = wider, positive = taller. |
| rotation | float | 0 | -180..180 (degrees) | Rotation around Position (clockwise positive). |
| distortion | float | 0 | 0..100 (percent) | Edge distortion amount. |
| distortion_size | float | 50 | 0..100 (percent) | Edge distortion detail frequency. |
| randomize | float | 0 | 0..100 (percent) | Deterministic distortion seed offset. |
| softness_x | float | 35 | 0..100 (percent) | Horizontal edge softness. |
| softness_y | float | 35 | 0..100 (percent) | Vertical edge softness (linked when Softness-Gang is on). |
| softness_gang | bool | true | bool | Links Softness X and Softness Y. |
| blend_mode | enum | "Normal" | Normal, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Add | How vignette color blends with the source. |
| mix_with_original | float | 0 | 0..100 (percent) | 0 = effect, 100 = original source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented BCC rendering preference; no output difference in NinoCut WASM. |

## Presets

`classic_film`, `soft_feather`, `rectangular_frame`, `oval_widescreen`, `warm_brown`, `off_center_spot`, `defocus_dream`, `distorted_grunge`, `shape_matte`.

## Defaults, fidelity notes and limits

The official documentation lists the controls and the directions for Aspect Ratio (-100 wider, +100 taller), but does not publish numeric defaults, ranges, internal shape math, distortion noise, blend mode list or how Blur and Softness differ internally. All numeric choices above are clean-room approximations: the superellipse shape, noise-based edge distortion, directional ramp weighting and blend formulas are original. View = Shape preserves alpha as a premultiplied matte; actual BCC host overlays may differ. No extra inputs are required and no neighborhood sampling is performed (only single source samples plus closed-form math and one `noise2` call when Distortion > 0).

## Performance

Single pass, four source samples per pixel, no loops or extra passes; one deterministic `noise2` lookup when Distortion > 0. Output is source-sized RGBA8.
