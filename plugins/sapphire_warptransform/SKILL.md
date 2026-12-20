---
name: mainfx-sapphire-warptransform
description: mainfx-sapphire-warptransform usage notes for the NinoCut MainFX suite.
---

# WarpTransform

Use `com.themikudev.mainfx.sapphire_warptransform` for combined scale, shift, zoom, rotate, shear and 3D swivel/tilt perspective transforms of a layer. Clean-room remake of Boris FX Sapphire 2027 WarpTransform (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- 2D: scale (vec2 default [1,1]; >1 enlarges, negative flips, |scale| guarded to >=0.01); shift (vec2 default [0,0], x in frame widths, y in frame heights; positive moves image right/down); z_dist (default 1, 0.001..64; >1 shrinks, <1 enlarges); rotate (degrees, positive clockwise, default 0); shear (vec2 default [0,0], clamped +/-16).
- 3D: swivel (vertical axis, degrees, default 0); tilt (horizontal axis, degrees, default 0); perspective_amount (default 1, 0.25..4; projection k = 0.15 * perspective_amount). Angles near +/-90 are nearly edge-on.
- Wrap: wrap_x / wrap_y in No / Tile / Reflect (default No / No, so uncovered areas are transparent black). filter is a no-op (always nearest single source tap). opacity All Opaque / Normal / As Premult.
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (0.05 default; 5-tap cross), invert_mask. The matte scales warp amplitude.

## Presets

- default_identity (documented defaults), push_in, swivel_card, dutch_tilt, tilted_title, sheared_slide, mirror_tile.

## Approximations and fuel

- Single-shader, one nearest source sample per pixel (filter 0). Mapping order (inverse): shear -> rotate -> z_dist/scale -> 3D swivel/tilt pinhole back-projection -> shift. Scale > 1 enlarges; Z Dist > 1 shrinks. Filter is a no-op.
- Early-out when matte is 0 (pixel untouched). Optional matte adds at most 5 nearest matte taps only when use_mask is on.
- Crop, Mocha, motion blur, OCIO, widgets not implemented. Fuel linear in pixel count, HD-viable.
