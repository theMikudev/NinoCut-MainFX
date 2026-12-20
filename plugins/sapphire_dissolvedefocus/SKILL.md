---
name: mainfx-sapphire-dissolvedefocus
description: mainfx-sapphire-dissolvedefocus usage notes for the NinoCut MainFX suite.
---

# DissolveDefocus

Use `com.themikudev.mainfx.sapphire_dissolvedefocus` for a focus-pull dissolve. Required input: `--effect-input to=<image>`.
- `progress` 0..1; source defocuses with `p * defocus_rel_from`, `to` sharpens from `(1-p) * defocus_rel_to`. `auto_trans=true` ramps by frame; `transition_dir` reverses. Exact 0/1 early-out to source/`to`.
- `defocus_width` default 0.8 (0..10; 1% min frame dimension per unit, radius capped at 25%). Iris: `shape` Circle|3 sides..8 sides, `rel_height`, `roundness` (-1 star .. 1 circle .. 2 flower), `rotate` degrees, `bokeh` (-1 ring .. 1 soft edge), `lens_noise`, `noise_freq`, `noise_freq_rel_x`, `noise_seed`.
- Highlights: `use_gamma` (default 1; >1 preserves highlights), `boost_highlights`, `highlight_threshold` (0.9), `brightness` (1). Output: `edge_mode` Reflect|Repeat|Transparent, `opacity` Normal|All Opaque|As Premult. `show_shape=true` renders the iris shape preview.
- Presets: start, quarter_default, half_defaults, half_hex_bokeh, half_triangle_ellipse, half_highlights, half_soft_wide, three_quarter, reverse_half, show_pentagon, full.
- Limits: bounded 5-tap iris kernel per clip (<=40 nearest lookups/pixel, 10 taps max), no large-radius disc sampling or multipass. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolvedefocus --effect-preset half_hex_bokeh --effect-input to=shot2.png`.
