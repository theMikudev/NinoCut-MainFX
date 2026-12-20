---
name: mainfx-bcc-edge-composite
description: mainfx-bcc-edge-composite usage notes for the NinoCut MainFX suite.
---

# BCC Edge Composite

Use `com.themikudev.mainfx.bcc_edge_composite` (clean-room BCC+ Edge Composite) to grade/blur only the edge of the foreground alpha and optionally fade that edge into a background.

- **Input:** `background` (role background, optional, RGBA8 premultiplied; missing = transparent black). Supply `--effect-input background=bg.png`.
- **Effect controls:** `view` (Output, Matte, Edge), `side` (Inside default, Both, Outside — clean-room edge-band side), `edge_size` 0..50 px (default 2; 5-tap alpha cross max/min at +-max(1,size); 0 = no edge).
- **Grade (edge pixels only):** `hue` -180..180, `saturation` -100..100, `brightness` -100..100 (+b/200), `contrast` -100..100, `gamma` -100..100 (positive lightens), `temperature` -100..100, `cyan_magenta` -100..100, `red`/`green`/`blue` -100..100 (/200 add). Defaults 0.
- **Blur:** `blur_x` 0..50 px, `blur_y` 0..50 px, `blur_gang` (default true: Blur Y follows Blur X). 5-tap cross on straight source color at radius max(1, value), only inside the edge matte.
- **Opacity:** `opacity` 0..100% (default 0): mixes the foreground back to the background only in the edge matte (`fg_alpha = alpha * (1 - e * opacity/100)`).
- **Views:** Matte = edge matte grayscale; Edge = isolated edge color premultiplied by e * alpha.
- **Clean-room limits:** vendor page gives no formulas/defaults/Side options; defaults above are NinoCut choices. Outside side only affects semi-transparent fringe pixels. GPU Rendering and PixelChooser omitted.
- **Presets:** edge_darken, edge_warm, edge_soften, edge_cool_fade, edge_both_lighten, outside_fringe_tint, edge_vignette_fade, matte_view, edge_only_view.
- **Fuel:** single pass, zero loops; 4 alpha taps for edge matte; 0/4/8 scene taps for blur only when edge active; Matte view early-outs. Output rgba8, same dimensions.
