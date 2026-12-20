---
name: mainfx-universe-point-zoom
description: mainfx-universe-point-zoom usage notes for the NinoCut MainFX suite.
---

# Point Zoom

Clean-room remake of Universe - Point Zoom (catalog `fx-rg-universe-point-zoom`, Blurs and Glows). Use `com.themikudev.mainfx.universe_point_zoom` for holographic projection rays: zoom blur + glow streaming toward a source point.

## Key parameters
- `position` vec2 normalized (default [0.5, 0.5]; may lie beyond 0..1). `length` 0..500 px (default 100; span = min(length/300, 1) toward Position; 0 = no effect). `glow` 0..100% (default 35; clean-room extension, 0 = rays only).
- `blend_with_original` 0..100% (0 = full effect with Blend Mode over original; 100 = untouched original). `blend_mode`: Normal, Add (default), Screen, Overlay, Soft Light, Multiply, Lighten, Darken.
- Mask: `use_mask`, `visualize_mask` (grayscale preview), `mask_shape` Ellipse|Rectangle, `mask_mode` Apply / Show Mask / Show Red Mask / Show Inverted Red Mask, `mask_invert`, `point_a` [0.25,0.25], `point_b` [0.75,0.75], `mask_radius` 0..100, `feather_size` 0..100%, `feather_direction` -100..100%, `red_opacity` 0..100%, `mask_alpha` (default off), `straighten` (un-premultiplied preview).

## Presets
`hologram`, `projector_beams`, `warp_speed`, `subtle_trail`, `masked_portal`, `mask_preview_red`.

## Clean-room notes
- 5-tap ray kernel weights 0.12/0.20/0.36/0.20/0.12 toward Position + 5-tap glow cross (radius 2 + length*0.08 px). Slight ray banding on fine detail at long Length is expected; the glow softens it. Kernel, defaults, glow boost, mask math, blend list and Blend with Original semantics are clean-room choices; no extra inputs. See README.md for formulas and fuel notes.
