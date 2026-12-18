# Lens Flare

NinoCut MainFX effect `com.themikudev.mainfx.lens_flare` (After Effects 27.0.1 Generate -> Lens Flare, catalog `fx-native-lens-flare`).

After Effects documents Lens Flare only as simulating the refraction caused by shining a bright light into the camera lens, with the flare center placed by clicking inside the image thumbnail or dragging its cross hair; it works in 8-bpc color and is multi-frame-render capable. The consulted official documentation does **not** name individual parameters, defaults, lens types or formulas. NinoCut therefore implements a documented, closed-form procedural lens flare with the controls listed below (Center, Brightness, Lens Type, Glow/Halo/Streak/Ghosts/Chroma/Tint/Blend mode).

## Procedural model (closed form, no image sampling except compositing)

All distances are evaluated analytically per pixel; there are no loops over image neighborhoods and no buffers. Let `C = (center.x * width, center.y * height)`, frame center `O = ((width - 1)/2, (height - 1)/2)`, pixel offset `R = (x - C.x, y - C.y)`, radial distance `r = |R|`.

- **Lens Type character:** each type sets a halo/ghost scale `Ls`, ghost spacing `Sp`, ray length factor `Sf` and anamorphic flag:

  | Lens Type | Ls | Sp | Sf | Anamorphic |
  | --- | --- | --- | --- | --- |
  | 35mm Prime | 0.78 | 0.82 | 1.20 | no |
  | 50mm Prime | 1.00 | 1.00 | 1.00 | no |
  | 105mm Prime | 1.42 | 1.24 | 0.78 | no |
  | 50-300mm Zoom | 1.15 | 1.08 | 1.05 | no |
  | Anamorphic | 1.00 | 0.92 | 0.90 | yes |

  Overall size `S = flare_scale * Ls`; ray length uses `flare_scale` (not `Ls`).
