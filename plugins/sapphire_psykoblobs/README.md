# Sapphire PsykoBlobs (Clean-Room)

Clean-room NinoCut MainFX v3 remake of the documented **Boris FX Sapphire 2027 – PsykoBlobs** effect (Other Stylize), built from public research notes (documented controls, defaults and input descriptions) without copying vendor code. It blends the source clip with a field of blob elements and colorizes the combined result; Phase Speed makes the colors rotate automatically over time.

- Plugin id: `com.themikudev.mainfx.sapphire_psykoblobs`
- Effect name: `Sapphire PsykoBlobs`
- Output: `rgba8`, dimensions `same`
- Inputs: implicit `source` (premultiplied RGBA) and optional matte input **`mask`** (`role: matte`, `--effect-input mask=<png>`).

## Behavior

1. **Source preparation (Source Blur).** Two capped 3-tap Gaussian passes (`_src_h`, `_src_v`, taps at \(-\sigma, 0, +\sigma\), weights \(e^{-0.5}/2.2130613, 1/2.2130613, e^{-0.5}/2.2130613\), \(\sigma = \text{Source Blur}\) px) blur premultiplied RGBA. At Source Blur 0 the passes reduce to a nearest copy.
2. **Input Opacity.** `Normal` unpremultiplies the prepared source by its (blurred) alpha and processes straight RGB; `As Premult` processes the premultiplied RGB directly and keeps the prepared alpha; `All Opaque` treats RGB as straight opaque color, ignores alpha and uses base alpha 1.
3. **Blob field.**
   Fractal value noise: with \(u = (x - \text{Noise Shift}_x)\cdot f\cdot r_x / W\), \(v = (y - \text{Noise Shift}_y)\cdot f / H\) (\(f=\text{Noise Freq}\), \(r_x=\text{Noise Freq Relx}\)), the octave sum is \(\sum_{i=0}^{N-1} 2^{-i}\,\text{noise2}(2^i u, 2^i v, s + 7.31(i+1))\) normalized by \(\sum 2^{-i}\) with \(N=\operatorname{clamp}(\text{Noise Octaves},1,10)\) and \(s=0.137\cdot\text{Noise Seed}\). The blob pattern is \(0.8\cdot\operatorname{smoothstep}(0.42, 0.68, n)\).
