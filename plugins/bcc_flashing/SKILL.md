---
name: mainfx-bcc-flashing
description: BCC+ Flashing (bcc_flashing) usage notes for the NinoCut MainFX suite.
---

# BCC+ Flashing

Use `com.themikudev.mainfx.bcc_flashing` — Replicates film-lab flashing: selects shadow and highlight regions with luma-driven Position/Range smoothsteps, lifts shadows toward the shadow flash color, blends highlights toward the highlight flash color, optionally limits the effect with a matte image, and mixes back toward the source. Preserves premultiplied alpha.

## Quick use

- Presets: `neutral_flash`, `negative_flash`, `print_flash`, `cool_shadows`, `full_lab_flash`, `half_mix`.
- Params: `view`, `shadow_brightness`, `shadow_preset`, `shadow_color`, `shadow_position`, `shadow_range`, `highlight_brightness`, `highlight_preset`, `highlight_color`, `highlight_position`, `highlight_range`, `mix_with_original`, `gpu_rendering`.
- Input: `matte` (matte, optional).
- Output: `rgba8`, dimensions `same`, premultiplied RGBA; alpha is preserved.

## Notes

- Use for film-lab flashing: raise blacks into a chosen color (`shadow_brightness`, `shadow_preset`/`shadow_color`, `shadow_position`, `shadow_range`) and/or soften and tint whites (`highlight_brightness`, `highlight_preset`/`highlight_color`, `highlight_position`, `highlight_range`).
- Shadow/highlight presets: Custom (uses the matching color param), Neutral, Warm, Cool, Amber, Rose.
- `view` = Output | Shadows | Threshold; Shadows/Threshold return premultiplied grayscale mattes.
- Optional `matte` input limits shadow and highlight flashing in Output view; omit it for full-frame. Animate `shadow_brightness`, `highlight_brightness`, `mix_with_original` (all animatable).
- `shadow_brightness = 0` and `highlight_brightness = 0` (or `mix_with_original = 100`) are exact pass-through early-outs. Alpha is preserved.
- Clean-room approximation: luma smoothstep Position/Range bands and palette tables; `gpu_rendering` is compatibility-only.
