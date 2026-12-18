# CC Plastic

NinoCut MainFX effect `com.themikudev.mainfx.cc_plastic` (After Effects 27.0.1 Stylize, Cycore CC Plastic, catalog `fx-native-cc-plastic`).

CC Plastic is a surface filter that texturizes the source layer using a bump-map layer input (`--effect-input bump=<image>`). Softness blurs the bump, Height and Cut Min/Cut Max shape the height field, and Light plus Shading controls (Ambient, Diffuse, Dust, Specular, Roughness, Metal) produce anything from a basic matte emboss to a shiny plastic wrap. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Input

- `bump` (role `map`, required): the bump layer, supplied with `--effect-input bump=<image>`. It is sampled bilinearly in its own pixel coordinate space at the layer pixel position (clamped at its edges), so author the bump image at the layer dimensions. Adobe documents the default Bump layer as "the current layer": NinoCut cannot reference the source layer in a pop-up, so pass the source image itself as `bump` to reproduce that setup.

## Formula (explicit NinoCut definition)

Adobe documents the Surface Bump (Bump layer, Property, Softness, Height, Cut Min, Cut Max), Light (Using, Light Intensity, Light Color, Light Type, Light Height, Light Position, Light Direction, Ambient Light Color) and Shading (Ambient, Diffuse, Dust, Specular, Roughness, Metal) groups qualitatively but not numeric defaults, the shading equations or the texture-generation algorithm. NinoCut uses this three-pass closed-form model (pixel centers at integer coordinates, y down):

**Pass 1 (`plastic_h`, rgba32f) - bump channel extraction and horizontal blur:**

- Property channel of the `bump` input at clamped `(px, py)`: Red/Green/Blue/Alpha = that stored channel; Luminance = `0.2126 R + 0.7152 G + 0.0722 B`; Lightness = `(max(R,G,B) + min(R,G,B)) / 2` on the stored RGB channels.
- Horizontal 5-tap Gaussian with `S = clamp(Softness, 0, 100)` pixels: offsets `u * S` for `u in {-1, -0.5, 0, 0.5, 1}` with weights `exp(-2 u^2)` (sum 2.4837), normalized, sampled bilinearly with clamped coordinates.

**Pass 2 (`plastic_v`, rgba32f) - vertical blur:** the same 5-tap normalized kernel applied vertically to `plastic_h`, yielding the blurred bump `h in [0, 1]`.

**Pass 3 (final shader) - cut range, normal, lighting:**

- **Cut Min / Cut Max:** with `cmin = clamp(Cut Min, 0, 100)/100`, `cmax = clamp(Cut Max, 0, 100)/100` and `span = cmax - cmin`: if `|span| > 0.0001`, the remapped height is `t = clamp((h - cmin) / span, 0, 1)`; otherwise (Cut Min = Cut Max) `t = 0` (flat, no relief). Bright values above Cut Max flatten to 1 and dark values below Cut Min flatten to 0 (parts of the effect are cut out); a narrower span stretches the gradient; Cut Min > Cut Max inverts the bump values.
- **Normal:** central differences of the remapped field at +/-1 px: `gx = (t(x+1, y) - t(x-1, y)) / 2`, `gy = (t(x, y+1) - t(x, y-1)) / 2`; with relief scale `R = 24 * clamp(Height, 0, 200)/100`, surface slope `dzdx = R * gx`, `dzdy = R * gy` and `N = normalize(-dzdx, -dzdy, 1)`. CC Plastic does not displace the source lookup.
- **Light vector L (toward the light):**
  - Using = Effect Light + Distant Light: `dir = radians(Light Direction)`, `lh = Light Height / max(1, 0.5 * max(W, H))`, `L = (cos(dir), sin(dir), lh) / sqrt(1 + lh^2)`. Default -135 degrees lights from the upper-left; negative Light Height lights from behind.
  - Using = Effect Light + Point Light: `P = (Light Position.x * W, Light Position.y * H, Light Height)`, `L = normalize(P - (x, y, 0))`, no distance attenuation. Light Position is unused for Distant Light and Light Direction is unused for Point Light.
  - Using = AE Lights: **AE light objects are not supported in NinoCut.** The whole Light group (including Ambient Light Color) is ignored; directional terms are zero and the surface is shaded with the flat white Ambient term only.
