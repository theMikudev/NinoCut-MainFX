---
name: mainfx-sapphire-warpwaves
description: mainfx-sapphire-warpwaves usage notes for the NinoCut MainFX suite.
---

# WarpWaves

Use `com.themikudev.mainfx.sapphire_warpwaves` to warp a layer with a travelling sinusoidal plane-wave pattern. Clean-room remake of Boris FX Sapphire 2027 WarpWaves (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Waves: amplitude (default 0.1, cap +/-8; displacement = amplitude*0.25*R*sin(phase)); frequency (default 8, 0.01..128 cycles per R = 0.5*min(W,H)); angle (default 45 deg, clockwise on screen; 0 travels right, 90 down); displace_angle (default 90 deg relative to angle; 0 = compression-expansion, 90 = side-to-side).
- Phase/time: phase_start (default 0, cycles, shifts pattern along angle); phase_speed (default 0, cycles/s, moves pattern along angle; positive moves forward, negative reverses).
- Transform/wrap: z_dist (default 1, 0.001..64; 1.03..1.08 hides edges); wrap_x / wrap_y No/Tile/Reflect (default Reflect/Reflect). filter is a no-op (always nearest). opacity All Opaque/Normal/As Premult.
- Crop: crop_left, crop_right, crop_top, crop_bottom (pixels 0..4096) restrict sampling/wrapping to an active box; No wrap makes outside transparent.
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (0 default, 5-tap cross), invert_mask. Matte scales warp amplitude by coordinate interpolation, so matte 0 returns the untouched source.

## Presets

- default_waves (documented defaults), horizontal_flag, vertical_ripple, side_to_side, glass_ripple, ink_twist, transparent_wave.

## Approximations and fuel

- Single shader, one nearest source tap per pixel. Wave = sin(2*pi*(frequency*s - phase_start - phase_speed*time)), s = normalized coordinate along angle in units of R. Waveform, normalization and amplitude scale are clean-room choices.
- Early-outs: zero amplitude or matte 0 skips all sinusoidal math (Z Dist/crop/wrap still apply); OOB pixels write transparent black.
- Optional matte adds at most 5 nearest matte taps only when use_mask is on. Fuel linear in pixel count, HD-viable.
- Crop, Mocha, motion blur, OCIO and adaptive Filter are not implemented.
