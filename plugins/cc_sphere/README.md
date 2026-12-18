# CC Sphere

NinoCut MainFX effect `com.themikudev.mainfx.cc_sphere` (After Effects 27.0.1 Perspective, Cycore CC Sphere, catalog `fx-native-cc-sphere`).

CC Sphere wraps the source layer onto a virtual 3D sphere. Rotation X/Y/Z, Radius, Offset, Render (Full / Outside / Inside), the Light group (Light Intensity, Light Color, Light Height, Light Direction), the Shading group (Ambient, Diffuse, Specular, Roughness, Metal, Reflective), an optional Reflection Map input and the Options Internal Shadows and Transparency Falloff are implemented. Output is `rgba8`, same dimensions, premultiplied RGBA; pixels outside the sphere are transparent.

## Input

- `reflection` (role map, optional, `--effect-input reflection=<image>`): the Reflection Map layer, treated as an equirectangular (latitude-longitude) environment in world space and sampled at the source layer dimensions (`u * W - 0.5`, `v * (H - 1)`, bilinear, horizontal repeat). It is only read when Reflective > 0. When the input is omitted (absent inputs read zero) or a reflection sample is fully zero, NinoCut falls back to sampling the source layer itself at the same equirectangular coordinates, so Reflective still shows a self-environment without the extra input.

## Formula (explicit NinoCut definition)

Adobe documents the controls qualitatively (Rotation X/Y/Z in degrees, Radius, Offset, Render modes, Light Height/Direction semantics, Shading compared to AE Material Options with Roughness the opposite of Shininess, Metal 0 = light color / 100 = layer color, Reflective + Reflection Map, Internal Shadows off by default, Transparency Falloff off by default) but not numeric defaults, ranges, projection math or shading equations. NinoCut uses this single-pass closed-form ray-cast model (pixel centers at integer coordinates, y down, z toward the viewer):

**Camera, sphere and rays.**
- Output pixel `(x, y)` defines image-plane point `Q = (x - W/2, y - H/2, 0)`. The fixed camera is at `C = (0, 0, D)` with `D = max(2.5 * hypot(W, H), 100)` px; the pixel ray is `W(s) = C + s * (Q - C)`.
- Sphere radius: `R = clamp(Radius, 1, 400) / 100 * 0.5 * min(W, H)` pixels. 100% gives a sphere of diameter `min(W, H)`; 200% doubles it.
- Sphere center: `O = ((Offset.x - 0.5) * W, (Offset.y - 0.5) * H, 0)`, so Offset is the center in normalized layer coordinates ([0.5, 0.5] = layer midpoint).
- Rotations: local-to-world rotation applies Rotation Y, then Rotation X, then Rotation Z:
  - `Ry(a): x1 = x*cos a + z*sin a; y1 = y; z1 = -x*sin a + z*cos a`
  - `Rx(b): x2 = x1; y2 = y1*cos b - z1*sin b; z2 = y1*sin b + z1*cos b`
  - `Rz(c): x3 = x2*cos c - y2*sin c; y3 = x2*sin c + y2*cos c; z3 = z2`
  - Positive Rotation Y turns the front of the sphere toward the right; positive Rotation X tilts the top away from the viewer; positive Rotation Z rolls clockwise on screen. The inverse rotation transforms `C - O` and `Q - C` into local space (`O_l + s*D_l`).

**Ray-sphere intersection.** `A = D_l . D_l`, `B = 2 * (O_l . D_l)`, `C0 = O_l . O_l - R^2`, `disc = B^2 - 4*A*C0`. If `disc < 0` or `A <= 1e-9` the pixel is transparent. Roots `s_near = (-B - sqrt(disc)) / (2*A)` and `s_far = (-B + sqrt(disc)) / (2*A)`:
- **Render Full / Outside:** use `s_near` when `s_near > 0.0001` (the outward front surface; it covers the far side).
- **Render Inside:** use `s_far` when `s_far > 0.0001` (the interior of the far wall, interior-globe view).
- Local hit point `L = O_l + s*D_l`; world hit `W(s) = (s*(x - W/2), s*(y - H/2), D*(1 - s))`. Local outward unit normal `n_l = L / R`; world outward normal `N_out = Rot * n_l`. The shading normal `N` is `N_out` for outside hits and `-N_out` (facing the viewer) for interior hits.

**Spherical texture mapping.** From the local unit point `n_l = (nx, ny, nz)`:
- Longitude `lon = atan2(nx, nz)` (0 at the front, increasing to the right); latitude `lat = asin(clamp(-ny, -1, 1))` (positive toward the top of the sphere).
- `u = fract(lon / (2*pi) + 0.5)`, `v = clamp(0.5 - lat / pi, 0, 1)`; `sx = u * W - 0.5` (horizontal repeat so the seam is invisible), `sy = v * (H - 1)`.
- One bilinear sample of premultiplied source RGBA per pixel. At defaults the equator shows the middle row and the layer center (u = 0.5) faces the viewer.