- **Resolution-relative sizes:** let `H = min(width, height)`. Core glow sigma, halo radius/width and streak width are specified as percentages of `H`, so the flare keeps its proportions at any layer resolution; `flare_scale` multiplies all of them.
- **Core glow:** `sigma = max(glow_radius/100 * H * flare_scale, 0.5)`, `q = r / sigma`, `core = exp(-0.5*q^2) + 0.35*exp(-4.5*q^2)`; contribution `glow_intensity * core * tint`.
- **Halo rings (SDF bands):** ring band `ring(d, rr, rw) = 1 - smoothstep(0, rw, |d - rr|)`. With `R1 = max(halo_radius/100 * H * S, 1)`, `w1 = max(halo_width/100 * H * flare_scale, 0.5)`, ring 2 radius `0.58*R1` and width `0.7*w1`. Chroma shift `delta = chroma * w1 * 0.8`: the red channel evaluates rings at radius `+delta`, green at the nominal radius and blue at `-delta` (clamped >= 0.1), creating chromatic fringes. A soft veil `0.10 * (1 - smoothstep(0, 1.15*R1, r))` is added inside the primary ring. All halo channels are multiplied by `halo_intensity * tint`; ring 2 has weight 0.5.
- **Radial streaks:** `n = streak_count` rays at angles `theta_i = radians(streak_rotation) + i * 2*pi/n`. For each ray with direction `d = (cos theta_i, sin theta_i)`: `along = R.d`, `perp = R.(-d.y, d.x)`, `t = clamp(along / Lray, 0, 1)`, distance to the ray segment `ds = hypot(perp, along - t*Lray)` with `Lray = streak_length * width * flare_scale * Sf`. Ray light `= exp(-0.5*(ds / (0.55 * streak_width/100 * H * flare_scale))^2) * (1 - t)^1.3`. Rays are summed and multiplied by `streak_intensity * tint`.
- **Anamorphic streak:** for the Anamorphic lens an extra horizontal ray along `streak_rotation + 0` at `2.6x` ray length and `0.8x` ray width is added with weight `1.5` and blue color `(0.45, 0.72, 1.00)` before the `streak_intensity * tint` multiply.
- **Ghosts (SDF discs and rings):** ghost `i` sits at `G_i = C + (O - C) * a_i` with `a_i = [1.25, 1.62, 2.05, 2.55, 3.10, 3.70]_i * Sp` (mirrored through the frame center; if Center equals the frame center all ghosts coincide with the core, as in a real lens). Radius `Rg_i = max(0.5 * min(width, height) * [0.22, 0.34, 0.16, 0.28, 0.13, 0.40]_i * S, 1)` px, weight `1 - 0.08*i`. Even indices are soft discs `1 - smoothstep(max(Rg - soft, 0), Rg + soft, d)` with `soft = max(0.30*Rg, 0.75)`; odd indices are rings `ring(d, Rg, max(0.28*Rg, 0.9))`. Chroma shifts radii by `delta = chroma * Rg * 0.22` (red `+delta`, green nominal, blue `-delta`). Each ghost has a fixed palette color (cyan, orange, violet, green, pink, gold) and channels are multiplied by `ghosts_intensity * tint`.
- **Combine:** `L = clamp(brightness * (glow + halo + streaks + ghosts), 0, 1)` per channel (additive light), premultiplied alpha `max(L.r, L.g, L.b)`.
- **Composite:** with Blending Mode `None` the flare is output alone on transparent. Otherwise the generated layer `G` is composited over the premultiplied source `B` with straight colors `Cs = G.rgb / G.a`, `Cb = B.rgb / B.a`: `out = G.rgb*(1 - B.a) + B.rgb*(1 - G.a) + G.a*B.a*blend(Cb, Cs)`, `alpha = G.a + B.a*(1 - G.a)`. Blend functions: Normal `Cs`; Add `min(1, Cb+Cs)`; Screen `Cb+Cs-Cb*Cs`; Multiply `Cb*Cs`; Overlay `Cb<0.5 ? 2*Cb*Cs : 1-2*(1-Cb)*(1-Cs)`; Darken `min(Cb,Cs)`; Lighten `max(Cb,Cs)`.
- **Output:** RGBA8, same dimensions, premultiplied, clamped 0..1. Fully closed form: at most 6 rays + 6 ghosts per pixel, no passes, trivial fuel use.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Position of the bright light source (flare center) in normalized layer coordinates (0..1 = layer width/height), like clicking or dragging the cross hair in After Effects. |
| brightness | float | 1.25 | 0..4 (x) | Overall flare brightness (Flare Brightness) multiplying every generated element: core glow, halo rings, streak rays and ghosts. |
| lens_type | enum | "50mm Prime" | 35mm Prime, 50mm Prime, 105mm Prime, 50-300mm Zoom, Anamorphic | Lens character. 35mm Prime: compact 0.78x halos/ghosts, tighter ghost spacing, stronger rays. 50mm Prime: balanced 1.0x. 105mm Prime: larger 1.42x halos/ghosts, wider ghost spacing, shorter rays. 50-300mm Zoom: 1.15x tele-zoom layout. Anamorphic: adds a long blue horizontal streak 2.6x streak length. |
| flare_scale | float | 1 | 0.25..3 (x) | Overall size multiplier applied on top of the Lens Type scale for halo rings, ghosts, ray lengths and the core glow sigma. |
| glow_radius | float | 12 | 0.5..50 (percent of short side) | Gaussian sigma of the core glow as a percentage of min(width, height) (at Flare Scale 1). The core combines exp(-0.5*(r/sigma)^2) plus a tighter hot spot 0.35*exp(-0.5*(3r/sigma)^2). |
| glow_intensity | float | 1 | 0..4 (x) | Strength of the core glow around Center. |
| tint | color | "#ffffff" | color | Color tint multiplying the core glow, halo rings, rays and ghosts. |
| chroma | float | 0.35 | 0..1 | Chromatic aberration amount. Shifts the red channel radius outward and the blue channel radius inward on halo rings (by Chroma * halo width * 0.8 px) and ghosts (by Chroma * ghost radius * 0.22 px), producing rainbow fringes. |
| halo_radius | float | 26 | 2..100 (percent of short side) | Radius of the primary lens halo ring as a percentage of min(width, height) (before Flare Scale * Lens Type scale). A second ring at 0.58x radius and 0.7x width is added at half weight. |
| halo_width | float | 3.5 | 0.5..25 (percent of short side) | Thickness of the halo ring band as a percentage of min(width, height) (smoothstep falloff from the center line of the ring). |
| halo_intensity | float | 0.55 | 0..4 (x) | Strength of the halo rings plus a soft veil inside 1.15x halo radius (veil weight 0.10). |
| streak_intensity | float | 0.9 | 0..4 (x) | Strength of the radial starburst rays (and the extra blue anamorphic streak for the Anamorphic lens). |
| streak_length | float | 0.35 | 0.05..1.5 (fraction of width) | Ray length as a fraction of the layer width (multiplied by Flare Scale and the Lens Type ray factor). |
| streak_width | float | 2.5 | 0.5..25 (percent of short side) | Gaussian thickness of each ray as a percentage of min(width, height) at Flare Scale 1; the ray core uses sigma = 0.55 * that width. |
| streak_count | int | 4 | 2..6 | Number of evenly spaced radial rays (2..6), rotated by Streak Rotation. |
| streak_rotation | float | 0 | -180..180 (degrees) | Rotation of the ray fan in degrees (0 = first ray to the right, positive rotates clockwise in screen coordinates). |
| ghosts_intensity | float | 0.65 | 0..4 (x) | Strength of the lens ghosts (soft discs and rings mirrored through the frame center along the flare-center-to-frame-center line). |
| ghost_count | int | 4 | 0..6 | Number of ghosts along the flare axis (0..6). Ghost i sits at factors [1.25, 1.62, 2.05, 2.55, 3.10, 3.70] * lens spacing from Center through the frame center. |
| blending_mode | enum | "Screen" | None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten | None renders only the generated layer on transparent. Normal, Add, Screen, Multiply, Overlay, Darken and Lighten composite the generated layer over the original source using Timeline-style blending. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| warm_sun_add | Warm 50mm sun flare in the upper right, added over the original. | center=[0.72,0.28], brightness=1.3, lens_type="50mm Prime", glow_radius=13, glow_intensity=1, halo_radius=24, halo_width=3.2, halo_intensity=0.6, streak_intensity=1, streak_length=0.32, streak_width=2.4, streak_rotation=20, ghosts_intensity=0.7, chroma=0.35, tint="#fff1d6", blending_mode="Add" |
| anamorphic_blue | Blue anamorphic flare with a long horizontal streak, screened over the source. | center=[0.5,0.42], brightness=1.25, lens_type="Anamorphic", flare_scale=1, glow_radius=10, halo_radius=22, halo_width=3, streak_length=0.32, streak_width=2.8, streak_intensity=1.1, streak_rotation=0, ghosts_intensity=0.5, chroma=0.2, tint="#cfe4ff", blending_mode="Screen" |
| prime_35_starburst | 35mm prime flare with six bright rays and strong chromatic fringing. | center=[0.66,0.32], brightness=1.1, lens_type="35mm Prime", glow_radius=10, halo_radius=24, halo_width=3, streak_count=6, streak_length=0.3, streak_width=2.2, streak_intensity=1, chroma=0.6, halo_intensity=0.55, ghosts_intensity=0.6, tint="#ffffff", blending_mode="Screen" |
| zoom_tele_flare | 50-300mm zoom layout with six ghosts and larger halos, added over the source. | center=[0.3,0.36], brightness=1.25, lens_type="50-300mm Zoom", flare_scale=1.1, glow_radius=12, halo_radius=28, halo_width=3.5, halo_intensity=0.8, streak_length=0.32, ghosts_intensity=1, ghost_count=6, chroma=0.45, tint="#fff4e0", blending_mode="Add" |
| tele_105_halo | 105mm prime with large cool halo rings and shorter rays, screened over the source. | center=[0.72,0.26], brightness=1.2, lens_type="105mm Prime", glow_radius=12, halo_radius=36, halo_width=4.5, halo_intensity=0.95, streak_length=0.3, streak_width=2.4, streak_intensity=0.6, ghosts_intensity=0.45, chroma=0.15, tint="#eaf2ff", blending_mode="Screen" |
| clean_flare_only | Centered flare rendered alone on transparent (no source composite). | center=[0.5,0.5], brightness=1.4, lens_type="50mm Prime", glow_radius=9, halo_radius=24, halo_width=3, halo_intensity=0.35, streak_length=0.35, streak_intensity=0.5, ghosts_intensity=0.25, blending_mode="None" |

