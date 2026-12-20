# EmbossShiny

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_embossshiny` (vendor Boris FX Sapphire 2027, category Embossing, plug-in identifier `S_EmbossShiny`). Clean-room remake implemented only from public documentation and paraphrased research notes (`research/parts/third_sapphire.md`, Boris FX Sapphire AE documentation for EmbossShiny). No Boris FX source code, binaries, presets or assets were copied or used.

## Behavior

Embosses the Source clip using the brightness of Bumps as a relief map, with a lighting model that adds specular-reflection highlights (Blinn-Phong) on top of diffuse shading. The documented effect-specific controls are Light Dir, Brightness, Light Color, Bumps Scale, Bumps Threshold, Bumps Smooth, Subpixel Smooth, Hilight Brightness, Hilight Size, Blur Matte, Invert Matte, Matte Use, Opacity, Crop Top/Bottom/Left/Right and Show Light Dir. Shared host-UI controls (Load/Save Preset, Mocha mask suite) are host features and not implemented; `show_light_dir` is an inert compatibility toggle.

## Clean-room math and approximations

The official documentation lists controls, defaults and modes but not the internal formulas. The following math is exact for this plugin and chosen clean-room, so results are an approximation rather than pixel-identical to Sapphire:

1. **Bump height** (`esh_bump_prep`): with `use_bumps_input` off the height is the source's straight Rec.709 luminance; on uses the `bumps` input's straight Rec.709 luminance. `h = max(luma - bumps_threshold, 0)`.
2. **Bumps Smooth** (`esh_smooth_h`, `esh_smooth_v`): separable 5-tap Gaussian with sigma = `bumps_smooth` px and weights `exp(-0.5*k^2)`, `k = -2..2`, normalized. `subpixel_smooth` on samples taps bilinearly; off rounds tap offsets to integer pixels (nearest). At sigma <= 0.0001 the pass copies the center tap.
3. **Slope and normal** (shader): central differences `bx = 0.5*(h(x+1,y)-h(x-1,y))`, `by = 0.5*(h(x,y+1)-h(x,y-1))`, `n = normalize(-bx*g, -by*g, 1)` with `g = bumps_scale * 4.0`.
4. **Diffuse** (shader): light vector `L = normalize(light_dir.x, light_dir.y, 0.35)`; `shade = clamp(dot(n, L) / max(L.z, 0.001), 0, 2)`, so flat surfaces shade to 1.
5. **Specular highlight** (shader): Blinn-Phong with half vector `H = normalize(L + (0, 0, 1))`; `spec = hilight_brightness * pow(max(dot(n, H), 0), 8 / max(hilight_size, 0.1))`; lighting `illum = shade + spec`. This exponent mapping mirrors the clean-room EmbossGlass family; the original Sapphire specular model is undocumented.
6. **Color and opacity**: `result = straight_source * illum * brightness * light_color`, handled per `opacity`: Normal unpremultiplies the RGBA8 input, embosses and premultiplies by input alpha; As Premult uses the premultiplied channels directly and keeps alpha; All Opaque uses channels directly and outputs alpha 1.
7. **Matte** (when `use_matte` is on and a `matte` input is present): coverage = Luma (Rec.709 of straight RGB) or Alpha, a 5-tap cross Gaussian of radius `blur_matte` px when positive, optionally inverted; the final pixel is `mix(original premultiplied source, embossed pixel, coverage)`.
8. **Crop**: pixels outside [crop_left, width-1-crop_right] x [crop_top, height-1-crop_bottom] are transparent black.

## Parameters

See `marketplace.json` for types, defaults, bounds, labels, groups and descriptions. Groups: Lighting (`light_dir`, `brightness`, `light_color`), Bumps (`bumps_scale`, `bumps_threshold`, `bumps_smooth`, `subpixel_smooth`, `use_bumps_input`), Highlights (`hilight_brightness`, `hilight_size`), Matte (`use_matte`, `blur_matte`, `invert_matte`, `matte_use`), Output (`opacity`), Crop (`crop_top/bottom/left/right`), Widgets (`show_light_dir`).

## Inputs and output

- Optional `bumps` (role map) and `matte` (role matte) via `--effect-input bumps=<png>` / `--effect-input matte=<png>`. Missing optional inputs sample as 0, so use the `use_bumps_input` / `use_matte` switches.
- Output: single `rgba8`, dimensions `same`, premultiplied RGBA.

## Presets

`documented_defaults`, `wet_chrome`, `soft_gold_gloss`, `deep_emboss_glint`, `cool_side_sheen`, `bumps_map_relief`, `matte_luma_glossy`, `opaque_fast_crop`.

## Performance and fuel

Three rgba32f passes (bump prep + two 5-tap blur passes; at `bumps_smooth <= 0.0001` the blur passes copy one tap) and a single-sample shader with one `pow`. Cost is constant per pixel apart from the optional 5-tap matte cross blur and does not depend on frame index. No noise, no state. Not runtime-render-verified in this authoring pass; built with SDK 1.8.0.
