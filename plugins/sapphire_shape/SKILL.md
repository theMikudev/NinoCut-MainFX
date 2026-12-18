---
name: mainfx-sapphire-shape
description: mainfx-sapphire-shape usage notes for the NinoCut MainFX suite.
---

# Shape

Use `com.themikudev.mainfx.sapphire_shape` to draw an antialiased shape (ellipse/circle, polygon, star, flower, swirled starfish) into a frame and combine it with the current layer. It is a clean-room remake of the documented Boris FX Sapphire 2027 Shape (S_Shape) controls.

## Key controls

- Geometry: `center` (normalized offset in frame-width units, [0,0] = frame center), `size` (base radius = size * 0.5 * width), `rel_width` (default 1.4) and `rel_height` (default 1), `points` (3..500), `pointiness`, `roundness` (0..1), `swirl` (-5..5), `rotate` and `rotate_pre_scale` (clockwise degrees).
- Pointiness anchors: 0 = circle (Roundness 1), 1 = regular polygon (Roundness ignored), >1 = star, <0 = rounded outward flower lobes.
- Look: `color1` + `brightness1` fill the shape, `color0` + `offset0` fill the shape-image background (and soft edge matte under Blur), `blur` softens the whole shape (sigma = blur * 0.5 * min(width,height) px).
- Combine: `combine` = Over (default; shape over brightened source), Shape Only (shape image only), Mult, Add, Screen, Difference, Overlay; `bg_brightness` scales the source first; `opacity` = Normal, All Opaque, As Premult.
- Mask: pass `--effect-input matte=mask.png` AND set `use_mask` true (omitted inputs sample as zero). Then `mask_use` (Luma/Alpha), `blur_mask` and `invert_mask` control the matte; white uses the Shape result, black keeps the source clip.

## Presets

- `default_ellipse` (documented defaults, white 1.4x ellipse Over), `five_point_star` (gold star on navy, Shape Only), `flower_lobes` (pink 8-lobe flower), `swirled_starfish` (cyan vortex starfish), `hexagon_screen` (soft warm hexagon Screened), `tilted_blossom` (stretched amber blossom Overlay).

## Tips

- Shape over footage without altering the background outside the shape: use Screen or Add with Color0 black, or Overlay with Color0 #808080 (neutral gray), or Over with color0 = color1 for tint-free soft edges.
- Star: pointiness 2..4, points 5-8, roundness 0.7-1, rotate -90 to stand a point upright; add swirl 0.8-2 for a vortex/starfish.
- Circle/ellipse: pointiness 0, roundness 1 (default); use rel_width/rel_height for ellipses.
- Soft glow shape: screen combine, black color0, blur 0.02-0.06.
- All presets/default fit inside a 64x64 frame at size <= 0.5; keep size <= 1 to stay inside the frame.
- Matte tip: Luma reads matte RGB only; if your matte is white RGB with varying alpha, set mask_use to Alpha. Turn use_mask off when no matte is supplied.
- Output is premultiplied RGBA8, same dimensions as the source.
