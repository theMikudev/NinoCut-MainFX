---
name: mainfx-sapphire-infinitezoom
description: mainfx-sapphire-infinitezoom usage notes for the NinoCut MainFX suite.
---

# InfiniteZoom

Use `com.themikudev.mainfx.sapphire_infinitezoom` for endlessly repeating zoomed copies of an image (Droste / Escher style), clean-room Sapphire 2027 InfiniteZoom. Output premultiplied RGBA8, same dimensions.

- Core: `transparent_area` Outside|Inside (default Outside; Inside for picture frames with transparent center), `shrink_per_level` (0.001..0.9, default 0.5), `zoom` (default 1, capped 64; animate linearly), `zoom_center` (vec2 offset from frame center in frame-width units, default [0,0]).
- Shape: `twist` (default 0, 30 deg/level in No Spiral), `spiral_strands` No Spiral | 1 Clockwise | 1 Counterclockwise (default) | 2 Clockwise | 2 Counterclockwise. Spiral modes use a log-polar fold inside the inscribed circle (approximation).
- Overall: `rotate` (clockwise deg), `shift` (frame-width units), `wrap` No|Tile|Reflect (default No), `opacity` All Opaque|Normal|As Premult.
- Optional Mask/Matte: pass `--effect-input matte=<image>`; ignored when absent. `matte_use` Luma|Alpha, `invert_matte`. The matte defines transparent source area and is sampled at the source coordinate of each candidate copy.
- Presets: default_zoom, frame_inside, spiral_twirl, clockwise_tunnel, tile_zoom, nested_frames.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_infinitezoom --effect-preset spiral_twirl` or `--effect-params '{"transparent_area":"Inside","spiral_strands":"No Spiral","zoom":1.3,"twist":0.4}'`.
- Limits: one nearest source sample for typical pixels; transparent fallback is capped at 8 tries (Outside/Spiral) or 12 tries (Inside); copies deeper than 20 levels near the zoom center are approximated by the cap. First copy with content wins (no blending). Works best with alpha or matte transparency.
