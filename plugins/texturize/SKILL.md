---
name: mainfx-texturize
description: mainfx-texturize usage notes for the NinoCut MainFX suite.
---

# Texturize

Use `com.themikudev.mainfx.texturize` to make a layer appear to have the texture of another layer. Pass the texture image with `--effect-input texture=<image>` (required, role image; author it at layer size for Center/Stretch; Tile repeats at the texture's own period). Key params: `light_direction` -360..360 degrees (-135 default = upper-left, 0 = right, 90 = below), `texture_contrast` 0..500% (scales relief emboss from neighbor taps along the light), `texture_placement` Tile Texture, Center Texture or Stretch Texture To Fit (Center and Stretch are 1:1 in layer pixel space because NinoCut cannot read input dimensions), `texture_amount` 0..100% (NinoCut blend with the original source; 0 = original, 100 = full texture). The texture multiplies the source color via pigment * (0.5 + emboss) and source alpha is preserved. Presets: default, tile_bricks, centered, crisp_emboss, side_light_right, side_light_left, subtle_blend, flat_texture, dramatic_tile, from_below.
