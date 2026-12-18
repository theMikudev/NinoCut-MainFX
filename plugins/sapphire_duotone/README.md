# DuoTone

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_duotone` (catalog `fx-sapphire-duotone`). Clean-room 1:1 remake of the publicly documented Boris FX Sapphire 2027 **DuoTone** effect (Adjust category, plug-in identifier S_DuoTone). No Sapphire source code was copied; formulas not published by Boris FX are clean-room choices documented below.

## Behavior

DuoTone maps each source pixel's brightness to a linear interpolation between two colors: `Color0` at the dark end and `Color1` at the bright end. In NinoCut the input is premultiplied RGBA8; the shader unpremultiplies RGB for tone evaluation, computes the duotone color, blends toward the original source, and re-premultiplies by the source alpha.

### Formulas (clean-room)

- Source straight RGB: `S = clamp(rgb / alpha, 0, 1)` with `alpha = clamp(a, 0, 1)`; if `alpha <= 0.00001`, `S = 0`.
- Source brightness: Rec.709 luma `Y = clamp(0.2126*Sr + 0.7152*Sg + 0.0722*Sb, 0, 1)`. (Boris FX documents "source brightness" without weights.)
- Interpolation factor: `t = clamp((Y - Threshold) / Softness + 0.5, 0, 1)`. Threshold is the midpoint (t = 0.5); Softness is the total brightness distance over which Color0 -> Color1 interpolation happens, so the documented defaults Threshold 0.5 / Softness 1 span Y = 0..1 linearly.
- Base duotone: `D = mix(Color0, Color1, t)`, with straight colors clamped to 0..1.
- Invert: when on, `D = 1 - D` per RGB channel. The documentation says this is similar to swapping Color0 and Color1; clean-room math uses literal result inversion (they differ unless Color0 + Color1 = 1 per channel).
- Result weight: `w = clamp(1 - MixWithSource, 0, 1)`; when the mask is active, `w = w * M` with `M` the final matte in 0..1 (white = result, black = source). Final straight RGB: `out = mix(S, D, w)`.
- Output: `rgb = out * alpha` (premultiplied, clamped 0..1); `a = alpha` is copied unchanged from the first input, matching Sapphire's documented alpha handling for DuoTone.

### Mask input and passes

The optional extra input is `mask` (role matte, not required). In Sapphire the Mask input defaults to None; an omitted NinoCut input samples as zero, so the boolean `use_mask` switch (default off) selects whether the mask is applied. Supply both `--effect-input mask=mask.png` and `"use_mask": true` to use it.

1. `mask_prep` (rgba32f): reads the mask 1:1 at pixel centers and makes a monochrome matte. **Luma** uses Rec.709 luminance of unpremultiplied (straight) mask RGB; **Alpha** uses only mask alpha.
2. `mask_blur_h` and `mask_blur_v` (rgba32f): when Blur Mask >= 0.0001, run a normalized 5-tap Gaussian at offsets k*sigma (k = -2..2) with weights exp(-0.5*k^2), where sigma = Blur Mask in source pixels; sampled bilinearly with clamp wrap. Below 0.0001 the mask is copied unchanged.
3. `shader`: applies Invert Mask (M = 1 - M) after blur when enabled, then blends the duotone result with the source.

When `use_mask` is off, Mask Use, Blur Mask and Invert Mask have no visible effect (matching "no effect unless the Matte input is provided"). Maximum sampling cost/pixel: 4 mask channel reads + 5 horizontal taps + 5 vertical taps + 1 final pass tap = 15 input/pass samples in Luma mask mode (12 in Alpha mode); all blur loops are fixed at 5 iterations.

## Alpha and color notes

- Output format is premultiplied RGBA8, dimensions same as source. No HDR output.
- Source alpha is preserved unchanged (documented Sapphire DuoTone behavior: alpha copied unchanged from the first input). RGB is re-premultiplied, so fully transparent pixels output RGB 0.
- Tonal brightness is evaluated on straight (unpremultiplied) source RGB. Color parameters are interpreted as 0..1 straight colors; any fourth color component is ignored.
- Blur Mask operates on the monochrome matte, not on the source image. Mask input pixels are read as premultiplied RGBA8 and unpremultiplied for Luma mode.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| color1 | color | [1,0.9,0.8] | color | Color used at the brighter source regions. Sapphire documented default rgb [1, 0.9, 0.8]. Clean-room colors are clamped to 0..1; any alpha component is ignored. |
| color0 | color | [0,0,0.2] | color | Color used at the darker source regions. Sapphire documented default rgb [0, 0, 0.2]. Clean-room colors are clamped to 0..1; any alpha component is ignored. |
| invert | bool | false | bool | Invert the resulting RGB colors (out = 1 - mapped color after the Color0..Color1 mix). The documentation notes this is similar to swapping Color0 and Color1; clean-room math uses literal channel inversion. Alpha is unchanged. |
| threshold | float | 0.5 | -4..4 (brightness) | Source Rec.709 brightness at the midpoint of the Color0..Color1 interpolation (t = 0.5). Default 0.5. User documentation states range any; clean-room caps it to -4..4 to keep a finite slider while preserving normal and HDR-headroom values. |
| softness | float | 1 | 0.001..100 (brightness) | Width in source brightness over which Color0->Color1 interpolation occurs, centered on Threshold at t = 0.5. Smaller is sharper. Default 1 (full 0..1 transition at Threshold 0.5). Documented minimum 0.001; clean-room caps the value at 100. |
| mix_with_source | float | 0 | 0..1 (mix) | Interpolates between the DuoTone result (0) and the original source (1). Default 0. |
| use_mask | bool | false | bool | NinoCut integration toggle: when on, blends the result with the source using the optional mask image input (white = result, black = source). Default off, matching Sapphire Mask: None. Required because DSL v3 cannot detect whether an optional input was supplied (an omitted input samples as zero). When off, Mask Use, Blur Mask and Invert Mask have no effect. |
| mask_use | enum | "Luma" | Luma, Alpha | How the mask input is converted to a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB; Alpha uses only the mask alpha channel. Default Luma. Active only when Use Mask Input is on. |
| blur_mask | float | 0.05 | 0..100 (pixels (Gaussian sigma)) | Blurs the monochrome matte before use. Default 0.05. Clean-room interpretation: Gaussian sigma in source pixels, approximated by a normalized 5-tap separable Gaussian at offsets k*sigma (k=-2..2) with weights exp(-0.5*k^2); capped at 100. No effect unless Use Mask Input is on. |
| invert_mask | bool | false | bool | Invert the matte after blurring so the effect is applied where the mask is black instead of white. Default off. No effect unless Use Mask Input is on. |

## Presets

| Preset | Description |
| --- | --- |
| classic_duotone | Documented Sapphire defaults: navy shadows [0, 0, 0.2] to warm cream highlights [1, 0.9, 0.8], Threshold 0.5, Softness 1. |
| cyanotype | Cool blueprint duotone from deep blue-black shadows to pale cyan highlights. |
| sepia_print | Warm sepia print from dark brown shadows to cream highlights with a slightly sharper transition. |
| inverted_contrast | Inverted cyan/blue duotone with a crisp Softness 0.35 transition and 10% source bleed. |
| masked_luma_blur | Amber/violet duotone gated by the mask image luminance with a 2 px Gaussian mask blur (supply --effect-input mask=...). |
| masked_alpha_inverted | Green duotone gated by inverted mask alpha with a 1.5 px mask blur (supply --effect-input mask=...). |

`masked_luma_blur` and `masked_alpha_inverted` require `--effect-input mask=<mask.png>` because they set `use_mask` to true. The other presets and the default invoke no mask.

## Caps, approximations and omitted shared controls

- **Threshold** is documented with range "any"; NinoCut caps it to -4..4 for a finite slider (normal brightness is 0..1).
- **Softness** is documented with range 0.001 or greater; NinoCut clamps it to 0.001..100 so the transition stays well-defined.
- **Blur Mask** is documented as 0 or greater with default 0.05; NinoCut caps it at 100 pixels. The blur kernel is a clean-room 5-tap separable Gaussian approximation of Gaussian sigma = Blur Mask pixels, not a claimed exact copy of Sapphire's internal blur.
- **Color0/Color1** are clamped to 0..1; **Invert** is literal RGB inversion as described above. Brightness weights (Rec.709 luma) and the exact Threshold/Softness interpolation formula are clean-room choices because Boris FX does not publish them.
- **Sapphire shared controls** not implemented: Load/Save Preset UI buttons and the 15 Mocha mask/tracking controls (Mocha Project, Blur Mocha, Mocha Opacity, Invert Mocha, Resize Mocha, Resize Rel X/Y, Shift Mocha, Dilate Mocha, Dilation Quality, Bypass Mocha, Show Mocha Only, Combine Masks), plus host OCIO, pixel-aspect, motion-blur and GPU controls. The NinoCut mask input/use_mask/Mask Use/Blur Mask/Invert Mask cover the documented effect-level matte behavior.
- The extra boolean `use_mask` is a NinoCut integration control, not a Sapphire parameter; it exists because DSL v3 cannot detect whether an optional image input was supplied. Default off reproduces Sapphire's Mask: None behavior.

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/sapphire_duotone' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/sapphire_duotone' --json
```

## Sources (public research documentation)

- Boris FX Sapphire 2027 DuoTone: https://borisfx.com/documentation/sapphire/ae/duotone/
- Boris FX Sapphire general info / shared controls: https://borisfx.com/documentation/sapphire/ae/general-info/
- Sapphire summary index: https://borisfx.com/documentation/sapphire/ae/summary-index/

License MIT. Original NinoCut DSL v3 implementation.
