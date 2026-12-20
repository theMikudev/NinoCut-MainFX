---
name: mainfx-sapphire-stretchframeedges
description: mainfx-sapphire-stretchframeedges usage notes for the NinoCut MainFX suite.
---

# StretchFrameEdges

Use `com.themikudev.mainfx.sapphire_stretchframeedges` to squeeze the center of a 4:3 image while stretching its left/right edges outward to fill a 16:9 frame (hides black pillars). Clean-room Sapphire 2027 StretchFrameEdges; premultiplied RGBA8, same dimensions.

- `center_squeeze` (0..2, default 1.33): center squeeze factor; 4/3 = 1.333 fits 4:3 into 16:9; 1 = identity when border and shift are 0.
- `center_width` (0..0.99, default 0.4): fraction of frame width that is uniformly squeezed (un-distorted center zone; 0.5 = middle half).
- `border_width` (0..1, default 0): fraction of frame width left as border on each side (transparent with Wrap No, filled with Tile/Reflect).
- `shift_x` (-1..1, default 0): shifts the picture left/right in frame widths; positive moves image right and reveals the left edge unless Wrap is Tile/Reflect.
- `smooth` (0..1, default 0.5): 0 = linear edge stretch (visible seam slope), 1 = seam hidden by matching center slope (more edge distortion).
- `wrap` No|Tile|Reflect (default No).
- Presets: widescreen_fit, soft_16x9, border_frame, shift_right, tight_center, tile_fill.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_stretchframeedges --effect-preset widescreen_fit` or `--effect-params '{"center_squeeze":1.333,"center_width":0.45,"smooth":0.6,"wrap":"Reflect"}'`.
- Limits: horizontal-only transform, one nearest source sample per pixel, no loops, no matte; Wrap No outside coordinates become transparent black.
