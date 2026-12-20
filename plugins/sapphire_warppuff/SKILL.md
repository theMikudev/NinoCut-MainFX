---
name: mainfx-sapphire-warppuff
description: mainfx-sapphire-warppuff usage notes for the NinoCut MainFX suite.
---

# WarpPuff

Use `com.themikudev.mainfx.sapphire_warppuff` to warp a layer by its own luminance gradient: brighter areas puff outward and darker areas shrink inward by default. Clean-room remake of Boris FX Sapphire 2027 WarpPuff (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Warp: direction Puff/Shrivel (default Puff); amount (default 0.5, cap +/-8; negative inverts; 0 preserves source); smoothness (default 0.4, 0..4; probe spacing d = max(1, 0.025*smoothness*min(W,H)) px); rotate_warp_dir (degrees, clockwise on screen, default 0) twists the displacement relative to the gradient.
- Wrap and crop: wrap_x / wrap_y in No / Tile / Reflect (default Reflect / Reflect). crop_left, crop_right, crop_top, crop_bottom in pixels (0..4096) define the active box; wrap operates on that box and No makes outside transparent.
- Quality/output: filter is a no-op (always nearest); opacity All Opaque / Normal / As Premult.
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (default 0, 5-tap cross, 0..8), invert_mask. The matte scales warp amplitude (coordinate interpolation from untouched source to warped coordinate), so matte 0 leaves the pixel untouched.

## Presets

- default_puff (documented defaults), shrivel_dark, swirl_twist, broad_bloom, crisp_glass, transparent_edges.

## Approximations and fuel

- Single shader: four nearest luminance probes for the central-difference gradient plus one nearest source tap per pixel. Early-outs skip probes when amount is 0 or the active matte is 0; out-of-bounds pixels write transparent black.
- Displacement = rotated gradient * amount * direction * 0.4 * min(W,H), magnitude capped at |amount|*0.0625*min(W,H). Smoothness is a gradient stencil, not a true blur.
- Optional matte adds at most 5 nearest matte taps only when use_mask is on. Fuel linear in pixel count, HD-viable.
- Crop, Mocha, motion blur, OCIO and adaptive Filter are not implemented.
