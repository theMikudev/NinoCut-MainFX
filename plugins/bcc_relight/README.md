# BCC+ ReLight

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_relight` (catalog slug `bcc_relight`, type effect). Clean-room remake of BCC+ ReLight (Boris FX Continuum 2027, BCC Lights category, catalog slug `bcc_relight`).

## Clean-room note

Public Boris FX documentation (BCC+ ReLight page and Continuum 2027 effects list, as recorded in `third_continuum.md`) was consulted only for the documented control names and intent. Internal light-source rendering, blur kernels, gel palettes, defaults and ranges are undocumented; every formula, palette entry, bound, default and preset here is a clean-room choice. Transform controls not listed in this manifest (Crop, Corner Pin, Shear X/Y, Anchor X/Y, Filter resampling menu, View sub-modes beyond Output/Matte/Light) are intentionally omitted rather than faked.

## Behavior and formulas

- **Pass `relight_light` (rgba32f)**: evaluates the light distribution per pixel and stores it in R=G=B (alpha 1).
- **Light source shape**: pixel offsets from `Position` (frame fractions, default 0.5,0.5) are normalized by the frame's short side (`min(w,h)`), divided by `Scale x/y` (vec2, default 1,1), aspect-corrected (`qx = rx / (scale_x * Aspect)`, `qy = ry / scale_y`) and rotated by `-Rotate`. With `rad = Radius/100`, `fr = Falloff Radius/100`, `fall = Falloff/100`, the shape is `1 - smoothstep(rad - fall*fr, rad + (1-fall)*fr, dist)`. `Invert` flips it to `1 - shape`. `Falloff` moves the mid-point toward the light center.
- **Displacement (light wrap)**: when `Displacement > 0`, the source luminance gradient is estimated from the right and down neighbours (`gx = L(x+1,y) - L(x,y)`, `gy = L(x,y+1) - L(x,y)`), the light evaluation coordinate is shifted by `-36 px * Displacement/100 * (gx, gy)` (clamped to the frame, bilinear source sampling for the matte extraction), so light wraps from bright objects toward darker neighbours.
- **Matte extraction (`Extract On`)**: evaluates the displaced/current straight source color as Luminance (Rec.709), Hue (HSV hue in 0..1, 0 for neutral), Saturation (HSV S), Average ((R+G+B)/3), Red, Green, Blue, Cyan (1-R), Magenta (1-G) or Yellow (1-B). Band matte: `1 - smoothstep(Range/100, Range/100 + soft, |value - Position/100|)` with `soft = max(0.02, 0.6 * Matte Blur/100)`. Matte Blur is folded into the band transition width rather than a spatial blur (0 extra taps). With default Position 50 / Range 100 the matte is 1 everywhere.
- **Light Source Blend**: blends the shape `s` with the matte `m` to form the light source: `Shape Only` = s; `Add` = m + s; `Subtract` = |m - s|; `Multiply` = m*s; `Screen` = m + s - m*s; `Difference` = |m - s|; `Darken` = min(m, s); `Lighten` = max(m, s). Result is clamped to [0,1] and multiplied by `Opacity/100`.
- **Blur**: the final shader softens the light distribution with a 5-tap cross blur (center 0.36, four axis neighbours 0.16 at radius `Blur * 0.5` px, bilinear clamped); `Blur = 0` reads only the center pass value.
- **Color and Gels**: each Gel preset is a clean-room tint multiplier `(R, G, B)`: None (1,1,1), Warm (1.00,0.78,0.52), Cool (0.60,0.78,1.00), Tungsten (1.00,0.68,0.38), Daylight (1.00,0.95,0.88), Moonlight (0.55,0.68,1.00), Red (1.00,0.25,0.25), Green (0.30,1.00,0.45), Blue (0.30,0.50,1.00), Magenta (1.00,0.30,0.85), Cyan (0.30,0.90,1.00). Light color = `Color * Gel`; final light per channel `L_c = light * Brightness * Color_c * Gel_c`.
- **Light Blend**: `Add` = src + L; `Screen` = src + L - src*L; `Subtract` = src - L; straight RGB clamped to [0,1] and re-premultiplied by the preserved source alpha.
- **Views**: `Output` = final blended image; `Matte` = light distribution before color/brightness, premultiplied gray; `Light` = colored, brightness-scaled light premultiplied by source alpha.
- **Early-outs**: transparent pixels return the source; `Displacement = 0` skips all gradient/displaced taps; `Blur = 0` skips the neighbour pass taps; Output view with zero light or `Brightness = 0` returns the source unchanged.
- **GPU Rendering**: documented compatibility enum only; all options use the same deterministic f32 RGBA8 path.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | `"Output"` | Output, Matte, Light | Effect Controls | Output = final result; Matte = light distribution before color/brightness (premultiplied gray); Light = colored, brightness-scaled light source premultiplied by source alpha. |
| light_blend | enum | `"Screen"` | Add, Screen, Subtract | Light Group | How the light is combined with the image: Add sums light, Screen retains highlights, Subtract darkens by the light amount. |
| brightness | float | `1` | 0..4 (x) | Light Group | Intensity of the light. 0 is a neutral early-out in Output view. |
| displacement | float | `0` | 0..100 (%) | Light Group | Displaces the light evaluation by the source luminance gradient (up to 36 px at 100 %) to fake light wrapping over objects. 0 skips the gradient and displaced source taps. |
| blur | float | `20` | 0..100 (%) | Light Group | Softness of the light via a 5-tap cross blur at radius Blur * 0.5 pixels. 0 reads only the center value. |
| gels | enum | `"None"` | None, Warm, Cool, Tungsten, Daylight, Moonlight, Red, Green, Blue, Magenta, Cyan | Light Group | Color gel preset multiplied onto the light: clean-room tint multipliers (None = neutral). |
| color | color | `#ffffff` | color | Light Group | Light color (standard color picker); multiplied with the selected Gel tint. |
| ls_blend | enum | `"Multiply"` | Shape Only, Add, Subtract, Multiply, Screen, Difference, Darken, Lighten | Light Source Group | How the light source shape is blended with the extracted matte: Shape Only = shape alone; Add/Subtract/Difference combine m and shape; Multiply/Screen/Darken/Lighten are standard blend modes (m = extracted matte, shape = light source). |
| opacity | float | `100` | 0..100 (%) | Light Source Group | Opacity of the light source after the Light Source blend. |
| aspect | float | `1` | 0.1..10 (x) | Light Source Group | Aspect ratio of the light source: values above 1 widen the ellipse, below 1 make it taller. |
| radius | float | `30` | 0..200 (%) | Light Source Group | Un-blurred radius of the light source (fraction of frame short side at 100 %). |
| falloff_radius | float | `40` | 0..200 (%) | Light Source Group | Blurred edge radius of the light source (fraction of frame short side at 100 %). |
| falloff | float | `50` | 0..100 (%) | Light Source Group | Moves the falloff toward the light centerpoint: 0 spreads the soft edge outward, 100 pulls it fully inward. |
| invert | bool | `false` | bool | Light Source Group | Inverts the light source shape (bright outside the ellipse instead of inside). |
| position | vec2 | `[0.5,0.5]` | vec2 | Transform Group | Position of the light center as frame fractions (x right, y down; values outside 0..1 place the light off-frame). |
| scale | vec2 | `[1,1]` | vec2 | Transform Group | Horizontal and vertical scaling of the light ellipse in light space (values below 1 shrink, above 1 enlarge). |
| rotate | float | `0` | -180..180 (degrees) | Transform Group | Rotation of the light ellipse in degrees. |
| matte_extract | enum | `"Luminance"` | Luminance, Hue, Saturation, Average, Red, Green, Blue, Cyan, Magenta, Yellow | Matte Group | Source color measure used to build the matte that the light source is blended into: Luminance (Rec.709), Hue, Saturation, Average, Red/Green/Blue, or Cyan (1-R)/Magenta (1-G)/Yellow (1-B). |
| matte_position | float | `50` | 0..100 (%) | Matte Group | Pinpoints the matte value (0..100 % of the extracted measure) around which the light passes; default 50 with Range 100 gives matte 1 everywhere. |
| matte_range | float | `100` | 0..100 (%) | Matte Group | Half-width of the full matte band around Position. Larger values include more source values (100 = full frame); smaller values restrict the light to values near Position. |
| matte_blur | float | `0` | 0..100 (%) | Matte Group | Softens the matte band edge by widening its transition (soft = max(0.02, 0.6 * Blur/100), approximated without spatial taps). |
| gpu_rendering | enum | `"Default"` | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility | Documented BCC+ compatibility control. NinoCut WASM renders one deterministic f32 RGBA8 path for every option. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| soft_window | Warm soft window light from the upper left screened onto the image. | `{"light_blend":"Screen","brightness":1.2,"displacement":0,"blur":35,"gels":"Warm","color":"#ffffff","ls_blend":"Multiply","opacity":90,"aspect":1,"radius":30,"falloff_radius":45,"falloff":45,"position":[0.25,0.2],"scale":[1.2,1],"rotate":0,"matte_extract":"Luminance","matte_position":50,"matte_range":100,"matte_blur":0}` |
| sunset_wrap | Tungsten light wrapped around saturated foreground edges. | `{"light_blend":"Screen","brightness":1.5,"displacement":45,"blur":25,"gels":"Tungsten","color":"#ffd0a0","ls_blend":"Screen","opacity":85,"radius":35,"falloff_radius":40,"falloff":40,"position":[0.8,0.3],"matte_extract":"Saturation","matte_position":40,"matte_range":80,"matte_blur":10}` |
| neon_kicker | Magenta rim kicker light with tight falloff and rotated ellipse. | `{"light_blend":"Add","brightness":1.8,"displacement":20,"blur":10,"gels":"Magenta","color":"#ffffff","ls_blend":"Lighten","opacity":100,"aspect":0.6,"radius":25,"falloff_radius":20,"falloff":70,"position":[0.9,0.6],"scale":[1,1],"rotate":25,"matte_extract":"Luminance","matte_position":55,"matte_range":70,"matte_blur":15}` |
| moon_fill | Cool moonlight fill limited to average-brightness areas. | `{"light_blend":"Screen","brightness":0.7,"displacement":0,"blur":45,"gels":"Moonlight","color":"#ffffff","ls_blend":"Screen","opacity":100,"aspect":1,"radius":40,"falloff_radius":55,"falloff":50,"position":[0.3,0.25],"matte_extract":"Average","matte_position":50,"matte_range":100}` |
| hard_spot | Crisp daylight spot with no blur, Shape Only blend. | `{"light_blend":"Add","brightness":2,"displacement":0,"blur":0,"gels":"Daylight","color":"#ffffff","ls_blend":"Shape Only","opacity":100,"aspect":1,"radius":15,"falloff_radius":10,"falloff":50,"invert":false,"position":[0.5,0.5],"rotate":0}` |
| subtract_shadow | Subtracts a soft elliptical light to create a shadow/falloff. | `{"light_blend":"Subtract","brightness":1.2,"displacement":0,"blur":30,"gels":"None","color":"#ffffff","ls_blend":"Shape Only","opacity":100,"aspect":1,"radius":35,"falloff_radius":40,"falloff":55,"position":[0.5,0.55],"matte_extract":"Luminance","matte_position":30,"matte_range":60}` |
| invert_flare | Inverted cool light source (vignette-like flare) screened over the image. | `{"light_blend":"Screen","brightness":0.9,"displacement":0,"blur":20,"gels":"Cool","color":"#ffffff","ls_blend":"Shape Only","opacity":80,"aspect":1,"radius":20,"falloff_radius":50,"falloff":30,"invert":true,"position":[0.5,0.5]}` |
| light_view | Shows the colored warm light source (View = Light). | `{"view":"Light","brightness":1,"gels":"Warm","color":"#ffffff","blur":0,"position":[0.3,0.3],"radius":30,"falloff_radius":40,"falloff":50}` |

