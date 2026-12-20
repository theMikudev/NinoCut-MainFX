---
name: mainfx-sapphire-warpperspective
description: mainfx-sapphire-warpperspective usage notes for the NinoCut MainFX suite.
---

# WarpPerspective

Use `com.themikudev.mainfx.sapphire_warpperspective` to place a layer on a 3D tilted plane: Latitude pitch, Swing in-plane rotation, Roll camera rotation, Z Dist distance, Tele Lens Width tele/wide perspective, Shift Orig translation, wrap and optional matte. Clean-room remake of Boris FX Sapphire 2027 WarpPerspective (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- 3D/lens: latitude (default 35, -89..89; positive tips top away), swing (initial-frame rotation, +/-3600), roll (camera rotation, +/-3600), z_dist (default 3, 0.001..64; >1 farther/smaller), tele_lens_width (default 1, 0.2..3; >1 zooms in with less perspective, <1 wider with more), shift_orig (vec2 default [0,0]; x in frame widths, y in frame heights, applied before tilt after swing).
- Wrap: wrap_x / wrap_y in No / Tile / Reflect (default Tile / Tile). No gives transparent outside the mapped source; invalid/horizon rays are transparent black. wrap_above_horizon (default off) mirrors the mapping across the horizon so the image repeats on both sides.
- Quality: filter is a no-op (nearest single tap); opacity All Opaque / Normal / As Premult.
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (default 0; 5-tap cross when >0), invert_mask; matte scales projection amplitude.

## Presets

- default_tilt, identity_flat, billboard, dutch_camera, sideways_swing, wide_angle, horizon_tile, push_in_tilt.

## Approximations and fuel

- Single shader; inverse roll -> inverse pitch/pinhole -> inverse swing/shift -> one nearest source tap. Identity early-out when lat=swing=roll=shift=0, tele=z_dist=1.
- Pinhole convention is clean-room: D = z_dist*tele, focal = tele^2; Z Dist and Tele both affect zoom and perspective. Wrap Above Horizon mirrors negative inverse depth. Filter is a no-op.
- Early-outs: matte 0 and identity skip projection; invalid/horizon and No-wrap OOB pixels skip sampling. Optional matte adds up to 5 nearest taps. Crop, Mocha, motion blur, OCIO, widgets not implemented. Fuel linear in pixel count, HD-viable.
