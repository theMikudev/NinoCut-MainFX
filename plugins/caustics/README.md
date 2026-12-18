# Caustics

NinoCut MainFX effect `com.themikudev.mainfx.caustics`, a clean-room, deterministic 1:1 remake of the After Effects 27.0.1 Simulation -> Caustics effect (`fx-native-caustics`). Implemented from public documentation only (no vendor source code); where the consulted documentation leaves formulas, option enumerations or defaults undocumented, clean-room math and defaults are chosen and documented below.

Caustics simulates the bright light patterns at the bottom of a body of water caused by refraction through the water surface. A Water Surface layer supplies a luminance height map (white high, black low), the Bottom layer is distorted by refraction and lit by lensing caustics, and an optional Sky layer plus a tinted water surface are blended on top according to Surface Color / Surface Opacity.

## Inputs

| Input | Role | Required | Behavior |
| --- | --- | --- | --- |
| `source` | implicit | yes | Used as the Bottom layer whenever the optional `bottom` input is absent or transparent (alpha <= 0.001) at the sampled point. Its alpha channel is ignored (colors are unpremultiplied; transparent pixels read as black), matching the documented "Caustics ignores masks and alpha channels". |
| `bottom` | image | no | Bottom layer image distorted by refraction and lit by caustics (`--effect-input bottom=<png>`). |
| `water_surface` | map | no | Water Surface height map (`--effect-input water_surface=<png>`). Driver is luminance `0.2126 R + 0.7152 G + 0.0722 B` of the unpremultiplied sample. When absent (alpha <= 0.001 at the pixel) a deterministic procedural wave field is evaluated instead. |
| `sky` | image | no | Sky layer seen when Surface Opacity > 0 (`--effect-input sky=<png>`). When absent (alpha <= 0.001) a procedural gray gradient sky (derived from Light Color/Surface Color) is used. |

Extra inputs cannot be resized in NinoCut; supply them at the layer dimensions (e.g. 64x64 for a 64x64 layer). All image inputs are sampled bilinearly.

## Behavior and formulas

All geometry is per pixel in layer pixel coordinates (pixel centers at integers 0..width-1 / 0..height-1). Output is RGBA8, same dimensions, always **opaque** (`alpha = 1`), RGB clamped 0..1.

### Water surface height field

- `d = 1 + 24 * smoothing/100` pixels (Smoothing maps to a wider finite-difference stencil, low-pass filtering the surface and rounding the waves; high values eliminate detail).
- Centered height samples `h(X,Y) = L(X,Y) - 0.5` are read at `(x,y)`, `(x-d,y)`, `(x+d,y)`, `(x,y-d)`, `(x,y+d)` (Water Surface, bilinear, clamped; procedural fallback `0.5 + 0.22 sin(px*k*2.1 + 1.3 sin(py*k*1.3)) + 0.14 sin((0.7 px + py)*k*2.9 + 0.8) + 0.08 cos((px - 1.2 py)*k*3.7)` with `k = 2*pi/max(width,height)`).
- Height in pixel units: `H = (L - 0.5) * wave_height * 100`.
- Slopes in pixel/pixel: `gx = (hR - hL)/(2d) * wave_height * 100`, `gy = (hD - hU)/(2d) * wave_height * 100`.
- Lens curvature (Laplacian) in pixel/pixel^2: `lap = (hL + hR + hU + hD - 4 hC)/d^2 * wave_height * 100`.
- **Refraction factor** `kf = water_depth * (refractive_index - 1) * 0.1` (zero at refractive index 1, so no distortion). Bottom lookup offset: `refr = (-gx*kf, -gy*kf)` pixels. Deeper water and higher refractive index increase distortion; shallow water distorts only moderately.
- Water surface normal (image space x right, y down, z toward viewer): `N = normalize((-gx*na, -gy*na, 1))` with `na = water_depth * (refractive_index - 1) * 0.005`.

### Shared lighting

