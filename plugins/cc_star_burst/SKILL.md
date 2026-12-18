---
name: mainfx-cc-star-burst
description: mainfx-cc-star-burst usage notes for the NinoCut MainFX suite.
---

# CC Star Burst

Use `com.themikudev.mainfx.cc_star_burst` to break the source layer into a grid of stars and animate them flying through space toward (or away from) the viewer. Clean-room remake of the After Effects / CycoreFX CC Star Burst effect. No extra inputs required.

## Key controls

- `grid_spacing` 4..200 px: packing density and star size base; `size` 5..100 % of half a cell.
- `shading` -100..100: positive darkens star rims (3D depth), negative brightens rims.
- `scatter` -90..300 %: radial scatter around the layer center; positive pushes stars outward in all directions, negative inward, 0 = original assigned grid positions.
- `speed` -500..500: automatic fly-through speed toward viewer (negative backwards).
- `phase` 0..100 %: shifts the depth cycle to align the effect with the original layer.
- `blend_with_original` 0..100 %: 100 = source only, 50 = even blend, 0 = star field only.

## Presets and ranges

- `warp_field` (default look), `classic_tunnel` (unscattered, grid-aligned), `hyperspace` (dense, fast, strong scatter), `soft_edges` (negative shading bright rims), `blend_overlay` (50% original blend), `slow_drift` (backwards inward drift).
- Typical ranges: `grid_spacing` 12..40 px for 64-128 px frames, 16..48 px for HD; `size` 20..60%; `shading` 15..60 for depth or -20..-60 for glow rims.
- Animate `phase` or `speed` for custom timing; `blend_with_original` for fades into the original layer; `scatter` for an expanding/contracting burst.
