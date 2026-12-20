---
name: mainfx-bcc-edge-lighting
description: mainfx-bcc-edge-lighting usage notes for the NinoCut MainFX suite.
---

# BCC Edge Lighting

Use `com.themikudev.mainfx.bcc_edge_lighting` for clean-room BCC Edge Lighting: directional edges become colored highlights and shadows applied to the image.

- Direction: `light_direction` (-180..180 deg, default 45) and `light_elevation` (0..90 deg, default 25). Low elevation = strongly directional highlight on one edge side and shadow on the other; 90 deg = undirected edge magnitude.
- Highlight layer: additive `highlight_color` * `highlight_intensity` (0..300%); shadow layer: multiplicative tint toward `shadow_color` scaled by `shadow_intensity` (0..300%). Each layer has its own `highlight_post_blur` / `shadow_post_blur` (0..64 px) and `*_apply_mode` / `*_apply_mix` (Normal, Multiply, Screen, Overlay, Add, Soft Light).
- Edge selection: `edges_from` = Luma, Alpha, Red, Green or Blue; `threshold` (higher = fewer edges), `edge_floor` (removes weak edges), `pre_blur` (widens the gradient step), `ambient_light` (100 = unchanged), `background_follow` (fades ambient/shadows in lit areas).
- Optional `--effect-input edge_source=<image>` supplies an Edge Layer; otherwise edges come from the source.
- `view` = Highlights / Shadows / Both gives grayscale edge diagnostics; `reduce_flicker` smooths edge maps vertically (1-2-1, 2-3-2, 1-1-1); `alpha_from` selects output alpha (Source, Highlight Edges, Source and Highlight, Highlight and Shadow, Full); `mix_with_original` (0..100) blends back the source.
- Presets: `classic_edge_light`, `molten_gold`, `neon_cyan_magenta`, `top_soft_light`, `graphic_threshold`, `graphic_screen_apply`, `highlights_view`. `post_blur_quality` and `gpu_rendering` are parity-only. Kernels and apply-mode semantics are clean-room approximations.
