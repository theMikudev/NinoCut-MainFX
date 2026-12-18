# CC Bubbles

NinoCut MainFX effect `com.themikudev.mainfx.cc_bubbles` — a clean-room, single-pass remake of the documented After Effects 27.0.1 / CycoreFX HD 1.8.9 **CC Bubbles** effect (Simulation category, catalog `fx-native-cc-bubbles`), implemented only from public research notes and the public CycoreFX HD manual. No Cycore or Adobe source code, binaries or presets were used.

## Behavior
CC Bubbles creates an animated field of drifting, reflective bubbles. **Bubble Amount** sets the bubble density, **Bubble Speed** moves them up (positive) or down (negative), **Wobble Amplitude** and **Wobble Frequency** add side-to-side sway, and **Bubble Size** scales them. **Reflection Type** selects self-contained procedural reflections (Inverse Reflection) or reflections of the source layer (World Reflection). **Shading Type** selects opaque bubbles, white/dark periphery fades, or transparent bubble centres/peripheries. Output is `rgba8`, same dimensions, premultiplied RGBA: bubbles are written over a transparent background, so the effect can be layered over footage in the host (use World Reflection to reflect the source layer inside the bubbles).

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Reflection environment for World Reflection (sampled premultiplied, bilinearly, at the reflected point inside each bubble). Inverse Reflection uses no source samples. |

No extra inputs are declared.

## Formula (explicit NinoCut definition)