- **Shading:** `V = (0, 0, 1)`, `Hh = normalize(L + V)`, `I = Light Intensity / 100`, `a = Ambient / 100`, `kd = (Diffuse / 100) * max(N dot L, 0) * I`, specular exponent `p = 2 + 128 * (1 - Roughness/100)^2`, `ks = (Specular / 100) * max(N dot Hh, 0)^p * I` (zero in AE Lights mode).
- **Dust (NinoCut approximation):** Adobe describes Dust only as very small particles reflecting light differently and more subtly than Diffuse. NinoCut models it as a grain-modulated wrapped-diffuse term: `grain = 0.65 + 0.70 * hash3(x * 0.731 + 13.1, y * 0.613 + 7.9, 3.0)` (mean 1.0), `wrap = clamp(0.5 + 0.5 * (N dot L), 0, 1)`, `dustk = (Dust/100) * I * grain * (0.25 + 0.75 * wrap) * 0.35` (zero in AE Lights mode).
- **Color:** `C` is the straight source color (premultiplied RGBA divided by alpha), `Lc` the Light Color, `Ac` the Ambient Light Color. `lit = C * (Ac * a + Lc * kd + Lc * dustk) + ks * mix(Lc, C, Metal/100)`. Metal 0 reflects the light color in the highlight (plastic), Metal 100 the layer color (metal).
- **Composite:** `outA = sourceA`; `outRGB = clamp(lit, 0, 1) * outA` (premultiplied).

## Defaults and NinoCut choices

Adobe does not publish numeric defaults, ranges or formulas. NinoCut defaults: Property Luminance, Softness 10 px, Height 50%, Cut Min 0%, Cut Max 100%, Using Effect Light, Light Intensity 100%, Light Color `#ffffff`, Light Type Distant Light, Light Height 100 px, Light Position [0.25, 0.25], Light Direction -135 degrees, Ambient Light Color `#ffffff`, Ambient 35%, Diffuse 65%, Dust 20%, Specular 45%, Roughness 25%, Metal 0%. Ranges: Softness 0..100 px, Height 0..200%, Cut Min/Max 0..100%, Light Intensity 0..400%, Light Height -500..500 px, Light Direction -360..360 degrees, Shading controls 0..100%.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| property | enum | "Luminance" | Red, Green, Blue, Alpha, Luminance, Lightness | Channel of the Bump input that defines the height map (bright = high, dark = low). Red/Green/Blue/Alpha read that stored channel; Luminance = 0.2126 R + 0.7152 G + 0.0722 B; Lightness = (max(R,G,B) + min(R,G,B)) / 2. |
| softness | float | 10 | 0..100 (pixels) | Blurring of the selected Bump channel in pixels (separable 5-tap Gaussian spanning +/- Softness). Higher values remove small details and flatten the emboss; 0 keeps the hard bump map. |
| height | float | 50 | 0..200 (percent) | Relative height of the bump map; scales the surface slope used for plastic shading (slope = 24 * Height/100 * gradient of the remapped height field). |
| cut_min | float | 0 | 0..100 (percent) | Lower cut of the bump brightness range: remapped = clamp((h - Cut Min/100) / (Cut Max/100 - Cut Min/100), 0, 1). Values below Cut Min flatten to 0 (cut out), values above Cut Max flatten to 1. A Cut Min higher than Cut Max inverts the bump values. |
| cut_max | float | 100 | 0..100 (percent) | Upper cut of the bump brightness range. Together with Cut Min it compresses/cuts the bump range; equal Cut Min and Cut Max flatten the bump (no relief). |
| using | enum | "Effect Light" | Effect Light, AE Lights | Effect Light uses the Light group controls below. AE Lights disables the whole Light group; NinoCut cannot read After Effects light objects, so AE Lights mode is approximated by flat ambient-only shading. |
| light_intensity | float | 100 | 0..400 (percent) | Power of the effect light; scales diffuse, dust and specular terms. Ignored when Using = AE Lights. |
| light_color | color | "#ffffff" | color | Color of the effect light, multiplying diffuse and dust light and the plastic (Metal < 100) part of the specular highlight. Ignored when Using = AE Lights. |
| light_type | enum | "Distant Light" | Distant Light, Point Light | Distant Light: parallel rays from Light Direction with elevation from Light Height (Light Position unused). Point Light: rays from Light Position at depth Light Height (Light Direction unused). |
| light_height | float | 100 | -500..500 (pixels) | Light distance in front of (positive) or behind (negative) the layer on Z. For Distant Light it sets elevation via h = Light Height / max(1, 0.5 * max(W, H)); for Point Light it is the light Z coordinate. Negative values light the layer from behind so front faces darken. |
| light_position | vec2 | [0.25,0.25] | normalized vec2 (0..1 = layer) | XY position of a Point Light in normalized layer coordinates (0..1 = layer extents). Used only when Light Type = Point Light. |
| light_direction | float | -135 | -360..360 (degrees) | Direction toward the Distant Light in degrees (0 = light from the right, +90 = from below, -90 = from above, -135 = from the upper-left). Used only when Light Type = Distant Light. |
| ambient_light_color | color | "#ffffff" | color | Color of the ambient (non-directional) light that multiplies the Ambient shading term when Using = Effect Light. Ignored when Using = AE Lights (which uses white ambient only). |
| ambient | float | 35 | 0..100 (percent) | How much ambient light is reflected by the plastic surface. With AE Lights this is the only active shading term (flat white ambient). |
| diffuse | float | 65 | 0..100 (percent) | How much diffuse light is reflected from surfaces facing the light (Lambert N dot L term). |
| dust | float | 20 | 0..100 (percent) | How much simulated dust covering the surface reflects light. Adds a subtle, grain-modulated wrapped-diffuse term (softer and broader than Diffuse, gain 0.35). |
| specular | float | 45 | 0..100 (percent) | Intensity of the glossy highlight (Blinn-Phong N dot H term); 0 gives a matte rubber look, 100 a strong shiny highlight. |
| roughness | float | 25 | 0..100 (percent) | Roughness of the plastic material (the opposite of After Effects shininess). Lower values give a small sharp highlight; higher values spread a dimmer sheen (exponent = 2 + 128 * (1 - Roughness/100)^2). |
| metal | float | 0 | 0..100 (percent) | Color of the specular highlight: 0 = light-source color (plastic), 100 = layer color (metal), blended linearly. |

