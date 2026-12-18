# CC Glass

NinoCut MainFX effect `com.themikudev.mainfx.cc_glass` (After Effects 27.0.1 Stylize, Cycore CC Glass, catalog `fx-native-cc-glass`).

CC Glass gives the source layer a convincing glassy, refracted appearance using a bump-map layer input (`--effect-input bump=<image>`), displacement, light and shading properties. The selected bump channel is blurred by Softness to form a height map; Height and Displacement distort the source lookup, and the resulting surface normals are shaded with the Effect Light (or an ambient-only fallback for AE Lights). Output is `rgba8`, same dimensions, premultiplied RGBA.

## Input

- `bump` (role `map`, required): the bump-map layer, supplied with `--effect-input bump=<image>`. It is sampled bilinearly in its own pixel coordinate space at the layer pixel position (clamped to its edges), so author the bump image at the layer dimensions. Adobe documents the default Bump Map as "the current layer": NinoCut cannot reference the source layer in a pop-up, so pass the source image itself as `bump` (or omit the default by passing any other layer) to reproduce that setup.

## Formula (explicit NinoCut definition)

Adobe documents the Surface (Bump Map, Property, Softness, Height, Displacement), Light (Using, Light Intensity, Light Color, Light Type, Light Height, Light Position, Light Direction) and Shading (Ambient, Diffuse, Specular, Roughness, Metal) groups qualitatively (brighter bump = high, darker = low; Roughness is the opposite of AE Shininess; Metal 0 = light color, 100 = layer color) but not the numeric defaults or shading equations. NinoCut uses this three-pass model (pixel centers at integer coordinates, y down):

**Pass 1 (`glass_h`, rgba32f) - bump channel extraction and horizontal blur:**

- Property channel of the `bump` input at clamped `(px, py)`: Red/Green/Blue/Alpha = that stored channel; Luminance = `0.2126 R + 0.7152 G + 0.0722 B`; Lightness = `(max(R,G,B) + min(R,G,B)) / 2`; Hue = HSV hue / 360 (0 when achromatic); Saturation = HSV saturation (0 when max = 0). All derived values are computed on the stored (premultiplied) RGB channels.
- Horizontal 5-tap Gaussian with `S = clamp(Softness, 0, 100)` pixels: offsets `u * S` for `u in {-1, -0.5, 0, 0.5, 1}` with weights `exp(-2 u^2)` (1, 0.6065, 0.6065, 0.1353, 0.1353; sum 2.4837), normalized, sampled bilinearly with clamped coordinates.

**Pass 2 (`glass_v`, rgba32f) - vertical blur:** the same 5-tap normalized kernel applied vertically to `glass_h`. The result is the blurred height field `h in [0, 1]`.

**Pass 3 (final shader) - slope, refraction, normal, lighting:**

- **Height and slope:** `hg = clamp(Height, 0, 200) / 100`; relief scale `R = 24 * hg` (pixel height units). Central differences at +/-1 px: `gx = (h(x+1, y) - h(x-1, y)) / 2`, `gy = (h(x, y+1) - h(x, y-1)) / 2`; surface slope `dzdx = R * gx`, `dzdy = R * gy`.
- **Normal:** `N = normalize(-dzdx, -dzdy, 1)`. Flat bump areas face the viewer `(0, 0, 1)`.
- **Displacement / refraction:** the source is sampled bilinearly (clamped edges) at `(x - Displacement * dzdx, y - Displacement * dzdy)`. At Displacement 0 the lookup is exactly the current pixel. Displacement is in pixels at unit slope, so the actual shift scales with Bump Height as documented.
- **Light vector L (toward the light):**
  - Using = Effect Light + Distant Light: `dir = radians(Light Direction)`, `lh = Light Height / max(1, 0.5 * max(W, H))`, `L = (cos(dir), sin(dir), lh) / sqrt(1 + lh^2)`. Default -135 degrees lights from the upper-left. Negative Light Height moves the light behind the layer (L.z < 0), so front faces go dark.
  - Using = Effect Light + Point Light: `P = (Light Position.x * W, Light Position.y * H, Light Height)`, `L = normalize(P - (x, y, 0))`. No distance attenuation; Light Position is unused for Distant Light and Light Direction is unused for Point Light.
  - Using = AE Lights: **AE light objects are not supported in NinoCut.** The Light group is ignored; all directional terms (diffuse, specular) are zero and the surface is shaded only by the flat white Ambient term.
