---
name: mainfx-cc-griddler
description: mainfx-cc-griddler usage notes for the NinoCut MainFX suite.
---

# CC Griddler

Use `com.themikudev.mainfx.cc_griddler` to cut a layer into square tiles and scale/rotate each tile in place. `tile_size` in pixels (2..2048, grid anchored top-left), `horizontal_scale`/`vertical_scale` -400..400% (100 = full cut tile, 50 = shrunk in tile center, -100 = mirrored), `rotation` degrees clockwise per tile, `cut_tiles` on (default) leaves transparent gaps when rotated/scaled down and clips tiles to their cell; off fills cells with magnified/rotated content. Bilinear sampling, transparent outside layer. Presets: identity, spin_15, spin_45, shrink_70, flip_horizontal, mirror_both_rotated, uncut_spin_20, uncut_zoom.
