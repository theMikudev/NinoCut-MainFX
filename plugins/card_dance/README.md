# Card Dance

NinoCut MainFX effect `com.themikudev.mainfx.card_dance`, a clean-room, deterministic 1:1 remake of the After Effects 27.0.1 Simulation -> Card Dance effect (`fx-native-card-dance`). Implemented from public documentation only (no vendor source code); where the consulted documentation leaves formulas or defaults undocumented, clean-room math and defaults are chosen and listed below.

Card Dance divides the layer into a Rows x Columns grid of 2D cards (each card has no inherent thickness; there is no Z scale) and drives every card's Position X/Y/Z, Rotation X/Y/Z and Scale X/Y from channels of two optional gradient control layers. All cards are then rendered through a perspective camera with 3D lighting, showing the source on the card fronts and an optional Back Layer in segments on the card backs.

## Inputs

| Input | Role | Required | Behavior |
| --- | --- | --- | --- |
| `source` | implicit | yes | Front card imagery (tile of the layer the effect is applied to). Premultiplied RGBA8. |
| `gradient1` | map | no | Gradient Layer 1 displacement/control map. Card-center pixel values are sampled bilinearly: white = +1, 50% gray = 0, black = -1. An absent input (or alpha 0 at the card center) reads as 0 (neutral), so transforms fall back to their Offsets. |
| `gradient2` | map | no | Gradient Layer 2, same mapping as Gradient Layer 1. |
| `back` | image | no | Back Layer imagery shown in segments on the card backs. Sampled at the card's own layer-space texture coordinates. An absent input (or alpha 0 at the sampled pixel) falls back to the source texture. |

Extra inputs cannot be re-sized in NinoCut: supply them at the layer dimensions (e.g. 64x64 for a 64x64 layer). Pass them with `--effect-input gradient1=<png> --effect-input gradient2=<png> --effect-input back=<png>`.

## Behavior and formulas

All geometry is computed per output pixel in layer pixel coordinates (pixel centers at integers 0..width-1 / 0..height-1). World space is centered on the layer: `X` right, `Y` down, `Z` away from the camera (pixels). Output is premultiplied RGBA8, clamped 0..1.

### Grid and card identity

- `rows = clamp(round(rows), 1, 1000)`, `cols = clamp(round(columns), 1, 1000)`; with **Columns Follows Rows** `cols = rows` and Columns is ignored.
- The layer is divided evenly: cell width `cw = width/cols`, cell height `ch = height/rows`. Card `(i, j)` covers `[i*cw - 0.5, (i+1)*cw - 0.5] x [j*ch - 0.5, (j+1)*ch - 0.5]`; its center pixel coordinate is `C = ((i+0.5)*cw - 0.5, (j+0.5)*ch - 0.5)`, half extents `hw = cw/2`, `hh = ch/2`. Cards always tile the full rectangular frame (source alpha does not cut cards).

### Gradient source values

Source enum options: None, Intensity 1, Red 1, Green 1, Blue 1, Intensity 2, Red 2, Green 2, Blue 2. For each candidate card the selected gradient input is sampled bilinearly (clamp wrap) at the card center; channels are unpremultiplied and clamped 0..1. Channel values map to `s = 2*c - 1` (white +1, 50% gray 0, black -1). Intensity is luminance `0.2126*R + 0.7152*G + 0.0722*B` (then mapped to -1..1). None gives 0. Each property value is `v = s * Multiplier + Offset`.

Clean-room units: Position X and Position Z values are fractions of the source width, Position Y values are fractions of the source height (so 0.25 = 25% of width); Rotation values are degrees; Scale values are factors (Offset 1.0 = 100%). Scale is clamped to -8..8 (negative flips the card).

### Card transformation

Each card starts as local geometry `p = (u*hw, v*hh, 0)`, `u,v in [-1,1]`, with affine state linear matrix `L = I` and translation `t = 0`. The three operations selected by **Transformation Order** are applied in sequence (Scale, Rotate, Position in the chosen permutation):