4. **Combine and colorize.** The combined value is \(v = Y\cdot\max(\text{Source Scale},0) + \text{pattern}\), where \(Y\) is the Rec.709 luma of the prepared straight source (the pattern itself is never scaled). Phase is \(p = \text{Phase Start} + \text{time}\cdot\text{Phase Speed}\) in cycles. With \(b = v\cdot\max(\text{Freq Colors},0)\), each channel is \(c_k = 0.5 + 0.5\cos(2\pi(p + \text{Phase}_k + b\cdot\max(\text{Freq}_k,0)))\) for \(k\in\{R,G,B\}\).
5. **Grade.** In documented order: multiply by Brightness and per-channel Color; add Offset; scale saturation around Rec.709 luma; multiply by Scale By Source factor \(\operatorname{clamp}(Y_{orig}\cdot\max(\text{Scale By Src Amp},0),0,1)^{\text{Scale By Source}}\) using the original (unblurred) source luma; blend with the original straight source by Mix With Source; clamp.
6. **Output Opacity.** `Copy From Input` keeps base alpha and premultiplies the result by it; `All Opaque` outputs alpha 1 with unpremultiplied RGB.
7. **Mask.** The optional `mask` input is converted to a scalar (Mask Use Luma/Alpha), blurred with the same capped 3-tap separable Gaussian (\(\sigma=\text{Blur Mask}\), passes `_mask_h`, `_mask_v`), inverted by Invert Mask, and blends the original source with the processed result (white = effect, black = source). An omitted or fully zero/transparent mask reads as absent and applies the effect fully.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| noise_freq | float | 4 | 0.01..64 | Spatial frequency of the blob noise texture in cycles across the frame height. Increase for more blobs. |
| noise_freq_relx | float | 1 | 0.01..64 | Relative horizontal frequency of the noise texture (stretches blobs vertically when increased). |
| noise_octaves | int | 1 | 1..10 | Number of summed fractal noise octaves (1 = smooth blobs, each further octave doubles frequency and halves amplitude; capped at 10). |
| noise_seed | float | 0.23 | 0..1000 | Seed for the blob noise generator; different seeds give different blob layouts. |
| noise_shift | vec2 | [0, 0] | -10..10 | X/Y translation offset of the blob noise texture in pixels. |
| source_blur | float | 0.088 | 0..200 (pixels) | Smooths the source with a capped 3-tap separable Gaussian (sigma in pixels) before blending and colorization. 0 skips the blur passes. |
| source_scale | float | 1 | 0..10 | Scales the source brightness before adding the blob field; the added pattern is not scaled. |
| freq_colors | float | 4 | 0..64 | Frequency of the color pattern: cycles through the spectrum per unit of combined brightness. |
| freq_red | float | 1 | 0..32 | Frequency multiplier for the red color component. |
| freq_green | float | 1.1 | 0..32 | Frequency multiplier for the green color component. |
| freq_blue | float | 1.2 | 0..32 | Frequency multiplier for the blue color component. |
| phase_start | float | 0.5 | -16..16 (cycles) | Phase offset of the color patterns in cycles. |
| phase_speed | float | 1 | -16..16 (cycles/s) | Automatic phase animation speed in cycles per second (added as time * Phase Speed). 0 freezes the colors. |
| phase_red | float | 0 | -16..16 | Phase offset of the red color component in cycles. |
| phase_green | float | 0 | -16..16 | Phase offset of the green color component in cycles. |
| phase_blue | float | 0 | -16..16 | Phase offset of the blue color component in cycles. |
| brightness | float | 1 | 0..10 | Scales the brightness of the colorized result. |
| color | color | #ffffff | — | Per-channel RGB multiplier applied to the colorized result (e.g. yellow [1,1,0] removes blue). |
| offset | float | 0 | -8..2 | Gray value added to the graded result (subtracted when negative). 0.5 is middle gray. |
| saturation | float | 1 | 0..10 | Scales saturation around Rec.709 luma after Color and Offset. 0 yields monochrome, 1 is unchanged. |
| scale_by_source | float | 0 | 0..1 | Scales result brightness down by original source luma as this increases to 1: factor = clamp(src_luma * Scale By Src Amp, 0, 1) ^ Scale By Source. |
| scale_by_src_amp | float | 1 | 0..8 | Amplifies Scale By Source so brighter mids keep full brightness. No effect when Scale By Source is 0. |
| mix_with_source | float | 0 | 0..1 | Interpolates between the colorized result (0) and the original source (1). |
| input_opacity | enum | Normal | All Opaque, Normal, As Premult | Input alpha handling. All Opaque: treat RGB as straight opaque (faster, ignores alpha). Normal: unpremultiply, process straight, re-premultiply. As Premult: process premultiplied RGB directly. |
| output_opacity | enum | Copy From Input | Copy From Input, All Opaque | Output alpha: Copy From Input keeps the source alpha (1 for All Opaque input); All Opaque outputs alpha 1. |
| mask_use | enum | Luma | Luma, Alpha | Channel read from the optional mask input: Luma = Rec.709 luminance of straight RGB, Alpha = mask alpha. |
| blur_mask | float | 0.05 | 0..200 (pixels) | Blurs the mask scalar with a capped 3-tap separable Gaussian (sigma in pixels). |
| invert_mask | bool | false | — | Inverts the mask so the effect applies to black mask areas and keeps the source in white areas. Ignored without a mask input. |

## Presets

- **default_boil**: Documented defaults: smooth 4-cycle blobs with animated color boiling.
- **lava_lamp**: Large soft blobs with warm red-shifted spectrum and stronger source blur.
- **plasma_static**: Busy high-frequency static plasma with frozen colors.
- **toxic_ooze**: Green-biased ooze with lifted offset and denser green cycles.
- **deep_neon**: Stretched wide blobs with 4 octaves and vivid neon cycling.
- **source_blend**: Source-weighted blobs mixed 50% back over the original clip.

## Alpha and color notes

- Output RGB is premultiplied. `Input Opacity: Normal` (default) and `As Premult` keep the input alpha; `All Opaque` ignores input alpha and outputs alpha 1. `Output Opacity: All Opaque` forces alpha 1.
- Phase Speed animates with the host `time` (seconds), so colors boil deterministically per frame and freeze at Phase Speed 0.

## Clean-room approximations and limits

- The official documentation lists controls, defaults and descriptions but not the internal formula. The noise-to-blob mapping, stripe phase reference (frame height along the rotated axis), cosine RGB colorization, Scale By Source formula, grade order, blur taps and mask blur are clean-room choices documented above.
- All sliders use finite bounds in the manifest even where the vendor lists open ranges (e.g. Noise Shift -10..10, Phase values -16..16, Stripe Dir -360..360, Stripe Mag 0..16).
- Noise Octaves supports 1..10 via an explicit loop; each octave costs one `noise2` call and the loop is skipped above the chosen octave count. The source and mask blur taps are skipped when their sigma is 0 and all mask passes skip sampling when no mask input is available.
- Fuel: 4 capped 3-tap preparation passes (source H/V, mask H/V) plus one shader; no extra sampling in the shader apart from reading pass results.
