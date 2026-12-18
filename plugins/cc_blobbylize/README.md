# CC Blobbylize

NinoCut MainFX effect `com.themikudev.mainfx.cc_blobbylize` (After Effects 27.0.1 Distort, Cycore CC Blobbylize, catalog `fx-native-cc-blobbylize`).

CC Blobbylize turns the source layer into a blobby, glossy cutout stenciled by a channel of another layer (the Blob Layer input, supplied with `--effect-input blob_layer=<image>`). Property selects the stencil channel, Softness blurs/rounds the stencil, Cut Away erodes it, the Light group (effect light) or AE Lights mode controls illumination, and the Shading group (Ambient, Diffuse, Specular, Roughness, Metal) gives the cutout its dimensional look. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Input

- `blob_layer` (role map, required): the layer acting as the blobby stencil. It is sampled bilinearly in its own pixel coordinate space at the layer pixel position (clamped at its edges), so size it to the layer dimensions.

## Formula (explicit NinoCut definition)

Adobe documents the Blobbiness controls (Property, Softness, Cut Away), the Light group (Using, Light Intensity, Light Color, Light Type, Light Height, Light Position, Light Direction) and the Shading group (Ambient, Diffuse, Specular, Roughness, Metal) qualitatively, including 0 = nothing cut away / 100 = empty frame and Metal 0 = light color / 100 = layer color, but not numeric defaults or the internal algorithm. NinoCut uses this three-pass model (pixel centers at integer coordinates, y down):

**Pass 1 (`blob_h`, rgba32f) - stencil extraction and horizontal blur:**

- Property channel from the Blob Layer at clamped `(px, py)`: Red/Green/Blue/Alpha = that stored channel; Luminance = `0.2126 R + 0.7152 G + 0.0722 B`; Lightness = `(max(R, G, B) + min(R, G, B)) / 2`.
- Horizontal 5-tap Gaussian with `S = clamp(Softness, 0, 100)` pixels: offsets `u * S` for `u in {-1, -0.5, 0, 0.5, 1}` with weights `exp(-2 u^2)` (1, 0.6065, 0.6065, 0.1353, 0.1353, sum 2.4837), normalized, sampled bilinearly with clamped coordinates.

**Pass 2 (`blob_v`, rgba32f) - vertical blur:** the same 5-tap normalized kernel applied vertically to `blob_h`. The result is the blurred stencil `s in [0, 1]`.

**Pass 3 (final shader) - stencil mask, normal, lighting:**

- **Cut Away mask:** `c = Cut Away / 100`. If `c >= 0.9995` then `mask = 0` (100% cuts everything away, empty frame); otherwise `mask = clamp((s - c) / (1 - c), 0, 1)`. At Cut Away 0 the mask equals the blurred stencil `s` (nothing cut away from the blob); increasing Cut Away erodes the stencil range until the frame is empty.
- **Surface normal (relief from the stencil):** central differences on `s` at +/-1 px: `gx = (s(x+1, y) - s(x-1, y)) / 2`, `gy = (s(x, y+1) - s(x, y-1)) / 2`. With fixed relief scale `R = 12`: `N = normalize(-R gx, -R gy, 1)`. Flat stencil areas face the viewer `(0, 0, 1)`; blurred blob edges tilt the normal outward so lighting and highlights wrap the rim.
- **Light vector L (direction toward the light):**
  - Using = AE Lights: the Light group is ignored. NinoCut has no After Effects light objects, so all directional terms are zero (`L = (0, 0, 1)`, diffuse and specular contributions multiply by 0) and the cutout is shaded only by the Ambient term.
  - Effect Light + Distant Light: `dir = radians(Light Direction)`, `h = Light Height / max(1, 0.5 * max(W, H))`, `L = (cos(dir), sin(dir), h) / sqrt(1 + h^2)`. Default -135 degrees lights from the upper-left. Negative Light Height places the light behind the layer (`L.z < 0`) so front faces receive no light.
  - Effect Light + Point Light: `P = (Light Position.x * W, Light Position.y * H, Light Height)`, `L = normalize(P - (x, y, 0))`. No distance attenuation is applied; only the direction matters. Light Position is unused for Distant Light and Light Direction is unused for Point Light.
