---
name: mainfx-sapphire-warpfisheye
description: mainfx-sapphire-warpfisheye usage notes for the NinoCut MainFX suite.
---

# WarpFishEye

Use `com.themikudev.mainfx.sapphire_warpfisheye` to expand a layer center like a fish-eye lens (or shrink it with negative Amount). Clean-room remake of Boris FX Sapphire 2027 WarpFishEye (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Lens: amount (default 1, UI -8..8; positive expands center, negative bug-eye, 0 = identity; center magnification at Amount 1 is about 2x); center (vec2 offset from frame center in frame-width units, default [0,0]).
- Transform: z_dist (default 1, 0.001..64; >1 zoom out, <1 zoom in); rotate (degrees, positive clockwise, default 0); shift_orig (vec2 source translation before warp, x in frame widths, y in frame heights, default [0,0]).
- Wrap: wrap_x / wrap_y in No / Tile / Reflect (default Reflect/Reflect). No gives transparent black outside the source. filter is a no-op (always nearest single source tap). opacity All Opaque / Normal / As Premult.
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (0.05 default; 5-tap cross), invert_mask. The matte scales warp amplitude.

## Presets

- default_fisheye (documented defaults), subtle_lens, bug_eye, rotated_portal, shifted_glass, transparent_frame.

## Approximations and fuel

- Single-shader, one nearest source sample per pixel (filter 0). Radial map: k = Amount/(1+|Amount|), scale = 1 - k*(1 - d^2) with d = radius / (0.5*min(W,H)). Filter is a no-op.
- Early-out when matte is 0 (pixel untouched). Optional matte adds at most 5 nearest matte taps only when use_mask is on.
- Reflection fill is the default (Reflect/Reflect); use No/No for transparent edges.
- Crop, Mocha, motion blur, OCIO, widgets not implemented. Fuel linear in pixel count, HD-viable.
