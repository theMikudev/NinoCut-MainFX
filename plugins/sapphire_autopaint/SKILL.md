---
name: mainfx-sapphire-autopaint
description: mainfx-sapphire-autopaint usage notes for the NinoCut MainFX suite.
---

# AutoPaint

Use `com.themikudev.mainfx.sapphire_autopaint` for a paint-brushed copy of a clip.

- `style`: Van Gogh (default, strokes follow edge tangents) | Hairy Paint (strokes cross edges) | Pointalize (non-directional dabs). A negative `stroke_length` swaps Van Gogh and Hairy Paint.
- `frequency` (default 50, 0.1..200) sets stroke density (higher = smaller strokes); `stroke_length` (-4..4) shapes strokes; `stroke_align` (0..1) trades edge alignment for random cell directions.
- `smooth_colors` (0..4) softens stroke colours and switches the stroke tap to bilinear; `sharpen` / `sharpen_width` add post unsharp; `mix_with_source` (0..1) blends back to the original.
- Temporal control: `seed` (0..9999) and `jitter_frames` (0 = fixed pattern, 1 = boil every frame, 2 = every second frame).
- Optional mask: enable `use_mask` and pass `--effect-input mask=<image>` (white = effect, black = source; `mask_use` Luma|Alpha, `blur_mask` sigma, `invert_mask`). Missing mask with `use_mask` on applies the effect everywhere.
- Presets: van_gogh_default, hairy_paint, pointalize_dabs, smooth_impression, crisp_brush, animated_strokes, half_mix_source, masked_paint.
- Limits: single shader + 1 mask pass; 2 gradient taps + 1 displaced stroke tap per pixel; clean-room approximation of Sapphire's undocumented brush rasterizer.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_autopaint --effect-preset pointalize_dabs`.
