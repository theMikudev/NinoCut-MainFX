---
name: mainfx-videocopilot-color-vibrance
description: mainfx-videocopilot-color-vibrance usage notes for the NinoCut MainFX suite.
---

# VC Color Vibrance

Use `com.themikudev.mainfx.videocopilot_color_vibrance` for intense "hot" colourisation: chroma-weighted vibrance, optional duotone tint toward `hot_color`, and matte-driven alpha generation.

- Colour controls: `vibrance` 0..200% (default 50), `saturation` 0..300% (default 115, 100 = neutral), `hot_color` (default `#ff5a1f`), `hot_amount` 0..100% (default 30), `mix_with_original` 0..100%.
- Matte group: `matte_mode` (`Luminance`, `Saturation`, `Hot Color`, `Matte Input`), `matte_threshold` 0..100%, `matte_softness` 0..100%, `matte_invert`, `output_alpha` (`Source Alpha` or `Generated Matte`).
- Optional input `matte` (role matte, not required): in `Matte Input` mode its straight luma is the matte (falls back to source luma when absent); in other modes it multiplies the generated matte.
- Alpha-channel cutout: set `output_alpha` = `"Generated Matte"` (preset `alpha_hot_cutout`) to output alpha = source alpha * matte with the colourised RGB premultiplied by it.
- Presets: `hot_neon`, `subtle_pop`, `fiery_skin`, `electric_blue`, `alpha_hot_cutout`, `matte_input_key`.
- Animate `vibrance`, `saturation`, `hot_amount`, `mix_with_original`, `matte_threshold`, `matte_softness`; `matte_mode` and `output_alpha` are static mode enums.
- Clean-room note: Video Copilot publishes only the purpose of Color Vibrance (hot colorization + matte alpha options), so all controls, constants and presets are approximations; see README.md.
- Performance/fuel: single pass, per-pixel arithmetic plus at most one optional matte tap; RGBA8 same-size output; runs well within the `min(2e9, 2e8 + width*height*1024)` instruction budget.
