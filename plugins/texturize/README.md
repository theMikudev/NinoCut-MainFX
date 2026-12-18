# Texturize

NinoCut MainFX effect `com.themikudev.mainfx.texturize` (After Effects 27.0.1 Stylize, native Texturize, catalog `fx-native-texturize`).

Texturize gives a layer the appearance of having the texture of another layer — for example, an image of a tree can appear to have the texture of bricks. The texture layer input (`--effect-input texture=<image>`) supplies both pigment and relief height; Light Direction sets the angle at which light hits the texture, Texture Contrast sets the magnitude of the result, Texture Placement selects Tile, Center or Stretch, and the NinoCut Texture control blends the textured result with the original source. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Input

- `texture` (role `image`, required): the Texture Layer, supplied with `--effect-input texture=<image>`. RGB channels (unpremultiplied by the texture's alpha) provide the pigment and the emboss height. Because NinoCut cannot read an extra input's pixel dimensions, author the texture at the layer dimensions when using Center Texture or Stretch Texture To Fit; Tile Texture uses the input's own repeat period.

## Formula (explicit NinoCut definition)

Adobe documents Texture Layer, Light Direction, Texture Contrast and Texture Placement (Tile Texture, Center Texture, Stretch Texture To Fit; Best quality positions/scales with subpixel precision) but not numeric defaults, ranges or the shading algorithm. NinoCut uses this closed-form single-pass model (pixel centers at integer coordinates, y down, bilinear texture taps):

1. **Placement and coordinates:** output pixel `(x, y)` maps to texture coordinates `(u, v)`:
   - **Tile Texture:** `(u, v) = (x, y)` sampled with repeat wrapping (wrap = 1), so the texture repeats across the layer with its own native pixel period regardless of layer size.
   - **Center Texture / Stretch Texture To Fit:** `(u, v) = (x, y)` sampled with clamped edges (wrap = 0), i.e. the texture is displayed 1:1 in layer pixel space (Center anchors the texture center on the layer center; Stretch maps the layer extent onto the texture extent). For textures authored at the layer dimensions both are identical; with other sizes the sampled region is the top-left area and edges clamp (documented NinoCut limitation — input dimensions are not available to the shader).
2. **Taps:** three bilinear texture samples per pixel: center `C` at `(u, v)`, toward-light tap `T` at `(u + ox, v + oy)`, and away-from-light tap `A` at `(u - ox, v - oy)`, where `angle = radians(clamp(Light Direction, -360, 360))`, `ox = cos(angle)`, `oy = sin(angle)` (1 px step; 0 degrees = light from the right, +90 = from below because y points down, -90 = from above, -135 = upper-left). Each tap is converted to straight (unpremultiplied) RGB: `rgb / alpha` clamped to 0..1 (0 when alpha <= 0.001).
3. **Relief (Texture Contrast):** with `c = clamp(Texture Contrast, 0, 500) / 100`, per channel:
   - `emboss = clamp(0.5 + 1.5 * c * (A - T), 0, 1)`. When the texture gets darker toward the light (height increases away from the light), the slope faces the light and `emboss > 0.5` (lit); `emboss = 0.5` at flat areas or Contrast 0.
   - Textured factor `F = clamp(C * (0.5 + emboss), 0, 1.5)`. A flat 100% white texture gives `F = 1` (no change); flat black gives 0; flat 50% gray gives 0.5. Higher Contrast deepens lit/shadowed edges.
4. **Source blending (NinoCut extension):** `k = clamp(Texture, 0, 100) / 100`. With straight source color `S` and source alpha `A_src`:
   - `outRGB = clamp(S * mix(1, F, k), 0, 1) * A_src` (texture pigment and relief multiply the source color; k = 0 leaves the source untouched, k = 1 applies the full texture).
   - `outA = A_src` (alpha is always preserved).

## Defaults and NinoCut choices

Adobe does not publish numeric defaults, ranges or the relief formula. NinoCut defaults: Light Direction -135 degrees, Texture Contrast 100%, Texture Placement Stretch Texture To Fit, Texture 100% (source blending). Ranges: Light Direction -360..360 degrees, Texture Contrast 0..500%, Texture 0..100%. The **Texture** parameter (source blending amount) is a NinoCut extension not present in the After Effects effect.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| light_direction | float | -135 | -360..360 (degrees) | Angle of the light hitting the texture relief in degrees (0 = light from the right, +90 = from below, -90 = from above, -135 = from the upper-left). Neighbor taps are taken along (cos, sin) of this angle. |
| texture_contrast | float | 100 | 0..500 (percent) | Magnitude of the relief result: scales the directional luminance gradient in emboss = clamp(0.5 + 1.5 * Contrast/100 * (away - toward), 0, 1). 0 removes relief shading (flat texture tint remains); higher values give stronger emboss. |
| texture_placement | enum | "Stretch Texture To Fit" | Tile Texture, Center Texture, Stretch Texture To Fit | How the texture layer is applied. Tile Texture repeats the texture with its native pixel period (repeat wrapping). Center Texture and Stretch Texture To Fit display the texture 1:1 across the layer with clamped edges (NinoCut cannot read input dimensions, so pre-size the texture to the layer). |
| texture_amount | float | 100 | 0..100 (percent) | NinoCut source-blending amount: 0 returns the unmodified source, 100 applies the full relief-textured factor, intermediate values mix the source color and the textured source linearly. |

## Presets

- **default**: Stretch placement, upper-left light (-135 degrees), 100% contrast and full 100% Texture blending.
- **tile_bricks**: Tile placement repeats the texture with its native pixel period; stronger 150% contrast from the upper-left.
- **centered**: Center placement (1:1, texture assumed pre-sized to the layer) with 120% contrast.
- **crisp_emboss**: Light straight from above (-90 degrees) with strong 250% contrast for a crisp emboss.
- **side_light_right**: Light from the right (0 degrees) with 180% contrast: horizontal relief.
- **side_light_left**: Light from the left (180 degrees) with 180% contrast: opposite horizontal relief.
- **subtle_blend**: Tile placement with only 45% Texture blending for a light overlay on the source.
- **flat_texture**: Texture Contrast 0: relief shading off, only the flat texture color multiplies the source.
- **dramatic_tile**: Tiled texture with 300% contrast and light from the upper-right (-45 degrees).
- **from_below**: Light from below (+90 degrees), 150% contrast and 85% Texture blending.

## Limits and edge cases

- **Placement without input dimensions:** NinoCut's DSL cannot query an extra input's width/height. Tile Texture is fully dimension-independent (the host wraps at the input's own period). Center Texture and Stretch Texture To Fit sample 1:1 in layer pixel coordinates and therefore assume the texture image is authored at (or pre-scaled to) the layer's pixel dimensions; they coincide for such textures.
- **Texture alpha:** each tap is unpremultiplied by its alpha; fully transparent texels contribute zero (black pigment, flat relief). Tile wrapping applies to alpha as well, so make tiling textures seamless in alpha if they contain transparency.
- **1 px neighbor taps:** relief uses a fixed 1 px step along Light Direction with bilinear filtering; very high Texture Contrast can hard-clip emboss to 0 or 1 (posterized relief edges).
- **Multiply compositing:** the textured factor multiplies the source color, so texture cannot brighten beyond 1.5x the source (clamped at 1) and black source pixels stay black.
- **Fuel:** 3 bilinear texture taps (3 channels + alpha each = 12 bilinear reads) and closed-form arithmetic per pixel; fixed cost, no loops.
