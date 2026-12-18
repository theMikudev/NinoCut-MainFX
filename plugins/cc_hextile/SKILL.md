---
name: mainfx-cc-hextile
description: mainfx-cc-hextile usage notes for the NinoCut MainFX suite.
---

# CC HexTile

Use `com.themikudev.mainfx.cc_hextile` to tile a layer into a honeycomb of hexagons. `render`: Tile, Fold Aligned or Fold Seamlessly; `radius` 0.02..1.0 normalized to min(W,H) (default 0.25, larger = bigger tiles showing more source); `center` normalized vec2 (default [0.5,0.5]); `lock_center_tile` true keeps the pattern centered on the layer and ignores Center; `rotate` degrees (-360..360); `smearing` 0..100% offsets each tile toward its own source region so tiles differ. Presets: tile_small, tile_default, tile_large, rotated, smeared, fold_aligned, fold_seamless, off_center, locked_center.
