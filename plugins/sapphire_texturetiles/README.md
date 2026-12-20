# TextureTiles

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_texturetiles` (catalog `fx-sapphire-texturetiles`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id S_TextureTiles, Render menu). Built only from the public Boris FX documentation summary, documented inputs and the documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Draws a repeated pattern of tiles on a hexagonal lattice. Angle, Rel Width, Rel Wid Pre Rot and Shift place the lattice; Morph Shapes + Morph Speed * time + Morph Grad Add + Morph Radial blend each tile continuously between hexagon, triangle, diamond and star shapes; Size plus Size Grad Add / Size Radial scale each tile within its cell; Edge Softness with relative Softness Red/Green/Blue feathers edges per channel (0 gives a hard edge); Color0/Color1, Brightness1, Offset0 and Invert map coverage to colour. The result combines with the Background (Texture Only/Mult/Add/Screen/Difference/Overlay) and optional mask; same-size premultiplied RGBA8 output.

### Algorithm (clean-room)

- **Coordinates and placement**: frame-centred coordinates normalised by the smaller frame dimension. Shift moves the pattern and sets the rotation/gradient center. Rel Wid Pre Rot divides x before rotation; Angle rotates the point around the Shift center; Rel Width divides x after rotation. Frequency scales the pattern into hexagonal lattice cells; effective frequency is clamped to `0.35 * minDim` so cells stay >= ~3 px.
- **Lattice**: nearest cell found by cube rounding of axial hex coordinates (flat-top hex lattice, cell spacing 1, apothem sqrt(3)/2); local coordinates are normalised by the apothem so a hexagon at Size 1 exactly fills its Voronoi cell.
- **Morph shapes**: polar boundary functions R(theta): hexagon `1 / cos(mod(theta, 60deg) - 30deg)`, triangle `0.55 / cos(mod(theta, 120deg) - 60deg)`, diamond `0.80 / (|cos| + |sin|)`, 5-point star `0.42 + 0.66 * |cos(2.5 theta)|^1.2`. Morph phase `fract(Morph Shapes + Morph Speed * time + Morph Grad Add * grad + Morph Radial * dist * 0.5) * 4` smoothly interpolates hexagon -> triangle -> diamond -> star -> hexagon (1 unit of Morph Shapes = one full 4-shape cycle; Morph Speed 1 = one cycle per second).
- **Size**: `Size + Size Grad Add * grad - Size Radial * dist * 0.5`, clamped 0..2, scales R(theta). A tile covers pixels where `rho - size * R(theta) < 0`; Size 0 gives all Color0, Size 1 fills the hex cell at Morph 0.
- **Edges**: per-channel half-width `Edge Softness * Softness_c * 0.5`; coverage is `1 - smoothstep(-w, w, edgeDistance)`. Softness_c = 0 produces a hard step edge (no anti-aliasing) in that channel, which reproduces the colour fringing of the documented defaults (R/G/B = 0/1/2). Set all three to 1 for neutral edges.
- **Colour / composite**: Invert flips coverage per channel; `mix(clamp(Color0 + Offset0), clamp(Color1 * Brightness1), coverage)` gives straight texture RGB. Combine with Background (optional `background` input, else source) via Texture Only / Mult / Add / Screen / Difference / Overlay; Input Opacity / Output Opacity; optional mask (Luma/Alpha, 5-tap separable Gaussian Blur Mask, Invert Mask) blends with the Source clip.

## Controls

32 parameters (all animatable except enum/bool toggles and Show Frequency), optional inputs `background` (role background) and `mask` (role matte), output `rgba8` same dimensions. Parameter values outside the listed bounds are clamped internally as documented.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `size` | Size | float | 0.5 | 0..2 | Tiles | Size of each tile within its cell: 0 gives all Color0, 1 fills the cell (all Color1 for hexagons at Size 1). Default 0.5; clean-room cap 2. |
| `frequency` | Frequency | float | 5 | 0.01..100 | Tiles | Spatial frequency of the tile pattern (cells per smaller frame dimension); increase for many smaller tiles. Default 5. Internally clamped to keep cells >= ~3 px. |
| `angle` | Angle | float | 0 | -3600..3600 | Transform | Rotates the whole pattern around the Shift center point, in degrees. Default 0. |
| `rel_width` | Rel Width | float | 1 | 0.2..100 | Transform | Squashes or stretches the pattern horizontally after rotation. Default 1, range 0.2 or greater. |
| `rel_wid_pre_rot` | Rel Wid Pre Rot | float | 1 | 0.1..100 | Transform | Squashes or stretches the pattern before rotating by Angle, so the squashed pattern rotates around the center; identical to Rel Width when Angle is 0. Default 1, range 0.1 or greater. |
| `shift` | Shift | vec2 | [0, 0] | — | Transform | Shifts the whole pattern in frame units (1 = smaller frame dimension) and sets the center point for rotation, Morph Radial and Size Radial. Default [0, 0]. |
| `morph_shapes` | Morph Shapes | float | 0 | -64..64 | Morph | Shape morph phase: cycles smoothly through hexagons (0) -> triangles (1) -> diamonds (2) -> stars (3) -> hexagons (4). Default 0. |
| `morph_speed` | Morph Speed | float | 0.5 | -64..64 | Morph | Automatic shape morph speed; 1 means one complete 4-shape morph cycle per second. Default 0.5. |
| `morph_grad_add` | Morph Grad Add | float | 0 | -64..64 | Morph | Morph phase offset varying linearly across the image along Morph Grad Angle (left side one shape, right side another). Default 0. |
| `morph_grad_angle` | Morph Grad Angle | float | 0 | -3600..3600 | Morph | Angle of the morph gradient in degrees; no effect when Morph Grad Add is zero. Default 0. |
| `morph_radial` | Morph Radial | float | 0 | -64..64 | Morph | Morph phase offset growing with distance from the Shift center (hexagons in the center morphing outward). Default 0. |
| `size_grad_add` | Size Grad Add | float | 0 | -10..10 | Size Modulation | Changes tile size linearly across the image along Size Grad Angle. Default 0, range -10..10. |
| `size_grad_angle` | Size Grad Angle | float | 0 | -3600..3600 | Size Modulation | Angle of the size gradient in degrees; no effect when Size Grad Add is zero. Default 0. |
| `size_radial` | Size Radial | float | 0 | -64..64 | Size Modulation | Changes tile size with distance from the Shift center; increase to make shapes smaller around the edges. Default 0. |
| `edge_softness` | Edge Softness | float | 0.17 | 0..4 | Edges | Softens tile edges (half-width in tile-radius units); 0 gives hard edges. Default 0.17. |
| `softness_red` | Softness Red | float | 0 | 0..8 | Edges | Relative edge softness of the red channel (multiplied by Edge Softness); 0 gives a hard red edge, set R/G/B to 1 to remove colour fringing. Documented default 0. |
| `softness_green` | Softness Green | float | 1 | 0..8 | Edges | Relative edge softness of the green channel; set all Softness R/G/B to 1 for neutral edges. Default 1. |
| `softness_blue` | Softness Blue | float | 2 | 0..8 | Edges | Relative edge softness of the blue channel; set all Softness R/G/B to 1 for neutral edges. Default 2. |
| `invert` | Invert | bool | off | — | Colour | Inverts the whole pattern, swapping the dark and bright areas. Default off. |
| `brightness1` | Brightness1 | float | 1 | 0..8 | Colour | Scales the brightness of Color1; increase for more contrast. Default 1. |
| `color1` | Color1 | color | [1, 1, 1] | — | Colour | Colour of the brighter tile areas (inside the shapes at coverage 1). Documented default rgb [1, 1, 1]. |
| `color0` | Color0 | color | [0, 0, 0] | — | Colour | Colour of the darker areas (outside the shapes at coverage 0). Documented default rgb [0, 0, 0]. |
| `offset0` | Offset0 | float | 0 | -4..4 | Colour | Adds this value to Color0 (all channels); decrease to a negative value for more contrast. Default 0. |
| `bg_brightness` | Bg Brightness | float | 1 | 0..8 | Composite | Scales the background brightness before combining with the texture. Default 1. |
| `combine` | Combine | enum | Texture Only | Texture Only / Mult / Add / Screen / Difference / Overlay | Composite | How the texture is combined with the Background (optional background input, else the source): Texture Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Texture Only. |
| `input_opacity` | Input Opacity | enum | Normal | All Opaque / Normal / As Premult | Alpha | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| `output_opacity` | Output Opacity | enum | Copy From Input | All Opaque / Copy From Input | Alpha | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| `use_mask` | Use Mask Input (NinoCut) | bool | off | — | Mask | NinoCut integration toggle: blend the result with the source through the optional mask image input (white = texture result, black = source). Default off (Sapphire Mask: None). Active only when the mask input is supplied. |
| `mask_use` | Mask Use | enum | Luma | Luma / Alpha | Mask | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| `blur_mask` | Blur Mask | float | 0.05 | 0..100 | Mask | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. |
| `invert_mask` | Invert Mask | bool | off | — | Mask | When on, inverts the matte so the effect applies where the mask is black instead of white. Default off. |
| `show_frequency` | Show Frequency | bool | on | — | UI | UI-only on-screen frequency widget toggle from the host AE/Premiere plug-in; kept for manifest parity and has no effect on rendered pixels. Default on. |

## Presets

7 presets: classic_tiles (documented defaults), honeycomb_gold, tribal_triangles, star_mosaic, diamond_mono, morph_radial_warm, invert_squeezed_stars.

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `classic_tiles` | Documented Sapphire defaults: soft hexagonal tiles (Size 0.5, Frequency 5, Edge Softness 0.17 with red/green/blue relative softness 0/1/2 giving colour fringing) on black at time 0. | all documented defaults |
| `honeycomb_gold` | Nearly touching golden hexagons with neutral single-width soft edges. | `size` = 0.9, `frequency` = 6, `edge_softness` = 0.06, `softness_red` = 1, `softness_green` = 1, `softness_blue` = 1, `color0` = [0.08,0.05,0.01], `color1` = [1,0.8,0.35], `brightness1` = 1.1 |
| `tribal_triangles` | Cyan triangles on dark navy with crisp neutral edges. | `morph_shapes` = 1, `size` = 0.86, `frequency` = 6.5, `edge_softness` = 0.05, `softness_red` = 1, `softness_green` = 1, `softness_blue` = 1, `color0` = [0.02,0.03,0.05], `color1` = [0.3,0.9,1] |
| `star_mosaic` | Pink-violet stars on deep purple, rotated 12 degrees with slightly tinted edge softness. | `morph_shapes` = 3, `size` = 0.8, `frequency` = 4.5, `angle` = 12, `edge_softness` = 0.08, `softness_red` = 1, `softness_green` = 1.2, `softness_blue` = 1.6, `color0` = [0.07,0,0.1], `color1` = [1,0.45,0.8] |
| `diamond_mono` | Monochrome off-white diamonds on black at higher frequency. | `morph_shapes` = 2, `size` = 0.75, `frequency` = 7, `edge_softness` = 0.1, `softness_red` = 1, `softness_green` = 1, `softness_blue` = 1, `color0` = [0,0,0], `color1` = [0.95,0.95,0.9] |
| `morph_radial_warm` | Warm amber tiles morphing radially outward from the center, screened over the source/background. | `size` = 0.78, `frequency` = 5.5, `edge_softness` = 0.12, `softness_red` = 1, `softness_green` = 1, `softness_blue` = 1.2, `morph_radial` = 0.6, `color0` = [0.1,0.02,0], `color1` = [1,0.62,0.22], `combine` = "Screen" |
| `invert_squeezed_stars` | Inverted light-on-dark stars stretched 1.6x horizontally and rotated 25 degrees with a morph gradient. | `size` = 0.8, `frequency` = 4, `angle` = 25, `rel_width` = 1.6, `morph_shapes` = 3, `morph_grad_add` = 0.5, `edge_softness` = 0.1, `softness_red` = 1, `softness_green` = 1, `softness_blue` = 1, `invert` = true, `color0` = [0.02,0.02,0.05], `color1` = [0.95,0.95,1] |

## Cost, fuel and approximations

- **Cost / fuel:** 3 mask passes plus the final shader (4 units), fully closed-form: no loops in the shader and no source resampling. Only the optional mask passes sample (1 + 5 + 5 scalar taps when enabled). Per-pixel cost is constant, so default and presets stay well inside the NinoCut 1.8.0 fuel budget (200M + 1024 fuel/pixel, cap 2B) at any frame size.
- **Approximations and clean-room caps:**
  - The exact tile distance fields, morph interpolation and edge filter of the original plug-in are not published. Clean-room choices: hexagonal lattice, polar shape radii, linear 4-shape morph phases, and smoothstep edge coverage with per-channel half-widths.
  - Non-hexagon shapes occupy less than their hex cell, so gaps appear between triangles/diamonds/stars.
  - Show Frequency is a GUI-only widget toggle in the host plug-in; it is kept as a manifest parameter for parity and has no effect on pixels.
  - Ranges documented as 'any' are capped (Angle +-3600 deg, Morph +-64, Size Radial +-64, Size Grad Add -10..10) and Size is capped at 2.
- **Neutral early-outs:** optional inputs are only sampled when present; the mask chain does no sampling when `use_mask` is off; the background layer falls back to the implicit source pixel when no `background` input is supplied; `Texture Only` / `Noise Only` ignores the background in the combined result. With the documented defaults the plug-in is deterministic for a given frame, frame size and parameter set (no ambient randomness).
- **Alpha / colour:** straight RGB is computed internally, Output Opacity decides alpha (Copy From Input copies source alpha), and the RGBA8 result is written premultiplied (RGB * alpha). No colour-space conversion is applied inside the effect.
- **Verification:** validated with the NinoCut SDK 1.8.0 builder (`Build.exe --check` and build) in this repository. CLI renders are validated separately by the suite harness; fuel figures above are analytic cost bounds, not measured timings.
