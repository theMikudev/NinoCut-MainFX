---
name: mainfx-sapphire-warpmagnify
description: mainfx-sapphire-warpmagnify usage notes for the NinoCut MainFX suite.
---

# WarpMagnify

Use `com.themikudev.mainfx.sapphire_warpmagnify` for a glass-lens magnifier (or minifier) over an elliptical region. Clean-room remake of Boris FX Sapphire 2027 WarpMagnify (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Lens: magnify_amount (default 2, UI -32..64; <1 shrinks, negative flips inside lens); magnify_rel (vec2 per-axis multipliers, default [1,1], clamped 0.01..64); lens_center (vec2 offset from frame center in frame-width units, default [0,0]); lens_radius (default 0.4, in fractions of half min(W,H), so 0.4 -> 0.2*min(W,H) px); lens_edge_width (fraction of inner radius, default 0.5, 0 = hard edge).
- Lens shape: lens_rel_height / lens_rel_width (default 1, clamped 0.1..8); lens_rotate (degrees, positive clockwise); lens_edge_shape (-1..1, default 1: 0 linear, 1 smoothstep, negative t^2 toe).
- Wrap: wrap_x / wrap_y in No / Tile / Reflect (default Reflect/Reflect). filter is a no-op (always nearest single source tap). opacity All Opaque / Normal / As Premult.
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (0.05 default; 5-tap cross), invert_mask. The matte scales warp amplitude.

## Presets

- default_lens (documented defaults), reading_lens, strong_glass, shrink_lens, oval_tilted, horizontal_stretch.

## Approximations and fuel

- Single-shader, one nearest source sample per pixel (filter 0). Inside the lens sample = center + offset / effective magnification; magnification tapers to 1 across the edge band. Filter is a no-op.
- Early-outs: matte 0 leaves pixel untouched; lens_radius 0 or pixel outside outer radius samples identity.
- Optional matte adds at most 5 nearest matte taps only when use_mask is on.
- Show* widget toggles, Crop, Mocha, motion blur, OCIO not implemented. Fuel linear in pixel count, HD-viable.
