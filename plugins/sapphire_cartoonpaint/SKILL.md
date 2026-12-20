---
name: mainfx-sapphire-cartoonpaint
description: mainfx-sapphire-cartoonpaint usage notes for the NinoCut MainFX suite.
---

# CartoonPaint

Use `com.themikudev.mainfx.sapphire_cartoonpaint` for a cartoon look whose fills are built from paint strokes rather than flat smoothed colours, with fresh outlines around detected edges.

- Edge controls: `edge_width` (0..0.25 fraction of min(width,height), default 0.02), `edge_strength` (default 2), `edge_threshold` (default 0.1), `edge_color`, `suppress_small_edges` (default 0.5), `edge_sharpen` (default 0).
- Paint controls: `frequency` (0.3..200, default 50), `stroke_length` (-4..4, default 2; positive = Van Gogh edge tangent, negative = edge-perpendicular Hairy Paint), `stroke_align` (0..1), `smooth_colors` (0..4; bilinear colour taps + edge pre-smooth), `seed`, `jitter_frames` (0 fixed, 1 boil every frame).
- Fill grade: `posterize_amount` (0..1), `posterize_smooth` (0..1), `posterize_phase` (0..1), `saturation` (0..3), `scale_lights` (0..4), `offset_darks` (-1..1), `tint_lights`, `tint_darks`.
- Optional mask: enable `use_mask` and pass `--effect-input mask=<image>` (`mask_use` Luma|Alpha, `blur_mask` sigma, `invert_mask`). Missing mask applies the effect everywhere.
- Presets: cartoon_paint_default, comic_paint, ink_van_gogh, hairy_impression, soft_pastel_paint, animated_paint, cyan_neon_ink, sepia_cartoon_paint, masked_cartoon_paint.
- Limits: 5 passes + shader, <=5 sample positions per pass; clean-room combination of AutoPaint-style stroke sampling and Cartoon-style edges (approximates S_CartoonPaint). Example: `--effect-plugin com.themikudev.mainfx.sapphire_cartoonpaint --effect-preset comic_paint`.
