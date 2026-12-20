---
name: mainfx-universe-edge-glow
description: mainfx-universe-edge-glow usage notes for the NinoCut MainFX suite.
---

# Edge Glow

Clean-room remake of Universe Edge Glow (com.themikudev.mainfx.universe_edge_glow, catalog fx-rg-universe-edge-glow): finds image outlines and wraps them in a colored glow for titles, logos and footage.

## Controls and defaults

- edge_detect: 0..1000, default 100. Higher catches finer/weaker edges (docs examples 100, 500, 1000).
- glow_radius: 0..100, default 25; blur sigma = radius x 0.5 px. 0 = sharp outlines.
- brightness: 0..500, default 100 (glow gain = brightness/100).
- saturation: 0..300%, default 100 (around glow luminance).
- colorize: default off. tint_color: default #ffffff (multiplied when Colorize is on).
- opacity: 0..100%, default 100. Animatable; keyframe it for a pulsing glow.
- blend_mode: Normal, Add, Screen (default), Multiply, Overlay, Soft Light, Hard Light, Difference, Exclusion, Lighten, Darken, Color Dodge, Color Burn.
- premult: default off. On outputs only the glow RGB with alpha 0 (additive layer).

## Presets

- neon_purple - purple colorized Screen glow, Edge Detect 500.
- electric_cyan - wide cyan Add glow.
- hot_gold - warm golden contour glow.
- subtle_outline - natural Soft Light edge accent, Opacity 80.
- dream_glow - large soft pink halo (radius 70).
- comic_ink - tight grayscale Multiply outline.
- toxic_green - strong green Add glow.
- pulse_premult - glow-only output with transparent alpha.

## Tips

- For colored logos: enable colorize and pick tint_color; raise edge_detect (300-500) when the tint seems weak, or raise brightness.
- edge_detect and brightness look similar but differ: high Edge Detect finds thin edges; high Brightness only boosts strong edges.
- Pair premult=true with Add/Screen compositing over background footage; alpha is 0 and RGB carries the glow.
- Fuel: prep pass uses 15 nearest source reads; two 5-tap blur passes (30 nearest pass reads); shader reads 3 pass channels + 4 source channels. No loops, no extra inputs.