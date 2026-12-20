---
name: mainfx-sapphire_wipetiles
description: mainfx-sapphire_wipetiles usage notes for the NinoCut MainFX suite.
---

# WipeTiles

Use `com.themikudev.mainfx.sapphire_wipetiles` for hexagons, triangles, diamonds, or stars two-input transition wipes. Required input: `--effect-input to=<image>` (source = foreground/first clip, `to` = background/revealed second clip). Output is `rgba8`, same dimensions.

## Key parameters

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). `transition_dir` `"Wipe Off to Bg"` (default; source -> `to`) or `"Wipe On from Bg"` (reverse). `auto_trans=true` ramps by `frame/(duration_frames-1)`.
- `tile_shapes` `"Hexagons"` (default), `"Triangles"`, `"Diamonds"`, `"Stars"`; `shapes_dir` `"Grow"` (default) or `"Shrink"`; `angle` default 0, `frequency` default 4 (0.1..64), `rel_width`/`rel_wid_pre_rot` default 1, `shift` vec2 `[0,0]`, `morph_shapes` default 0 degrees (-360..360; 90 degrees per family step Hex->Tri->Diamond->Star->Hex).
- `grad_add` (-10..10, default 0) and `grad_angle` (default 0 = left-to-right) apply `pl = clamp(pe + grad_add*gt*4*pe*(1-pe), 0, 1)`; `edge_softness` 0..1 (default 0) softens pattern edges in frame-width units.
- Border/glow: `border_width` 0..1 (default 0), `border_color` #bf0000, `border_opacity` 1, `border_softness` 0, `border_shift` -1..1, `border_glow` 0..4, `glow_width` 0.1, `width_red` 1 / `width_green` 1.2 / `width_blue` 1.4, `glow_color` #ffffff, `noise_amp` 1, `noise_freq` 16, `noise_speed` 2. `opacity`: `"All Opaque"` | `"Normal"` | `"As Premult"`.
- Full parameter names: progress, transition_dir, auto_trans, tile_shapes, shapes_dir, angle, frequency, rel_width, rel_wid_pre_rot, shift, morph_shapes, edge_softness, grad_add, grad_angle, border_width, border_color, border_opacity, border_softness, border_shift, border_glow, glow_width, width_red, width_green, width_blue, glow_color, noise_amp, noise_freq, noise_speed, opacity.

## Presets

- `start`: 0%: source only (Wipe Off to Bg).
- `hex_grow_half`: Grow hexagons at 50%, frequency 4, angle 0.
- `triangle_grow_half`: Grow triangles on the hex lattice at 50%.
- `diamond_shrink_half`: Shrink source diamonds at 50% to reveal to.
- `star_gradient`: Rotated six-pointed stars with diagonal timing gradient.
- `morphed_hex`: Hexagons morphed halfway toward triangles (Morph Shapes 45).
- `glowing_tiles`: Rotated wide hex tiles with gold border and cyan noisy glow.
- `full`: 100%: to only (Wipe Off to Bg).

## Limits and approximations

- Single-pass direct shader; exact 0/1 early-outs return raw source/`to`, so borders/glow render only for `0 < pe < 1`.
- Clean-room formulas (not Sapphire internals): see README. Tiles use a hex-lattice polar boundary field; Morph Shapes is a continuous four-family cycle rather than literal edge rotation; a completion envelope blends the polar boundary toward the hex-cell envelope over radial progress 0.6..1.0 so non-hex shapes close their cells smoothly before the endpoint early-out. Shift/Border/Glow widths are in frame-width fractions; Frequency is cycles per frame width; out-of-range documented values are capped as listed in the manifest.
- Fuel: no spatial sampling loops; at most 4 nearest samples of `to` per pixel and one `noise3` call only when glow and noise are active.
