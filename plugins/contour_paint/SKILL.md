---
name: mainfx-contour-paint
description: mainfx-contour-paint usage notes for the NinoCut MainFX suite.
---

# Contour Paint

Use `com.themikudev.mainfx.contour_paint` to smear footage along its edges/contours and paint flat palette-reduced fills in the style of After Effects Contour Paint.

Key controls:
- `view`: `Final Result` or `Edge Map` (cyan flow arrows; green = Change Contour Flow area, red = Remove Contour Flow area).
- Flow map: `offset_flow_angles` (deg), `quantize_flow_angles` (deg; 0 = off), `edge_strength_adjustment` (%) multiplies edge strength by 2^(v/50) and also changes Limit Fills.
- External edges: `take_edges_from_layer` = `External Edge Layer` uses the optional `--effect-input edge_map=<png>` layer; `edge_layer_behavior`: `Center Map`, `Stretch Map to Fit` (clamped, identical for same-size maps), `Tile Map` (repeat wrap). Color Reduction always uses own-layer edges.
- Freehand: `freehand_path` normalized polyline + `freehand_tool` (`Change Contour Flow` blends toward `freehand_angle`, `Remove Contour Flow` reduces flow magnitude, `Delete Strokes` ignores the path), `brush_size` px, `brush_pressure` %.
- Smearing: `stylization` (step length 0.75..5 px), `cleanliness` (gradient scale 1..7 px), `smear_iterations` 1..8, `apply_to_alpha`.
- Fills: `draw_color_fills` = `None` / `Over Smeared Image` / `Only`; `reduction_method` = `Posterization (K-Means)`, `Posterization (Median)`, `Match to Nearest Custom Color`; `posterization_level` 1..16; `custom_color_set` gradient (up to 8 swatches sampled at k/7); `feathering` px; `opacity` %; `low_strength` / `high_strength` % (own-layer edge strength window for fills).
- Palette statistics are frame-average (8x8 grid of the smeared frame), so fills adapt to each frame's colours.

Presets: `classic_smear`, `poster_fills`, `median_print`, `custom_palette_only`, `edge_map_arrows`, `external_edges_tiled`, `limited_fills`, `freehand_flow_override`, `alpha_smear`.

Tips:
- Start with `draw_color_fills = None` to tune `stylization`, `cleanliness` and `smear_iterations`, then enable `Over Smeared Image` or `Only` for flat fills.
- For text/shape layers enable `apply_to_alpha` so alpha smears with RGB and fills follow the matte.
- Use `limited_fills` or Low/High Strength to restrict fills to selected edge strengths.
- Output is premultiplied RGBA8 at source size; deterministic, fuel-bounded (Smear Iterations capped at 8, Posterization Level at 16).
