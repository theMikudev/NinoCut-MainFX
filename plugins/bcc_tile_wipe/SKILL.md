---
name: mainfx-bcc-tile-wipe
description: mainfx-bcc-tile-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Tile Wipe

Use `com.themikudev.mainfx.bcc_tile_wipe` for a clean-room BCC Tile Wipe transition: staggered tiles rotate and shrink around their centers to reveal the incoming clip, then incoming tiles spin back into place. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass all work).
- Tile Grid: `tile_columns` 1..24 (default 6), `tile_rows` 1..24 (default 4), `tile_order` Random | Left to Right | Top to Bottom | Diagonal | Center Out (default Random), `stagger` 0..100% (default 50; spreads tile starts over up to 85% of the timeline), `random_seed` 0..9999 (default 1).
- Tile Motion: `rotation` 0..360 deg (default 180; outgoing rotates out, incoming rotates in from the opposite side), `scale` 0..100% (default 30; tile shrink at the handoff).
- Drop Shadow Group: `drop_shadow_on` (default true), `shadow_color` (#000000), `shadow_strength` 0..100% (55), `shadow_direction` -180..180 deg (135), `shadow_distance` 0..100 px (16), `shadow_softness` 0..100 px (10; bounded 5-tap mask average).
- Animation Tuning: `ease_in`, `ease_out` 0..100% (default 20 each).

## Presets
`quarter_twist`, `half_random`, `row_wave`, `diagonal_shadow`, `center_burst`, `full`.

## Notes
- Single shader, no passes; nearest sampling of card texels; 5-tap shadow only while the card is partial and shadows are enabled. Constant bounded per-pixel fuel, inside the host budget.
- Clean-room approximations: 2D rotation + shrink handoff, two-phase outgoing/incoming cards, hash stagger and tile-order modes are MainFX choices; View Ease Curve and shared host controls omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_tile_wipe --effect-preset row_wave --effect-params '{"completion":50}' --effect-input to=shot2.png`.
