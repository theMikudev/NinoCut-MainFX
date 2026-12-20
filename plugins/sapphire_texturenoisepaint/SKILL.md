---
name: mainfx-sapphire_texturenoisepaint
description: mainfx-sapphire_texturenoisepaint usage notes for the NinoCut MainFX suite.
---

# TextureNoisePaint

Use `com.themikudev.mainfx.sapphire_texturenoisepaint` (catalog `fx-sapphire_texturenoisepaint`) for a clean-room remake of Boris FX Sapphire 2027 TextureNoisePaint (Procedural Textures, S_TextureNoisePaint): noise-seeded directional brush-stroke texture that follows source edges.

## Controls

- Defaults: `noise_frequency` 5, `noise_freq_rel_x` 1, `noise_octaves` 1, `noise_seed` 0.23, `noise_shift` [0, 0], `stroke_frequency` 30, `stroke_length` -5, `stroke_align` 0, `sharpen` 2, `sharpen_width` 0.1, `jitter_frames` 0, `brightness` 1, `color` [1, 1, 1], `saturation` 0.8, `offset` 0, `bg_brightness` 1, `combine` Texture Only, `input_opacity` Normal, `output_opacity` Copy From Input, `use_mask` off, `mask_use` Luma, `blur_mask` 0.05, `invert_mask` off.
- 23 typed parameters across groups `Noise`, `Strokes`, `Sharpening`, `Animation`, `Colour`, `Composite`, `Alpha`, `Mask`.
- Optional inputs: `background` (image), `mask` (matte); output `rgba8`, same dimensions, premultiplied.
- Presets: `classic_noise_paint`, `impasto_oil`, `hairy_ink`, `neon_brush`, `animated_jitter`, `soft_pastel`.

## Quick recipes

- Stroke size/density: `stroke_frequency` (30 default); elongation by `stroke_length` (positive = along source edges, negative = perpendicular HairyPaint, magnitude = elongation). Length 0 gives isotropic noise blobs and skips the direction field.
- Direction coherence: `stroke_align` lowers direction-field frequency and blends toward a smoother field so nearby strokes are more parallel.
- Detail: `noise_frequency`, `noise_freq_rel_x`, `noise_octaves`, `noise_seed`, `noise_shift` shape the initial noise; `sharpen` and `sharpen_width` control analytic unsharp detail (negative softens).
- Animation: `jitter_frames` = 0 keeps strokes fixed (even when other parameters animate); 1 re-randomises each frame, 2 every second frame, up to 120.
- Grade: `brightness`, `color`, `saturation` (0.8 default), `offset` (-8..2). Overlay via `combine` + `bg_brightness`; matte via `use_mask` + mask input.

## Clean-room algorithm

- **Coordinates and time**: pixel centres map to frame-centred units (1 = smaller frame dimension) plus Noise Shift. Jitter Frames `N`: 0 keeps strokes fixed; N > 0 advances a hash epoch `floor(frame/N)` that offsets the stroke noise's third axis, re-randomising stroke positions every N frames.
- **Initial noise**: Noise Octaves (1..10) of deterministic `noise3` at Noise Frequency × Noise Freq Rel X (X) and Noise Frequency (Y), frequency doubling and 0.5 amplitude decay, normalised and contrast-stretched. It contributes 32% of the final scalar.
- **Stroke orientation**: when Stroke Length is non-zero, a smooth procedural angle field `2π * noise2(u*df, v*df)` with `df = max(0.18, 1.8/(1 + 0.5*StrokeAlign))` sets stroke direction. For Stroke Align > 0 the vector is blended toward a second field at 0.35× the frequency with weight `Align/(Align+2)`, making neighbouring strokes more parallel. Source-edge alignment uses four fixed taps 2 px left/right/up/down (no sampling loop) to form the source luma gradient `(gx, gy)`; its strength `clamp(hypot(gx, gy) * minDim * 0.12, 0, 1)` blends the procedural direction toward the edge direction. Positive Stroke Length follows edges (`atan2(gy, gx) + 90°`); negative Stroke Length follows the gradient perpendicular to edges (HairyPaint). Stroke Length 0 makes the kernel isotropic and skips the whole direction/source-tap branch (early-out).
- **Anisotropic strokes**: rotated coordinates `along = u·dir_x + v·dir_y`, `across = -u·dir_y + v·dir_x` are scaled by `sf/(1 + 0.65|StrokeLength|)` and `StrokeFrequency` respectively. A 3-octave bounded `noise3` field (0.5 amplitude decay) in these coordinates produces elongated brush streaks; a companion 3-octave field at half frequency provides the soft version.
- **Analytic Sharpen**: `gain = clamp(Sharpen * (0.12 + 2.2*SharpenWidth), -4, 8)`, `stroke = clamp(fine + gain*(fine - soft), 0, 1)`. Positive Sharpen enhances edges/detail; negative softens. Sharpen Width scales the effect. No neighbourhood sharpening taps are used. Final scalar = `0.32*baseNoise + 0.68*stroke`.
- **Colour**: scalar × Brightness × Color; Saturation scales chroma around Rec.709 luma; Offset is added to all channels; clamped 0..1, then Background combine, opacity and mask.

## Limits and fuel

- Sapphire's exact stroke generator, source-direction estimation, sharpening kernel and jitter hashing are not publicly documented; this is a clean-room bounded noise/math approximation using the documented controls and fixed 4-tap source gradient for direction.
- Source gradient taps use nearest-neighbour premultiplied `sample_r/g/b` (clamped at edges), converted to Rec.709 luma; on flat or black sources the gradient is zero and strokes follow the procedural direction field. Alpha is not divided out of the 4 direction taps, which only affects alignment strength on transparent edges, not colour/compositing.
- Clean-room bounds: Noise Frequency 0.1..100, Noise Freq Rel X 0.01..100, Noise Octaves 1..10, Noise Seed 0..10000, Noise Shift ±100, Stroke Frequency 0.1..200, Stroke Length ±64, Stroke Align 0..16, Sharpen ±8, Sharpen Width 0..8, Jitter Frames 0..120, Brightness 0..8, Saturation 0..10, Offset -8..2, Bg Brightness 0..8, Blur Mask 0..100.
- **Loops**: initial noise 1..10 octaves, stroke field fixed 3 octaves × 2 (fine + soft), optional mask blur three fixed 5-tap separable passes. No sampling loops. Direction/source-tap branch is skipped when Stroke Length is 0; source-edge blend skipped when gradient is zero; jitter epoch is skipped when Jitter Frames is 0.

Per-pixel work: 2 noise2 calls for direction (only when Stroke Length != 0), 12 fixed source taps for the gradient (same condition; no loop), NoiseOctaves noise3 calls (1..10) plus 6 fixed noise3 calls for stroke/soft fields. Worst case ~16 noise3 + 2 noise2 + 12 taps, deterministic fuel below 1024 units/pixel.

- Clean-room numerical output is not bit-identical to Sapphire; no on-screen widgets or Mocha tracking controls exist in NinoCut. Presets apply named overrides on top of manifest defaults.