## Inputs and output

Implicit `source` only (no extra inputs). `rgba8`, `dimensions: same`, premultiplied RGBA. Source alpha is preserved unchanged in all views.

## Caps, approximations, and fuel

- **Control subset**: the vendor documents 72 controls across Light, Light Source, Transform, Matte and GPU Rendering groups. This remake implements the light creation path (Light Group, Light Source Group, Position/Scale/Rotate, Matte Group, Views, GPU Rendering) and intentionally omits Crop, Corner Pin, Shear X/Y, Anchor X/Y, the Filter resampling menu and extra View sub-modes; it does not fake them.
- **Light model**: the vendor's internal light-source and blur math is undocumented. This remake uses an analytic rotated ellipse with smoothstep radial falloff, a single 5-tap cross blur and luminance-gradient displacement (36 px max) as clean-room approximations.
- **Matte Blur**: approximated by widening the matte band transition (`soft = max(0.02, 0.6 * Blur/100)`) instead of a spatial blur, so it costs zero taps. Matte Position/Range semantics (band around Position, Range = full-band half-width, default 50/100 = full frame) are clean-room choices.
- **Gels palette**: all eleven gel entries (None plus ten tints) are clean-room RGB multipliers, not vendor gel data.
- **Add/Subtract/Difference**: Subtract and Difference share the absolute-difference behavior described for the vendor Subtract mode ("subtracts either the blend color from the base color or the base color from the blend color, depending on which has the greater brightness value").
- **Displacement**: gradient estimated from right and down neighbours with nearest sampling; when the displaced sample lands off-frame it is clamped. Transparent pixels have zero gradient contribution.
- **GPU Rendering**: compatibility enum only; every option uses the same deterministic f32 RGBA8 path.
- **Fuel**: 1 rgba32f pass + final shader. Pass `relight_light`: 0 extra source taps when Displacement = 0; when Displacement > 0 it adds 8 nearest neighbour channel reads (right/down RGBA) + 4 bilinear displaced reads. Final shader: 1 pass read at Blur = 0, else 5 pass reads (1 channel) for the 5-tap cross blur. No loops; bounded constant work per pixel.