- **Shading terms:** view vector is `V = (0, 0, 1)`, half vector `H = normalize(L + V)`, `I = Light Intensity / 100`, `a = Ambient / 100`, diffuse amount `kd = (Diffuse / 100) * max(N dot L, 0) * I`, specular exponent `p = 2 + 128 * (1 - Roughness/100)^2` (Roughness 0 = sharp mirror highlight, 100 = broad dull sheen; the opposite of AE shininess), specular amount `ks = (Specular / 100) * max(N dot H, 0)^p * I` (zero in AE Lights mode, zero when Specular = 0 or N dot H = 0).
- **Color:** `C = clamp(srcRGB / max(srcA, 0.001), 0, 1)` is the unpremultiplied source color, `Lc` is Light Color. `lit = C * (a + Lc * kd) + ks * mix(Lc, C, Metal / 100)`. Metal 0 reflects the light-source color in the highlight (plastic); Metal 100 reflects the layer color (metal).
- **Composite:** `outA = clamp(srcA * mask, 0, 1)`; `outRGB = clamp(lit * mask, 0, outA)` (premultiplied, never brighter than alpha). Masking happens after lighting, so semi-transparent blob edges fade out cleanly.

## Defaults and NinoCut choices

Adobe does not publish numeric defaults or ranges for Blobbylize. NinoCut defaults: Property Alpha, Softness 10 px, Cut Away 0%, Using Effect Light, Light Intensity 100%, Light Color `#ffffff`, Light Type Distant Light, Light Height 100 px, Light Position [0.25, 0.25], Light Direction -135 degrees, Ambient 35%, Diffuse 65%, Specular 45%, Roughness 25%, Metal 0%. Ranges: Softness 0..100 px, Cut Away 0..100%, Light Intensity 0..400%, Light Height -500..500 px, Light Direction -360..360 degrees, all Shading controls 0..100%.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| property | enum | "Alpha" | Red, Green, Blue, Alpha, Luminance, Lightness | Channel of the Blob Layer that drives the blobby stencil. Red/Green/Blue/Alpha read that channel directly; Luminance = 0.2126 R + 0.7152 G + 0.0722 B; Lightness = (max(R,G,B) + min(R,G,B)) / 2, all on the stored premultiplied Blob Layer. |
| softness | float | 10 | 0..100 (pixels) | Blurring of the selected Blob Layer channel in pixels (separable 5-tap Gaussian spanning +/- Softness). Higher values remove small details and make the blobs rounder, smoother and deeper-looking; 0 keeps the hard stencil. |
| cut_away | float | 0 | 0..100 (percent) | Erosion threshold on the blurred stencil: mask = clamp((s - Cut Away/100) / (1 - Cut Away/100), 0, 1). 0 cuts nothing away and keeps the stencil value as alpha; 100 cuts everything away and leaves an empty transparent frame; 50 keeps only the upper half of the stencil range. |
| using | enum | "Effect Light" | Effect Light, AE Lights | Effect Light uses the Light group controls below. AE Lights disables the whole Light group; because NinoCut has no After Effects light objects, the cutout is then shaded with the Ambient term only (flat white ambient). |
| light_intensity | float | 100 | 0..400 (percent) | Power of the effect light; scales both the diffuse and the specular terms. Ignored when Using = AE Lights. |
| light_color | color | "#ffffff" | color | Color of the effect light, multiplying diffuse lighting and the plastic (Metal < 100) part of the specular highlight. Ignored when Using = AE Lights. |
| light_type | enum | "Distant Light" | Distant Light, Point Light | Distant Light: parallel rays from Light Direction at elevation set by Light Height (Light Position unused). Point Light: rays from Light Position at depth Light Height (Light Direction unused). |
| light_height | float | 100 | -500..500 (pixels) | Light distance in front of (positive) or behind (negative) the layer on Z. For Distant Light it sets ray elevation via h = Light Height / max(1, 0.5 * max(W, H)); for Point Light it is the light Z coordinate. Negative values light the layer from behind so front faces darken. |
| light_position | vec2 | [0.25,0.25] | normalized vec2 (0..1 = layer) | XY position of a Point Light in normalized layer coordinates (0..1 = layer extents). Used only when Light Type = Point Light. |
| light_direction | float | -135 | -360..360 (degrees) | Direction toward the Distant Light in degrees (0 = light from the right, +90 = from below, -90 = from above, -135 = from the upper-left). Used only when Light Type = Distant Light. |
| ambient | float | 35 | 0..100 (percent) | Amount of non-directional 100% white ambient light reflected by the blob material; affects all visible surfaces including the unlit side. Also the only shading term when Using = AE Lights. |
| diffuse | float | 65 | 0..100 (percent) | Amount of omnidirectional light reflected from surfaces facing the light (Lambert N dot L term). |
| specular | float | 45 | 0..100 (percent) | Intensity of the glossy specular highlight (Blinn-Phong N dot H term); 0 gives a matte rubber look, 100 a strong shiny highlight. |
| roughness | float | 25 | 0..100 (percent) | Roughness of the material (the opposite of After Effects shininess). Lower values give a small, sharp mirror-like highlight; higher values spread it into a larger, dimmer sheen (exponent = 2 + 128 * (1 - Roughness/100)^2). |
| metal | float | 0 | 0..100 (percent) | Color of the specular highlight: 0 = light-source color (plastic), 100 = layer color (metal), blended linearly between the two. |

