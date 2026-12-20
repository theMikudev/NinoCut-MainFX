# VC Reflection

NinoCut MainFX effect `com.themikudev.mainfx.videocopilot_reflection` - clean-room v3 implementation of the **Video Copilot Reflection** plug-in look (free AE reflection plug-in, r14).

Video Copilot describes Reflection only as a free plug-in for creating reflections in After Effects and customising the look of the reflection in 3D space. No parameter names, defaults, ranges or formulas are published, so every control, preset and equation below is a clean-room approximation. No vendor code or binaries were used.

## Documentation mapping (purpose -> clean-room controls)

| Documented purpose | Clean-room implementation |
| --- | --- |
| Create reflections | Mirror line at `horizon` (% of height), optionally `angle`-rotated; pixels below the line show a vertically reflected copy sampled from above the line. |
| Customise the look in 3D space | `perspective` + `vanishing_x` (convergence), `vertical_scale` (reflection depth compression), `skew` (depth shear), `fade` + `falloff` (depth fade), `opacity`, `intensity`, `tint`, `blur`, `composite`. |
| Matte / layer shaping (clean-room extra) | Optional `mask` input (role matte): straight luma 1 shows the reflection, 0 hides it. |

## Formulas (clean-room)

Let the mirror line pass through `(width/2, horizon/100 * height)` with direction `(cos a, sin a)`, `a = radians(angle)`. Pixel offsets `dx = x - cx`, `dy = y - hy`:

1. **Mirror coordinates.** `u = dx*cos a + dy*sin a` along the line; `d = -dx*sin a + dy*cos a` perpendicular. `d <= 0` is the source side (copied unchanged).
2. **Reflected sample.** `fac = 1 / max(1 - perspective/100 * 0.8 * d/height, 0.05)`; `u' = u_vp + (u - u_vp) * fac + skew/100 * d` with `u_vp = (vanishing_x/100 - 0.5) * width`; `d' = -d * vertical_scale/100`. Back to image space: `qx = cx + u'*cos a - d'*sin a`, `qy = hy + u'*sin a + d'*cos a`. With angle 0 this is `qx = vanishing_x + (x - vanishing_x)*fac + skew_term`, `qy = hy - d*vertical_scale/100`.
3. **Depth fade.** `f = 1` when `fade = 0`, otherwise `f = pow(1 - clamp(d / (height * fade/100), 0, 1), falloff)`.
4. **Matte & gain.** `gain = opacity/100 * f * mask_luma` (mask luma 1 when no `mask` input is bound).
5. **Reflection colour.** Source is sampled bilinearly with clamped edges. With `blur > 0.05` five taps are used: centre weight 0.4 and four neighbours at +/-`blur` pixels in x and y with weight 0.15 each. Premultiplied RGB is multiplied by `tint * intensity/100 * gain`, alpha by `gain`, and RGB is clamped to alpha so output stays valid premultiplied RGBA.
6. **Composite below the line.** `Reflection`: output = reflection. `Over Source`: reflection over source (`Rf + Src*(1 - Rf_a)`). `Under Source`: source over reflection (`Src + Rf*(1 - Src_a)`).

## Alpha and colour handling

Input and output are premultiplied RGBA8. Reflection taps read premultiplied RGBA; all scaling multiplies RGB and alpha by the same factors, and RGB is clamped to the resulting alpha. Source pixels above the mirror line (and all pixels on the early-out path) are copied unchanged.

## Caps, approximations and performance

- Single `shader` pass. Pixels on or above the mirror line early-out with zero extra taps (only the optional mask tap is read for pixels below the line). Reflection pixels use 1 bilinear source tap (blur 0) or 5 bilinear taps (blur > 0), plus 1 optional mask tap.
- Perspective, 0.8 depth factor, skew, 5-tap cross blur weights (0.4 / 15%), fade normalisation by full image height and the three composite modes are clean-room choices; exact vendor behaviour is undocumented.
- Fuel: NinoCut gives image calls `min(2,000,000,000, 200,000,000 + width*height*1024)` wasm instructions. At most 6 texture taps + arithmetic per pixel stays far inside that budget at 1080p.
- Output is `rgba8`, dimensions `same`.

## Parameters

| Name | Type | Default | Range / options | Description |
| --- | --- | --- | --- | --- |
| horizon | float | 52 | 0..100 (%) | Vertical mirror-line position. |
| angle | float | 0 | -180..180 (degrees) | Rotates the mirror line around the image centre. |
| vanishing_x | float | 50 | 0..100 (%) | Perspective convergence point along the mirror line. |
| perspective | float | 35 | 0..100 (%) | Horizontal convergence with depth; 0 = parallel reflection. |
| vertical_scale | float | 100 | 1..200 (%) | Reflection distance compression/stretch from the mirror line. |
| skew | float | 0 | -100..100 (%) | Horizontal shear proportional to depth. |
| opacity | float | 70 | 0..100 (%) | Overall reflection opacity. |
| fade | float | 55 | 0..100 (%) | Depth over which the reflection fades out (percent of image height); 0 = no fade. |
| falloff | float | 1.5 | 0.2..4 | Fade curve exponent. |
| blur | float | 3 | 0..32 (pixels) | 5-tap cross blur radius; 0 = single tap. |
| intensity | float | 100 | 0..100 (%) | Reflected RGB brightness multiplier. |
| tint | color | #ffffff | colour | Multiplied into reflected RGB. |
| composite | enum | Reflection | Reflection, Over Source, Under Source | How the reflection combines with the source below the mirror line. |

### Inputs

| Name | Role | Required | Use |
| --- | --- | --- | --- |
| mask | matte | no | Optional RGBA matte; straight luma scales the reflection opacity. Absent = full reflection. |

## Presets

| Preset | Description |
| --- | --- |
| glossy_floor | Classic polished-floor reflection over the source with a soft depth fade. |
| wet_asphalt | Cool blue-tinted, blurrier reflection that fades quickly like wet pavement. |
| mirror_table | Sharp, full-strength mirror reflection with no fade or blur. |
| glass_plinth | Faint, fast-fading glass reflection for product plinths. |
| angled_glass | Tilted mirror line with skew and a shifted vanishing point. |
| fade_ghost | Very soft ghost reflection that replaces the region below the horizon. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/videocopilot_reflection' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/videocopilot_reflection' --out 'D:/fx/ninocut-fx-test/wave20/videocopilot_reflection/plugin.wasm' --no-package --json
```

## Sources (public documentation)

- https://www.videocopilot.net/presets/reflection_plug-in
- Research summary: `research/parts/vendor_videocopilot_free.md` (Video Copilot - Reflection)

License: MIT. Video Copilot and Reflection are trademarks of Video Copilot / Final Image Inc.; this is an independent clean-room implementation.
