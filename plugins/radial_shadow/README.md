# Radial Shadow

NinoCut MainFX effect `com.themikudev.mainfx.radial_shadow` (After Effects 27.0.1 Perspective, catalog `fx-native-radial-shadow`).

Radial Shadow casts a shadow from the source layer's **alpha silhouette** relative to a **point light source** (unlike Drop Shadow's infinite directional light). The shadow is extruded radially away from the light, optionally blurred, tinted by Shadow Color or (in Glass Edge mode) by semitransparent layer colors, and then the original premultiplied source is composited over it. Output is `rgba8` at source dimensions; input and output are premultiplied RGBA.

## Formula (explicit NinoCut definition)

1. **Light position.** `L = (light_source.x * width, light_source.y * height)` in layer pixel-center coordinates (normalized 0..1 = layer).
2. **Ray-march pass `rs_raw` (16 steps, hard cap).** For each pixel `p = (x, y)`, let `v = p - L`, `r = |v|`, and `dir = v / r` (zero when `r <= 1e-5`). The shadow ray marches from `p` toward the light:
   `q_k = p - dir * (k / 15) * ProjectionDistance`, for `k = 0..15` (16 steps; `ProjectionDistance` in pixels, clamped 0..500).
   At each step the bilinear source alpha is sampled (samples outside `[0, W-1] x [0, H-1]` read 0). The shadow coverage is `A = max_k alpha(q_k)`; the step `t*` with the largest alpha is the casting sample. Thus opaque silhouette pixels are extruded outward, away from the light, by up to Projection Distance pixels, and a larger Projection Distance produces a larger shadow — matching Adobe's description of the point light projecting onto a surface at the Projection Distance. When `p = L`, `dir = 0` and the marcher samples the pixel itself.
3. **Shadow color pass output.** Pass `rs_raw` stores premultiplied coverage-weighted color in `rgba32f`: `R = A`, `(G, B, A) = (mixColor_r, mixColor_g, mixColor_b) * A`.
   - **Regular:** `mixColor = Shadow Color` regardless of semitransparency (Color Influence ignored).
   - **Glass Edge:** the casting sample is unpremultiplied to straight RGB and mixed with Shadow Color using weight `w = (ColorInfluence / 100) * (1 - A)`: `mixColor = mix(ShadowColor, sourceColor, w)`. Fully opaque pixels (`A = 1`) cast pure Shadow Color in the shadow center, anti-aliased/partly transparent pixels (`A < 1`) carry their own color into the shadow, and more transparent pixels approach full layer color — the documented stained-glass behavior. With no semitransparent pixels Glass Edge matches Regular.
4. **Softness passes `rs_blur_h` / `rs_blur_v`.** The four channels are blurred with a separable 5-tap Gaussian, weights `exp(-0.5 j^2)`, offsets `j * sigma` for `j = -2..2`, normalized by the weight sum; `sigma = Softness` in pixels (clamped 0..50). For `sigma < 0.001` the passes copy through (crisp shadow).
5. **Composite shader.** Let `k = (Opacity / 100) * ShadowColor.a`. Shadow premultiplied color is `(Rs, Gs, Bs) = blurred(G, B, A) * k` and shadow alpha is `As = blurred(R) * k` (blurring coverage-weighted color means multiplying by k gives the exact premultiplied shadow). With **Shadow Only** the output is the shadow alone. Otherwise the source is composited **over** the shadow:
   `out.rgb = src.rgb + shadow.rgb * (1 - src.a)`, `out.a = src.a + shadow.a * (1 - src.a)`.

## Defaults and NinoCut choices

Adobe does not publish numeric defaults/ranges for Radial Shadow controls. NinoCut defaults: Shadow Color `#000000`, Opacity 50%, Light Source [0.5, 0.5] (frame center), Projection Distance 50 px, Softness 5 px, Render Regular, Color Influence 100%, Shadow Only off, Resize Layer off. Ranges: Opacity 0..100, Projection Distance 0..500 px, Softness 0..50 px, Color Influence 0..100%, Light Source normalized vec2.

## Parameters

${paramsTable(params)}

## Limits and edge cases

- Four stages total (ray-march pass, horizontal blur, vertical blur, shader), 3 named passes + shader (limit is 8). Ray march is hard-capped at 16 alpha taps, plus one RGBA bilinear lookup at the winning tap.
- Output dimensions cannot grow. **Resize Layer** is accepted for After Effects compatibility but has no pixel effect: the shadow is already computed across the whole fixed source frame, and anything beyond the frame is clipped.
- Source content is composited over the shadow, so shadows are only visible outside/through the source alpha (use Shadow Only to inspect the shadow alone).
- Blur is a 5-tap finite Gaussian approximation with edge taps skipped and weights renormalized, equivalent to the Drop Shadow softness model.
- Uses the 200M fuel budget efficiently: no per-pixel work beyond 16 alpha taps, 1 RGBA tap, and 2x5 blur taps.

## Presets

${presets.map(p => '- **' + p.name + '**: ' + p.description).join('\n')}

## Build

`Build.exe --dir plugins\radial_shadow --check --json` then `Build.exe --dir plugins\radial_shadow --json`.
License MIT. Original NinoCut DSL v3 implementation.
