# Solarize

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_solarize`, catalog `fx-sapphire-solarize` (clean-room 1:1 remake inspired by Boris FX Sapphire 2027 Solarize, S_Solarize, Other Stylize category).

Produces a solarization look by inverting colors wherever a channel's brightness exceeds **Threshold**, then shaping color with **Saturation**, optional **Invert**, **Brightness** and **Offset Darks**. An optional **Mask** input limits the effect spatially. Source alpha is preserved; RGB is processed straight (unpremultiplied) and written premultiplied.

## Clean-room notice

This plugin is a clean-room reimplementation written from public research notes describing the documented controls and behavior of Sapphire Solarize. No Sapphire source code, binaries, presets or internal tables were copied or inspected. The official documentation describes the controls and their intent but not the internal formulas, so the exact math, order of operations, color weights, blur kernel and edge behavior below are documented clean-room choices consistent with the public descriptions. Known approximations are listed at the end.

## Pipeline and formulas

All color math works on straight (unpremultiplied) RGB in 0..1. For each pixel with premultiplied input (P_r, P_g, P_b, a) and channels c in {r, g, b}:

1. **Unpremultiply:** s = clamp(P / a, 0, 1) (0 when a = 0).
2. **Threshold fold (per channel):** f = (s > Threshold) ? (1 - s) : s (Threshold clamped to 0..1). This is the classic solarize curve: Threshold 0 inverts all non-black channels (negative look), Threshold 0.5 folds the top half back down so no channel exceeds 0.5, and Threshold 1 leaves every channel unchanged.
3. **Saturation:** Y = 0.2126 f_r + 0.7152 f_g + 0.0722 f_b (Rec.709 luma), then e = Y + Saturation * (f - Y). Saturation 0 gives monochrome Y; negative values invert chroma around Y; values above 1 boost color.
4. **Invert (optional):** if Invert is on, e = 1 - e for all three channels. As documented, this happens before Brightness and Offset Darks.
5. **Brightness:** e = e * Brightness (Brightness clamped to >= 0). With Threshold 0.5 the folded channels never exceed 0.5, so the default Brightness 2 maps them back to 0..1.
6. **Offset Darks:** e = e + Offset Darks (gray value added equally to R, G and B), then c_out = clamp(e, 0, 1).
7. **Mask interpolation:** m = mask value in 0..1 (see below), then output RGB = mix(P, c_out * a, m) and alpha a_out = a. White mask areas use the effect result, black areas use the source. When the mask is not in use, m = 1 and the output is c_out * a.

### Worked examples (defaults: Threshold 0.5, Saturation 1, Invert off, Brightness 2, Offset Darks 0, opaque source)

- s = 0.25 -> fold 0.25 -> not inverted -> x2 = **0.50**.
- s = 0.75 -> fold 1 - 0.75 = 0.25 -> x2 = **0.50**.
- s = 1.0 -> fold 0 -> x2 = **0.0** (white becomes black).
- s = 0.0 -> fold 0 -> **0.0**.
- Threshold 0, Brightness 1, Saturation 1: s = 0.25 -> **0.75**; s = 0.5 -> **0.5** (a negative except pure black, which stays 0 because inversion requires s > Threshold).
- Saturation 0, Threshold 0.5, Brightness 1 on a pure red pixel (1, 0, 0): fold -> (0, 0, 0) since 1 > 0.5 and 0 <= 0.5 -> monochrome 0.
- Semi-transparent pixel a = 0.5 with straight color s = (0.25, 0.75, 1.0): default result straight (0.5, 0.5, 0.0), premultiplied output (0.25, 0.25, 0.0, 0.5).

## Mask input and mask parameters

The optional extra input is named `mask` (role `matte`, not required). Pass it with `--effect-input mask=mask.png` and enable **Use Mask Input** (`use_mask`). NinoCut delivers optional image inputs as zero-filled buffers when absent, which is indistinguishable from a supplied all-black mask, so the plugin uses an explicit `use_mask` switch (default **off**): off applies the effect to the whole frame, on reads the mask input.

When `use_mask` is on:

1. **Monochrome mask (Mask Use):** `Luma` (default) unpremultiplies the mask RGB and takes Rec.709 luma 0.2126 R + 0.7152 G + 0.0722 B (0 where mask alpha is 0). `Alpha` uses only the mask alpha channel. The result is clamped to 0..1.
2. **Blur Mask:** a separable 5-tap Gaussian blur of the monochrome mask in two `rgba32f` passes, with tap offsets k * sigma for k = -2..2 and weights exp(-0.5 k^2) normalized by their sum (0.1353, 0.6065, 1, 0.6065, 0.1353). Clean-room unit choice: sigma = Blur Mask * min(width, height) pixels (default 0.05 -> 3.2 px sigma at 64x64, 108 px at 1920x1080). Sampling uses bilinear filtering with clamp-to-edge wrapping; the kernel width is fixed at 5 taps per direction regardless of sigma, so large radii are broad approximations rather than exact Gaussians. When Blur Mask is below 0.001 or Use Mask is off, the blur passes copy the unblurred mask.
3. **Invert Mask:** if on (and Use Mask is on), the blurred mask is replaced by 1 - mask, so the effect applies where the mask is black.
4. **Interpolation:** out = mix(source, effect, mask) per channel in premultiplied RGBA; alpha is always the source alpha.

Note: Invert Mask only participates when Use Mask Input is on. When Use Mask is off, mask-related parameters (Mask Use, Blur Mask, Invert Mask) have no visual effect, matching the documented "no effect unless the Matte input is provided".

## Alpha behavior

- The effect does not modify alpha: a_out = a (source alpha, already clamped 0..1 by the RGBA8 input).
- Color operations happen on unpremultiplied RGB, then results are re-premultiplied by a. Fully transparent pixels remain (0,0,0,0) and outputs never exceed the pixel's alpha before RGBA8 quantization.
- The mask input is premultiplied RGBA; Luma mode unpremultiplies its RGB before computing luma so matte coverage in alpha does not darken the luma value.

## Parameters

| Parameter | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| threshold | float | 0.5 | 0..1 | Channels above this value invert (1 - c). 0 = negative look, 0.5 = fold, 1 = unchanged. |
| saturation | float | 1 | -2..4 | Chroma scale around Rec.709 luma; 0 = monochrome, negative = inverted chroma. |
| invert | bool | false | bool | Invert the result after Saturation and before Brightness / Offset Darks. |
| brightness | float | 2 | 0..8 | Scale brightness after Invert; 2 restores 0..1 range after a 0.5 threshold fold. |
| offset_darks | float | 0 | -1..1 | Gray offset added after Brightness; negative increases contrast, positive lifts darks. |
| mask_use | enum | Luma | Luma, Alpha | Channel interpretation for the Mask input. |
| blur_mask | float | 0.05 | 0..1 | Gaussian sigma of the mask blur as a fraction of min(width, height). |
| invert_mask | bool | false | bool | Invert the blurred mask (effect where mask is black). |
| use_mask | bool | false | bool | Enable the optional mask input (off = apply effect to the whole frame). |

## Presets

- `classic` - documented defaults (Threshold 0.5, Saturation 1, Invert off, Brightness 2, Offset Darks 0).
- `negative` - Threshold 0, Brightness 1: inverted negative look.
- `pastel` - Threshold 0.55, Saturation 0.4, Brightness 1.4, Offset Darks 0.15.
- `vivid_pop` - Threshold 0.42, Saturation 1.6, Brightness 2.2, Offset Darks -0.05.
- `inverted_chroma` - Threshold 0.5, Saturation -1, Brightness 2.
- `invert_result` - Threshold 0.5, Invert on, Brightness 1.6, Offset Darks 0.05.

## Caps, approximations and clean-room choices

- **Hard threshold:** the fold is a discontinuous per-channel comparison (s > threshold), as implied by the documented "colors above this value are inverted". No anti-aliased or soft threshold knee is documented or applied. At threshold 0, pure black (0) is not inverted, so the result is a negative for all non-black values rather than a strict 1 - s for black; threshold 1 leaves the input unchanged.
- **Saturation luma weights:** Rec.709 (0.2126, 0.7152, 0.0722) chosen clean-room; the official documentation does not state its luma matrix.
- **Pipeline order:** Threshold -> Saturation -> Invert -> Brightness -> Offset Darks follows the documented control list and the note that Invert is applied before Brightness and Offset. The official documentation does not specify where Saturation sits relative to Invert; placing it before Invert is a clean-room choice.
- **Offset Darks:** implemented as a uniform gray offset to all channels after Brightness (a pedestal), clamped to 0..1. The documentation says it "adds this gray value to the darker regions"; a uniform offset is the simplest consistent reading and mostly shows in darks because bright values clip at 1. No shadow weighting is applied.
- **Blur Mask units and kernel:** normalized fraction of min(width, height) and a fixed 5-tap-per-direction separable Gaussian approximation; the official unit and kernel are undocumented. Large sigma values under-blur compared with a true Gaussian of that sigma, and clamp-to-edge sampling extends edge values.
- **Mask presence:** requires `use_mask` = true because absent optional inputs read as zeros, which cannot be distinguished from a supplied black mask.
- **Parameter ranges:** documentation lists Threshold "0 or greater", Saturation "any", Brightness "0 or greater" and Offset Darks "any"; the manifest bounds (Threshold 0..1, Saturation -2..4, Brightness 0..8, Offset Darks -1..1, Blur Mask 0..1) cover the useful range for normalized RGBA8 processing and are clamped in the shader. Values outside those bounds only clip or leave the image unchanged.
- **Output format:** RGBA8 only (clamped, quantized), dimensions same as source. No HDR float output, no Mocha/shared Sapphire controls, no motion blur, and no host preset library.
- **Fuel/taps:** three mask passes (up to 4 mask taps for extraction, 5 bilinear taps horizontal, 5 bilinear taps vertical) plus a closed-form final shader that samples one pass value and the four source channels (no per-pixel loops); about 9-11 bilinear taps per pixel and well within the 200M fuel budget per frame at any allowed dimension.
- **Determinism:** purely per-pixel/closed-form, no randomness or time dependence; animatable float parameters (threshold, saturation, brightness, offset_darks, blur_mask) support host keyframes.
