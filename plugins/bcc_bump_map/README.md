# BCC Bump Map

NinoCut MainFX effect `com.themikudev.mainfx.bcc_bump_map` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Bump Map** (BCC Art Looks), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented purpose of BCC Bump Map is to create three-dimensional detail on an image from its luminance information: each pixel's luminance determines height (brighter = higher), the generated bump map can be offset, rotated, scaled and tiled, and lit by Point, Distance or Spot lights with ambient, diffuse and specular controls.

### Clean-room model

1. **Input / placement**: premultiplied RGBA. Texture coordinate from offset, rotation and scale about the image centre:
   `tx = cx + (dx*cos a + dy*sin a)/sx`, `ty = cy + (-dx*sin a + dy*cos a)/sy` with `dx = x+0.5 - offset_x*width - cx`, `dy = y+0.5 - offset_y*height - cy`, `a = rotation`, `sx = scale_x/100`, `sy = lock_to_scale_x ? sx : scale_y/100`. Samples beyond the frame follow **Tiling Style**: `Repeating` = periodic repeat (wrap 1), `Symmetric` = mirror tiling (wrap 2). (The public docs table swaps the two descriptions; the clean-room uses the standard meaning of the option names.)
2. **Height field**: 3 nearest luma taps at `(tx, ty)`, `(tx + step, ty)`, `(tx, ty + step)` where `step = 1 + bump_smoothness/100 * 3` px (1..4 px baseline acts as the smoothness control with no extra taps). Luma = `clamp(0.2126R + 0.7152G + 0.0722B, 0, 1)` of the sampled premultiplied RGB (identical to straight on opaque footage).
3. **Normals**: forward differences `gx = (hR - hC)/step`, `gy = (hD - hC)/step`; `N = normalize(-gx*H, -gy*H, 1)` with `H = bump_height/100 * 6.0`.
4. **Albedo**: with **Use Texture Color** off, grayscale luma `hC`; on, the center texel un-premultiplied by its sampled alpha (black when alpha = 0).
5. **Lighting** (image-height units, plane z = 0, viewer at z = 1.2 above the image centre):
   - **Point**: light at `(light_x*aspect, light_y, light_z)`; direction from pixel to light; attenuation `1/(1 + 0.15*d^2)`.
   - **Distance**: constant direction from the image centre toward `(light_x*aspect, light_y, light_z)`; attenuation 1.
   - **Spot**: Point behaviour times a cone aimed from the light position at `(spot_x*aspect, spot_y, 0)`: `smoothstep(cos(outer), cos(inner), cosAngle)` with `outer = spotlight_angle`, `inner = outer*(1 - spotlight_falloff/100)` (step edge when falloff = 0).
   - `diffuse = max(N·L, 0) * diffuse_intensity/100 * attenuation * light_intensity/100`.
   - Specular: Blinn-Phong `spec = pow(max(N·H, 0), shininess) * specular_intensity/100 * attenuation * light_intensity/100`, `H = normalize(L + V)`; highlight color = `mix(light_color, white, white_in_specular/100)`.
   - Result = `albedo*ambient_intensity/100 + albedo*diffuse*light_color + highlight*spec`. `light_intensity` scales diffuse and specular and also the attenuation/spot term; `bump_height = 0` yields a flat normal.
6. **Apply**: result clamped to 0..1 is blended with the source pixel by **Apply Mode** (Normal, Multiply, Screen, Overlay, Add, Soft Light) weighted by `apply_mix/100`; then **Opacity** `opacity/100 * mask` blends it over the source; **Mix with Original** blends toward the source; RGB is re-premultiplied by source alpha.
7. **Source Alpha**: one mask switch covers the documented Use Alpha / Source Alpha checkboxes. When on, pixels with alpha <= 0.0001 pass through untouched (early-out before any sampling); otherwise `mask = alpha`. On opaque footage the mask is 1 everywhere.

