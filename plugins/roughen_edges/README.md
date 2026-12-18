# Roughen Edges

NinoCut MainFX effect `com.themikudev.mainfx.roughen_edges` (After Effects 27.0.1 Stylize, catalog `fx-native-roughen-edges`). Makes the source alpha channel rough and optionally adds color to simulate rust, corrosion or a photocopy.

## Behavior and formulas

1. **Fractal noise**: pixel coordinates centered on the frame are rotated by **Rotation**, divided by **Stretch Width** / **Stretch Height**, divided by **Scale** (pixels per noise cell), offset by `Offset * (3.17, 1.91)` and sampled with `fbm3(u, v, z, seed, octaves)`.
   - `octaves = clamp(round(Complexity), 1, 8)`, `seed = Random Seed * 1.37 + 11.1`.
   - `z = Evolution * 4` normally. With **Cycle Evolution** on, `z = sin(2*pi * Evolution / Cycle) * 2`, which returns smoothly to its starting state every Cycle revolutions.
2. **Edge proximity**: 8 nearest alpha probes (`sample_a`) are taken from the source alpha on a circle of radius **Border** pixels around the pixel (the fractal below is evaluated only when the pixel is active). `prox = clamp((1 - average(probes)) * 2, 0, 1)` is 1 at an alpha edge and 0 at Border pixels inside the shape (and 0 deep in the interior or outside). If Border <= 0.25 px, Fractal Influence = 0 or the source alpha is 0, the effect is a pass-through.
3. **Carving**: with `n = fbm3(...)` in 0..1, `d = prox * Fractal Influence - n` and `w = 1 / Edge Sharpness`:
   - `erode = smoothstep(0, w, d)`, new alpha `= sourceAlpha * (1 - erode)`.
   - `fringe = smoothstep(-1.5*w, 0.5*w, d) * smoothstep(0, 0.25, prox)` is the colorized band around the carved boundary (zero away from an edge).
4. **Edge Type** (straight RGB of the source is `s`, Edge Color is `e`):
   - **Roughen Color**: `mix(s, e, fringe)`.
   - **Rusty Color**: `mix(s, e * rust, fringe)` where `rust = clamp(0.55 + 0.90 * fbm3(2.3*u + 5.1, 2.3*v + 9.7, z + 0.5, seed + 19.3, octaves), 0, 2)` gives corrosion-like tonal variation.
   - **Photocopy Color**: the fill is recolored with `mix(s, e * (0.80 + 0.40*n), sourceAlpha)`, so opaque fill becomes Edge Color with fractal brightness variation while the carved alpha stays rough.
5. Output is premultiplied: `rgb = straightResult * newAlpha`, `a = newAlpha`. When inactive the source is returned unchanged. Deterministic: no ambient randomness; randomness comes only from Random Seed / coordinates / Evolution.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| edge_type | enum | "Roughen Color" | Roughen Color, Rusty Color, Photocopy Color | Roughen Color blends Edge Color onto the roughened fringe; Rusty Color modulates Edge Color with a corrosion-like secondary fractal; Photocopy Color recolors the opaque fill with Edge Color. |
| edge_color | color | "#8b4513" | color | Color applied to roughened edge pixels (Roughen/Rusty) or to the fill (Photocopy). |
| border | float | 10 | 0..500 (pixels) | How far in pixels the roughening extends inward from the alpha edge. 0 disables roughening. |
| edge_sharpness | float | 2 | 0.1..10 | Sharpness of the carved alpha boundary. Low values give soft feathered bites, high values give hard cut edges. |
| fractal_influence | float | 1 | 0..3 | Strength of the fractal carving. 0 disables roughening; higher values erode deeper into the Border band. |
| scale | float | 40 | 1..2000 (pixels) | Size in pixels of one fractal noise cell (larger = bigger, coarser corrosion shapes). |
| stretch_width | float | 1 | 0.1..10 | Horizontal stretch of the fractal pattern (values above 1 stretch it horizontally). |
| stretch_height | float | 1 | 0.1..10 | Vertical stretch of the fractal pattern (values above 1 stretch it vertically). |
| offset | float | 0 | -100..100 | Shifts which part of the fractal shape is used for the roughness. |
| rotation | float | 0 | -360..360 (degrees) | Rotates the fractal pattern around the frame center (NinoCut extension). |
| complexity | int | 4 | 1..8 | Fractal octave count 1..8. Higher values add finer roughness detail and cost more fuel. |
| evolution | float | 0 | -1000..1000 (revolutions) | Progressive state of the fractal in revolutions; animate for evolving roughness. |
| cycle_evolution | bool | false | bool | Loop Evolution smoothly inside Cycle revolutions (returns to the starting fractal state each cycle). |
| cycle | float | 1 | 0.1..100 (revolutions) | Number of Evolution revolutions per loop when Cycle Evolution is on. |
| random_seed | int | 1 | 0..9999 | Seed of the fractal roughness texture. Changing it switches shapes; animate Evolution for smooth changes. |

## Notes and limits
Adobe does not publish numeric defaults, ranges or the exact fractal algorithm for Roughen Edges. NinoCut defaults (Roughen Color, Edge Color #8b4513, Border 10 px, Edge Sharpness 2, Fractal Influence 1, Scale 40 px, Stretch 1/1, Offset 0, Rotation 0, Complexity 4, Evolution 0, Cycle Evolution off, Cycle 1, Random Seed 1) and the formulas above are documented NinoCut choices. Because proximity is measured inward from an alpha edge, fully opaque regions away from any transparent pixel pass through unchanged (the effect never extends outward). Presets are tuned to fit the 200M fuel budget at 64x64; high Complexity (up to 8 octaves) and large frames consume more fuel per frame. Complexity is capped at 8 octaves by the DSL fbm limit; Rotation is a NinoCut extension. Cost is 8 alpha probes + one 3D fbm (plus one 2D-sized fbm for Rusty Color) per pixel: closed-form, no loops over the image.