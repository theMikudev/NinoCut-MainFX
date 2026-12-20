# TextureCells

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_texturecells` (catalog `fx-sapphire-texturecells`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id S_TextureCells, Render menu). Built only from the public Boris FX documentation summary, documented inputs and the documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Produces an image of procedural cellular shapes using a bounded 3x3 Voronoi search over hashed cell points. Vary Grid jitters points inside their cells (0 = regular grid, 1 = maximum randomness); Rotate Centers + Rotate Speed * time rotates each cell point around its cell center; Vary Size varies per-cell radius. Mode chooses smooth Cells or ringed Bubbles; Bubble Profile picks Round (nearest distance), Puffy (squared distance, no sqrt) or Bumpy (mean neighbour distance). The scalar runs through Pre Tone, a five-stop ramp (Color0 -> Mid Color3/2/1 -> Color1), optional Invert, grade, combine and mask; same-size premultiplied RGBA8 output.

### Algorithm (clean-room)

- **Coordinates**: frame-centred, normalised by the smaller frame dimension, shifted by Shift, scaled by `min(Frequency, 0.35 * minDim)` (cells stay >= ~3 px) and by Frequency Rel X horizontally.
- **Cell points**: a bounded 3x3 neighbour search over integer cells. For each cell three `hash2` values give the point jitter x, jitter y and cell size hash. Jitter amplitude is `0.95 * Vary Grid` around the cell center (Vary Grid 0 = regular grid, 1 = maximum randomness). Each jitter vector is rotated around its cell center by `radians(Rotate Centers + Rotate Speed * time)`, so cell centers rotate/wiggle inside their cells over time.
- **Distances**: nearest distance F1, second-nearest F2 and mean distance to the 9 searched points are computed per pixel. Bubble Profile picks the metric: Round = F1; Puffy = `F1^2 * 1.6` (squared distance, omitting sqrt as documented); Bumpy = `meanDistance * 1.6`.
- **Vary Size**: nearest cell's size hash gives radius factor `clamp(1 + (hash - 0.5) * Vary Size * 0.12, 0.25, 2)`; normalised distance `dn = metric / (0.62 * factor)`.
- **Mode**: Cells -> `pow(clamp(1 - dn, 0, 1), 1.3)` smooth rounded blobs; Bubbles -> `sqrt(clamp(1 - dn^2, 0, 1)) * smoothstep(0, 0.08, F2 - F1)` (spherical bubble body with dark border gaps). Invert flips the scalar.
- **Tone / colour / composite**: scalar -> Pre Scale Lights, Pre Offset Darks -> five-stop ramp Color0 (0) -> Mid Color3 (0.25, optional) -> Mid Color2 (0.5, optional) -> Mid Color1 (0.75, optional) -> Color1 (1, * Brightness1; Offset0 added to Color0) -> Scale Lights -> Offset Darks -> Hue Shift -> Saturation. Then combined with the Background (optional `background` input, else source) via Texture Only / Mult / Add / Screen / Difference / Overlay, Input/Output Opacity and optional mask (Luma/Alpha, 5-tap separable Gaussian blur, Invert Mask).

## Controls

35 parameters (all animatable except enum/bool toggles and Show Frequency), optional inputs `background` (role background) and `mask` (role matte), output `rgba8` same dimensions. Parameter values outside the listed bounds are clamped internally as documented.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `mode` | Mode | enum | Cells | Cells / Bubbles | Cells | Cell rendering style: Cells = smooth rounded cell blobs; Bubbles = spherical bubbles with dark gaps at cell borders. Default Cells. |
| `bubble_profile` | Bubble Profile | enum | Round | Round / Puffy / Bumpy | Cells | Distance measure for cell appearance: Round = distance to closest neighbour; Puffy = squared distance (omitting the square root) for a puffier look; Bumpy = average distance to all 3x3 neighbouring cell points. Default Round. |
| `vary_grid` | Vary Grid | float | 1 | 0..1 | Cells | Varies cell spacing: 0 is a regular grid of cells, 1 is maximum randomness (jitter bounded to 0.475 cell). Default 1, range 0..1. |
| `vary_size` | Vary Size | float | 1 | 0..12 | Cells | Varies the size of cells (per-cell radius factor 1 + (hash - 0.5) * Vary Size * 0.12, clamped 0.25..2). Larger values cost no extra fuel (3x3 window unchanged). Default 1, range 0..12. |
| `frequency` | Frequency | float | 16 | 0.01..100 | Cells | Spatial frequency of the texture (cells per smaller frame dimension); increase to zoom out, decrease to zoom in. Default 16. Internally clamped to keep cells >= ~3 px. |
| `frequency_rel_x` | Frequency Rel X | float | 1 | 0.01..100 | Cells | Relative horizontal frequency; increase to stretch the texture vertically, decrease to stretch it horizontally. Default 1. |
| `seed` | Seed | float | 0.234 | 0..10000 | Cells | Deterministic random seed; different values give different cells, the same value repeats identically. Default 0.234. |
| `rotate_centers` | Rotate Centers | float | 0 | -3600..3600 | Animation | Rotation offset of the cell centers within their cells, in degrees. Default 0. |
| `rotate_speed` | Rotate Speed | float | 90 | -3600..3600 | Animation | Automatic rotation speed of cell centers within their cells, in degrees per second; non-zero wiggles the cells over time. Default 90. |
| `shift` | Shift | vec2 | [0, 0] | — | Transform | Translation offset of the texture in frame units (1 = smaller frame dimension). Default [0, 0]. |
| `pre_scale_lights` | Pre Scale Lights | float | 1 | 0..8 | Pre Tone | Scales the procedural scalar before the colour ramp. Default 1. |
| `pre_offset_darks` | Pre Offset Darks | float | 0 | -8..8 | Pre Tone | Offsets the darker regions of the procedural scalar (added as value * (1 - scalar)) before the colour ramp. Default 0. |
| `brightness1` | Brightness1 | float | 1 | 0..8 | Colour Ramp | Scales the brightness of Color1; increase for more contrast. Default 1. |
| `color1` | Color1 | color | [1, 1, 1] | — | Colour Ramp | Colour of the brighter parts of the texture (top stop of the ramp). Documented default rgb [1, 1, 1]. |
| `mid_color1_enable` | Mid Color1 Enable | bool | off | — | Colour Ramp | Enables Mid Color1, the darker mid stop placed at texture position 0.75. Default off. |
| `mid_color1` | Mid Color1 | color | [0.7, 0.7, 0.7] | — | Colour Ramp | Darker mid colour between Color1 and Color0 (position 0.75). Documented default rgb [0.7, 0.7, 0.7]. |
| `mid_color2_enable` | Mid Color2 Enable | bool | off | — | Colour Ramp | Enables Mid Color2, the middle stop placed at texture position 0.5. Default off. |
| `mid_color2` | Mid Color2 | color | [0.5, 0.5, 0.5] | — | Colour Ramp | Mid colour between Color1 and Color0 (position 0.5). Documented default rgb [0.5, 0.5, 0.5]. |
| `mid_color3_enable` | Mid Color3 Enable | bool | off | — | Colour Ramp | Enables Mid Color3, the lighter mid stop placed at texture position 0.25. Default off. |
| `mid_color3` | Mid Color3 | color | [0.2, 0.2, 0.2] | — | Colour Ramp | Lighter mid colour between Color1 and Color0 (position 0.25). Documented default rgb [0.2, 0.2, 0.2]. |
| `color0` | Color0 | color | [0, 0, 0] | — | Colour Ramp | Colour of the darker parts of the texture (bottom stop of the ramp). Documented default rgb [0, 0, 0]. |
| `offset0` | Offset0 | float | 0 | -4..4 | Colour Ramp | Adds this value to Color0 (all channels); decrease to a negative value for more contrast. Default 0. |
| `scale_lights` | Scale Lights | float | 1 | 0..8 | Tone | Scales the RGB result after the colour ramp. Default 1. |
| `offset_darks` | Offset Darks | float | 0 | -8..2 | Tone | Adds this gray value to the darker regions of the result (weighted by 1 - luma); negative increases contrast. Default 0. |
| `hue_shift` | Hue Shift | float | 0 | -8..8 | Tone | Shifts the hue in revolutions (red to green to blue to red = 1), rotating RGB around the neutral axis. Default 0. |
| `saturation` | Saturation | float | 1 | -2..8 | Tone | Scales colour saturation around Rec.709 luma; 0 is monochrome, negative values invert chroma. Default 1, documented range -2..8. |
| `invert` | Invert | bool | off | — | Colour | Inverts the resulting texture colours (bright cells become dark and vice versa). Default off. |
| `bg_brightness` | Bg Brightness | float | 1 | 0..8 | Composite | Scales the background brightness before combining with the texture. Default 1. |
| `combine` | Combine | enum | Texture Only | Texture Only / Mult / Add / Screen / Difference / Overlay | Composite | How the texture is combined with the Background (optional background input, else the source): Texture Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Texture Only. |
| `input_opacity` | Input Opacity | enum | Normal | All Opaque / Normal / As Premult | Alpha | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| `output_opacity` | Output Opacity | enum | Copy From Input | All Opaque / Copy From Input | Alpha | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| `use_mask` | Use Mask Input (NinoCut) | bool | off | — | Mask | NinoCut integration toggle: blend the result with the source through the optional mask image input (white = texture result, black = source). Default off (Sapphire Mask: None). Active only when the mask input is supplied. |
| `mask_use` | Mask Use | enum | Luma | Luma / Alpha | Mask | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| `blur_mask` | Blur Mask | float | 0.05 | 0..100 | Mask | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. |
| `invert_mask` | Invert Mask | bool | off | — | Mask | When on, inverts the matte so the effect applies where the mask is black instead of white. Default off. |

## Presets

7 presets: classic_cells (documented defaults), round_bubbles, puffy_gold, bumpy_organic, neon_bubbles, inverted_cells, screen_cells.

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `classic_cells` | Documented Sapphire defaults: white rounded Cells on black, Frequency 16, Vary Grid/Size 1, Seed 0.234, Rotate Speed 90 deg/s. | all documented defaults |
| `round_bubbles` | Round semi-random bubbles on deep blue-black, rotating slowly. | `mode` = "Bubbles", `bubble_profile` = "Round", `frequency` = 12, `vary_grid` = 0.55, `vary_size` = 2.5, `rotate_speed` = 25, `color0` = [0,0.01,0.03], `color1` = [0.75,0.95,1], `scale_lights` = 1.1 |
| `puffy_gold` | Puffy cells (squared distance metric) in warm gold on dark brown. | `bubble_profile` = "Puffy", `frequency` = 9, `vary_size` = 3, `vary_grid` = 0.8, `rotate_speed` = 15, `color0` = [0.09,0.03,0], `color1` = [1,0.82,0.45], `scale_lights` = 1.15, `saturation` = 1.2 |
| `bumpy_organic` | Bumpy mean-neighbour metric cells in mint green with a slight hue shift. | `bubble_profile` = "Bumpy", `frequency` = 13, `vary_size` = 2.2, `vary_grid` = 0.75, `rotate_speed` = 40, `color0` = [0,0.05,0.03], `color1` = [0.55,1,0.75], `hue_shift` = -0.08, `saturation` = 1.25 |
| `neon_bubbles` | Dense puffy neon pink-violet bubbles using all three mid stops. | `mode` = "Bubbles", `bubble_profile` = "Puffy", `frequency` = 18, `vary_grid` = 0.9, `vary_size` = 1.2, `rotate_speed` = 60, `color0` = [0.02,0,0.08], `mid_color3_enable` = true, `mid_color2_enable` = true, `mid_color1_enable` = true, `mid_color3` = [0.15,0.05,0.4], `mid_color2` = [0.5,0.15,0.7], `mid_color1` = [0.9,0.3,0.8], `color1` = [1,0.35,0.85] |
| `inverted_cells` | Inverted pale cells on blue with a rotated grid phase and negative rotation speed. | `invert` = true, `frequency` = 10, `vary_size` = 4, `vary_grid` = 0.65, `rotate_centers` = 20, `rotate_speed` = -30, `color0` = [0.85,0.9,1], `color1` = [0.05,0.08,0.2] |
| `screen_cells` | Warm firefly cells screened over the source/background as an opaque overlay. | `combine` = "Screen", `frequency` = 11, `vary_grid` = 0.7, `vary_size` = 2, `color0` = [0,0,0], `color1` = [1,0.75,0.4], `output_opacity` = "All Opaque", `bg_brightness` = 0.85 |

## Cost, fuel and approximations

- **Cost / fuel:** 3 mask passes plus the final shader (4 units). The shader runs a fixed 3x3 loop (9 cells, 27 hash2 calls) per pixel plus closed-form arithmetic, with no source resampling and no dependence on Vary Size, so cost is constant per pixel and well inside the NinoCut 1.8.0 budget (200M + 1024 fuel/pixel, cap 2B) at any frame size.
- **Approximations and clean-room caps:**
  - The original cell generator is unpublished. Clean-room choices: hashed 3x3 Voronoi points, per-cell size radius, squared-distance Puffy metric, mean-distance Bumpy metric, cell blobs and rimmed spherical Bubbles.
  - Vary Size varies the per-cell radius factor only (clamped 0.25..2) instead of enlarging the neighbour search window, keeping fuel constant (the original notes larger sizes need more compute up to Vary Size 12).
  - Rotating a jittered point around its cell center can move it up to ~0.67 cell from the center; in rare border cases the true nearest point could lie just outside the searched 3x3 window, which may show as a subtle cell-boundary artifact.
  - Ranges documented as 'any' are capped (Rotate Centers/Speed +-3600, Shift +-100); internal clamps mirror them.
- **Neutral early-outs:** optional inputs are only sampled when present; the mask chain does no sampling when `use_mask` is off; the background layer falls back to the implicit source pixel when no `background` input is supplied; `Texture Only` / `Noise Only` ignores the background in the combined result. With the documented defaults the plug-in is deterministic for a given frame, frame size and parameter set (no ambient randomness).
- **Alpha / colour:** straight RGB is computed internally, Output Opacity decides alpha (Copy From Input copies source alpha), and the RGBA8 result is written premultiplied (RGB * alpha). No colour-space conversion is applied inside the effect.
- **Verification:** validated with the NinoCut SDK 1.8.0 builder (`Build.exe --check` and build) in this repository. CLI renders are validated separately by the suite harness; fuel figures above are analytic cost bounds, not measured timings.