- **Scale**: `L` rows 0 and 1 are multiplied by `sx`, `sy`; `t.x *= sx`, `t.y *= sy`.
- **Rotate**: rotations about X, Y, Z (degrees) are left-multiplied onto `L` and `t` in the axis order selected by **Rotation Order** (XYZ means X applied first, then Y, then Z). Standard right-handed elementary matrices are used.
- **Position**: translation `t += (pos.x*width, pos.y*height, pos.z*width)` (added after any earlier operations have already scaled/rotated prior translation, so order genuinely matters).

After the sequence the card is the parallelogram with origin `O = (C - center) + t` and axes `ax = hw * L_col0`, `ay = hh * L_col1`; front normal `N_front = -normalize(L_col0 x L_col1)` (pointing toward the camera when untransformed). Card centers are `(C.x - (width-1)/2, C.y - (height-1)/2, 0)`.

### Rendering (inverse ray casting, 3x3 candidate cap)

For each output pixel a world ray from the camera through the pixel is intersected with the planes of the 3x3 block of cards surrounding the pixel's home cell `(floor((x+0.5)/cw), floor((y+0.5)/ch))`. Each candidate hit must have positive ray distance, lie inside `|u| <= 1, |v| <= 1`, and the nearest valid hit wins. **Cap/approximation:** cards moved by position controls more than roughly one cell away from their home cell are not tested for that pixel; keep position offsets small (<= ~1 cell) for exact coverage.

For the winning hit, texture coordinates are `T = C + (u*hw, v*hh)`. If `dot(N_front, ray_dir) < 0` the front is visible and `source` is sampled bilinearly at `T`; otherwise the back is visible, `back` is sampled at `T` (falling back to `source` when its alpha <= 0.001), and the shading normal is flipped (`-N_front`). Pixels with no hit output transparent black `(0,0,0,0)`. Output alpha is the sampled texture alpha; RGB is premultiplied.

### Camera