**Lighting (own closed-form model).**
- Light vector toward the light: `dir = radians(Light Direction)`, `h = Light Height / max(1, 0.5*max(W, H))`, `L = normalize(cos(dir), sin(dir), h)`. Default -135 degrees with positive Light Height lights from the upper-left in front; negative Light Height puts the light behind the layer.
- `V = normalize(C - W(s))`, half vector `Hv = normalize(L + V)`.
- `I = clamp(Light Intensity, 0, 400)/100`, `amb = Ambient/100`, `kd = Diffuse/100 * max(N.L, 0) * I`, `ks = Specular/100 * max(N.Hv, 0)^p * I` with `p = 2 + 128*(1 - Roughness/100)^2` (Roughness is the opposite of AE Shininess).
- **Internal Shadows (off by default):** when enabled and rendering an interior hit, the near wall casts a shadow on the interior. Closed-form approximation: take the local light direction `L_l = InvRot(L)` and compute the exit parameter `t = -2 * (L_hit . L_l)` (second intersection of the ray `L_hit + t*L_l` with the sphere of radius R). If `t > 0.0001`, sample the source alpha at the equirectangular coordinates of the exit point `(L_hit + t*L_l) / R` and set `occl = 1 - alpha_exit`; otherwise `occl = 0`. Both `kd` and `ks` are multiplied by `occl` (ambient is unaffected). Opaque texture areas on the near wall therefore block light and cast shadows on the interior; transparent areas let light through. Outside hits are unaffected (`occl = 1`).
- Unpremultiplied source color `C = clamp(srcRGB / max(srcA, 1e-4), 0, 1)`, light color `Lc`: `lit = C * (amb + Lc * kd) + ks * mix(Lc, C, Metal/100)`. Metal 0 reflects the light-source color (plastic), Metal 100 reflects the layer color (metal).

**Reflection.** With `kr = clamp(Reflective, 0, 100)/100 > 0`: reflection direction `Rf = 2*(N.V)*N - V` (world space, using the shading normal). Map `Rf` to equirectangular coordinates with the same convention as the sphere texture: `u_r = fract(atan2(Rf.x, Rf.z) / (2*pi) + 0.5)`, `v_r = clamp(0.5 - asin(clamp(-Rf.y, -1, 1)) / pi, 0, 1)`. Sample the `reflection` input (or, when all four sampled channels are zero including when the input is absent, the source layer) bilinearly at `(u_r * W - 0.5, v_r * (H - 1))` with horizontal repeat. Reflection is additive and unlit: `finalRGB = lit + kr * envRGB`. Because the reflection vector is world-space, rotating the sphere rotates its texture but not the environment reflection.

**Transparency Falloff and output.**
- Source alpha `sa = clamp(srcA, 0, 1)`. With Transparency Falloff disabled (default), `outA = sa` (uniform texture transparency). With it enabled, edges become more opaque: `edge = 1 - |N.V|`, `outA = clamp(sa + (1 - sa) * edge^2, 0, 1)` (at the silhouette `edge -> 1` so alpha -> 1).
- Output premultiplied: `outRGB = clamp(finalRGB * outA, 0, 1)`, `outA` as above. Pixels with no intersection output (0, 0, 0, 0).

## Defaults and NinoCut choices

