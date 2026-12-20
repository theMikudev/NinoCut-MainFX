---
name: mainfx-universe-glo-fi-ii
description: mainfx-universe-glo-fi-ii usage notes for the NinoCut MainFX suite.
---

# Glo Fi II

Clean-room remake of Universe - Glo Fi II (catalog `fx-rg-universe-glo-fi-ii`, Blurs and Glows, refactored engine). Use `com.themikudev.mainfx.universe_glo_fi_ii` for organic animated glow on titles and text with a Gaussian bloom plus optional directional streak layer and tri-tone colorize. Prefer this over the legacy `universe_glo_fi`.

## Key parameters
- Color Map: `color_map` Chlorophyll (default) / Nostalgic / Ice / H Warm / Custom; Colorize swatches `highlights` (#eaffd0), `midtones` (#4fd66b), `shadows` (#0a3d1a) are used only with Custom; `saturation` 0..200%.
- Main: `loop_duration` sec (4), `speed` (3), `brightness` 0..10 (4; gate threshold = 1-b/10), `boost` 0..10 (1.8), `post_glow` 0..100% (15), `glow_mix` 0..100% (100), `allow_hdr_results`.
- Blur: `directional_blur` Horizontal|Vertical|None (default None = Gaussian only); `gaussian_blur_size` 0..200 px (20), `gaussian_blur_mix` 0..100% (100), `streak_blur_size` 0..200 px (20), `streak_blur_mix` 0..100% (100).
- Source Pattern: `source_contrast` -500..500, `source_scale` 0..1000% (0 = no variation), `scroll_x`/`scroll_y` -100..100, `random_seed` 0..1000 (animatable).

## Presets
`chlorophyll_gaussian`, `chlorophyll_horizontal`, `chlorophyll_vertical`, `nostalgic_gaussian`, `nostalgic_horizontal`, `nostalgic_vertical`, `ice_gaussian`, `ice_vertical`, `h_warm_gaussian`, `h_warm_horizontal`.

## Clean-room notes
- Only 4 of the documented 12 color schemes are named in docs; palette hex values, fbm2 pattern, 5-tap Gaussian/Streak/Post Glow kernels, colorization and additive composite are clean-room. Color Map schemes ignore the Custom swatches; switch to Custom to use your own colors. No mask, no extra inputs. See README.md for formulas and fuel notes.