All numeric constants (6.0 height gain, step baseline, attenuation 0.15, viewer distance 1.2, cone mapping, blend set) and the merged Source Alpha switch are clean-room approximations. **Omitted documented controls**: separate Image Layer/Position/Scale/Image Rotation/Image Opacity (second surface layer), Edge Source layers, PixelChooser/Mocha, Compare Mode, Beat Reactor and GPU Rendering.

## Parameters

| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| offset_xy | vec2 | [0, 0] | frame fraction | Position of the bump map. |
| rotation | float | 0 | -180..180 deg | Rotation about the image centre. |
| bump_height | float | 35 | 0..100 % | Gradient multiplier = value/100 * 6.0. |
| bump_smoothness | float | 20 | 0..100 % | Widens the gradient baseline 1..4 px. |
| tiling_style | enum | "Symmetric" | Symmetric, Repeating | Mirror vs periodic tiling. |
| lock_to_scale_x | bool | true | - | Link Scale Y to Scale X. |
| scale_x / scale_y | float | 100 / 100 | 10..400 % | Texture scale. |
| light_type | enum | "Point" | Point, Distance, Spot | Light model. |
| light_xy | vec2 | [0.35, 0.25] | frame fraction | Light position. |
| light_z | float | 1 | 0.05..10 | Light depth (image heights). |
| light_intensity | float | 100 | 0..400 % | Overall light multiplier. |
| light_color | color | "#ffffff" | - | Light color. |
| spot_xy | vec2 | [0.5, 0.5] | frame fraction | Spot aim point. |
| spotlight_angle | float | 30 | 1..89 deg | Spot outer cone half-angle. |
| spotlight_falloff | float | 50 | 0..100 % | Spot edge softness. |
| use_texture_color | bool | false | - | Shade texture colors instead of luma gray. |
| white_in_specular | float | 50 | 0..100 % | White mix in the specular highlight. |
| ambient_intensity | float | 20 | 0..100 % | Ambient light amount. |
| diffuse_intensity | float | 80 | 0..100 % | Diffuse light amount. |
| specular_intensity | float | 50 | 0..100 % | Specular highlight amount. |
| shininess | float | 30 | 1..100 | Specular exponent. |
| source_alpha | bool | false | - | Mask the filter by source alpha (Use Alpha / Source Alpha). |
| opacity | float | 100 | 0..100 % | Texture opacity over the source. |
| apply_mode | enum | "Normal" | Normal, Multiply, Screen, Overlay, Add, Soft Light | Blend of lit result with source. |
| apply_mix | float | 100 | 0..100 % | Mix of Apply Mode with Normal. |
| mix_with_original | float | 0 | 0..100 % | 0 = filtered result, 100 = source. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| brushed_metal | Glossy metal relief. | height 35, smooth 10, specular 80, shininess 60, texture color |
| paper_emboss | Soft matte paper emboss. | height 25, smooth 30, specular 20, shininess 12 |
| spotlight_relief | Spotlit relief from upper left. | Spot, angle 25, falloff 60, height 45 |
| distant_sun | Parallel distant sunlight. | Distance, light_xy [0.85, 0.2], height 40 |
| tiled_relief | Rotated 150% repeating tiles. | scale 150, Repeating, rotation 20, height 50 |
| glossy_plastic | Strong white specular. | specular 100, shininess 80, white 90 |
| multiply_relief | Relief multiplied over source. | Multiply, apply_mix 60, height 30 |

## Fuel budget and verified limits

The SDK 1.8.0 per-call fuel budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. The default path uses **3 nearest luma taps = 9 scalar input fetches per pixel** (center RGB for height/albedo, RGB at +step X, RGB at +step Y), plus one alpha fetch when Use Texture Color is on, in a single pass with no loops, buffers, passes or extra inputs. When Source Alpha is on, fully transparent pixels early-out before any sampling. Because 9 scalar fetches with lighting math is the heaviest kernel of this plugin group, HD/4K renders sit closest to the per-pixel budget; keep `use_texture_color` off, `source_alpha` on for matted footage, and avoid stacking extra effects if a host reports `plugin.fuel_exhausted`. Build validation with SDK 1.8.0 `Build.exe --check` / build passes; render validation is performed by the suite harness.