Adobe does not publish defaults, ranges or units for most CC Sphere controls. NinoCut defaults: Rotation [0, 0, 0], Radius 100% (diameter = min(W, H)), Offset [0.5, 0.5], Render Full, Light Intensity 100%, Light Color #ffffff, Light Height 100 px, Light Direction -135 degrees, Ambient 35%, Diffuse 65%, Specular 45%, Roughness 25%, Metal 0%, Reflective 0%, Internal Shadows off, Transparency Falloff off (both documented as off at defaults). Ranges: Rotations -360..360 degrees, Radius 1..400%, Light Intensity 0..400%, Light Height -500..500 px, Light Direction -360..360 degrees, Ambient/Diffuse/Specular/Roughness/Metal/Reflective 0..100%. The light model, reflection mapping convention, exit-point shadow approximation and fixed perspective camera `D = max(2.5*hypot(W,H), 100)` are NinoCut implementation choices.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| rotation_x | float | 0 | -360..360 (degrees) | Tilt of the sphere around the horizontal X axis. Positive values tilt the top of the sphere away from the viewer and bring the upper (northern) texture hemisphere toward the front. |
| rotation_y | float | 0 | -360..360 (degrees) | Spin of the sphere around the vertical Y axis. Positive values turn the front surface toward the right; 360 degrees is one full turn. |
| rotation_z | float | 0 | -360..360 (degrees) | Roll of the sphere around the view (Z) axis. Positive values rotate it clockwise on screen. |
| radius | float | 100 | 1..400 (percent of half the shorter layer side) | Radius of the sphere. 100% gives a sphere whose diameter equals the shorter layer dimension (it touches the top and bottom edges of a square layer). |
| offset | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center point of the sphere in normalized layer coordinates (0..1 across width/height; [0.5, 0.5] is the layer center). |
| render | enum | "Full" | Full, Outside, Inside | Full renders the outer front surface; Outside renders only the outward-facing front surface; Inside renders only the interior of the far wall (interior globe view) for splitting the sphere around another layer. |
| light_intensity | float | 100 | 0..400 (percent) | Power of the built-in directional light; scales the diffuse and specular terms. |
| light_color | color | "#ffffff" | color | Color of the built-in light, multiplying diffuse lighting and the plastic (Metal < 100) part of the specular highlight. |
| light_height | float | 100 | -500..500 (pixels) | Z distance of the light source from the layer plane. Negative values place the light behind the layer so it strikes the sphere from behind. |
| light_direction | float | -135 | -360..360 (degrees) | Direction toward the light in the layer plane (0 = from the right, 90 = from below, -90 = from above, -135 = upper-left). |
| ambient | float | 35 | 0..100 (percent) | Amount of non-directional ambient light reflected by the surface, including the dark side of the sphere. |
| diffuse | float | 65 | 0..100 (percent) | Amount of omnidirectional light reflected from surface areas facing the light (Lambert N dot L). |
| specular | float | 45 | 0..100 (percent) | Intensity of the glossy highlight (Blinn-Phong N dot H term). |
| roughness | float | 25 | 0..100 (percent) | Spread of the specular highlight; the opposite of AE Shininess. Lower = small sharp highlight, higher = larger duller highlight (exponent = 2 + 128*(1 - Roughness/100)^2). |
| metal | float | 0 | 0..100 (percent) | Color of the specular highlight: 0 reflects the light-source color (plastic), 100 reflects the layer color (metal). |
| reflective | float | 0 | 0..100 (percent) | How strongly the sphere mirrors the Reflection Map (or, if the reflection input is absent, the source layer itself wrapped as an equirectangular environment). |
| internal_shadows | bool | false | bool | When Render is Inside, opaque pixels of the near wall cast shadows on the sphere interior: diffuse and specular light are reduced by the alpha of the texture at the point where the light ray exits the sphere. |
| transparency_falloff | bool | false | bool | When enabled, the silhouette edges of the sphere become more opaque (alpha rises toward 1 at grazing angles). When disabled the sphere keeps the source texture alpha uniformly. |

## Limits and edge cases

- Single pass; one closed-form ray-sphere quadratic per pixel, one bilinear source lookup, optional reflection lookup (4 channel reads, plus 4 fallback reads when the reflection sample is all zero) and optional internal-shadow alpha lookup. Well within the 200M fuel budget.
- No anti-aliasing: the sphere silhouette is a hard pixel edge. Pixels outside the projected sphere, or rays with roots `s <= 0`, output transparent premultiplied (0, 0, 0, 0).
- The reflection map is assumed to have the same dimensions as the source layer because DSL v3 offers no input-size query; it is sampled in source pixel units with horizontal repeat and clamped latitude.
- Internal Shadows is only active for interior hits (Render Inside); with Render Full/Outside the near wall always covers the interior.
- Inside rendering uses the far root; if the sphere is behind the fixed camera no root has `s > 0` and the frame is transparent.
- Alpha falls toward zero wherever the bilinear texture sample has transparent neighbors; light can still add specular color only in proportion to `outA` at the final premultiplication.

## Presets

- **classic_globe**: Default outward sphere with equatorial mapping and front upper-left light.
- **spin_180**: Sphere rotated 180 degrees so the back of the texture faces the viewer.
- **axial_tilt**: Tilted planet-like orientation at 105% radius.
- **chrome**: Polished metal sphere with strong specular highlight and 65% reflection.
- **mirror_ball**: Highly reflective mirror ball with 100% Reflective.
- **inside_globe**: Interior far-wall view (Render Inside) looking at the back hemisphere.
- **interior_shadows**: Interior view with Internal Shadows so the near wall casts shadows inside.
- **matte_rubber**: Matte diffuse-only sphere without specular highlight.
- **night_side**: Light behind the sphere with low ambient for a dramatic dark side.
- **glass_rim**: Transparency Falloff with moderate reflection and a soft highlight.

## Build

`Build.exe --dir plugins\cc_sphere --check --json` then `Build.exe --dir plugins\cc_sphere --json`.
License MIT. Original NinoCut DSL v3 implementation.