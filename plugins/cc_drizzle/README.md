# CC Drizzle

NinoCut MainFX clean-room remake of **CC Drizzle** (`com.themikudev.mainfx.cc_drizzle`, After Effects Simulation / Cycore CC effect). It adds a light rain effect to the layer: deterministic drops are born at a set rate, each drop spawns a circular ripple that expands to its full radius over its lifetime, and the rings both distort the source (water-like lens displacement) and catch light through procedural normals.

## Behavior

- **Drops and ripples:** drops are born deterministically from a 2D cell lattice over the layer. The cell size is `2 * Spreading` pixels, and a 3x3 neighborhood around each pixel is inspected, so every drop whose ripple can reach the pixel is always included.
- **Time:** ripples are driven by the render clock (`time`, i.e. frame/fps). Longevity is non-animatable, matching the documented behavior ("Longevity cannot be animated").
- **Lighting:** Using = Effect Light uses Light Intensity, Light Color, Light Type (Distant Light or Point Light), Light Height, Light Position and Light Direction. Using = AE Lights disables the Light group and falls back to flat white ambient-only shading, because NinoCut effects cannot read After Effects light objects. Shading follows the documented Material Options analogy: Ambient, Diffuse, Specular, Roughness (opposite of AE Shininess) and Metal (0 = light-source highlight color, 100 = layer color).
- **Alpha:** the source is read premultiplied, unpremultiplied for shading, and re-premultiplied on output. Ripple distortion moves alpha with RGB; specular highlights are multiplied by the displaced alpha, so transparent areas receive no highlight. Output is `rgba8`, same dimensions.

## Formula (clean-room definition)

Adobe/Cycore document the controls and qualitative behavior only; numeric defaults, ranges and the internal particle algorithm are not published. NinoCut uses this explicit closed-form, fuel-bounded model (pixel centers at integer coordinates, y down):

1. **Cell lattice and drop schedule:** `C = 2 * Spreading`; grid counts `ncx = max(1, ceil(W/C))`, `ncy = max(1, ceil(H/C))`, `N = ncx*ncy`. Each cell `(kx,ky)` has a hashed phase `u = hash3(kx+1.37, ky+4.11, 3.7) * P`, where the per-cell spawn period is `P = max(N / max(Drip Rate, 1e-4), Longevity)` seconds. At time `t`: cycle `n = floor((t-u)/P)`, birth time `tb = u + n*P`, age `a = t - tb`. A drop is active when `0 <= a < Longevity`. On large layers `N/Drip Rate >= Longevity`, so the global birth rate equals Drip Rate drops per second; on small layers the period is clamped to Longevity so a cell never holds overlapping drops and each cell's drop age is uniform over `[0, Longevity]`.
2. **Drop position:** `kx + 0.15 + 0.7*hash3(kx+17.3, ky+9.1, n*1.13+21)` and the analogous y hash (`+31.7, +23.9, n*1.71+47`), multiplied by C. Jittered positions stay inside the cell, which is why the 3x3 neighborhood is complete for support radius Spreading.
3. **Ripple wave:** with `r = |p - drop|`, normalized age `tau = a/Longevity`, front radius `Rf = Spreading*tau`, only pixels with `r < Rf` are disturbed. Radial window `w = 1 - smoothstep(0.65*Rf, Rf, r)`, age envelope `E = sin(pi*tau)`, phase `phi = 2*pi*k*(r/Spreading - tau)` with `k = Rippling`. The wave weight is `W = -sin(phi) * E * w` (zero at birth, at death and outside the expanding front). Rings travel outward with normalized age; `k` rings fit across one Spreading radius.
4. **Displacement:** offsets sum `(W * dir)` over active drops, clamped to length `0.5*Spreading`. The source is sampled bilinearly with clamped wrap at `(x + dx, y + dy)`, `dx,dy = offset * Displacement * (Ripple Height/100)`.
5. **Normals and shading:** slope vector `S = sum(W * dir) * (Ripple Height/100) * (0.35 + 0.15*k)`; `N = normalize(-Sx, -Sy, 1)`. Distant Light: `L = (cos(dir), sin(dir), h)/sqrt(1+h^2)` with `h = Light Height / max(1, 0.5*max(W,H))`, `dir = radians(Light Direction)`. Point Light: `L = normalize((Px*W, Py*H, Light Height) - (x, y, 0))` from Light Position. Then `ndl = max(N·L,0)`, `Hh = normalize(L + (0,0,1))`, `ndh = max(N·Hh,0)`, exponent `p = 2 + 128*(1-Roughness/100)^2`, `ks = (Specular/100)*ndh^p*(Light Intensity/100)` (zero in AE Lights mode). Let `I = Light Intensity/100`, `a = Ambient/100`, `kd = (Diffuse/100)*ndl*I`, `C` = straight displaced source color, `Lc` = Light Color. `lit = clamp(C*(a + Lc*kd) + ks*mix(Lc, C, Metal/100), 0, 1)`. Shading is blended in only on disturbed pixels: `m = smoothstep(0, 0.06, |S_wave|)` where `S_wave = sum(W * dir)`; `outRGB = mix(C, lit, m) * displacedAlpha`, output alpha = displaced alpha. Undisturbed pixels therefore keep the plain (displaced = original) source color.
6. **AE Lights fallback:** with Using = AE Lights, the light vector terms and `ks` are zero, so `lit = C * Ambient` (flat white ambient) inside ripples, matching the "Light group unused" rule as closely as a self-contained shader can.