## Defaults and fidelity notes

Adobe does not publish Lens Flare parameters, lens-type names, defaults or formulas in the consulted official documentation. NinoCut defines: Center `[0.5, 0.5]`, Brightness `1.25`, Lens Type `50mm Prime` (35mm Prime, 50mm Prime, 105mm Prime, 50-300mm Zoom, Anamorphic), Flare Scale `1.0`, Glow Radius `12% of short side`, Glow Intensity `1.0`, Halo Radius `26% of short side`, Halo Width `3.5% of short side`, Halo Intensity `0.55`, Streak Intensity `0.9`, Streak Length `0.35` (fraction of width), Streak Width `2.5% of short side`, Streak Count `4`, Streak Rotation `0`, Ghosts Intensity `0.65`, Ghost Count `4`, Chroma `0.35`, Tint `#ffffff`, Blending Mode `Screen`. AE's classic three lens types (50-300mm Zoom, 35mm Prime, 105mm Prime) are covered and extended with 50mm Prime and Anamorphic; the SDF formulas, ghost layout and palette are NinoCut's own design. Output is RGBA8 (AE Lens Flare is 8-bpc).

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.lens_flare `
  --effect-preset anamorphic_blue --session-id <ID> --json
```

Animate Center and Brightness for a moving light source with a pulse:

```json
{"center":{"keyframes":[{"frame":0,"value":[0.2,0.3]},{"frame":60,"value":[0.8,0.25]}],"interpolation":"linear"},"brightness":{"keyframes":[{"frame":0,"value":0.6},{"frame":30,"value":1.6},{"frame":60,"value":0.8}],"interpolation":"ease"}}
```