Light world position for point lights: `(light_position.x*(width-1), light_position.y*(height-1), light_depth)` in image space with +z toward the viewer. Positive Light Depth is in front of the layer; negative depth moves the light behind the layer.

- **Distant Source**: unit direction `L = normalize((2*light_position.x-1, 2*light_position.y-1, clamp(light_depth/500, -4, 4)))` used everywhere (parallel rays). Default position [0.5,0.5], depth 500 gives `L = (0,0,1)`.
- **Point Source** and **First Comp Light** (clean-room fallback — NinoCut has no composition lights): `L = normalize(light_world - (x, y, 0))`.
- Viewer `V = (0,0,1)`; `ndl = max(dot(N,L), 0)`; `H = normalize(L + V)`; `ndh = max(dot(N,H), 0)`; `exp = 2 + 126*(highlight_sharpness/100)^2`.
- `sh = ambient_light + diffuse_reflection * ndl`; `sp = specular_reflection * ndh^exp`.

### Caustics (lensing light concentrations)

- `focus = clamp(1 / max(1 - kf * lap, 0.2), 0.25, 5)` — inverse area magnification of the refraction map: convex/concave wave curvature concentrates light (focus > 1, bright filaments) or spreads it (focus < 1, dark troughs).
- When **Render Caustics** is on and `caustics_strength > 0.001`: `caust = clamp(1 + caustics_strength * (focus - 1), 0, 8)`; otherwise `caust = 1` (the bottom is distorted but no lighting effect is rendered, matching the documented behavior when no Caustics Strength is set).
- Bottom light factor: `light_intensity * (sh * caust + sp)`; bottom RGB = straight bottom RGB * light_color * that factor.

### Bottom addressing, scaling, repeat and blur

- **If Layer Size Differs (Bottom)** (clean-room interpretation; NinoCut cannot read extra-input dimensions): `Center` scales about the layer center: `q = center + (p - center)/s`; `Stretch` forces `s = 1.0` (input fills the layer); `Top Left` anchors scaling at the layer corner: `q = p/s`, where `s = clamp(bottom_scaling, 0.05, 4)`.
- Refraction is applied in scaled bottom space: lookup coordinate `(bx, by) = q + refr / s`.
- **Repeat Mode (Bottom)**: `Once` clamps at the input edge (wrap 0), `Tiles` repeats the input (wrap 1), `Reflected` mirrors at edges (wrap 2). Sample filter is bilinear.
- **Blur**: effective radius `r = clamp(blur, 0, 20) * clamp(0.25 + water_depth*0.015, 0.25, 4)` pixels, so blur grows with water depth. When `r <= 0.05` a single bilinear tap is used; otherwise 5 weighted taps (center 0.4, four cross neighbors at ±r weight 0.15 each). Bottom samples fall back to `source` at the same coordinate when `bottom` is absent or transparent at that tap.
- Bottom colors are unpremultiplied by the blurred alpha: `straight = sum(weight * premult) / max(sum(weight * alpha), 0.001)`.

### Surface, Sky and final composite

`so = clamp(surface_opacity, 0, 100) / 100`.

