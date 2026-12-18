# CC Hair

NinoCut MainFX clean-room remake of **CC Hair** (`com.themikudev.mainfx.cc_hair`, After Effects Simulation / Cycore CC effect). It grows procedural particles-as-filaments (hair, threads, fibers) from follicles distributed over the source layer, uses an optional height-map layer to steer hair-fall direction, and renders each strand with cylindrical lighting and shading.

## Input

- `hairfall_map` (role `map`, optional): the "Map Layer" height field, supplied with `--effect-input hairfall_map=<image>`. Bright = high, dark = low (after the selected Map Property channel is extracted). Slopes make hair lean away from high points (downhill), matching the documented cone example (radial ramp bright center to dark rim pushes hair radially outward). A flat map or a missing map gives zero slope, so hair only falls under Weight/droop. Author the map at layer size; it is sampled in layer pixel coordinates with clamped edges.
- **Mask:** the source layer's alpha is the hair-generating mask. Follicles only grow where source alpha at the root is opaque (`smoothstep(0.35, 0.65, alpha)`); with an opaque source hair grows everywhere, matching the "with no mask, hair grows everywhere" rule. The hair layer and the source are the same NinoCut input.

## Behavior

- **Follicles:** one jittered follicle per cell of a pixel-space lattice. Cell size `C = clamp(18 * sqrt(50 / Density), 3, 64)` pixels (Density 50 -] 18 px, 80 -] 14.2 px, 200 -] 9 px). Each follicle has a deterministic root, length/ thickness variation (`0.78..1.22` x Length, `0.75..1.25` x Thickness) and a straight-to-drooping quadratic strand path.
- **Length / Thickness / Weight / Constant Mass:** a strand of length `L` follows `s in [0,1]`: `p(s) = root + L*(lean_x*s, lean_y*s + droop*s^2)`. Droop = `Weight/100 * mass * 0.9`, where `mass = clamp((L/30)*(T/2), 0.1, 4)`; this couples Length and Thickness to relative weight, as documented. With `Constant Mass` enabled, `mass = 1` regardless of Length/Thickness, so animating Length grows the hair along a static path instead of bending it down.
- **Hairfall Map:** `Map Property` extracts Red, Green, Blue, Alpha, Luminance (`0.2126 R + 0.7152 G + 0.0722 B`), Lightness (`(max+min)/2`), Hue (HSV / 360) or Saturation (HSV) from `hairfall_map`. `Map Softness` blurs it with a separable 3-tap Gaussian (weights 0.25/0.5/0.25, spacing = Softness px). `Add Noise` adds deterministic 2D value noise (`noise2` at 0.16 cycles/px, amplitude `1.6*Add Noise/100`) to the softened height field **after** Map Softness, before central-difference gradients. `Map Strength` scales the downhill lean vector `(-dH/dx, -dH/dy) * Map Strength/100 * 14`, clamped to unit length.
- **Color / Color Inheritance / Opacity:** strand base color is `mix(Color, inherited, Color Inheritance/100)`, where `inherited` is the straight (unpremultiplied) source pixel color at the follicle root. Each strand's coverage is tapering: radius `r(s) = max(0.25, T/2 * (1 - 0.55*s))` with a 0.75 px anti-aliased edge; final coverage is multiplied by the root mask and `Opacity/100`.
- **Light & Shading:** a single internal distant light (there is no AE Lights option, as documented): `L = normalize(cos(dir), sin(dir), h)` with `dir = radians(Light Direction)` and `h = Light Height / max(1, 0.5*max(W,H))`; negative Light Height lights from behind. The strand is treated as a cylinder: across-strand parameter `q in [-1,1]` gives normal `N = (perp_x*q, perp_y*q, sqrt(1-q^2))` where `perp` is the screen-space normal of the strand tangent. `ndl = max(N·L,0)`, `ndh = max(N·Hh,0)` with `Hh = normalize(L+(0,0,1))`, specular exponent `p = 2 + 128*(1-Roughness/100)^2`. Lit color = `clamp(base*(Ambient/100 + Diffuse/100*ndl) + (Specular/100)*ndh^p*0.65, 0, 1)`. This creates the documented depth/texture across each strand; Roughness is the opposite of AE Shininess as documented.
- **Compositing / Alpha:** strands are composited front-to-back with over-accumulation (`acc = strand*cov + acc*(1-cov)`), then the result is placed over the original premultiplied source (`out = hair + source*(1-hairAlpha)`). Output is `rgba8`, same dimensions, premultiplied RGBA. Hair alpha extends only where strands are drawn; source alpha is preserved where no strand covers it.

## Formula summary

- `C = clamp(18*sqrt(50/Density), 3, 64)` px.
- Root = `((ci + 0.15 + 0.70*hash3(ci+3.7, cj+8.3, 11))*C, (cj + 0.15 + 0.70*hash3(ci+19.1, cj+5.9, 37))*C)`.
- Per-follicle variation: `Lv = L*(0.78+0.44*hash3(ci+7.1, cj+13.9, 53))`, `Tv = T*(0.75+0.5*hash3(ci+29.3, cj+2.7, 71))`.
- Flow field pass: `H' = blur(H, Softness) + noise`, `flow = (-dH'/dx, -dH'/dy)`; shader lean = `flow * MapStrength * 14` clamped to length 1.
- Strand path evaluated as 4 quadratic segments with closest-point distance; coverage `clamp((r - d)/max(0.75, 0.35*r) + 0.5, 0, 1) * mask * Opacity`.
- Shading as above; final premultiplied over-composite over the source.

