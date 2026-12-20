---
name: mainfx-bcc-split-tone
description: mainfx-bcc-split-tone usage notes for the NinoCut MainFX suite.
---

# BCC+ Split Tone

Use `com.themikudev.mainfx.bcc_split_tone` to tint shadows, midtones and highlights independently with full control over each band's colour, strength, position and range.

- Three tonal groups: `shadows_*`, `midtones_*`, `highlights_*`, each with `opacity` 0..100%, `color`, `position` 0..100% (source brightness: 0 = black, 50 = midtones, 100 = white) and `range` 0..100% (band half-width; higher includes more image).
- Shared controls: `preserve_highlights` 0..100%, `exposure_compensation` -4..4 stops, `mix_with_original` 0..100%.
- Formula: Rec.709 luma `Y` selects smooth bands around each Position; each tint is luminance-normalised `C * Y / max(luma(C), 0.05)`; opacity-weighted tints blend at weight `clamp(ksum,0,1) * highlightProtection * (1 - mix)`.
- Diagnostic `view` modes: `"Output"`, `"Shadows"`, `"Midtones"`, `"Highlights"`. Diagnostic views show the band matte times its opacity in grey.
- Presets: `classic_teal_orange`, `sepia_split`, `cold_cinema`, `golden_hour`, `matte_pastel`, `muted_green_shadows`, `shadows_matte_view`, `highlights_matte_view`.
- Animate opacities, positions, ranges, colours, `preserve_highlights`, `exposure_compensation` or `mix_with_original` with keyframes. `view` and `gpu_rendering` are static enums; `gpu_rendering` does not affect output.
- Alpha is preserved; RGB is processed in straight colour and re-premultiplied. Single pass, no texture taps; zero opacities or mix 100 short-circuit to the original.
- Clean-room note: band selection, luminance-normalised tinting and defaults are not published by Boris FX; see README.md for approximations.
