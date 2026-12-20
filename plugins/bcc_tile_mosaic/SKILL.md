---
name: mainfx-bcc-tile-mosaic
description: mainfx-bcc-tile-mosaic usage notes for the NinoCut MainFX suite.
---

# BCC Tile Mosaic

Use `com.themikudev.mainfx.bcc_tile_mosaic` to rebuild the image from cut ceramic or glass tiles with grout, optional beveled emboss and surface grit (Continuum BCC Tile Mosaic, BCC Art Looks).

## Key parameters
- `seed` 0..9999 (default 1); `shape` 0..100 (default 30; 0 = square grid, higher = jagged seams); `lock_to_scale_x` bool (default false).
- `tile_size_x` / `tile_size_y` 4..512 px (default 64); `tile_gap_width` 0..64 px (default 4); `tile_gap_color` (default #808080).
- Emboss Group: `direction` 0..360 deg (default 225 = upper-left in y-down space), `relief` 0..100 (default 30), `contrast` 0..100 (default 50), `emboss_on` bool (default true).
- Noise Group: `noise_amount` 0..100 (default 8), `noise_size` 0.5..64 px (default 2), `mix_with_original` 0..100 (default 0).
- Output rgba8, source dimensions, source alpha preserved.

## Presets
`ceramic_grid`, `glass_tiles`, `ragged_stone`, `mosaic_small`, `wide_bricks`, `flat_groutless`, `locked_squares`.

## Notes
- Single pass, one nearest source tap per pixel at the tile centre; Shape > 0 adds 4 value-noise calls for ragged seams, Noise Amount > 0 adds 1 for grit (both early-out at 0). No loops or buffers.
- Clean-room approximations: seam-noise warp, grout smoothstep half-width 0.75 px, bevel width 14% of min tile size and emboss gain formulas are documented in README.md. Omitted shared controls: GPU Rendering, PixelChooser/Mocha, Compare Mode.
