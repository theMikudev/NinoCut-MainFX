---
name: mainfx-sapphire-warpbubble2
description: mainfx-sapphire-warpbubble2 usage notes for the NinoCut MainFX suite.
---

# WarpBubble2

Use `com.themikudev.mainfx.sapphire_warpbubble2` to distort a layer with two overlapping sets of animated fbm bubble patterns (heat diffusion, underwater refraction, glass boil). Clean-room remake of Boris FX Sapphire 2027 WarpBubble2 (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Set A: a_amplitude (default 0.25, cap +/-4), a_frequency (default 4 cells per min(W,H), 0.01..128), a_octaves (int default 1, manifest 1..10, shader clamps to 8), a_seed (default 0.23, 0..1000), a_shift_start (vec2 default [0,0]), a_shift_speed (vec2 default [0.1,0] per second; +x drifts pattern right).
- Set B: b_amplitude (default 0.25), b_frequency (default 4), b_octaves (default 1), b_seed (default 0.34), b_shift_start [0,0], b_shift_speed (default [-0.1,0]; drifts opposite to A).
- Shift units are min-dimension units (1.0 = min(W,H), isotropic x/y); total shift = start + speed*time is subtracted from the noise lookup. Displacement per set = amplitude * 0.15 * min(W,H) * (n1,n2) from two seeded fbm2 fields; both sets are summed in one tap.
- Transform/wrap: z_dist (default 1, 0.001..64); wrap_x / wrap_y No/Tile/Reflect (default Reflect/Reflect). filter is a no-op (always nearest). opacity All Opaque/Normal/As Premult.
- Crop: crop_left, crop_right, crop_top, crop_bottom (pixels 0..4096) restrict sampling/wrapping to an active box; No wrap makes outside transparent.
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (0 default, 5-tap cross), invert_mask. Matte scales warp amplitude by coordinate interpolation, so matte 0 returns the untouched source.

## Presets

- default_bubbles2 (documented defaults), heat_diffusion, underwater, glass_boil, slow_mirage, turbulent_water, transparent_boil.

## Approximations and fuel

- Single shader, one nearest source tap per pixel. 2 fbm2 calls per active set (4 total): 4 octave-units/pixel at defaults, 32 at worst case (both 8 effective octaves). Prefer 1..3 octaves on HD frames; lower octaves/resolution if fuel is exhausted.
- Early-outs: both amplitudes 0 or matte 0 skips all fbm math (Z Dist/crop/wrap still apply); zero-amplitude set skips its noise pair; OOB pixels write transparent black.
- Optional matte adds at most 5 nearest matte taps only when use_mask is on. Fuel linear in pixel count times octave count.
- Crop, Mocha, motion blur, OCIO and adaptive Filter are not implemented.
