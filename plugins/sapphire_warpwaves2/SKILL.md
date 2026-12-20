---
name: mainfx-sapphire-warpwaves2
description: mainfx-sapphire-warpwaves2 usage notes for the NinoCut MainFX suite.
---

# WarpWaves2

Use `com.themikudev.mainfx.sapphire_warpwaves2` to warp a layer with two overlapping travelling wave sets A and B whose displacement vectors are summed before one nearest source lookup. Clean-room remake of Boris FX Sapphire 2027 WarpWaves2 (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Set A: a_amplitude (default 0.06, cap +/-8), a_frequency (default 6, 0.01..128 cycles per R=0.5*min(W,H)), a_angle (default 45 deg clockwise on screen), a_displace_angle (default 0; 0 = compression-expansion, 90 = side-to-side), a_phase_start (default 0 cycles), a_phase_speed (default 1 cycle/s).
- Set B: b_amplitude (default 0.12), b_frequency (default 3), b_angle (default 15 deg), b_displace_angle (default 0), b_phase_start (default 0), b_phase_speed (default -1 cycle/s, counter-travelling).
- Transform/wrap: z_dist (default 1, 0.001..64; 1.03..1.08 hides edges); wrap_x / wrap_y No/Tile/Reflect (default Reflect/Reflect). filter is a no-op (always nearest). opacity All Opaque/Normal/As Premult.
- Crop: crop_left, crop_right, crop_top, crop_bottom (pixels 0..4096) restrict sampling/wrapping to an active box; No wrap makes outside transparent.
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (0 default, 5-tap cross), invert_mask. Matte scales warp amplitude by coordinate interpolation, so matte 0 returns the untouched source.

## Presets

- default_waves2 (documented defaults), cross_ripple, diamond_lattice, shear_mesh, ocean_swell, counter_travel, transparent_cross.

## Approximations and fuel

- Single shader, one nearest source tap per pixel. Each set uses sin(2*pi*(frequency*s - phase_start - phase_speed*time)) and displacement amplitude*0.25*R; displacements are added in one tap. Waveform, normalization and amplitude scale are clean-room choices.
- Early-outs: both amplitudes 0 or matte 0 skips all trig; a zero-amplitude set skips its own trig; OOB pixels write transparent black.
- Optional matte adds at most 5 nearest matte taps only when use_mask is on. Fuel linear in pixel count, HD-viable.
- Crop, Mocha, motion blur, OCIO and adaptive Filter are not implemented.
