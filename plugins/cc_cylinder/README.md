# CC Cylinder

NinoCut MainFX effect `com.themikudev.mainfx.cc_cylinder` (After Effects 27.0.1 Perspective, Cycore CC Cylinder, catalog `fx-native-cc-cylinder`).

CC Cylinder wraps the source layer around a virtual 3D cylinder. The full source width is wrapped around the cylinder circumference and the full source height runs along the cylinder axis. Position X/Y/Z, Rotation X/Y/Z, Radius (%), Render (Full / Outside / Inside), the Light group (Light Intensity, Light Color, Light Height, Light Direction) and the Shading group (Ambient, Diffuse, Specular, Roughness, Metal) are implemented. Output is `rgba8`, same dimensions, premultiplied RGBA; pixels outside the cylinder are transparent and the cylinder has no end caps.

The After Effects **Scrubbers** group (Position, Rotation, Radius (%) trackball handles) is only an indirect manipulator that mirrors the Position X/Y/Z, Rotation X/Y/Z and Radius sliders, so NinoCut exposes those typed sliders directly. NinoCut plugins cannot read an After Effects composition camera; CC Cylinder therefore renders through a fixed front perspective camera.

## Formula (explicit NinoCut definition)

Adobe documents the controls qualitatively, including Radius (%), Render modes, Light Height/Direction semantics and the Metal 0/100 endpoints, but not numeric defaults, ranges, projection math or shading equations. NinoCut uses this single-pass closed-form ray-cast model (pixel centers at integer coordinates, y down, z toward the viewer):

**Camera and coordinates.**
- Output pixel `(x, y)` defines the image-plane point `Q = (x - W/2, y - H/2, 0)`. The fixed camera is at `C = (0, 0, D)` with `D = max(2.5 * hypot(W, H), 100)` px, and the pixel ray is `W(s) = C + s * (Q - C)` (`s = 1` is the layer plane; `s > 0` is in front of the camera).
- Cylinder radius: `R = max(Radius, 0.1) / 100 * W / (2*pi)`. At Radius 100% the circumference equals the source width (2*pi*R = W); Radius 200% doubles the cylinder, Radius 50% halves it.
- Cylinder height equals the source height `H`; the axis is the local Y axis through the cylinder center.
- Cylinder center in world space: `O = (Position X, Position Y, -Position Z)`, so positive Position Z moves the cylinder farther away from the camera (smaller perspective), as documented. Position X/Y are pixels relative to the layer center (positive right / down).

**Rotations.** Local-to-world rotation applies Rotation Y, then Rotation X, then Rotation Z (angles in radians):
- `Ry(a): x1 = x*cos a + z*sin a; y1 = y; z1 = -x*sin a + z*cos a`
- `Rx(b): x2 = x1; y2 = y1*cos b - z1*sin b; z2 = y1*sin b + z1*cos b`
- `Rz(c): x3 = x2*cos c - y2*sin c; y3 = x2*sin c + y2*cos c; z3 = z2`
- World point `W = (x3, y3, z3) + O`. Positive Rotation Y spins the front of the cylinder toward the right; positive Rotation X tilts the top of the cylinder away from the viewer; positive Rotation Z rolls clockwise on screen. The inverse rotation (`Rz^T Rx^T Ry^T`) transforms the ray origin `C - O` and ray direction `Q - C` into cylinder-local space.

**Ray-cylinder intersection.** Local surface points satisfy `Lx^2 + Lz^2 = R^2` with `|Ly| <= H/2` (no caps). With local ray `O_l + s*D_l`:
- `A = Dlx^2 + Dlz^2`, `B = 2*(Olx*Dlx + Olz*Dlz)`, `C0 = Olx^2 + Olz^2 - R^2`, discriminant `disc = B^2 - 4*A*C0`. If `disc < 0` or `A <= 1e-9` the pixel is transparent.
- Roots `s = (-B +- sqrt(disc)) / (2*A)`; a root is geometrically valid when `s > 0.0001` and its hit height `Ly = Oly + s*Dly` lies in `[-H/2, H/2]`. The near root is the outer front surface, the far root is the inner back wall.
- Outward world normal at a hit is the rotated local normal `(Lx/R, 0, Lz/R)`. Facing test: `N_out . (C - W(s)) >= 0` means the outward (outside) face is visible; otherwise the interior face is visible.
- **Render:** `Full` takes the nearest geometrically valid root regardless of facing; `Outside` takes the nearest valid root whose outside face is visible; `Inside` takes the nearest valid root whose interior face is visible (normally the far root). Splitting Front/Outside and Inside lets you duplicate the effect around an intermediate layer in a compositing tool. For interior hits the shading normal is flipped (`-N_out`) so it faces the viewer.

