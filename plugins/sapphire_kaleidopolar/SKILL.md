---
name: mainfx-sapphire-kaleidopolar
description: mainfx-sapphire-kaleidopolar usage notes for the NinoCut MainFX suite.
---

# KaleidoPolar

Use com.themikudev.mainfx.sapphire_kaleidopolar to warp a source into a disk shape and reflect it radially like a view through a reflective cylinder. Clean-room remake of Boris FX Sapphire 2027 KaleidoPolar (Kaleidoscopes category). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Transform: center (vec2 normalized offset from frame center in frame-width units, default [0,0]); z_dist (default 1, 0.001..64; larger = zoom out); rotate (clockwise degrees, default 0); stretch (vec2 default [1,1], clamped 0.1..64; larger stretches the result wider/taller).
- Inside/pattern: inside_shift_y (default 0, capped +/-8 frame heights; positive moves source up before reflection so copies radiate outward); angle_repeats (default 6, clamped 0.01..64; even integers avoid a seam).
- Kaleido: kaleido_amount (default 1; 0 = original source, 1 = full disk warp, saturates above 1); filter (parity toggle, no-op: sampling is always nearest); opacity (All Opaque, Normal, As Premult; default Normal).
- Mask: pass --effect-input matte=mask.png AND set use_mask true (omitted optional inputs sample as zero). mask_use Luma/Alpha, blur_mask (default 0.05; single tap or fixed 5-tap cross), invert_mask. Unlike the lattice effects, the matte scales warp amplitude (coordinate interpolation), matching the documented Polar behavior.

## Presets

- default_cylinder (documented defaults), sixfold_disk, eightfold_ripple, sixteenfold_cyclone, wide_mirror, subtle_warp (Kaleido Amount 0.45).

## Approximations and fuel

- Single-shader, single nearest source sample per pixel (input_* filter 0, one spatial tap); no passes. Filter is a no-op. Borders use fixed mirror wrap because Polar documents no Wrap control.
- Early-out when effective warp weight (Kaleido Amount * mask) is 0: no mapping or resampling; original pixel preserved except All Opaque alpha 1.
- Optional matte adds at most 5 nearest spatial matte taps (single tap or fixed 5-tap cross approximation of Gaussian Blur Mask) only when use_mask is on.
- Geometry is a clean-room reconstruction: disk radius 0.5*min(W,H), radial triangle-wave mirror rings, mirrored full-width angular wedges, source top-to-bottom radial mapping, atan2(0,0)=0 at the exact center.
- Normal and As Premult coincide on premultiplied RGBA8; All Opaque forces alpha 1. Crop, Mocha tracking/masks, motion blur, OCIO and preset UI are not implemented.
- Fuel stays linear in pixel count (one source tap plus a few trig ops; max 5 matte taps when enabled), HD-viable.
