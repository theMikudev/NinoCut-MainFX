---
name: mainfx-sapphire-jpegdamage
description: mainfx-sapphire-jpegdamage usage notes for the NinoCut MainFX suite.
---

# Sapphire JpegDamage

Clean-room NinoCut effect `com.themikudev.mainfx.sapphire_jpegdamage` (effect name `Sapphire JpegDamage`) creates JPEG compression artifacts and random decompression errors from the documented Boris FX Sapphire 2027 JpegDamage controls.

## When to use

- Low-quality web/video transmission looks with visible 8 px-scaled blocking (`quality`, `res_factor`, `res_rel_x`).
- Datamosh / corrupted-stream glitches (`error_rate`, `err_block_density`, `error_amp`, `error_coherence`, `jitter_frames`, `rand_seed`).
- Unusual blocky frequency-mangled versions through `all_freq_scale`, `x_freq_scale`, `y_freq_scale`, `low_freq_scale`, `mid_freq_scale`, `high_freq_scale`, `affect_luma`, `affect_chroma`.
- Region-limited application via `--effect-input mask=<png>` (white = effect, black = source; `invert_mask` flips it).

## Key controls

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| quality | float | 0.1 | 0.01..1 | JPEG quality: lower values give coarser band quantization and therefore stronger normal JPEG artifacts (blocks, ringing-like posterization). 1 is nearly lossless. |
| res_factor | int | 1 | 1..16 | Downres factor: the JPEG block grid becomes 8 * Res Factor pixels tall and wide (1 = 8 px blocks, 2 = 16 px, 3 = 24 px, ...). Larger values create larger, more noticeable JPEG blocks. |
| res_rel_x | float | 1 | 0.01..16 | Horizontal relative downres: multiplies the block width without changing block height, so JPEG blocks become rectangular when not 1. |
| all_freq_scale | float | 1 | 0..4 | Scales all JPEG frequency bands. Values other than 1 produce abnormal, blocky versions of the input. |
| x_freq_scale | float | 1 | 0..4 | Scales horizontal JPEG frequencies (approximated as a geometric-mean AC detail multiplier combined with Y Freq Scale). |
| y_freq_scale | float | 1 | 0..4 | Scales vertical JPEG frequencies (approximated as a geometric-mean AC detail multiplier combined with X Freq Scale). |
| low_freq_scale | float | 1 | 0..4 | Scales the soft low-frequency band (block DC quantization error). |
| mid_freq_scale | float | 1 | 0..4 | Scales the middle frequency band (block center relative to block average). |
| high_freq_scale | float | 1 | 0..4 | Scales the sharp high-frequency band (pixel detail relative to block center). At low Quality the high band is quantized away. |
| affect_luma | float | 1 | 0..4 | How strongly the frequency scales affect the luminance component: 0 = no luminance change, 1 = normal, above 1 exaggerates. |
| affect_chroma | float | 0.5 | 0..4 | How strongly the frequency scales affect the chroma components: 0 = no chroma change, 0.5 default, above 1 exaggerates. |
| error_rate | float | 0 | 0..10 | If positive, random decompression errors are introduced per block. Larger values make errors more likely and more even/grainy. 0 disables errors. |
| err_block_density | float | 0.75 | 0..1 | Fraction of JPEG blocks eligible for errors (0.5 = half of the blocks, 1.0 = all blocks). |
| error_amp | float | 1 | 0..10 | Amplitude of the decompression errors; larger values give more obvious color/block corruption. No effect unless Error Rate is positive. |
| error_coherence | float | 1 | 0..10 | Groups error blocks into clusters as this increases (0 = evenly distributed single-block errors, higher = clustered corruptions). |
| jitter_frames | int | 1 | 0..64 | 0 keeps the same error pattern on every frame; 1 uses new errors each frame; 2 changes errors every other frame; and so on. |
| rand_seed | float | 0.123 | 0..1000 | Seed for the deterministic error generator: different seeds give different error patterns, the same seed repeats exactly. |
| flip_noise_vertically | bool | false | — | Flips the error noise field vertically. |
| scale_lights | float | 1 | 0..10 | Scales the brightness of the result. |
| offset_darks | float | 0 | -2..2 | Gray value added to darker regions (scaled by 1 - luma); negative values deepen darks and increase contrast. |
| saturation | float | 1 | -4..8 | Scales color saturation around Rec.709 luma. 0 is monochrome, 1 unchanged, negative values invert chroma. |
| mask_use | enum | Luma | Luma, Alpha | Channel read from the optional mask input: Luma = Rec.709 luminance of straight RGB, Alpha = mask alpha. |
| blur_mask | float | 0.05 | 0..200 (pixels) | Blurs the mask scalar with a capped 3-tap separable Gaussian (sigma in pixels). |
| invert_mask | bool | false | — | Inverts the mask so the effect applies to black mask areas and the source is kept in white areas. Ignored without a mask input. |

## Presets

- **default_stream**: Documented defaults: strong 8 px block artifacts at Quality 0.1 without random errors.
- **web_low_quality**: Aggressive low-quality web compression look without random errors.
- **datamosh**: Heavy clustered decompression errors with larger blocks and animated jitter.
- **vhs_transmission**: Rectangular blocks, damped frequencies and sparse clustered transmission errors.
- **blocky_poster**: Very large posterized blocks with amplified frequencies and boosted saturation.
- **frozen_glitch**: Static, dense corruption pattern that stays identical on every frame.
- **clean_high**: Nearly clean high-quality JPEG pass with a faint block grid.

## Examples

- Default look: `--effect-plugin com.themikudev.mainfx.sapphire_jpegdamage`
- Heavy corruption: add `--effect-preset datamosh`
- Frozen glitch pattern: add `--effect-preset frozen_glitch`
- Masked application: add `--effect-input mask=matte.png`
- Animation: `error_rate` / `error_amp` are animatable; with `jitter_frames` = 1 the error pattern changes every frame automatically when Error Rate > 0.

## Notes

- Alpha is preserved, output stays premultiplied; transparent pixels remain 0.
- Procedural approximation: 4 quadrant bilinear taps give the block DC, 1 center tap gives the mid band and the pixel gives the high band; no real DCT/codec is run. X/Y Freq Scale act as a combined AC multiplier.
- Fuel: 2 capped 3-tap mask passes + fixed-size shader (5 bilinear taps, optional hash error branch). Error branch is skipped at Error Rate 0.