**Texture mapping.** At the hit local point `(Lx, Ly, Lz)`:
- Longitude `theta = atan2(Lx, Lz)` (0 at the front); texture longitude `phi = theta - radians(Rotation Y)`; `u = fract(phi / (2*pi) + 0.5)`; `sx = u * W - 0.5` sampled with horizontal repeat wrapping so the seam is invisible.
- Vertical `v = Ly / H + 0.5` (top of cylinder = top of source); `sy = clamp(v * (H - 1), 0, H - 1)`.
- The source is sampled once per pixel with bilinear filtering of premultiplied RGBA.

**Lighting (own closed-form model).**
- Light vector toward the light: `dir = radians(Light Direction)`, `h = Light Height / max(1, 0.5*max(W, H))`, `L = normalize(cos(dir), sin(dir), h)`. Default -135 degrees with positive Light Height lights from the upper-left in front; negative Light Height puts the light behind the layer. No distance attenuation.
- View vector `V = normalize(C - W(s))`, half vector `Hv = normalize(L + V)`, oriented shading normal `N` (outward for outside hits, inward for inside hits).
- `I = clamp(Light Intensity, 0, 400)/100`, `amb = Ambient/100`, `kd = Diffuse/100 * max(N.L, 0) * I`, `ks = Specular/100 * max(N.Hv, 0)^p * I` with `p = 2 + 128*(1 - Roughness/100)^2` (Roughness is the opposite of AE Shininess: 0 = sharp highlight, 100 = broad sheen).
- Unpremultiplied source color `C = clamp(srcRGB / max(srcA, 1e-4), 0, 1)`, light color `Lc`: `lit = C * (amb + Lc * kd) + ks * mix(Lc, C, Metal/100)`. Metal 0 reflects the light-source color in the highlight (plastic); Metal 100 reflects the layer color (metal).
- Output premultiplied: `outRGB = clamp(lit * srcA, 0, 1)`, `outA = srcA` (source alpha comes from the bilinear wrapped sample at the hit point).

## Defaults and NinoCut choices