### Grid and bubble seeds
- Let `N = clamp(Bubble Amount, 1, 256)`, `cell = sqrt(W*H / N)`, `cols = max(1, round(W/cell))`, `rows = max(1, round(H/cell))`, cell width `cw = W/cols`, cell height `ch = H/rows`, pitch `p = sqrt(cw*ch)`. Each grid cell hosts at most one seeded bubble; the actual visible count therefore differs from N because seeds jitter inside cells, bubbles wrap at the layer edges and overlaps hide balls (matching the manual's warning).
- For cell `(ci, cj)`: five deterministic hashes `h1..h5` from `hash2` with distinct multipliers. Base position `bx0 = (ci + 0.12 + 0.76*h1)*cw`, `by0 = (cj + 0.12 + 0.76*h2)*ch`; radius `R = 0.30 * p * (Bubble Size/100) * (0.72 + 0.56*h3)`; wobble phase `phi = 2*pi*h4`; wobble frequency factor `fr = 0.8 + 0.4*h5`.

### Motion
- Let `vy = clamp(Bubble Speed, -400, 400)/100 * H` pixels per second (positive rises because Y points down), `A = clamp(Wobble Amplitude, 0, 100)/100 * cw` pixels, `F = clamp(Wobble Frequency, 0, 20)` Hz, and `t = time` seconds.
- Bubble center at time t: `bx = bx0 + A * sin(phi + 2*pi*F*fr*t)`, `by = mod(by0 - vy*t, H)`. Positive speed moves bubbles upward; negative speed moves them downward; they wrap vertically at the layer edge. Per-bubble frequency factor `fr` adds variation around F.
- **Inverse query**: for output pixel `(x, y)`, the base-space row query is `qy = mod(y + vy*t, H)`; output cell row is `floor(qy/ch)` and the 5x5 neighboring cells (25 candidates, clipped to `[0, cols) x [0, rows)`) are tested. The 5x5 window is guaranteed to include every bubble that can cover the pixel over the supported parameter ranges (wobble <= 1 cell, radius <= ~1.15 pitch).

### Reflection and sphere shading
- For a bubble covering the pixel, `dx = x - bx`, `dy = y - by`, `rho = hypot(dx,dy)/R` (0 centre .. 1 rim), sphere normal `(nx, ny, nz) = (dx/R, dy/R, sqrt(max(0, 1 - rho^2)))`.
- Clean-room light direction `L = (-0.4508, -0.6211, 0.6412)` (unit vector, upper-left front); `ndl = max(0, n . L)`, specular highlight `sp = ndl^24`.
- **Inverse Reflection**: self-contained environment gradient `env = clamp(0.5 + 0.5*(-0.35*nx - 0.55*ny + 0.42*nz), 0, 1)`; base color = `mix((0.08,0.18,0.36), (0.78,0.90,1.00), env) + 0.95*sp`.
- **World Reflection**: reflected source coordinate `(sx, sy) = (bx + 1.6*R*nx, by + 1.6*R*ny)`; one bilinear RGBA tap of the premultiplied source, straightened by its alpha (0 when alpha = 0), clamped to 0..1, plus `0.75*sp` highlight to each channel. This maps the source layer onto each bubble as a convex, inverted/mirrored reflection centred on the bubble position.
- The resulting base RGB is clamped to 0..1 before the shading style is applied.

### Shading Type
| Shading Type | Output RGB | Output alpha |
| --- | --- | --- |
| None | base RGB | 1 (fully opaque bubble) |
| Lighten | `base + (1 - base) * rho^2` (fades toward white at the periphery) | 1 |
| Darken | `base * (1 - rho^2)` (fades toward black at the periphery) | 1 |
| Fade Inwards | base RGB | `smoothstep(0, 1, rho)` (centre transparent, like soap bubbles) |
| Fade Outwards | base RGB | `1 - smoothstep(0, 1, rho)` (periphery transparent; high Bubble Amount gives the manual's smoky look) |

### Overlap and output
- When several bubbles cover a pixel, the frontmost wins: score = `nz + 0.001 * alpha`; candidates with alpha <= 0.002 are ignored. Stored winner values are used for the single reflection evaluation after the loop.
- Output is premultiplied: `(outRGB * alpha, alpha)`, clamped to 0..1; pixels with no covering bubble are (0,0,0,0).

## Defaults and NinoCut choices
Adobe/Cycore documents the seven controls qualitatively, marks Bubble Amount, Bubble Speed, Wobble Amplitude, Wobble Frequency and Bubble Size as "extended range", and states that Shading None gives fully opaque bubbles while Fade modes change transparency; it publishes no numeric defaults, ranges or algorithm. NinoCut clean-room defaults: Bubble Amount 24, Bubble Speed 40 %/s, Wobble Amplitude 25% of cell, Wobble Frequency 1.5 Hz, Bubble Size 100%, Reflection Type Inverse Reflection, Shading Type Lighten. Ranges: Bubble Amount 1..256, Bubble Speed -400..400, Wobble Amplitude 0..100, Wobble Frequency 0..20, Bubble Size 10..300. The seeded cell particle field, 5x5 candidate lookup, sphere-normal shading, highlight direction and world-reflection mapping are NinoCut implementation choices.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| bubble_amount | float | 24 | 1..256 (target bubble count) | Target number of bubbles filling the layer; the grid has round(W/cell) x round(H/cell) cells with one seeded bubble per cell. |
| bubble_speed | float | 40 | -400..400 (% of layer height per second) | Vertical speed: positive values make bubbles rise, negative values make them fall. |
| wobble_amplitude | float | 25 | 0..100 (% of grid cell width) | Sideways wobble amplitude; 100% moves a bubble up to one cell width from its base path. |
| wobble_frequency | float | 1.5 | 0..20 (Hz) | Side-to-side wobble frequency (per-bubble factor 0.8..1.2 around this value). |
| bubble_size | float | 100 | 10..300 (% of base radius) | Scales bubble radius; 100% gives radius 0.30 * pitch * per-bubble 0.72..1.28 factor. |
| reflection_type | enum | "Inverse Reflection" | Inverse Reflection, World Reflection | Inverse Reflection: self-contained procedural glass gradient + highlight. World Reflection: bubbles reflect the source layer (bilinear source tap). |
| shading_type | enum | "Lighten" | None, Lighten, Darken, Fade Inwards, Fade Outwards | None = opaque; Lighten/Darken fade color toward white/black at rim; Fade Inwards/Outwards make centres/peripheries transparent. |

## Alpha, color and color space
Input is premultiplied RGBA8. World Reflection straightens the premultiplied source tap by its alpha; Inverse Reflection needs no source. Output is premultiplied RGBA8 on transparent (0,0,0,0) where no bubble covers. Alpha is 1 for None/Lighten/Darken, smoothstep(0,1,rho) for Fade Inwards and 1 - smoothstep(0,1,rho) for Fade Outwards; RGB is multiplied by that alpha on output. No color-space conversion is applied; channels are clamped to 0..1.

## Limits and approximations
- **Particle model**: instead of a stateful particle simulation, bubbles are seeded deterministically from grid cells; count is a density target and the visible number differs. Bubbles only wobble horizontally and drift vertically with wrap-around; there is no collision, turbulence or size evolution (not documented controls).
- **Bounded cost**: fixed 5x5 = 25 candidate cells per pixel with cheap hash/sphere math; World Reflection performs at most one bilinear source sample (4 channel reads) per pixel, only when a bubble covers the pixel; Inverse Reflection performs no source taps. Well inside the 200M fuel budget at 64x64 and typical resolutions; constant cost per pixel independent of Bubble Amount.
- **Ranges capped**: Wobble Amplitude is capped at 100% of a cell width and Bubble Size at 300% so all covering bubbles remain in the 5x5 candidate window. "Extended range" in the manual is therefore larger than the NinoCut slider range; values are clamped.
- **No anti-aliasing**: bubble silhouettes are hard pixel edges, softened only by Fade Inwards/Outwards alpha ramps. World Reflection assumes the source has the layer dimensions (DSL v3 exposes no input-size query).
- **Frame 0**: time = 0 so seeded base positions and initial wobble phases are visible; animate time by rendering later frames and animate Bubble Speed/Wobble for motion changes.

## Presets
- **soda_rise** — 30 bubbles rising at 60 %/s, 12 px-class cells, World Reflection and Lighten shading.
- **soap_bubbles** — 18 larger bubbles with Fade Inwards and Inverse Reflection.
- **deep_darken** — 26 bubbles with Darken rim shading and Inverse Reflection.
- **falling_drops** — 40 bubbles falling (speed -80) with World Reflection and Fade Inwards.
- **smoke_veil** — manual's smoky tip: 180 bubbles, 150% size, Fade Outwards and Inverse Reflection.
- **dense_world** — 70 bubbles reflecting the source layer with Lighten shading.
- **opaque_glass** — 20 big opaque bubbles (Shading None) with Inverse Reflection.
- **big_wobble** — 12 bubbles with 80% wobble amplitude, Fade Outwards and World Reflection.

## Build
`Build.exe --dir plugins\cc_bubbles --check --json` then `Build.exe --dir plugins\cc_bubbles --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation.
