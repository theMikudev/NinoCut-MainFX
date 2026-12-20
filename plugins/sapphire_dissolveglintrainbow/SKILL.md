---
name: mainfx-sapphire-dissolveglintrainbow
description: mainfx-DissolveGlintRainbow usage notes for the NinoCut MainFX suite.
---

# DissolveGlintRainbow

Use `com.themikudev.mainfx.sapphire_dissolveglintrainbow` for transitions between source (first clip) and required image input to (second clip). Required input: `--effect-input to=<image>`.
- `progress` 0..1; exact 0/1 early-outs return source/`to`. `transition_dir` reverses; `auto_trans=true` ramps by sequence frame; `dissolve_speed` 1..10 accelerates the clip mix while the glint still pulses over the whole transition.
- Glint: `glint_brightness` (1.5), `glint_threshold` (0.7), `glint_threshold_blur` (0.0896), `glint_scale_colors`, per-axis `brightness_x/y/diag1/diag2` and `size_x/y/diag1/diag2`, `glint_size` (2), `glint_shrink` (0.8), `swap_diagonals`.
- Rainbow: `shift_out` (1), `shift_red` (0.3), `shift_blue` (-0.3) separate RGB ray lengths for spectral fringes; 0 shift_out keeps only the centre glow.
- Per-clip controls: `rel_from_brightness/size/color`, `from_offset_threshold`; `rel_to_brightness/size/color`, `to_offset_threshold`.
- Output: `affect_alpha`, `expand_borders`, `opacity` Normal|All Opaque|As Premult. 3 passes, fixed 4-axis x 2-side x 3-tap nearest accumulation (144 reads), no state.
- Fuel: fixed loops only; exact 0/1 early-outs skip all glint reads.
- Presets: start, quarter_default, half_defaults, half_rainbow_wide, half_soft_sparkles, half_magenta_cyan, three_quarter_fast, reverse_half, full.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolveglintrainbow --effect-preset half_defaults --effect-input to=shot2.png`.
