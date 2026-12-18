---
name: mainfx-sapphire-blurchannels
description: mainfx-sapphire-blurchannels usage notes for the NinoCut MainFX suite.
---

# BlurChannels

Use `com.themikudev.mainfx.sapphire_blurchannels` for per-channel (red/green/blue/alpha) blur with box, triangle, or Gaussian filters, optional horizontal/vertical bias, post-blur scales/offsets, matte-restricted blur, and soft frame borders.

- Widths: `blur_amount` (0..100 px, default 0.4) x `blur_red`/`blur_green`/`blur_blue`/`blur_alpha` (0..10, defaults 0/0.5/1/0) x `blur_rel` (vec2, default [1,1]; x=0 vertical-only, y=0 horizontal-only). Kernel spans +/- width (Gauss sigma = width/2, 5 taps; Triangle 3 non-zero taps; Box 5 equal taps).
- `filter`: Box | Triangle | Gauss; `subpixel` (default true) keeps fractional widths smooth, false rounds widths to whole pixels.
- `opacity`: Normal (default; un-premultiply, blur straight RGB+alpha, re-premultiply), As Premult, All Opaque. `soft_borders` true fades borders toward transparent; false clamps edges.
- Color: `brightness`, `scale_red/green/blue/alpha`, `offset_darks` (adds offset weighted by 1 - luma), `offset_red/green/blue/alpha` (-8..2), `mix_with_source` (0 blurred .. 1 original).
- Matte: declared optional input `matte`; enable `use_matte` and pass `--effect-input matte=<image>`. `matte_use` = Luma (stored RGB Rec.709) or Alpha; `invert_matte` swaps bright/dark. Masked pixels are normalized by per-channel matte weights; black matte pixels stay source and do not contribute.
- `show_blur_amount` is a UI-only parity toggle with no pixel effect.
- Presets: blue_soften, chroma_spread, box_horizontal, triangle_vertical, misty_mix, soft_borders_fade, matte_gated, dark_offset_contrast.
- Animate `blur_amount` or channel factors with linear/ease keyframes for smooth rack-focus/chromatic transitions (keep `subpixel` on).
