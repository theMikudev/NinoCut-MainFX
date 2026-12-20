# TextureNoisePaint

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_texturenoisepaint` (catalog `fx-sapphire_texturenoisepaint`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id `S_TextureNoisePaint`). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied; every internal formula is a clean-room definition documented below.

## Behaviour

Creates a painterly brush-stroke texture from a deterministic initial noise field and an orientation field. Stroke Length selects strokes along source-image edges (positive) or perpendicular to them (negative, HairyPaint) while Stroke Frequency sets stroke density and Stroke Align smooths stroke directions. Bounded anisotropic noise octaves produce curved streaks; Sharpen and Sharpen Width apply an analytic unsharp detail boost; Jitter Frames re-randomises strokes every N frames (0 = fixed). Brightness, Color, Saturation and Offset grade the result before Combine, opacity and Mask; same-size premultiplied RGBA8 output.

## Algorithm (clean-room)

- **Coordinates and time**: pixel centres map to frame-centred units (1 = smaller frame dimension) plus Noise Shift. Jitter Frames `N`: 0 keeps strokes fixed; N > 0 advances a hash epoch `floor(frame/N)` that offsets the stroke noise's third axis, re-randomising stroke positions every N frames.
- **Initial noise**: Noise Octaves (1..10) of deterministic `noise3` at Noise Frequency × Noise Freq Rel X (X) and Noise Frequency (Y), frequency doubling and 0.5 amplitude decay, normalised and contrast-stretched. It contributes 32% of the final scalar.
- **Stroke orientation**: when Stroke Length is non-zero, a smooth procedural angle field `2π * noise2(u*df, v*df)` with `df = max(0.18, 1.8/(1 + 0.5*StrokeAlign))` sets stroke direction. For Stroke Align > 0 the vector is blended toward a second field at 0.35× the frequency with weight `Align/(Align+2)`, making neighbouring strokes more parallel. Source-edge alignment uses four fixed taps 2 px left/right/up/down (no sampling loop) to form the source luma gradient `(gx, gy)`; its strength `clamp(hypot(gx, gy) * minDim * 0.12, 0, 1)` blends the procedural direction toward the edge direction. Positive Stroke Length follows edges (`atan2(gy, gx) + 90°`); negative Stroke Length follows the gradient perpendicular to edges (HairyPaint). Stroke Length 0 makes the kernel isotropic and skips the whole direction/source-tap branch (early-out).
- **Anisotropic strokes**: rotated coordinates `along = u·dir_x + v·dir_y`, `across = -u·dir_y + v·dir_x` are scaled by `sf/(1 + 0.65|StrokeLength|)` and `StrokeFrequency` respectively. A 3-octave bounded `noise3` field (0.5 amplitude decay) in these coordinates produces elongated brush streaks; a companion 3-octave field at half frequency provides the soft version.
- **Analytic Sharpen**: `gain = clamp(Sharpen * (0.12 + 2.2*SharpenWidth), -4, 8)`, `stroke = clamp(fine + gain*(fine - soft), 0, 1)`. Positive Sharpen enhances edges/detail; negative softens. Sharpen Width scales the effect. No neighbourhood sharpening taps are used. Final scalar = `0.32*baseNoise + 0.68*stroke`.
- **Colour**: scalar × Brightness × Color; Saturation scales chroma around Rec.709 luma; Offset is added to all channels; clamped 0..1, then Background combine, opacity and mask.

## Inputs, output and compositing

- **background** (optional, role `background`): when supplied it replaces the implicit source as the Background layer; ignored in Texture Only mode. Missing input or missing clip falls back to the source layer. Stroke direction always reads the implicit source layer through four fixed spatial gradient taps (no sampling loop), even when an explicit background input is supplied for compositing.
- **mask** (optional, role `matte`): active only when `use_mask` is on and the input exists. `mask_use` Luma uses Rec.709 luminance of straight RGB, Alpha uses mask alpha. `blur_mask` applies the fixed 5-tap separable Gaussian (sigma in pixels, clamped 0..100; < 0.0001 selects the bypass copy). `invert_mask` flips the matte. White areas use the painted result, black areas keep the source.
- **Combine**: `Texture Only` ignores the Background; `Mult`, `Add`, `Screen`, `Difference` and `Overlay` (background as base) blend straight channels after scaling the background by `bg_brightness`.
- **Opacity**: `input_opacity` = All Opaque / Normal / As Premult controls how the background/source is interpreted; `output_opacity` = All Opaque forces alpha 1, Copy From Input copies source alpha (All Opaque input mode also forces opaque output).
- **Output**: `rgba8`, dimensions `same`, premultiplied RGB (straight RGB multiplied by output alpha).

## Parameters

| Name | Type | Default | Bounds | Group |
| --- | --- | --- | --- | --- |
| `noise_frequency` | float | 5 | 0.1..100 | Noise |
| `noise_freq_rel_x` | float | 1 | 0.01..100 | Noise |
| `noise_octaves` | int | 1 | 1..10 | Noise |
| `noise_seed` | float | 0.23 | 0..10000 | Noise |
| `noise_shift` | vec2 | [0,0] | — | Noise |
| `stroke_frequency` | float | 30 | 0.1..200 | Strokes |
| `stroke_length` | float | -5 | -64..64 | Strokes |
| `stroke_align` | float | 0 | 0..16 | Strokes |
| `sharpen` | float | 2 | -8..8 | Sharpening |
| `sharpen_width` | float | 0.1 | 0..8 | Sharpening |
| `jitter_frames` | int | 0 | 0..120 | Animation |
| `brightness` | float | 1 | 0..8 | Colour |
| `color` | color | [1,1,1] | — | Colour |
| `saturation` | float | 0.8 | 0..10 | Colour |
| `offset` | float | 0 | -8..2 | Colour |
| `bg_brightness` | float | 1 | 0..8 | Composite |
| `combine` | enum | "Texture Only" | — | Composite |
| `input_opacity` | enum | "Normal" | — | Alpha |
| `output_opacity` | enum | "Copy From Input" | — | Alpha |
| `use_mask` | bool | false | — | Mask |
| `mask_use` | enum | "Luma" | — | Mask |
| `blur_mask` | float | 0.05 | 0..100 | Mask |
| `invert_mask` | bool | false | — | Mask |

Defaults: `noise_frequency` 5, `noise_freq_rel_x` 1, `noise_octaves` 1, `noise_seed` 0.23, `noise_shift` [0, 0], `stroke_frequency` 30, `stroke_length` -5, `stroke_align` 0, `sharpen` 2, `sharpen_width` 0.1, `jitter_frames` 0, `brightness` 1, `color` [1, 1, 1], `saturation` 0.8, `offset` 0, `bg_brightness` 1, `combine` Texture Only, `input_opacity` Normal, `output_opacity` Copy From Input, `use_mask` off, `mask_use` Luma, `blur_mask` 0.05, `invert_mask` off.

## Presets

| Preset | Description |
| --- | --- |
| `classic_noise_paint` | Documented Sapphire defaults: single-octave noise at Frequency 5, dense perpendicular hairy-paint strokes (Frequency 30, Length -5), Sharpen 2, saturation 0.8. |
| `impasto_oil` | Broad, long aligned oil strokes with richer octave detail, strong sharpening and boosted warm-biased colour. |
| `hairy_ink` | Fine, dense perpendicular strokes at high frequency with a long negative length, smoothed direction field and deep high-contrast tone. |
| `neon_brush` | Electric cyan-violet painted strokes with aggressive sharpening, saturated colour and lifted brightness. |
| `animated_jitter` | Medium stroke field re-randomised every frame with softer sharpening, lower saturation and a slight mid-grey lift. |
| `soft_pastel` | Softened, broad strokes with negative sharpening, pastel desaturation and a warm pale lift, screened over the background. |

## Approximations, bounds and fuel

- Sapphire's exact stroke generator, source-direction estimation, sharpening kernel and jitter hashing are not publicly documented; this is a clean-room bounded noise/math approximation using the documented controls and fixed 4-tap source gradient for direction.
- Source gradient taps use nearest-neighbour premultiplied `sample_r/g/b` (clamped at edges), converted to Rec.709 luma; on flat or black sources the gradient is zero and strokes follow the procedural direction field. Alpha is not divided out of the 4 direction taps, which only affects alignment strength on transparent edges, not colour/compositing.
- Clean-room bounds: Noise Frequency 0.1..100, Noise Freq Rel X 0.01..100, Noise Octaves 1..10, Noise Seed 0..10000, Noise Shift ±100, Stroke Frequency 0.1..200, Stroke Length ±64, Stroke Align 0..16, Sharpen ±8, Sharpen Width 0..8, Jitter Frames 0..120, Brightness 0..8, Saturation 0..10, Offset -8..2, Bg Brightness 0..8, Blur Mask 0..100.
- **Loops**: initial noise 1..10 octaves, stroke field fixed 3 octaves × 2 (fine + soft), optional mask blur three fixed 5-tap separable passes. No sampling loops. Direction/source-tap branch is skipped when Stroke Length is 0; source-edge blend skipped when gradient is zero; jitter epoch is skipped when Jitter Frames is 0.

Per-pixel work: 2 noise2 calls for direction (only when Stroke Length != 0), 12 fixed source taps for the gradient (same condition; no loop), NoiseOctaves noise3 calls (1..10) plus 6 fixed noise3 calls for stroke/soft fields. Worst case ~16 noise3 + 2 noise2 + 12 taps, deterministic fuel below 1024 units/pixel.

## Usage

```powershell
ninocut render start project.json --output out.mp4 --effect-plugin com.themikudev.mainfx.sapphire_texturenoisepaint --effect-preset classic_noise_paint --json
```

Pass typed overrides with `--effect-params '{"stroke_length":{"keyframes":[{"frame":0,"value":-12},{"frame":60,"value":10}],"interpolation":"ease"},"stroke_align":2,"jitter_frames":1}'`, an optional background with `--effect-input background=bg.png` (use `combine` to blend it), and an optional matte with `--effect-input mask=matte.png` together with `"use_mask":true`.

## Compatibility notes

- Clean-room port; numerical output will not be bit-identical to Boris FX Sapphire.
- No `version` field is declared in the manifest; package versioning is supplied by the release tag/packager.
- Manifest schema `ninocut.plugin/v3`, single effect, skills `SKILL.md`, 6 named presets applying parameter subsets over defaults.
