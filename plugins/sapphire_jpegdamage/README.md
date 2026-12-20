# Sapphire JpegDamage (Clean-Room)

Clean-room NinoCut MainFX v3 remake of the documented **Boris FX Sapphire 2027 – JpegDamage** effect (Other Stylize), built from public research notes (documented controls, defaults and input descriptions) without copying vendor code. It produces JPEG-compression artifacts and random decompression errors for low-quality digital transmission looks.

- Plugin id: `com.themikudev.mainfx.sapphire_jpegdamage`
- Effect name: `Sapphire JpegDamage`
- Output: `rgba8`, dimensions `same`
- Inputs: implicit `source` (premultiplied RGBA) and optional matte input **`mask`** (`role: matte`, `--effect-input mask=<png>`).

## Behavior

1. **Block grid.** JPEG blocks are \(b_w = 8\cdot\text{Res Factor}\cdot\text{Res Rel X}\) pixels wide and \(b_h = 8\cdot\text{Res Factor}\) pixels tall (minimum 1 px). Each pixel belongs to block \((\lfloor x/b_w\rfloor, \lfloor y/b_h\rfloor)\).
2. **Band decomposition (procedural, DCT-inspired).** All samples are converted to straight RGB by dividing premultiplied RGB by alpha. The **DC** is the average of 4 bilinear taps at the block quadrant centers; the **mid** reference is a bilinear tap at the block center; the **high** reference is the current source pixel.
3. **Quality and quantization.** With \(q=\operatorname{clamp}(\text{Quality},0.01,1)\), the base step is \(s = 0.03 + 1.15(1-q)^{2.2}\). Band steps are \(1.6s\) (DC/low), \(s\) (mid), \(0.8s\) (high). Each band is rounded to the nearest multiple of its step (band-pass quantization), producing blocking and posterization at low Quality and near-transparent fidelity at Quality 1.
4. **Frequency scaling and Affect Luma/Chroma.** Frequency keys are \(K_{low}=\text{All}\cdot\text{Low}\), \(K_{mid}=\text{All}\cdot\text{Mid}\cdot\sqrt{X\cdot Y}\), \(K_{high}=\text{All}\cdot\text{High}\cdot\sqrt{X\cdot Y}\). For each band the luma component is scaled by \(\max(0,1+(K-1)\cdot\text{Affect Luma})\) and the chroma remainder by \(\max(0,1+(K-1)\cdot\text{Affect Chroma})\); the reconstructed bands are summed onto the unquantized DC.
5. **Random decompression errors.** When Error Rate > 0, each block draws a deterministic hash value (clustered with a coarser group hash weighted by Error Coherence, optionally vertically flipped, keyed by \(\lfloor\text{frame}/\max(1,\text{Jitter Frames})\rfloor\) when Jitter Frames > 0, and Rand Seed). Blocks below probability \(\text{Density}\cdot(1-e^{-0.45\cdot\text{Error Rate}})\) receive per-channel block offsets scaled by Error Amp plus fine per-pixel grain. Jitter Frames 0 gives a frozen pattern.
6. **Grade.** Scale Lights multiplies RGB; Offset Darks adds \(\text{Offset Darks}\cdot(1-\operatorname{clamp}(\text{luma},0,1))\) to all channels; Saturation scales chroma around Rec.709 luma; result is clamped and re-premultiplied by source alpha.
7. **Mask.** The optional `mask` input is converted to a scalar (Mask Use Luma/Alpha), blurred with a capped 3-tap separable Gaussian (\(\sigma=\text{Blur Mask}\), passes `jd_mask_h`, `jd_mask_v`), inverted by Invert Mask, and mixes source with the processed result (white = effect, black = source). An omitted or zero/transparent mask applies the effect fully.

## Parameters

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

## Alpha and color notes

- Output alpha equals source alpha; output RGB is premultiplied. Transparent pixels stay 0.
- Block sampling and processing run in straight RGB, so partly transparent edges are processed by their unpremultiplied color.

## Clean-room approximations and limits

- The official documentation lists controls, defaults and descriptions but not the internal algorithm. This is **not** a real JPEG/DCT encoder: blocks are analyzed via 4 quadrant taps, one center tap and the current pixel into low/mid/high bands with scalar quantization. X/Y Freq Scale enter through the geometric mean \(\sqrt{XY}\) of the AC bands rather than separate horizontal/vertical DCT bases. Noise patterns use deterministic hashes of block coordinates, frame group and seed (no ambient randomness).
- Saturation and Offset Darks allow any vendor range; the manifest uses finite bounds (-4..8 and -2..2).
- Fuel: 2 capped 3-tap mask passes (skipped when no mask input) plus a shader with 4 quadrant bilinear taps in a fixed 4-iteration loop, 1 center bilinear tap, closed-form math and an optional error branch with 4 hash calls per pixel. Error branch is skipped entirely at Error Rate 0.