- **Shading:** view vector `V = (0, 0, 1)`, half vector `Hh = normalize(L + V)`, `I = Light Intensity / 100`, `a = Ambient / 100`, `kd = (Diffuse / 100) * max(N dot L, 0) * I`, specular exponent `p = 2 + 128 * (1 - Roughness/100)^2`, specular amount `ks = (Specular / 100) * max(N dot Hh, 0)^p * I` (zero in AE Lights mode, when Specular = 0 or N dot Hh = 0).
- **Color:** `C = clamp(displacedRGB / max(displacedA, 0.001), 0, 1)` is the straight displaced source color, `Lc` the Light Color. `lit = C * (a + Lc * kd) + ks * mix(Lc, C, Metal / 100)`. Metal 0 reflects the light color in the highlight (plastic), Metal 100 the layer color (metal).
- **Composite:** `outA = displacedA`; `outRGB = clamp(lit, 0, 1) * outA` (premultiplied).

## Defaults and NinoCut choices

Adobe does not publish numeric defaults, ranges or the internal algorithm. NinoCut defaults: Property Luminance, Softness 10 px, Height 50%, Displacement 10 px, Using Effect Light, Light Intensity 100%, Light Color `#ffffff`, Light Type Distant Light, Light Height 100 px, Light Position [0.25, 0.25], Light Direction -135 degrees, Ambient 35%, Diffuse 65%, Specular 45%, Roughness 25%, Metal 0%. Ranges: Softness 0..100 px, Height 0..200%, Displacement 0..100 px, Light Intensity 0..400%, Light Height -500..500 px, Light Direction -360..360 degrees, Shading controls 0..100%.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| property | enum | "Luminance" | Red, Green, Blue, Alpha, Luminance, Lightness, Hue, Saturation | Channel of the Bump input that defines the height map (bright = high, dark = low). Red/Green/Blue/Alpha read that stored channel; Luminance = 0.2126 R + 0.7152 G + 0.0722 B; Lightness = (max(R,G,B) + min(R,G,B)) / 2; Hue and Saturation use the HSV formulas on stored RGB. |
| softness | float | 10 | 0..100 (pixels) | Blurring of the selected Bump channel in pixels (separable 5-tap Gaussian spanning +/- Softness). Higher values remove small details and reduce depth; 0 keeps the hard bump map. |
| height | float | 50 | 0..200 (percent) | Relative height of the bump map. Scales both the surface slope used for glass shading and the displacement (surface Z = Height/100 * 24 * blurred bump in pixel units). |
| displacement | float | 10 | 0..100 (pixels) | Amount of source distortion, relative to Bump Height: the source is sampled at (x, y) - Displacement * surface slope. 0 disables distortion but keeps shading. |
| using | enum | "Effect Light" | Effect Light, AE Lights | Effect Light uses the Light group controls below. AE Lights disables the whole Light group; NinoCut cannot read After Effects light objects, so AE Lights mode is approximated by flat ambient-only shading (Light Color, Light Type and specular/diffuse are inactive). |
| light_intensity | float | 100 | 0..400 (percent) | Power of the effect light; scales diffuse and specular terms. Ignored when Using = AE Lights. |
| light_color | color | "#ffffff" | color | Color of the effect light, multiplying diffuse light and the plastic (Metal < 100) part of the specular highlight. Ignored when Using = AE Lights. |
| light_type | enum | "Distant Light" | Distant Light, Point Light | Distant Light: parallel rays from Light Direction with elevation from Light Height (Light Position unused). Point Light: rays from Light Position at depth Light Height (Light Direction unused). |
| light_height | float | 100 | -500..500 (pixels) | Light distance in front of (positive) or behind (negative) the layer on Z. For Distant Light it sets elevation via h = Light Height / max(1, 0.5 * max(W, H)); for Point Light it is the light Z coordinate. Negative values light the layer from behind so front faces darken. |
| light_position | vec2 | [0.25,0.25] | normalized vec2 (0..1 = layer) | XY position of a Point Light in normalized layer coordinates (0..1 = layer extents). Used only when Light Type = Point Light. |
| light_direction | float | -135 | -360..360 (degrees) | Direction toward the Distant Light in degrees (0 = light from the right, +90 = from below, -90 = from above, -135 = from the upper-left). Used only when Light Type = Distant Light. |
| ambient | float | 35 | 0..100 (percent) | Amount of non-directional 100% white ambient light reflected by the glass; affects all visible surfaces including the unlit side. With AE Lights this is the only active shading term. |
| diffuse | float | 65 | 0..100 (percent) | Amount of omnidirectional light reflected from surface normals facing the light (Lambert N dot L term). |
| specular | float | 45 | 0..100 (percent) | Intensity of the glossy specular highlight (Blinn-Phong N dot H term); 0 gives a matte surface, 100 a strong highlight. |
| roughness | float | 25 | 0..100 (percent) | Roughness of the glass material (the opposite of After Effects shininess). Lower values give a small sharp highlight; higher values spread a dimmer sheen (exponent = 2 + 128 * (1 - Roughness/100)^2). |
| metal | float | 0 | 0..100 (percent) | Color of the specular highlight: 0 = light-source color (plastic), 100 = layer color (metal), blended linearly. |

