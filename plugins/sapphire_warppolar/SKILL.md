---
name: mainfx-sapphire-warppolar
description: mainfx-sapphire-warppolar usage notes for the NinoCut MainFX suite.
---

# WarpPolar

Use `com.themikudev.mainfx.sapphire_warppolar` to wrap a layer into a rounded disk: source bottom maps to Inner Radius, top to Outer Radius, and the horizontal axis wraps around the disk Angle Repeats times. Clean-room remake of Boris FX Sapphire 2027 WarpPolar (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Disk: angle (degrees, positive clockwise, default 0); angle_repeats (default 1, 0.01..64; integers avoid a seam, fractions give a spiral); center (vec2 offset from frame center in frame-width units, default [0,0]); stretch (vec2 default [1,1], clamped 0.01..64); inner_radius (default 0.028) and outer_radius (default 0.84) in fractions of half min(W,H) (inner = source bottom edge, outer = source top edge).
- Wrap: wrap_x / wrap_y in No / Tile / Reflect (default Tile / No). No gives transparent black outside the source; corners outside the disk are transparent. filter is a no-op (always nearest single source tap). opacity All Opaque / Normal / As Premult.
- Soften: soften_outer_edge, soften_inner_edge (radius units, default 0; coverage fade, smoothstep for blur mode or linear for feather); soften_edge_mode feather/blur (default blur); soften_seam (copy widths, default 0; mirrored two-tap blend across copy seams).
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (0.05 default; 5-tap cross), invert_mask. apply_mask: Post-effect (default) blends the warped disk over the source by the matte; Pre-effect multiplies the warped sample by the matte at its source coordinate.

## Presets

- default_disk (documented defaults), two_copy_ring, mirrored_medallion, soft_badge, spiral_tunnel, tilted_oval.

## Approximations and fuel

- Single-shader, one nearest source sample per pixel (filter 0); a second nearest tap only near a softened seam. Edge softening is an alpha/coverage fade (approximation of blur mode).
- Early-outs: matte 0 skips warp (Post: source untouched, Pre: transparent); out-of-disk pixels write transparent black; no seam math when soften_seam is 0.
- Optional matte adds at most 5 nearest matte taps only when use_mask is on.
- Crop, Mocha, motion blur, OCIO, widgets not implemented. Fuel linear in pixel count, HD-viable.
