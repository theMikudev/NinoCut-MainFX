---
name: mainfx-sapphire-warpcornerpin
description: mainfx-sapphire-warpcornerpin usage notes for the NinoCut MainFX suite.
---

# WarpCornerPin

Use `com.themikudev.mainfx.sapphire_warpcornerpin` to pin the four corners of a layer onto any quadrilateral (billboards, screens, cards) with a true planar perspective warp. Clean-room remake of Boris FX Sapphire 2027 WarpCornerPin (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Pins: corner1 (lower-left, default [-0.806,0.133]), corner2 (lower-right, [0.389,0.577]), corner3 (upper-right, [-0.556,-0.441]), corner4 (upper-left, [0.611,-0.485]). Coordinates are frame-center-relative and per-axis normalized: +/-0.5 = frame edges; clamped +/-16. The defaults form a twisted bow-tie quad; use identity_frame ([-0.5,0.5] corners) for undistorted output.
- Bulge: vec2 signed -1..1 around 0 (default [0,0] = identity); radial pincushion-like output-space perturbation.
- Wrap/quality: wrap_x, wrap_y in No/Tile/Reflect (default No/No; No = transparent outside quad); filter is a no-op (nearest single tap); opacity All Opaque / Normal / As Premult.
- No optional inputs.

## Presets

- default_bowtie, identity_frame, billboard_tilt, keystone_top, rotated_screen, tiled_quad, bulged_card.

## Approximations and fuel

- Single shader; closed-form square-to-quad homography plus inverse adjugate; exactly one nearest source tap per valid pixel, no loops.
- Straight lines remain straight; corners land exactly on pins. Degenerate homographies return transparent black.
- Bulge is a clean-room signed approximation (docs are inconsistent about 0 vs 1 identity). Filter is a no-op. Crop, Mocha, motion blur, OCIO, widgets not implemented. Fuel linear in pixel count, HD-viable.
