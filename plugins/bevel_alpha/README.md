# Bevel Alpha

NinoCut MainFX effect `com.themikudev.mainfx.bevel_alpha` (After Effects 27.0.1 Perspective, catalog `fx-native-bevel-alpha`).

Bevel Alpha gives a chiseled, lighted 3D appearance to the **alpha-channel boundaries** of a layer. The alpha channel is preserved exactly; lighting is applied multiplicatively to straight RGB and stored premultiplied. Output is `rgba8` at source dimensions.

Adobe's official effect page describes the behavior (alpha-boundary bevel, softer than Bevel Edges, good for text alpha, and beveling the bounding box when the layer is fully opaque) but does not document individual controls. The controls below are the NinoCut definition modeled on the classic After Effects Bevel Alpha control set.

## Formula (explicit NinoCut definition)

1. **Alpha gradient (8 taps).** For each pixel, sample source alpha at 8 directions equally spaced by 45 degrees on a circle of radius `r = clamp(Edge Thickness, 0, 20)`:
   `g = sum_{k=0..7} alpha(x + r cos(k*45deg), y + r sin(k*45deg)) * (cos, sin)`.
   Taps are premultiplied-alpha bilinear samples. Samples outside the frame count as **alpha 0**, so a fully opaque layer (alpha 1 everywhere inside) gets a gradient at the frame boundary and is bevelled along its bounding box, as documented. If `r < 0.25` the gradient is zero (flat, no bevel).
2. **Normal.** Scale `g` by 2.0 (an ideal straight alpha step yields about 0.604 inward magnitude). For **Outward** (raised plateau) the surface normal is `N = normalize(-2 g_x, -2 g_y, 1)`; for **Inward** (engraved) it is `normalize(+2 g_x, +2 g_y, 1)`.
3. **Lighting.** Light direction from **Light Angle** `a` (degrees, 0 = right, 90 = top) is `L = (cos a, -sin a, 0.6)`. Lambert term normalized so a flat surface gives 1:
   `lam = (N_x cos a - N_y sin a + 0.6) / (|N| * 0.6)`.
   Per-channel shading gain is `gain_c = clamp(Ambient + Light Intensity * lam * LightColor_c, 0, 4)`. With defaults (Ambient 0, Intensity 1, white light), flat interior has gain 1 and stays unchanged; light-facing bevel edges brighten, opposite edges darken.
4. **Composite.** Unpremultiply the source (`straight = rgb / a` when `a > 0`), multiply each straight channel by its gain, clamp to 0..1, re-premultiply by the original alpha, then blend with the original premultiplied source using **Blend With Original** `k = value/100`: `out = mix(effect, source, k)`. Alpha is always the untouched source alpha.

## Defaults and NinoCut choices

NinoCut defaults: Bevel Direction Outward, Light Angle 135 (upper-left), Light Color `#ffffff`, Light Intensity 1, Ambient 0, Edge Thickness 2 px, Blend With Original 0%. Ranges are NinoCut choices: angle -360..360, intensity 0..5, ambient 0..2, thickness 0..20 px, blend 0..100%.

## Parameters

${paramsTable(params)}

## Limits and edge cases

- Single pass. Exactly 8 alpha tap lookups per pixel (hard-capped, independent of Edge Thickness), one bilinear lookup per tap.
- Edge Thickness caps the bevel reach at 20 px; the gradient direction is estimated from a ring of 8 taps, so edges narrower than the ring remain smooth but very thin isolated features may blend into their neighborhood.
- Alpha is preserved bit-for-bit (pass-through of source alpha); fully transparent pixels stay transparent because RGB stays premultiplied by 0.
- The effect is preview-safe at all sizes and uses far below the 200M fuel budget per frame.

## Presets

${presets.map(p => '- **' + p.name + '**: ' + p.description).join('\n')}

## Build

`Build.exe --dir plugins\bevel_alpha --check --json` then `Build.exe --dir plugins\bevel_alpha --json`.
License MIT. Original NinoCut DSL v3 implementation.
