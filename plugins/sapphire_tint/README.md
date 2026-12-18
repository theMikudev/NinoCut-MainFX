# Tint

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_tint` (catalog `fx-sapphire-tint`, Boris FX Sapphire 2027, Adjust category, vendor effect/menu id `S_Tint`). This is an original, clean-room DSL v3 remake based only on public Boris FX documentation (the `tint` effect page, summary index and general user info, as collected in the public research notes). It does not use or copy vendor source code and is not affiliated with or endorsed by Boris FX.

Documented behavior: tints the dark and light regions of the input clip toward given colors. Tint Darks affects the dark colors and Tint Lights affects the brighter colors; Source Saturation scales source chroma (at zero only the tint colors remain); Scale Lights and Offset Darks shape the result; an optional Mask/Matte input interpolates between the effect result (white) and the Source clip (black), with Luma/Alpha selection, Blur Mask and Invert Mask.

## Clean-room formula (premultiplied RGBA8 pipeline)

The vendor documentation describes the controls but not the internal equations, so this remake uses the following explicit, deterministic split-tone model on NinoCut's normalized RGBA8 values (no linearization or OCIO transform):

1. **Unpremultiply source**: straight `S = clamp(srcRGB / alpha)` for `alpha > 0`, else 0; `A = clamp(alpha)` unchanged.
2. **Source Saturation** `s` (default 1, range -2..8): with Rec.709 luma `Y = 0.2126 S_r + 0.7152 S_g + 0.0722 S_b`, compute `C_c = clamp(Y + s * (S_c - Y), 0, 1)` for each channel. At `s = 0`, `C = (Y, Y, Y)` grayscale; negative values invert chroma.
3. **Region weights** from post-saturation luma `L = 0.2126 C_r + 0.7152 C_g + 0.0722 C_b`: light weight `w_l = clamp(L, 0, 1)`, dark weight `w_d = 1 - w_l`. Thus pure black has `w_l = 0, w_d = 1` and pure white has `w_l = 1, w_d = 0`.
4. **Tint Darks** `D` (default black) and **Offset Darks** `o` (default 0, range -8..2): dark regions are shifted additively, `B_c = C_c + (D_c + o) * w_d`. The scalar `o` is added to all three channels; negative values lower dark values and increase contrast.
5. **Scale Lights** `k` (default 1, range 0..10): `P_c = B_c * k`.
6. **Tint Lights** `Lt` (default white): multiplicative color tint weighted toward lights, `T_c = clamp(P_c * mix(1, Lt_c, w_l), 0, 1)` where `mix(1, Lt_c, w_l) = 1 + (Lt_c - 1) * w_l`. At `w_l = 1` this is exactly `P_c * Lt_c`; at `w_l = 0` the light tint has no effect. Color parameter alpha components (if any) are ignored.
7. **Matte extraction and horizontal blur** (pass `mask_blur_h`): **Mask Use** = `Luma` (default) takes `0.2126 M_r + 0.7152 M_g + 0.0722 M_b` from the matte RGB channels as supplied; `Alpha` takes matte alpha. If `blur_mask <= 0.05`, the mask is sampled once at `(x, y)` with nearest filtering; otherwise the pass samples the mask horizontally at offsets `k * sigma` (`k = -2..2`, bilinear, clamped edges).
8. **Blur Mask**: scalar 5-tap separable Gaussian approximation with taps at offsets `k * sigma` for `k = -2..2`, `sigma = clamp(blur_mask, 0, 8)` pixels, weights `[0.13533528, 0.60653066, 1, 0.60653066, 0.13533528]` normalized by their sum (effective sigma about 0.96 * blur_mask). The horizontal half runs in `mask_blur_h`; the vertical half runs in the final shader with taps at `(0, k * sigma)` on that pass (bilinear, clamped edges). If `blur_mask <= 0.05` (including the 0.05 default), both blur paths are bypassed and the mask is used unchanged.
9. **Invert and matte composite**: if **Invert Mask** is on, the blurred mask is replaced by `1 - mask` (applied after the linear blur, which is equivalent to inverting first). With `m` clamped 0..1, straight output `F_c = mix(S_c, T_c, m)`, so white matte areas use the tinted result and black areas keep the source. Output is re-premultiplied: `rgb = clamp(F * A, 0, 1)`, `alpha = A`.

Default parameters (Tint Lights white, Tint Darks black, Source Saturation 1, Scale Lights 1, Offset Darks 0, Invert Mask off) make the color math an exact identity; with a fully white matte the output equals the source.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| tint_lights | color | "#ffffff" | color | Color multiplier for the lighter regions. Effective factor is mix(1, TintLights, luminance) on straight post-saturation RGB; white is neutral. Alpha component, if any, is ignored. |
| tint_darks | color | "#000000" | color | Additive color for the darker regions, weighted by (1 - luminance) on straight post-saturation RGB; black is neutral. Alpha component, if any, is ignored. |
| source_saturation | float | 1 | -2..8 (x) | Scales source chroma around Rec.709 luma on straight RGB. 1 = unchanged, 0 = grayscale (only the tint colors remain), negative values invert chroma. Result is clamped 0..1 before tinting. |
| scale_lights | float | 1 | 0..10 (x) | Scales the result (after Tint Darks and Offset Darks) by this gray value; 0 or greater, capped at 10 for the manifest. |
| offset_darks | float | 0 | -8..2 | Gray value added to all channels of the darker regions, weighted by (1 - luminance). Negative values deepen shadows and increase contrast. |
| mask_use | enum | "Luma" | Luma, Alpha | How the matte image is converted to a scalar mask: Luma = Rec.709 luminance of the supplied matte RGB channels; Alpha = matte alpha. |
| blur_mask | float | 0.05 | 0..8 (pixels) | Gaussian sigma in pixels (capped 0..8) for blurring the scalar mask with a 5-tap separable Gaussian. Values <= 0.05 bypass the blur; the vendor range is 0 or greater. |
| invert_mask | bool | false | bool | Invert the extracted mask (1 - mask) so the tint is applied to black matte areas instead of white areas. |

## Presets

| Preset | Description |
| --- | --- |
| cinematic_teal_orange | Warm creamy highlights and cool teal shadows with slightly boosted saturation and contrast. |
| sepia | Classic brown-to-cream sepia duotone with source saturation removed to zero. |
| moonlight | Cool blue night grade with deep navy shadows and slightly brightened lights. |
| vibrant_duotone | Graphic violet-to-amber duotone with low source saturation and lifted scale. |
| faded_film | Soft lifted shadows with warm cream highlights and reduced scale for a matte print look. |
| crisp_contrast | Near-neutral warm white balance with extra saturation, stronger lights and negative darks offset. |

## Inputs, alpha and output

- **Source** (implicit): premultiplied RGBA8. **Matte** (declared extra input, `--effect-input matte=<image>`): premultiplied RGBA8 image sampled 1:1 in source pixel coordinates (no rescaling or repositioning; supply the same dimensions as the source, e.g. 64x64 for a 64x64 render).
- The Sapphire documentation says the Mask input defaults to None. NinoCut v3 cannot detect whether an optional image input was omitted (omitted inputs read as zero, which would mean black matte = untouched source), so `matte` is declared **required** here. Pass an opaque white layer-sized image to emulate Mask = None; an all-white matte makes the matte interpolation select the full tinted result.
- **Alpha behavior**: source alpha is preserved unchanged and clamped 0..1. Color processing happens on straight RGB and is re-premultiplied; the matte only interpolates the straight tinted color against the straight source color, so it does not cut holes or alter transparency. Fully transparent pixels remain zero RGB / zero alpha. There is no Affect Alpha or Opacity option in the documented Tint controls, so none is exposed.
- **Output**: `rgba8`, dimensions `same`, premultiplied RGBA.

## Fuel, caps and approximations

- **Passes / cost**: 1 RGBA32F pass (`mask_blur_h`) plus the final shader = 2 pass/shader units (limit 8). With blur active, worst case is 5 horizontal taps x 3 matte RGB reads (15) + 5 vertical pass reads = 20 bilinear taps per pixel for Luma, or 10 for Alpha. With the default `blur_mask = 0.05` the blur loops are bypassed: 3 nearest matte RGB reads + 1 nearest pass read = 4 taps per pixel for Luma (2 for Alpha). Fixed 5-tap loops, no unbounded iteration; the 64x64 validation frame (default and all presets) passes within the 200M per-frame fuel budget. Fuel scales with output pixel count, so larger frames need more headroom.
- **Caps**: `source_saturation` -2..8, `scale_lights` 0..10 (vendor says 0 or greater), `offset_darks` -8..2, `blur_mask` 0..8 px (vendor says 0 or greater). All channels are clamped 0..1 after each major stage before RGBA8 output.
- **Approximations / omissions**: vendor internal equations, blur kernel shape and measurement of Blur Mask (interpreted here as Gaussian sigma in pixels), region-weight curves (linear in luma here), saturation matrix (Rec.709 luma-preserving chroma scale here), and exact clamping behavior are not publicly documented; they are clean-room choices, not pixel-exact reproductions. Boris FX host controls for Preset Load/Save, the Mocha mask/tracking group, Combine Masks, OCIO/color management, motion blur, pixel aspect ratio and GPU configuration are not part of the NinoCut ABI and are not implemented; NinoCut v3 presets replace the vendor preset browser. Matte images are sampled at native source size (no stretch-to-fit); Matte Luma uses the supplied RGB channels without alpha unpremultiplication. No temporal state or frame dependence.

## Build and test

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_tint' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_tint' --json
```

License MIT. Original NinoCut DSL v3 implementation. Public documentation sources: https://borisfx.com/documentation/sapphire/ae/tint/ , https://borisfx.com/documentation/sapphire/ae/summary-index/ , https://borisfx.com/documentation/sapphire/ae/general-info/ .
