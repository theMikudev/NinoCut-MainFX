---
name: mainfx-sapphire-dissolvestatic
description: mainfx-sapphire-dissolvestatic usage notes for the NinoCut MainFX suite.
---

# DissolveStatic

Use `com.themikudev.mainfx.sapphire_dissolvestatic` for a two-input randomized pixel-static dissolve. Required image input: `--effect-input to=<image>` (source is the outgoing clip, `to` is the incoming clip).

- `progress` runs 0..1 (Sapphire Dissolve Percent; NOT 0..100). Exact 0 shows source, exact 1 shows `to`; intermediate values swap pixels using a deterministic per-frame hash3 static field.
- `transition_dir` "Dissolve Off to Bg" (default) fades source -> `to`; "Dissolve On from Bg" reverses it (0 = `to`, 1 = source). `auto_trans=true` ignores `progress` and ramps by layer frame position.
- The static pattern changes with the rendered frame index; test at final resolution because pixel selection is resolution-dependent.
- Presets: start, quarter, half, three_quarter, full, reverse_half, on_from_bg_quarter, auto.
- Limits: single pass, one hash3 per interior pixel, binary per-pixel selection, no softness/opacity controls (none are documented); shared Sapphire framework controls are not exposed. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolvestatic --effect-preset half --effect-input to=shot2.png`.
