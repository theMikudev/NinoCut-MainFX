---
name: mainfx-set-matte
description: mainfx-set-matte usage notes for the NinoCut MainFX suite.
---

# Set Matte

Use `com.themikudev.mainfx.set_matte` (AE Set Matte) to replace the source alpha with a channel from a separate matte layer. The matte is the required input `matte` (role matte): pass `--effect-input matte=matte.png` with the SAME pixel dimensions as the source (inputs are sampled 1:1, never rescaled or centered).

- `use_for_matte` (default Alpha): Alpha, Red, Green, Blue, Luminance (Rec.709 0.2126R+0.7152G+0.0722B), Hue, Lightness, Saturation (HSL of matte RGB).
- `invert_matte` (default false): matte = 1 - matte.
- `composite_matte_with_original` (default false): when on, out_alpha = source_alpha * matte instead of replacing alpha.
- `premultiply_matte_layer` (default false): on reads matte RGB as premultiplied (stored RGB = straight * matte alpha) for non-Alpha channels; off unpremultiplies matte RGB to straight first. Alpha selection is unaffected.
- `stretch_matte_to_fit` (default true): AE parity only; has no effect in NinoCut 1.5.1 (no input-dimension query; matte always sampled 1:1).
- Output: straight source color re-premultiplied by out_alpha. Defaults reproduce the source with alpha replaced by the matte's alpha channel.
- Presets: matte_alpha, luma_matte, luma_matte_inverted, red_matte, matte_intersect, premultiplied_luma, saturation_matte.