## Limits and edge cases

- **Fixed 5-tap blur:** Softness controls the tap spacing (radius = Softness px) with a 5-tap kernel per axis; large Softness values are sparsely sampled and can faintly band fine stencil detail. 0 gives an unblurred stencil (all taps coincide).
- **Relief scale:** normals use fixed +/-1 px central differences on the blurred stencil with R = 12; very sharp stencils (Softness 0) can produce steep, slightly aliased rim shading.
- **No AE lights:** Using = AE Lights cannot sample composition lights in NinoCut; it disables the Light group and leaves only the flat Ambient term.
- **No Point Light attenuation or shadows:** point lighting depends only on ray direction; there is no self-shadowing or occlusion between blobs.
- **Blob Layer alignment:** the input is sampled in layer pixel coordinates (clamped to its edges); NinoCut cannot read input dimensions, so supply a blob image matching the layer size for 1:1 alignment.
- **Fuel:** one 5-tap pass (1 bilinear input sample per tap for single-channel properties, 3 for Luminance/Lightness), one 5-tap pass on pass values and five pass taps in the final shader; fixed cost, no per-pixel loops other than the two 5-iteration blur loops.

## Presets

- **default**: Alpha stencil, 10 px softness, no cut away, upper-left distant light and balanced shading.
- **soft_jelly**: Wider 18 px softness, slight cut away and a strong tight highlight for a glossy jelly look.
- **deep_blob**: 30 px softness with 35% cut away: thick rounded blobs with smaller footprints.
- **glossy_plastic**: Full 100% specular with low 12% roughness and brighter light: shiny plastic.
- **liquid_metal**: Metal 100%: the specular highlight takes the layer color for a chrome/liquid-metal look.
- **cut_half**: Cut Away 50%: keeps only the upper half of the stencil range, eroding the blob edges.
- **point_light**: Point Light at upper-left [0.25, 0.25], 60 px height, stronger intensity and tight glossy highlight.
- **hard_rim**: 2 px softness for crisp edges, low ambient and strong diffuse/specular rim shading.
- **top_light**: Distant light straight from above (-90 degrees) with 80 px height.
- **luminance_stencil**: Uses the Blob Layer luminance channel instead of alpha, 14 px softness and 10% cut away.
- **ae_lights_ambient**: Using = AE Lights: the Light group is disabled and the cutout is shaded with the flat Ambient term only (NinoCut has no AE light objects).
