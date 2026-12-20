---
name: mainfx-sapphire-dissolveautopaint
description: mainfx-sapphire-dissolveautopaint usage notes for the NinoCut MainFX suite.
---

# DissolveAutoPaint

Use `com.themikudev.mainfx.sapphire_dissolveautopaint` for a painted-look dissolve. Required input: `--effect-input to=<image>` (source = outgoing first clip, `to` = incoming second clip).
- `progress` 0..1 is multiplied by `dissolve_speed` (default 3, 1..10): effective progress reaches 1 at progress = 1/speed. `auto_trans=true` ramps by frame position; `transition_dir` reverses direction.
- `paint_fade` (default 0.25) fades the painted look in/out at the ends; brush size goes from `max_brush_size` (0.4) at the ends to `min_brush_size` (0.04) at the midpoint, where colors are quantized toward a small palette.
- `style`: Van Gogh (edge tangent, default) | Hairy Paint (edge perpendicular) | Pointalize (cellular). `stroke_length` negative flips direction; `stroke_align` 0..1 aligns nearby strokes; `smooth_colors`, `sharpen`, `sharpen_width`, `seed`, `jitter_frames` tune the look.
- Presets: start, fade_in, quarter_paint, midpoint_few_colors, three_quarter_hairy, midpoint_pointalize, snappy_mid, reverse_quarter, full.
- Limits: single pass, <=16 nearest lookups/pixel, single displaced sample per brush cell (no true stroke filter), green-channel gradient. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolveautopaint --effect-preset midpoint_few_colors --effect-input to=shot2.png`.
