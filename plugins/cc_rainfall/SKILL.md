---
name: mainfx-cc-rainfall
description: mainfx-cc-rainfall usage notes for the NinoCut MainFX suite.
---

Use `com.themikudev.mainfx.cc_rainfall` to add deterministic falling rain with background refraction/reflection.

## Recommended settings

- Rain: `drops` (1..2000), `size` (px), `scene_depth` (px) controls depth parallax; `speed` (%), `wind`, `variation` (%) and `spread` (%) shape the motion.
- Look: `color`, `opacity` (%), `influence` (%) blends Color with the refracted source; `spread_width`/`spread_height` limit sample offsets; `appearance` chooses Refracting (transparent centre, rim) or Soft Solid.
- Compositing: `composite_with_original` off renders drops only over transparency; on composites with source using `transfer_mode` Composite or Lighten. `embed_depth` only applies when compositing (0% in front, 100% behind opaque footage).
- Extras: `offset` pans the volume, `ground_level` sets a virtual ground cutoff, `random_seed` varies the layout (non-animatable).
- Presets: gentle_rain, refracting_storm, soft_solid_closeup, lighten_blend, isolated_drops, embedded_behind_ground. Animate drops/size/speed/wind/opacity/influence with keyframes; motion starts at frame 0. Output is premultiplied RGBA8 at the same dimensions.