## Presets

- **default**: Balanced plastic surface: Luminance bump, 10 px softness, 50% height, full 0..100% cut range, upper-left effect light, standard shading with 20% dust.
- **matte_emboss**: Matte rubber/basic emboss: no specular or dust, low ambient and strong diffuse with crisp 6 px softness and 70% height.
- **shiny_plastic**: Glossy plastic wrap: full 100% specular at 8% roughness, 130% light intensity and 30% ambient.
- **glossy_wrap**: Tight glossy highlight over a tall 80% bump with minimal 4 px softness.
- **brushed_metal**: Metal 100%: the highlight takes the layer color; medium roughness and extra dust for a brushed metal feel.
- **dusty_surface**: Dust 85% with softer 50% diffuse and 45% roughness: a fine dusty coating over the plastic.
- **cut_band**: Cut Min 30% / Cut Max 70%: compresses the bump range into a narrow band for strong isolated relief.
- **inverted_cut**: Cut Min 75% / Cut Max 25%: Min higher than Max inverts the bump values, flipping hills into valleys.
- **point_light**: Point Light at [0.3, 0.3], 70 px height, 130% intensity and a tight highlight.
- **ae_lights_ambient**: Using = AE Lights: Light group disabled; flat ambient-only shading (NinoCut has no After Effects light objects).
- **deep_height**: Exaggerated 150% bump height with 8 px softness for deep plastic relief.

## Limits and edge cases

- **AE Lights unsupported:** NinoCut effects cannot read composition light objects. Using = AE Lights disables the Light group and yields flat white Ambient-only shading.
- **Cut Min = Cut Max:** the span guard sets remapped height to 0, so the surface is flat (no relief, no cutout pattern). Adobe only documents Min > Max inverting the bump values.
- **Dust is an approximation:** the documented behavior ("very small particles reflecting light differently and more subtly than Diffuse") is not algorithmically specified; NinoCut uses the deterministic wrapped-diffuse grain term above.
- **Bump alignment:** the `bump` input is sampled in layer pixel coordinates; NinoCut cannot read input dimensions, so supply a bump image matching the layer size.
- **Fixed 5-tap blur:** Softness sets the tap spacing (radius = Softness px); large values are sparsely sampled and may faintly band very fine bump detail.
- **Fuel:** 2 blur passes (5 taps each, 1 bilinear input sample per tap for single channels, 3 for Luminance/Lightness) and the final shader (5 pass taps, one hash, closed-form shading). Fixed bounded cost, no image-sized loops.
