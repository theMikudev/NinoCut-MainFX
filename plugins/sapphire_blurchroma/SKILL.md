---
name: mainfx-sapphire-blurchroma
description: mainfx-sapphire-blurchroma usage notes for the NinoCut MainFX suite.
---

# BlurChroma

Use `com.themikudev.mainfx.sapphire_blurchroma` (BlurChroma) for separate luminance/chrominance blur control (chroma bleed, luma-only softening, selective desaturation).

- Blur: `blur_chroma` (default 0.4, frame-fraction width, capped 0..4), `blur_luminance` (default 0; also blurs alpha), `blur_rel` (vec2 default [1,1]; [1,0] = horizontal-only, [0,1] = vertical-only), `filter` Box|Triangle|Gauss (default Gauss), `subpixel` (default on = bilinear; off = rounded nearest taps).
- Color: `scale_chroma` (1; 0 = monochrome), `scale_luminance` (1), `offset_result` (0; gray added to RGB), `mix_with_source` (0..1; 0.1 gives a misty look).
- Split model: Y = Rec.709 luma, Cb = B - Y, Cr = R - Y; chroma blurred by `blur_chroma`, luma+alpha by `blur_luminance`; recombine and scale.
- Optional matte: pass `--effect-input matte=<image>` (auto-detected); blur only inside bright matte areas, dark matte pixels excluded. `matte_use` = Luma | Alpha, `invert_matte` flips.
- `opacity`: Normal (default; un-premultiply/re-premultiply), All Opaque (alpha 1), As Premult (direct premultiplied processing). `show_blur_chroma`/`show_blur_luminance` are UI-only parity toggles.
- Presets: default_chroma_only, strong_chroma_spread, luma_soften, horizontal_chroma_streak, vertical_chroma_streak, box_soften_both, triangle_vibrance, mono_dechroma, premult_fast_mist, all_opaque_soft.
- Limits: 5 passes + shader, fixed 5-tap kernels (0-width axes early-out); widths are frame fractions, not Sapphire's undocumented exact kernel.
