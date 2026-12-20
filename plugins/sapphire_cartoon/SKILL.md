---
name: mainfx-sapphire-cartoon
description: mainfx-sapphire-cartoon usage notes for the NinoCut MainFX suite.
---

# Cartoon

Use `com.themikudev.mainfx.sapphire_cartoon` for a cel/cartoon look: smoothed fills, optional posterization, colour grading and fresh outlines drawn from the clip's own edges.

- Edge controls: `edge_width` (0..0.25 fraction of min(width,height), default 0.02), `edge_strength` (default 2), `edge_threshold` (default 0.1), `edge_color` (default #000000), `suppress_small_edges` (default 0.5), `edge_sharpen` (default 0).
- Fill controls: `smooth` (0..5, default 0.1 -> 0.1% of min dimension blur radius), `posterize_amount` (0..1; >0 quantizes to 3..24 levels), `posterize_smooth` (0..1), `posterize_phase` (0..1, 1 equals 0).
- Grade: `saturation` (0..3), `scale_lights` (0..4), `tint_lights`, `tint_darks`, `offset_darks` (-1..1), `mix_with_source` (0..1).
- Optional mask: enable `use_mask` and pass `--effect-input mask=<image>` (white = cartoon, black = source; `mask_use` Luma|Alpha, `blur_mask` sigma, `invert_mask`). Missing mask applies the effect everywhere.
- Presets: classic_cartoon, gentle_ink, bold_outline, comic_poster, soft_pastel, anime_crisp, sepia_print, night_neon, masked_outline.
- Limits: 5 passes + shader, <=5 sample positions per pass; clean-room edge/gate/dilation/posterize math (approximates S_Cartoon). Example: `--effect-plugin com.themikudev.mainfx.sapphire_cartoon --effect-preset comic_poster`.
