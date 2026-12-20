---
name: mainfx-sapphire-dissolvepuddle
description: mainfx-DissolvePuddle usage notes for the NinoCut MainFX suite.
---

# DissolvePuddle

Use `com.themikudev.mainfx.sapphire_dissolvepuddle` for transitions between source (first clip) and required image input to (second clip). Required input: `--effect-input to=<image>`.
- `progress` 0..1; exact 0/1 early-outs return source/`to`. `transition_dir` reverses; `auto_trans=true` ramps by frame; `slow_in`/`slow_out` (0.2/0.2) ease the dissolve curve.
- Puddle geometry: `center` vec2 (0,0 = frame centre), `frequency` (5), `rel_height` (0.75), `rotate_puddle` degrees, `inner_radius`/`inner_softness` (0 / 0.1), `outer_radius`/`outer_softness` (1.4 / 0.42), `phase_start`, `phase_speed` (1).
- Warp: `amplitude` (0.2) scales radial displacement 0.09 * min(w,h) * sin(pi*p) * envelope * wave; `rel_amp2` (-1) is the relative to-clip amplitude (negative warps opposite, positive same direction).
- Sampling: `wrap_x`/`wrap_y` No|Tile|Reflect (default Reflect); nearest-neighbour only (documented Filter is omitted). `opacity` Normal|All Opaque|As Premult.
- Fuel: 1 shader, no passes/state/loops; 8 nearest input samples per active pixel; exact 0/1 early-outs skip everything. Approximate sine ripples, not a bit-exact refraction model.
- Presets: start, quarter_ripple, half_defaults, half_strong, half_rings, half_center_clear, half_tall_ripple, three_quarter_fast, reverse_half, full.
- Presets: start, quarter_ripple, half_defaults, half_strong, half_rings, half_center_clear, half_tall_ripple, three_quarter_fast, reverse_half, full.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolvepuddle --effect-preset half_defaults --effect-input to=shot2.png`.