## Params

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| drip_rate | float | 8 | 0..60 (drops/s) | Average drops born per second across the layer. |
| longevity | float | 1.5 | 0.05..20 (seconds) | Ripple lifetime; non-animatable as documented. |
| rippling | int | 3 | 1..8 (rings) | Number of rings per ripple. |
| displacement | float | 12 | 0..200 (pixels) | Radial distortion amount. |
| ripple_height | float | 50 | 0..200 (percent) | Scales both displacement and shading slope. |
| spreading | float | 25 | 1..150 (pixels) | Final ripple radius; sets cell size 2*Spreading. |
| using | enum | "Effect Light" | Effect Light, AE Lights | Light source; AE Lights disables the Light group. |
| light_intensity | float | 100 | 0..400 (percent) | Effect light power. |
| light_color | color | "#ffffff" | color | Effect light color. |
| light_type | enum | "Distant Light" | Distant Light, Point Light | Effect light type. |
| light_height | float | 100 | -500..500 (pixels) | Light Z distance (negative behind the layer). |
| light_position | vec2 | [0.25,0.25] | normalized layer coords | Point Light XY position. |
| light_direction | float | -135 | -360..360 (degrees) | Distant Light direction. |
| ambient | float | 35 | 0..100 (percent) | Non-directional white ambient term. |
| diffuse | float | 65 | 0..100 (percent) | Lambert diffuse term. |
| specular | float | 50 | 0..100 (percent) | Blinn-Phong highlight intensity. |
| roughness | float | 25 | 0..100 (percent) | Opposite of shininess; controls highlight spread. |
| metal | float | 0 | 0..100 (percent) | Highlight color: 0 = light color, 100 = layer color. |

## Presets

- **light_drizzle**: gentle sparse drizzle with small soft rings.
- **steady_rain**: moderate steady rain with two rings and a wet gloss.
- **heavy_shower**: dense fast shower with four strong rings.
- **pond_rings**: large slow expanding rings like raindrops on a pond.
- **glassy_ripples**: tight chrome-like highlight (high metal, low roughness).
- **metallic_pond**: point-lit metallic ripples with warm light.
- **ae_lights_flat**: Using = AE Lights, flat ambient-only shading.

## Defaults and NinoCut choices

Adobe does not publish defaults or ranges. Clean-room defaults: Drip Rate 8 drops/s (0..60), Longevity 1.5 s (0.05..20, non-animatable), Rippling 3 rings (1..8), Displacement 12 px (0..200), Ripple Height 50% (0..200), Spreading 25 px (1..150), Using Effect Light, Light Intensity 100% (0..400), Light Color #ffffff, Light Type Distant Light, Light Height 100 px (-500..500), Light Position [0.25, 0.25], Light Direction -135 deg (-360..360), Ambient 35%, Diffuse 65%, Specular 50%, Roughness 25%, Metal 0%.

## Limits and approximations

- **One active drop per cell:** the per-cell period is clamped to at least Longevity, so each cell shows at most one ripple and never overlaps two drops. Active ripples are evaluated only in the 3x3 cell neighborhood (at most 9 ripples per pixel).
- **Small layers:** the cell count uses the actual layer dimensions, so a 64x64 layer with large Spreading has only 1-4 cells. On such layers the clamped period caps the effective global birth rate at about `N/Longevity` drops per second (lower than a high Drip Rate setting); Drip Rate has full effect on layers where `N/Drip Rate >= Longevity`.
- **Fixed tap budget:** exactly 9 hashed cell evaluations and 1 bilinear source tap (4 channel reads) per pixel, regardless of Drip Rate or Spreading. No state buffers, no unbounded loops.
- **Ring cap:** Rippling is capped to 1..8 rings so the phase stays well-resolved at 64x64.
- **Wave model:** the ripple is a circular cosine whose rings travel outward with age; the actual Cycore particle kernel is undocumented, so this is a clean-room visual model.
- **AE Lights:** composition light objects are unavailable in NinoCut; AE Lights mode is an ambient-only approximation.
- **Color space:** shading is computed on stored (premultiplied, gamma-encoded) source values; there is no linear-light conversion.