## Params

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| length | float | 30 | 1..120 (pixels) | Hair length. Together with Thickness it affects relative weight unless Constant Mass is on. |
| thickness | float | 2 | 0.2..20 (pixels) | Strand radius scale (world radius = Thickness/2 at root, tapering toward tip). Values below 1 can alias; raise Density and lower Opacity. |
| weight | float | 35 | 0..100 (percent) | Relative weight / droop; higher values bend hair down more. Animate for bounce. |
| constant_mass | bool | false | bool | Overrides mass = 1 so Length animates along a static path instead of changing droop. |
| density | float | 80 | 1..200 | Follicle density; sets cell size C = clamp(18*sqrt(50/Density), 3, 64) px. |
| map_strength | float | 25 | 0..100 (percent) | How strongly the Map Layer height slope steers hair-fall direction. |
| map_property | enum | "Luminance" | Red, Green, Blue, Alpha, Luminance, Lightness, Hue, Saturation | Channel of hairfall_map used as the height field. |
| map_softness | float | 6 | 0..50 (pixels) | Blur radius of the height map (separable 3-tap Gaussian). |
| add_noise | float | 10 | 0..100 (percent) | Deterministic value noise added to the height map after Map Softness, making hair fall more randomly. |
| color | color | "#8b5a2b" | color | Hair strand color. |
| color_inheritance | float | 25 | 0..100 (percent) | 0 = Color only, 100 = color entirely from source pixels at each hair root. |
| opacity | float | 100 | 0..100 (percent) | Opacity of hair strands. |
| light_height | float | 100 | -500..500 (pixels) | Internal light Z distance; negative lights from behind. |
| light_direction | float | -135 | -360..360 (degrees) | Internal light direction (0 = right, +90 = below, -135 = upper-left). |
| ambient | float | 30 | 0..100 (percent) | Non-directional ambient reflection term. |
| diffuse | float | 70 | 0..100 (percent) | Lambert diffuse term from strand normal vs light. |
| specular | float | 40 | 0..100 (percent) | Specular highlight intensity across the strand. |
| roughness | float | 30 | 0..100 (percent) | Surface roughness (opposite of shininess); spreads/dims highlight. |

## Presets

- **natural_brown**: balanced default-like brown hair with 30% inherited color.
- **short_fur**: short, thick, sparse-weight fur at high density.
- **long_flow**: long, thicker, strongly map-steered flowing hair.
- **wet_droop**: heavy 85% weight droop with a wet glossy highlight.
- **constant_growth**: Constant Mass on: animate Length to grow along a static path.
- **golden_waves**: thin golden strands with strong softened map flow and noise.
- **dense_dark**: high-density dark thin hair at 85% opacity.

## Defaults and NinoCut choices

Adobe/Cycore do not publish numeric defaults, ranges or the internal particle simulation. Clean-room defaults chosen here: Length 30 px (1..120), Thickness 2 px (0.2..20), Weight 35% (0..100), Constant Mass off, Density 80 (1..200), Map Strength 25% (0..100), Map Property Luminance, Map Softness 6 px (0..50), Add Noise 10% (0..100), Color #8b5a2b, Color Inheritance 25% (0..100), Opacity 100% (0..100), Light Height 100 px (-500..500), Light Direction -135 deg (-360..360), Ambient 30%, Diffuse 70%, Specular 40%, Roughness 30%. The internal light uses a distant-light vector; there is no AE Lights mode because CC Hair documents only its own Light group.

## Limits and approximations

- **Fixed 5x5 follicle neighborhood:** each pixel evaluates at most 25 follicle cells (roots within about +/-2.5 cell widths). Strands whose root lies farther than 2.5*C from the pixel are not drawn, so when Length is much larger than 2.5*C (e.g. very long hair at very high Density) the effective strand count thins uniformly; keep Length below roughly 2.5*C for full coverage. Typical settings (Length 30, Density 80 -] C=14.2, 2.5*C=35.5 px) are fully covered.
- **Root reach pruning:** strands are skipped before distance testing when the pixel lies outside a conservative bounding radius `Lv*sqrt(lean_x^2 + (|lean_y|+droop)^2) + Tv + 1`; this is exact for the quadratic path (no visual change) and keeps the inner 4-segment loop cheap.
- **Smooth flow sampling:** the height-gradient flow field is evaluated once per pixel (not per follicle root), which is accurate because Map Softness makes the field smooth; per-follicle variation comes from jittered roots, length/thickness hashes and the Add Noise field.
- **4-segment polyline approximation:** each strand is tested as four quadratic segments with closest-point distance; very thin, very long strands may show slight faceting.
- **No true 3D or motion blur:** strands are a 2D projection of the documented height-map/gravity model, without self-shadowing, inter-hair collisions, depth sorting or motion blur. Constant Mass is modeled as fixed mass = 1 rather than a physical mass simulation.
- **Fuel/taps:** 2 blur passes (3 taps each; up to 3 channel reads per tap for derived properties), 1 flow pass (4 pass taps + 4 noise2), and the final shader (constant flow sample + at most 25 follicle cells with hash/reach culling, nearest root alpha/color taps only for contributing strands, up to 4 segment tests for cells that pass reach and mask). All loops are fixed/capped.
- **Color space:** inheritance and shading operate on stored (premultiplied, gamma-encoded) values; there is no linear-light conversion.