## Presets

- **default**: Balanced glass: Luminance bump, 10 px softness, 50% height, 10 px displacement, upper-left effect light and standard shading.
- **smooth_glass**: Softer bump (20 px), taller 60% height and 18 px displacement with a broad glossy highlight.
- **deep_glass**: Thick 100% height with 30 px displacement and strong tight highlight for heavy lens-like refraction.
- **frosted**: High 30 px softness with weak, wide 80% roughness highlight: frosted glass.
- **glossy_bevel**: Crisp 4 px softness with 80% height and full 100% specular at 8% roughness.
- **chrome_metal**: Metal 100%: specular highlight takes the layer color for a chrome look.
- **point_light**: Point Light at upper-left [0.25, 0.25], 60 px height, 130% intensity and a tight highlight.
- **top_light**: Distant light straight from above (-90 degrees) at 80 px height.
- **ae_lights_ambient**: Using = AE Lights: Light group disabled; flat ambient-only shading (NinoCut has no After Effects light objects).
- **hue_bump**: Uses the Hue channel of the Bump input with crisp 6 px softness and 60 px displacement-scaled height.

## Limits and edge cases

- **AE Lights unsupported:** NinoCut effects cannot read composition light objects. Using = AE Lights turns off the entire Light group and yields flat Ambient-only (white ambient) shading.
- **Bump alignment:** the `bump` input is sampled in layer pixel coordinates; NinoCut cannot read input dimensions, so supply a bump image matching the layer size.
- **Fixed 5-tap blur:** Softness sets the tap spacing (radius = Softness px); large values are sparsely sampled and may faintly band very fine bump detail. 0 keeps the unblurred bump.
- **Relief scale:** the slope scale R = 24 * Height/100 px is a NinoCut constant; sharp bumps with Softness 0 can alias. Very large Height/Displacement may sample far outside the source and clamp at the layer edge.
- **No shadows, no attenuation:** point lighting depends only on ray direction; there is no self-shadowing or distance falloff.
- **Fuel:** 2 blur passes (5 taps each, 1 bilinear input sample per tap for single channels, 3 for Luminance/Lightness/Hue/Saturation plus alpha-free RGB reads) and the final shader (4 pass taps + 1 bilinear source sample). Fixed bounded cost, no image-sized loops.
