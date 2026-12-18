---
name: mainfx-cc-repetile
description: mainfx-cc-repetile usage notes for the NinoCut MainFX suite.
---

# CC RepeTile

Use `com.themikudev.mainfx.cc_repetile` to tile the source layer. `expand_right/left/down/up` (pixels, default 0) grow the tiled canvas; NinoCut uniformly fits that expanded canvas centered into the fixed frame (pixels outside are transparent) and 0 expansion is identity. `tiling` (default Repeat) supports all 16 documented modes: Repeat, Checker Flip H/V, Unfold, Checker 180, Checker Flip 45, Checker 90 CW/CCW, Rosette, Random, None, Turn CW/CCW, Twist, Slide, Brick. `blend_borders` (pixels, default 0) cross-fades tile edges toward half-tile-offset content; disabled for Unfold, None and Slide. Presets: identity, repeat_3x3, checker_flip_h/v, unfold, checker_180, checker_flip_45, checker_90_cw/ccw, rosette, random, none, turn_cw/ccw, twist, slide, brick, blend_borders, expand_right_only.
