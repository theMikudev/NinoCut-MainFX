---
name: mainfx-motion-tile
description: mainfx-motion-tile usage notes for the NinoCut MainFX suite.
---

# Motion Tile

Use `com.themikudev.mainfx.motion_tile` to repeat the source in a tile grid. `tile_center` is normalized [0.5,0.5]; `tile_width`/`tile_height` set cell size (% of layer, 1..1000); `output_width`/`output_height` define the centered tiled output window (% of layer, outside is transparent; output buffer stays source size); `mirror_edges` flips odd cells; `phase` (-360..360 degrees, 360 = one full tile) shifts the grid vertically, or horizontally when `horizontal_phase_shift` is on. Animate `phase` for scrolling tiles. Presets: mirror_2x2, grid_3x3, phase_half_mirror, horizontal_shift, center_window_half.