- **Sky** (sampled only when `so > 0.0005`): same scaling/anchor/wrap model as the bottom with `sky_scaling`, `sky_if_layer_differs`, `sky_repeat_mode`. Its lookup coordinate is offset by `refr * convergence / s`, so Convergence controls how strongly the waves distort the sky (0 = undistorted, 1 = same offset as the bottom). Sampled straight sky RGB is multiplied by `sky_intensity`. When the sky input is absent, a procedural gray gradient `skyv = (0.55 + 0.45*(1 - y/(height-1))) * sky_intensity` is used.
- **Surface tint**: `surface_lit = surface_color * light_color * light_intensity * (sh + sp)`.
- **Final composite**: `out = mix(bottom_lit, sky * surface_lit, so)`, clamped 0..1, alpha = 1.
  - `so = 0`: clear liquid; output is the refracted, caustic-lit bottom only.
  - Intermediate `so`: milky blend of lit surface/sky over the bottom; raising Light Intensity brightens the milky surface.
  - `so = 1`: the bottom is fully hidden and the sky (distorted by Convergence) is shown tinted by Surface Color (set Surface Color to #ffffff for an untinted sky reflection).
- **Two-pass caustics workflow** (documented by Adobe): render with Render Caustics on and Surface Opacity 0 (e.g. preset `caustics_only_pass`); then feed that output into a second Caustics effect as its source/bottom with Render Caustics off and Surface Opacity for the final surface blend.

### Clean-room defaults and approximations

- Defaults not specified by the consulted docs: `surface_color` #2f7fa8, `surface_opacity` 0, `caustics_strength` 1, `wave_height` 1, `smoothing` 0, `water_depth` 50, `light_depth` 500, `ambient_light` 0, `diffuse_reflection` 1, `specular_reflection` 0.25, `highlight_sharpness` 50, `sky_intensity` 1, `convergence` 0.5, `bottom_scaling`/`sky_scaling` 1, `blur` 0, `render_caustics` true. Documented defaults honored: `refractive_index` 1.2, Repeat Mode "Once" options, Surface Opacity 0 clear / 100% sky, Caustics Strength 0 = distortion only.
- "If Layer Size Differs" options are not enumerated in the consulted docs; the clean-room enum Center / Stretch / Top Left controls the scaling anchor (inputs are always addressed in layer coordinates because NinoCut cannot query extra-input dimensions).
- First Comp Light falls back to Point Source controls (no composition light layers exist in a NinoCut plugin).
- Smoothing is a clean-room stencil widening (gradient half-width `d`) instead of an explicit Gaussian blur pass.
- Caustics lensing uses the Laplacian curvature formula above (geometric-optics approximation), capped to focus 0.25..5 and caustic factor 0..8.

### Fuel / caps

- Water sample locations: 5 (center + 4 stencil). Bottom sample locations: 1 (blur off) or 5 (blur on, 5-tap cross). Sky: 1 tap when Surface Opacity > 0, else 0. Total <= 11 bilinear sample locations per pixel, all loops fixed (no unbounded iteration), closed-form and deterministic. Note the bottom tap loop runs 4 alpha probes + 4 RGB taps per tap and alpha+RGB = 5 channel calls per tap when only one channel set is needed, still <= ~25 channel-sample calls typical.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| light_type | enum | "Distant Source" | Distant Source, Point Source, First Comp Light | Distant parallel light, point light at Light Position/Depth, or First Comp Light (clean-room: falls back to Point Source controls). |
| light_intensity | float | 1 | 0..10 (x) | Power of the light; brightens bottom and surface shading. |
| light_color | color | "#ffffff" | color | Color of the light falling on the water and bottom. |
| light_position | vec2 | [0.5,0.5] | normalized vec2 (0..1) | Normalized (0..1) light position in x,y space. |
| light_depth | float | 500 | -10000..10000 (px) | Light position in z space; negative numbers move the light behind the layer. |
| ambient_light | float | 0 | 0..2 (x) | Even illumination added to shading; 1 with other light terms at 0 makes the scene fully lit. |
| diffuse_reflection | float | 1 | 0..2 (x) | Form-defining shading from the angle between the water normal and the light. |
| specular_reflection | float | 0.25 | 0..2 (x) | Viewer-dependent highlight reflection of the light (animatable; raise over time for glints). |
| highlight_sharpness | float | 50 | 0..100 | Shininess of the specular highlight; higher values give a tighter reflection. |
| bottom_scaling | float | 1 | 0.05..4 (x) | Size of the bottom layer relative to the layer; values below 1 expose tiling according to Repeat Mode. |
| bottom_repeat_mode | enum | "Once" | Once, Tiles, Reflected | How a scaled-down bottom layer repeats: Once clamps, Tiles repeats, Reflected mirrors at tile edges. |
| bottom_if_layer_differs | enum | "Center" | Center, Stretch, Top Left | Clean-room addressing mode: Center scales about the layer center, Stretch forces scale 1.0 filling the layer, Top Left anchors scaling at the layer corner. NinoCut cannot read input dimensions. |
| blur | float | 0 | 0..20 (px) | Blur applied to the refracted bottom layer (0 = sharp); scaled by water depth. Implemented as a 5-tap weighted cross when above 0. |
| render_caustics | bool | true | bool | Enables the caustics lighting/shading pass. Turn off to composite the distorted bottom without caustic light concentrations. |
| wave_height | float | 1 | 0..10 (x) | Relative height of the waves derived from the Water Surface luminance height map; higher makes steeper waves and stronger displacement/caustics. |
| smoothing | float | 0 | 0..100 (%) | Roundness of the waves: gradient stencil half-width d = 1 + 24*(smoothing/100) pixels, low-pass filtering the water surface. |
| water_depth | float | 50 | 0..1000 (px) | Depth of the water; larger values distort the bottom and concentrate caustics much more strongly. |
| refractive_index | float | 1.2 | 1..3 (index) | How strongly light bends through the liquid: 1 = no distortion, 1.2 approximates water, higher adds distortion. |
| surface_color | color | "#2f7fa8" | color | Color/tint of the water surface (clean-room default). |
| surface_opacity | float | 0 | 0..100 (%) | How much of the bottom is hidden by the surface/sky: 0 = clear liquid showing only the distorted bottom, 100% = bottom fully hidden and sky/surface color shown, intermediate values give a milky blend. |
| caustics_strength | float | 1 | 0..10 (x) | Intensity of the caustic light concentrations on the bottom; 0 or Render Caustics off distorts the bottom without rendering caustic lighting. |
| sky_scaling | float | 1 | 0.05..4 (x) | Size of the sky layer relative to the layer. |
| sky_repeat_mode | enum | "Once" | Once, Tiles, Reflected | How a scaled-down sky layer repeats: Once clamps, Tiles repeats, Reflected mirrors. |
| sky_if_layer_differs | enum | "Center" | Center, Stretch, Top Left | Clean-room sky addressing mode: Center scales about the layer center, Stretch forces scale 1.0, Top Left anchors at the corner. |
| sky_intensity | float | 1 | 0..2 (x) | Opacity/intensity of the sky layer. |
| convergence | float | 0.5 | 0..2 (x) | Extent to which the waves distort the sky; 0 = undistorted sky, 1 = same refraction offset as the bottom. |

## Presets

| Preset | Description |
| --- | --- |
| clear_pool | Clear water (Surface Opacity 0): refracted bottom with refractive index 1.33 and caustics strength 1.2. |
| sunlit_shallows | Bright shallow water with a light surface tint, soft bottom blur and stronger caustic highlights. |
| tropical_lagoon | Milky turquoise surface over a tiled, scaled-down bottom with stronger refraction and sky convergence. |
| rough_sea_tiles | Steep waves, deep water, heavy caustics and blur over a tiled bottom under a point light. |
| sky_reflection | Opaque water surface (Surface Opacity 100%) reflecting the distorted sky with white surface color and no caustics. |
| caustics_only_pass | Isolated caustic shading pass (Surface Opacity 0, Render Caustics on, strength 3.0) for feeding a second Caustics effect as Bottom. |

## Testing

```powershell
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\caustics' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\caustics' --json
$env:NINOCUT_PLUGIN_ROOT='D:\fx\ninocut-fx-test\wave1\caustics\root'
& 'D:\fx\ninocut-sdk-v1.5.1\cli\NinoCut-Portable.exe' render start project.json --output out.png --frame 0 --effect-plugin com.themikudev.mainfx.caustics --effect-preset clear_pool --effect-input bottom=bottom.png --effect-input water_surface=water.png --effect-input sky=sky.png --session-id wave-caustics --json
```