Adobe does not publish defaults, ranges or units for CC Cylinder. NinoCut defaults: Position [0, 0, 0], Rotation [0, 0, 0], Radius 100%, Render Full, Light Intensity 100%, Light Color #ffffff, Light Height 100 px, Light Direction -135 degrees, Ambient 35%, Diffuse 65%, Specular 45%, Roughness 25%, Metal 0%. Ranges: Position X/Y -1000..1000 px, Position Z -500..500 px, Rotations -360..360 degrees, Radius 1..1000%, Light Intensity 0..400%, Light Height -500..500 px, Light Direction -360..360 degrees, Ambient/Diffuse/Specular/Roughness/Metal 0..100%. The light model (directional light with Light Height as normalized Z elevation, Blinn-Phong exponent and Metal blend) and the fixed perspective camera `D = max(2.5*hypot(W,H), 100)` are NinoCut implementation choices; Adobe does not document the shading math.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| position_x | float | 0 | -1000..1000 (pixels) | Horizontal position of the cylinder axis in layer pixels relative to the layer center (positive moves right). Mirrors the X axis of the AE Position scrubber. |
| position_y | float | 0 | -1000..1000 (pixels) | Vertical position of the cylinder center in layer pixels relative to the layer center (positive moves down). Mirrors the Y axis of the AE Position scrubber. |
| position_z | float | 0 | -500..500 (pixels) | Depth of the cylinder relative to the layer plane. Positive Z moves the cylinder farther from the fixed viewer (smaller perspective), negative Z moves it closer. Mirrors the Z axis of the Position scrubber. |
| rotation_x | float | 0 | -360..360 (degrees) | Tilt of the cylinder around the horizontal X axis. Positive values tilt the top of the cylinder away from the viewer. |
| rotation_y | float | 0 | -360..360 (degrees) | Spin of the cylinder around its own vertical axis. Positive values turn the front surface toward the right (the visible texture slides toward the left); 360 degrees is one full turn. |
| rotation_z | float | 0 | -360..360 (degrees) | Roll of the cylinder around the view (Z) axis. Positive values rotate it clockwise on screen (y-down coordinates). |
| radius | float | 100 | 1..1000 (percent) | Radius of the cylinder as a percentage of the radius that makes the circumference equal to the source width (100% = width / (2*pi), so the layer width wraps around the cylinder without stretching). |
| render | enum | "Full" | Full, Outside, Inside | Full renders the nearest valid surface (front and back seen through the open ends); Outside renders only outward-facing (front) surface; Inside renders only the interior of the far wall, for splitting the cylinder around another layer. |
| light_intensity | float | 100 | 0..400 (percent) | Power of the built-in directional light; scales the diffuse and specular terms. |
| light_color | color | "#ffffff" | color | Color of the built-in light, multiplying diffuse lighting and the plastic (Metal < 100) part of the specular highlight. |
| light_height | float | 100 | -500..500 (pixels) | Z distance of the light source from the layer plane (height). Negative values place the light behind the layer so it strikes the cylinder from behind. |
| light_direction | float | -135 | -360..360 (degrees) | Direction toward the light in the layer plane (0 = from the right, 90 = from below, -90 = from above, -135 = upper-left). |
| ambient | float | 35 | 0..100 (percent) | Amount of non-directional ambient light reflected by the surface, including the side facing away from the light. |
| diffuse | float | 65 | 0..100 (percent) | Amount of omnidirectional light reflected from surfaces facing the light (Lambert N dot L term). |
| specular | float | 45 | 0..100 (percent) | Intensity of the glossy highlight (Blinn-Phong N dot H term). |
| roughness | float | 25 | 0..100 (percent) | Spread of the specular highlight; the opposite of AE Shininess. Lower = small sharp highlight, higher = broad dull sheen (exponent = 2 + 128*(1 - Roughness/100)^2). |
| metal | float | 0 | 0..100 (percent) | Color of the specular highlight: 0 reflects the light-source color (plastic), 100 reflects the layer color (metal). |

## Limits and edge cases

- Single pass; one closed-form ray/cylinder quadratic per pixel (at most two roots evaluated), one bilinear source lookup (4 channel reads) and shading built-ins. Well within the 200M fuel budget and independent of resolution beyond pixel count.
- No anti-aliasing: the cylinder silhouette and the top/bottom rim are hard pixel edges at any resolution. No end caps are rendered.
- Pixels outside the projected cylinder, or rays whose roots have `s <= 0` or `|Ly| > H/2`, output transparent premultiplied (0, 0, 0, 0).
- The horizontal texture coordinate always wraps with repeat; at the back seam the bilinear filter blends the left and right texture borders. Vertical sampling clamps to the source rows.
- Edge-on views (Rotation X near +/-90 degrees) flatten the cylinder to a thin line; the quadratic still resolves valid hits or returns transparent where the axis is degenerate (`A <= 1e-9`).
- When Position Z places geometry behind the fixed camera, roots with `s <= 0` are discarded, so such pixels are transparent. No composition camera is read (NinoCut plugins have no access to AE cameras).

## Presets

- **classic_cylinder**: Default full cylinder: Radius 100%, no rotation, front lit from upper-left.
- **spin_90**: Cylinder spun 90 degrees around its vertical axis.
- **three_quarter**: Tilted three-quarter view at 110% radius.
- **inside_back**: Interior far wall of the cylinder for backdrop compositing.
- **outside_only**: Outward-facing front surface only.
- **polished_metal**: Metal 100% with a tight bright highlight.
- **matte_wrap**: Matte paper-like wrap with no specular highlight.
- **rim_backlight**: Light from behind with increased intensity and a rotated cylinder.
- **wide_zoom**: Larger cylinder pushed slightly farther away.

## Build

`Build.exe --dir plugins\cc_cylinder --check --json` then `Build.exe --dir plugins\cc_cylinder --json`.
License MIT. Original NinoCut DSL v3 implementation.