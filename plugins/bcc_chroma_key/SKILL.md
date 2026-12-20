---
name: mainfx-bcc-chroma-key
description: BCC Chroma Key (bcc_chroma_key) usage notes for the NinoCut MainFX suite.
---

# BCC Chroma Key

Use `com.themikudev.mainfx.bcc_chroma_key` - Keys a blue, green, red or custom screen color from premultiplied RGBA8 footage. Weighted chroma distance to `key_color` produces the matte; Density, Balance and Lightness refine it; Spill Ratio pulls key-aligned chroma toward neutral and Tone Mix adds key color back into lower tones inside the Crop rectangle. Composite puts the keyed foreground over the optional `background` input (or over transparency when omitted); Show Matte outputs opaque grayscale.

## Quick use

- Presets: `green_screen_default`, `blue_screen_clean`, `red_screen`, `transparent_matte_inspect`, `soft_edges_balance`, `crop_spill_only`.
- Params: `output`, `key_color`, `density`, `balance`, `lightness`, `color_weight_red`, `color_weight_green`, `color_weight_blue`, `spill_ratio`, `tone_mix`, `tone_range`, `crop_top_left`, `crop_bot_right`, `mix_with_original`, `gpu_rendering`.
- Input: `background` (background, optional; `--effect-input background=<image>`).
- Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- Default `key_color` is `#00b140`; for blue screen use `#0047bb`. Weighted chroma distance maps exact key color to matte 0 and neutral colors to matte 1; use `output` = `Show Matte` to inspect the matte as opaque grayscale.
- `density` > 0 increases matte contrast (background more transparent, foreground more opaque); `density` < 0 compresses the matte toward semi-transparency. `lightness` > 0 makes the whole matte more transparent; `balance` shifts the pivot and scales how strongly lightness acts.
- `spill_ratio` (0..100) removes key-aligned chroma toward neutral; `tone_mix` adds `key_color` back into tones below `tone_range` +/- 8% (protects bright/flesh tones at higher `tone_range` values). Both act only inside `crop_top_left`..`crop_bot_right` (normalized 0..1 frame coordinates).
- Composite math: `over` with optional `background` input (nearest sampled), `mix_with_original` blends back toward the original premultiplied source; Show Matte ignores the mix.
- Clean-room approximation: explicit weighted-chroma distance, density/balance/lightness and despill formulas; no Mocha/PixelChooser, no tracking. `gpu_rendering` is compatibility-only. Fuel: single shader, no passes/loops, ≤ 6 taps per pixel — trivial cost.
