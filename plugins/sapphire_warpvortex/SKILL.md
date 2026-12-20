---
name: mainfx-sapphire-warpvortex
description: mainfx-sapphire-warpvortex usage notes for the NinoCut MainFX suite.
---

# WarpVortex

Use `com.themikudev.mainfx.sapphire_warpvortex` to twist a layer into a vortex around a selectable Center. Clean-room remake of Boris FX Sapphire 2027 WarpVortex (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Vortex: vortex_start (degrees at edge, default 36, cap +/-3600); vortex_speed (deg/s, default 0; effective Vortex = start + speed*time); angle_offset (regular rotation added; negative relative to Vortex counter-rotates inner/outer regions); center (vec2 offset from frame center in frame-width units, default [0,0]); inner_radius (units of 0.5*min(W,H), default 0.042, 0..8) smoothstep-phases the 1/r twist in near the center.
- Transform/wrap: z_dist (default 1, 0.001..64) zooms before vortexing; wrap_x / wrap_y No/Tile/Reflect (default Reflect/Reflect). filter is a no-op (always nearest). opacity All Opaque/Normal/As Premult.
- Crop: crop_left, crop_right, crop_top, crop_bottom (pixels 0..4096) restrict sampling/wrapping to an active box; No wrap makes outside transparent.
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (0 default, 5-tap cross), invert_mask. Matte scales warp amplitude by coordinate interpolation, so matte 0 returns the untouched source.

## Presets

- default_vortex (documented defaults), slow_spin, counter_rotate, gentle_twirl, whirlpool, off_center_black.

## Approximations and fuel

- Single shader, one nearest source tap per pixel. Vortex twist = smoothstep(0, inner_radius, rho)/rho * Vortex at normalized radius rho; positive angle turns clockwise on screen. Inner radius calms/prevents aliasing at the very center.
- Early-outs: zero Vortex + zero Angle Offset skips all vortex math (Z Dist/crop/wrap still apply); matte 0 skips warp math; OOB pixels write transparent black.
- Optional matte adds at most 5 nearest matte taps only when use_mask is on. Fuel linear in pixel count, HD-viable.
- Crop, Mocha, motion blur, OCIO and adaptive Filter are not implemented.
