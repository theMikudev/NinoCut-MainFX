---
name: mainfx-sapphire-warpbubble
description: mainfx-sapphire-warpbubble usage notes for the NinoCut MainFX suite.
---

# WarpBubble

Use `com.themikudev.mainfx.sapphire_warpbubble` for heat-haze, underwater or bubbling noise displacement of a layer. Clean-room remake of Boris FX Sapphire 2027 WarpBubble (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Warp: amplitude (default 0.25, UI -4..4; offset = amplitude * min(W,H) * 0.25 * noise); frequency (default 16 cells per min dimension, 0.01..128); frequency_rel_x (default 1; lower = wider bubbles, higher = taller bubbles); octaves (int 1..10, default 1, clamped to 8 in shader); seed (default 0.23); rotate_warp_dir (degrees).
- Motion: shift_start ([0,0]) and shift_speed ([0.1,0] default, drifting right); pattern shift = shift_start + shift_speed * time in frame units.
- Transform: z_dist (default 1, 0.001..64; above 1 zooms out, below 1 zooms in).
- Wrap: wrap_x / wrap_y in No / Tile / Reflect (default Reflect/Reflect). No makes out-of-bounds pixels transparent black. filter is a no-op (always nearest single source tap). opacity All Opaque / Normal / As Premult.
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (0.05 default; 5-tap cross), invert_mask. The matte scales warp amplitude (coordinate interpolation toward the untouched source).

## Presets

- default_bubbles (documented defaults), heat_haze, underwater, glass_bubbles, strong_ripple, transparent_drift.

## Approximations and fuel

- Single-shader, one nearest source sample per pixel (filter 0). fbm fields are deterministic clean-room value-noise fbm2; Filter toggle is a no-op; prefilter externally for smoother edges.
- Early-outs: matte 0 skips everything; amplitude 0 skips noise.
- Matte adds at most 5 nearest matte taps only when use_mask is on.
- Octaves above 8 behave as 8; default octaves 1 is cheap, high octaves are heavier (2 fbm2 calls).
- Crop, Mocha, motion blur, OCIO, widgets not implemented.
