---
name: mainfx-sapphire-sapphire-kaleidotriangles
description: mainfx-sapphire-sapphire-kaleidotriangles usage notes for the NinoCut MainFX suite.
---

# KaleidoTriangles

Use com.themikudev.mainfx.sapphire_kaleidotriangles for a clean-room remake of the documented Boris FX Sapphire 2027 KaleidoTriangles (equilateral triangle mirror kaleidoscope). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Transform: center (vec2 normalized offset from frame center in frame-width units, default [0,0]); z_dist (default 2, 0.001..64; larger = zoom out); rotate (mirror axes only, clockwise degrees, default 0).
- Inside: inside_shift (vec2 frame-width units, positive moves image right/down, default [0,0]); inside_z_dist (default 1; larger = source zoomed out inside the mirrors); inside_rotate (clockwise degrees, default 0).
- Kaleido: kaleido_amount (default 1; 0 = original source, 1 = full mapping; values above 1 saturate); wrap_x and wrap_y (No, Tile, Reflect; defaults Reflect); filter (parity no-op, always nearest); opacity (All Opaque, Normal, As Premult; default Normal).
- Mask: pass --effect-input matte=mask.png AND set use_mask true (omitted optional inputs sample as zero). mask_use Luma/Alpha, blur_mask (default 0.05; single tap or fixed 5-tap cross), invert_mask. White uses the mapped result, black keeps the source.

## Presets

- `default_triangles`, `spinning_prism`, `offset_triad`, `dense_triangles`, `soft_morph_tri`, `void_edges_tri`.

## Approximations and fuel

- Single-shader, single nearest source sample per pixel (filter 0); no passes or buffers. The documented Filter toggle is accepted but ignored.
- Early-out when kaleido_amount is 0 or active matte weight is 0: mapping and source resampling are skipped.
- Optional matte adds at most 5 nearest matte taps (center plus +/-sigma cross) when use_mask is on; approximation of Gaussian Blur Mask.
- Equilateral-triangle geometry (rhombic cell spanned by e1=(L,0), e2=(L/2,H), diagonal fold into the canonical triangle, side L=0.6*min(W,H), centroid centering) is a clean-room reconstruction; Crop, Mocha tracking/masks, motion blur, OCIO and preset UI are not implemented.
- Tip: Rotate 30 or 60 aligns the triangle facets differently relative to the frame; keep mirror-space Rotate distinct from Inside Rotate.
- Tip: Use No/No wrap to isolate the triangular crystal silhouette on transparent black; Reflect/Reflect (default) keeps the frame filled seamlessly.
