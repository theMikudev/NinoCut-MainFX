---
name: mainfx-sapphire_texturenoiseemboss
description: mainfx-sapphire_texturenoiseemboss usage notes for the NinoCut MainFX suite.
---

# TextureNoiseEmboss

Use `com.themikudev.mainfx.sapphire_texturenoiseemboss` (catalog `fx-sapphire_texturenoiseemboss`) for a clean-room remake of Boris FX Sapphire 2027 TextureNoiseEmboss (Procedural Textures, S_TextureNoiseEmboss): fractal noise relief lit as a directional emboss.

## Controls

- Defaults: `frequency` 2, `frequency_rel_x` 1.5, `octaves` 5, `seed` 0.23, `bumps_scale` 2.5, `bumps_threshold` 0, `bumps_smooth` 0, `shift` [0, 0], `light_dir` [0.389, 0.33], `hilight_brightness` 0.5, `hilight_size` 0.5, `brightness` 1, `surface_color` [0.75, 0.75, 0.75], `light_color` [1, 1, 1], `show_light_dir` on, `bg_brightness` 1, `combine` Texture Only, `input_opacity` Normal, `output_opacity` Copy From Input, `use_mask` off, `mask_use` Luma, `blur_mask` 0.05, `invert_mask` off.
- 23 typed parameters across groups `Pattern`, `Bumps`, `Transform`, `Lighting`, `Colour`, `Composite`, `Alpha`, `Mask`.
- Optional inputs: `background` (image), `mask` (matte); output `rgba8`, same dimensions, premultiplied.
- Presets: `classic_emboss`, `rough_stone`, `liquid_chrome`, `gold_leaf`, `embossed_paper`, `screen_macro`.

## Quick recipes

- Classic relief: defaults (Frequency 2, Rel X 1.5, Octaves 5, Bumps Scale 2.5, Light Dir [0.389, 0.33], grey 0.75 surface).
- Change relief depth with `bumps_scale`; use `bumps_threshold` to create flat low "lakes"; use `bumps_smooth` to tame high octaves.
- Move/angle the light with `light_dir`; specular via `hilight_brightness` and `hilight_size`; tint via `surface_color`, `light_color`, `brightness`.
- `show_light_dir` is a compatibility no-op in NinoCut. Combine over a source/background with `combine` + `bg_brightness`; matte with `use_mask` + mask input.

## Clean-room algorithm

- **Coordinates**: frame-centred units (1 = smaller frame dimension), shifted by Shift, scaled by Frequency * Frequency Rel X horizontally and Frequency vertically.
- **Bounded height field**: Octaves (1..10) of deterministic `noise3` with frequency doubling and 0.5 amplitude decay (fractal 1/f). Bumps Smooth analytically attenuates octave k by `1 / (1 + 0.65 * BumpsSmooth * k^2)` (spectral low-pass, no blur taps). The height is evaluated at the pixel and at two neighbouring points offset by 0.75 pixels in noise space inside the same octave loop (three noise3 samples per octave, 30 worst case).
- **Bumps Scale / Threshold**: heights are averaged by the amplitude sum. Bumps Threshold is subtracted and clamped at 0 at all three sample points before the finite-difference slopes are taken, so regions under the threshold become flat "lakes" with zero relief. Bumps Scale and an octave-count normalisation `1/(1 + 0.45*(Octaves-1))` scale the slopes into tilt `(tx, ty) = -gain * (dh/du, dh/dv)`; the normal is `normalize(tx, ty, 1)`.
- **Lighting**: Light Dir X/Y defines the light vector; its Z is `sqrt(max(1 - X² - Y², 0.05))` and the vector is normalised. Diffuse shading is `clamp(0.30 + 0.70 * N·L / Lz, 0, 2.2)` (flat surface = 1.0, slopes darken toward shadow or lift toward light). Specular is Blinn-style `pow(max(N·H, 0), 4/HilightSize²) * HilightBrightness` with `H = normalize(L + (0,0,1))`. Final texture = `(SurfaceColor * LightColor * diffuse + LightColor * spec * 0.85) * Brightness`, clamped 0..1.
- **Show Light Dir** is accepted for host compatibility and has no pixel effect.

## Limits and fuel

- Sapphire's exact bump normalisation, light Z convention, diffuse/specular model and internal smoothing are not publicly documented; this is a clean-room closed-form emboss using the documented controls.
- Clean-room bounds: Frequency 0.1..100, Frequency Rel X 0.01..100, Octaves 1..10, Seed 0..10000, Bumps Scale ±8, Bumps Threshold 0..4, Bumps Smooth 0..8, Shift ±100, Light Dir ±8, Hilight Brightness 0..1, Hilight Size 0.1..8, Brightness 0..8, Bg Brightness 0..8, Blur Mask 0..100.
- No sampling loops are used for the emboss: the height loop is capped at 10 octaves and takes exactly three `noise3` samples per octave (max 30); no image blur passes. Optional mask blur adds three fixed 5-tap separable passes only when enabled. Cost is constant per pixel, independent of time (the texture is static) and resolution.

Per-pixel work: 3 noise3 calls × Octaves (3..30 calls), finite-difference normal, lighting, compositing; deterministic fuel well below 1024 units/pixel at default 5 octaves.

- Clean-room numerical output is not bit-identical to Sapphire; no on-screen widgets or Mocha tracking controls exist in NinoCut. Presets apply named overrides on top of manifest defaults.