- **Effect's Camera Position** (default): world-to-camera rotation `M` is built from Camera X/Y/Z Rotation (degrees) in the axis order of **Transform Order**. Position vector in camera axes is `(camX, camY, -Z Position)`. With "... Rotate First" the camera center is `C = M^T * (camX, camY, -Z Position)` (translation is expressed in rotated camera axes); with "... Position First" `C = (camX, camY, -Z Position)` in world axes. Effective focal length `F_eff = 1,000,000 / max(camera_focal_length, 1)` pixels, so default focal 1000 yields 1:1 at Z=1000 and smaller focal values zoom in (documented AE behavior). Defaults: rotations 0, positions 0/0/1000, focal 1000, order "XYZ Rotate First".
- **Default Composition Camera**: fixed neutral camera at world `(0,0,-1000)`, identity rotation, effective focal 1000. Lights still use the Lighting controls; no composition lights exist in NinoCut, so First Comp Light uses Point Source controls in every mode.
- **Effect's Corner Pins**: the four normalized vec2 pins (default 0,0 / 1,0 / 0,1 / 1,1) define output pixel positions `(pin.x*(width-1), pin.y*(height-1))`. A square-to-quad homography maps normalized layer coordinates to centered image coordinates. A clean-room homography decomposition recovers `M` and camera center `C = -M^T t` with principal point at image center:
  - **Auto Focal Length** on: focal is solved from the orthogonality/equal-norm constraints of `K^-1 H` (`K = diag(F,F,1)`), `F^2 = -(h1x h2x + h1y h2y)/(h1z h2z)` and `F^2 = ((h2x^2+h2y^2)-(h1x^2+h1y^2))/(h1z^2-h2z^2)`; valid estimates are averaged; if neither is valid (e.g. affine pins), the Focal Length parameter is used.
  - **Auto Focal Length** off: Focal Length (default 1000 px) is used. Rows of `M` are orthonormalized (Gram-Schmidt), so a mismatched focal produces a sheared/unusual camera as documented.
  - **Fallback:** if the pins are degenerate (zero-area quad or invalid decomposition) the neutral default camera is used (clean-room approximation of AE's outline fallback).
- The camera ray direction in camera space is `((x-cx0)/F_eff, (y-cy0)/F_eff, 1)` with `cx0=(width-1)/2`, `cy0=(height-1)/2`; world direction is `M^T` times this vector, normalized.

### Lighting and material

Light world position is `((light_position.x-0.5)*width, (light_position.y-0.5)*height, -light_depth)`; positive Light Depth is in front of the layer toward the camera and negative depth moves the light behind the layer. Default light position `[0.5,0.5]`, depth 500.

- **Distant Source**: unit vector from the layer center to the light position is used at every surface point (parallel rays).
- **Point Source** and **First Comp Light** (clean-room fallback): `L = normalize(light_world - P_hit)`.
- `V = normalize(C - P_hit)`, `H = normalize(L + V)`, `ndl = max(dot(N, L), 0)`, `ndh = max(dot(N, H), 0)`, `exp = 2 + 126*(highlight_sharpness/100)^2`, `spec = specular_reflection * ndh^exp`.
- `lit = light_intensity * (ambient_light + diffuse_reflection * ndl + spec)`; each RGB channel `out = clamp(straight_texture_rgb * light_color_rgb * lit, 0, 1) * alpha`, `out_alpha = alpha`, where straight texture RGB is the unpremultiplied front/back sample. Ambient 1 with other terms 0 therefore gives flat fully lit cards.
- Clean-room defaults where AE defaults were undocumented: ambient_light 0, diffuse_reflection 1, specular_reflection 0, highlight_sharpness 50, light_depth 500, light_position [0.5, 0.5], Distant Source, light_color #ffffff, light_intensity 1. The default render therefore leaves untransformed cards essentially unchanged.

### Alpha and coverage

- No card hit -> premultiplied transparent black.
- Hit card -> alpha is the sampled front (or back) alpha; RGB is premultiplied by lighting and alpha. Cards are rectangular tiles regardless of source alpha; source transparency only appears in RGB/alpha of the card face.

### Fuel / caps

- Candidate loop is capped at 3x3 = 9 card tests per pixel. Up to 2 gradient taps per candidate (only when a property actually selects that gradient: 9..18 bilinear taps/pixel) plus 1 final front/back texture tap (and optionally 1 back-alpha probe) = at most ~20 bilinear sample locations per pixel. All other loops are fixed (3 transform steps, 3 rotation-axis steps), closed-form and deterministic.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| rows_columns | enum | "Independent" | Independent, Columns Follows Rows | Independent makes Rows and Columns active; Columns Follows Rows drives Columns from Rows. |
| rows | int | 10 | 1..1000 | Number of card rows distributed evenly across the layer. |
| columns | int | 10 | 1..1000 | Number of card columns (ignored when Columns Follows Rows is selected). |
| rotation_order | enum | "XYZ" | XYZ, XZY, YXZ, YZX, ZXY, ZYX | Order in which card X/Y/Z rotations are applied. |
| transformation_order | enum | "Scale Rotate Position" | Scale Rotate Position, Scale Position Rotate, Rotate Scale Position, Rotate Position Scale, Position Scale Rotate, Position Rotate Scale | Sequence in which scale, rotation and position are applied to each card. |
| position_x_source | enum | "None" | None, Intensity 1, Red 1, Green 1, Blue 1, Intensity 2, Red 2, Green 2, Blue 2 | Gradient-layer channel driving Position (X). Pure white = +1, 50% gray = 0, black = -1. None = 0. |
| position_x_multiplier | float | 0 | -10..10 (fraction of source width) | Multiplier applied to the source value for Position (X). |
| position_x_offset | float | 0 | -10..10 (fraction of source width) | Offset added after the multiplier for Position (X). |
| position_y_source | enum | "None" | None, Intensity 1, Red 1, Green 1, Blue 1, Intensity 2, Red 2, Green 2, Blue 2 | Gradient-layer channel driving Position (Y). Pure white = +1, 50% gray = 0, black = -1. None = 0. |
| position_y_multiplier | float | 0 | -10..10 (fraction of source height) | Multiplier applied to the source value for Position (Y). |
| position_y_offset | float | 0 | -10..10 (fraction of source height) | Offset added after the multiplier for Position (Y). |
| position_z_source | enum | "None" | None, Intensity 1, Red 1, Green 1, Blue 1, Intensity 2, Red 2, Green 2, Blue 2 | Gradient-layer channel driving Position (Z). Pure white = +1, 50% gray = 0, black = -1. None = 0. |
| position_z_multiplier | float | 0 | -10..10 (fraction of source width (positive = away from camera)) | Multiplier applied to the source value for Position (Z). |
| position_z_offset | float | 0 | -10..10 (fraction of source width (positive = away from camera)) | Offset added after the multiplier for Position (Z). |
| rotation_x_source | enum | "None" | None, Intensity 1, Red 1, Green 1, Blue 1, Intensity 2, Red 2, Green 2, Blue 2 | Gradient-layer channel driving Rotation (X). Pure white = +1, 50% gray = 0, black = -1. None = 0. |
| rotation_x_multiplier | float | 0 | -3600..3600 (degrees) | Multiplier applied to the source value for Rotation (X). |
| rotation_x_offset | float | 0 | -3600..3600 (degrees) | Offset added after the multiplier for Rotation (X). |
| rotation_y_source | enum | "None" | None, Intensity 1, Red 1, Green 1, Blue 1, Intensity 2, Red 2, Green 2, Blue 2 | Gradient-layer channel driving Rotation (Y). Pure white = +1, 50% gray = 0, black = -1. None = 0. |
| rotation_y_multiplier | float | 0 | -3600..3600 (degrees) | Multiplier applied to the source value for Rotation (Y). |
| rotation_y_offset | float | 0 | -3600..3600 (degrees) | Offset added after the multiplier for Rotation (Y). |
| rotation_z_source | enum | "None" | None, Intensity 1, Red 1, Green 1, Blue 1, Intensity 2, Red 2, Green 2, Blue 2 | Gradient-layer channel driving Rotation (Z). Pure white = +1, 50% gray = 0, black = -1. None = 0. |
| rotation_z_multiplier | float | 0 | -3600..3600 (degrees) | Multiplier applied to the source value for Rotation (Z). |
| rotation_z_offset | float | 0 | -3600..3600 (degrees) | Offset added after the multiplier for Rotation (Z). |
| scale_x_source | enum | "None" | None, Intensity 1, Red 1, Green 1, Blue 1, Intensity 2, Red 2, Green 2, Blue 2 | Gradient-layer channel driving Scale (X). Pure white = +1, 50% gray = 0, black = -1. None = 0. |
| scale_x_multiplier | float | 0 | -8..8 (x (1.0 = 100%)) | Multiplier applied to the source value for Scale (X). |
| scale_x_offset | float | 1 | -8..8 (x (1.0 = 100%)) | Offset added after the multiplier for Scale (X). |
| scale_y_source | enum | "None" | None, Intensity 1, Red 1, Green 1, Blue 1, Intensity 2, Red 2, Green 2, Blue 2 | Gradient-layer channel driving Scale (Y). Pure white = +1, 50% gray = 0, black = -1. None = 0. |
| scale_y_multiplier | float | 0 | -8..8 (x (1.0 = 100%)) | Multiplier applied to the source value for Scale (Y). |
| scale_y_offset | float | 1 | -8..8 (x (1.0 = 100%)) | Offset added after the multiplier for Scale (Y). |
| camera_system | enum | "Effect's Camera Position" | Effect's Camera Position, Effect's Corner Pins, Default Composition Camera | Perspective model: effect camera position controls, corner-pin homography camera, or a fixed neutral composition camera. |
| camera_x_rotation | float | 0 | -3600..3600 (degrees) | Effect camera rotation around X. |
| camera_y_rotation | float | 0 | -3600..3600 (degrees) | Effect camera rotation around Y. |
| camera_z_rotation | float | 0 | -3600..3600 (degrees) | Effect camera rotation around Z. |
| camera_x_position | float | 0 | -10000..10000 (px) | Effect camera position along X. |
| camera_y_position | float | 0 | -10000..10000 (px) | Effect camera position along Y. |
| camera_z_position | float | 1000 | -10000..10000 (px) | Effect camera distance; smaller values move the camera closer. |
| camera_focal_length | float | 1000 | 1..10000 (px) | Zoom factor of the effect camera in Camera Position mode: effective focal = 1e6 / value, so smaller numbers zoom in. |
| camera_transform_order | enum | "XYZ Rotate First" | XYZ Rotate First, XZY Rotate First, YXZ Rotate First, YZX Rotate First, ZXY Rotate First, ZYX Rotate First, XYZ Position First, XZY Position First, YXZ Position First, YZX Position First, ZXY Position First, ZYX Position First | Camera rotation order and whether the camera rotates before or after its position offset is applied. |
| upper_left_corner | vec2 | [0,0] | normalized vec2 (0..1) | Normalized (0..1) output position of the upper-left layer corner. |
| upper_right_corner | vec2 | [1,0] | normalized vec2 (0..1) | Normalized (0..1) output position of the upper-right layer corner. |
| lower_left_corner | vec2 | [0,1] | normalized vec2 (0..1) | Normalized (0..1) output position of the lower-left layer corner. |
| lower_right_corner | vec2 | [1,1] | normalized vec2 (0..1) | Normalized (0..1) output position of the lower-right layer corner. |
| auto_focal_length | bool | true | bool | Derive the focal length from the corner-pin homography when possible; otherwise fall back to Focal Length. |
| focal_length | float | 1000 | 1..10000 (px) | Camera focal length used for corner-pin decomposition (and fallback when Auto Focal Length cannot solve a focal length). |
| light_type | enum | "Distant Source" | Distant Source, Point Source, First Comp Light | Distant parallel light, point light at Light Position/Depth, or First Comp Light (clean-room: falls back to Point Source controls). |
| light_intensity | float | 1 | 0..10 (x) | Power of the light. |
| light_color | color | "#ffffff" | color | Color of the light falling on the cards. |
| light_position | vec2 | [0.5,0.5] | normalized vec2 (0..1) | Normalized (0..1) light position in x,y space. |
| light_depth | float | 500 | -10000..10000 (px) | Light position in z space; negative numbers move the light behind the layer. |
| ambient_light | float | 0 | 0..2 (x) | Even illumination added to all cards; 1 with other light contributions at 0 gives fully lit cards. |
| diffuse_reflection | float | 1 | 0..2 (x) | Form-defining shading from the light angle to each card surface. |
| specular_reflection | float | 0 | 0..2 (x) | Viewer-dependent highlight strength from the light. |
| highlight_sharpness | float | 50 | 0..100 | Shininess of the specular highlight; higher values give a tighter highlight. |

## Presets

| Preset | Description |
| --- | --- |
| pin_wave | Extruded pin-sculpture look: Position Z and X tilt follow Gradient Layer 1 intensity with a closer perspective camera and directional point light. |
| x_tilt_wave | Top row tilts about -90 degrees and bottom row about +90 degrees from a top-to-bottom gradient on X Rotation. |
| scatter_tiles | Mixed gradient1/gradient2 control of Z position, Z rotation and scale with a perspective camera. |
| dramatic_tilt | Tilted effect camera with X rotation, wave-driven X tilt and Z displacement. |
| corner_perspective | Corner-pinned perspective with auto focal length and gradient1-driven Y rotation and Z lift. |
| point_shadow_dance | 14x14 cards (Columns Follows Rows) flipped around Y and Z under a warm point light, with back faces visible. |

## Testing

```powershell
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\card_dance' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\card_dance' --json
$env:NINOCUT_PLUGIN_ROOT='D:\fx\ninocut-fx-test\wave1\card_dance\root'
& 'D:\fx\ninocut-sdk-v1.5.1\cli\NinoCut-Portable.exe' render start project.json --output out.png --frame 0 --effect-plugin com.themikudev.mainfx.card_dance --effect-preset pin_wave --effect-input gradient1=grad1.png --effect-input gradient2=grad2.png --effect-input back=back.png --session-id wave-card_dance --json
```
