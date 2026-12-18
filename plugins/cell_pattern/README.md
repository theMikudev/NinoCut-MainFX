# Cell Pattern

NinoCut MainFX effect `com.themikudev.mainfx.cell_pattern`, ported from After Effects 27.0.1 Generate -> Cell Pattern (catalog `fx-native-cell-pattern`).

After Effects documents Cell Pattern as generating cellular patterns based on cellular noise for static or moving background textures, textured mattes, transition maps or displacement maps. Documented controls are Cell Pattern type (Bubbles, Crystals, Pillow, Mixed Crystals, Tubular, Plates, Static Plates, Crystallize and HQ variants), Invert, Contrast/Sharpness, Overflow (Clip, Soft Clamp, Wrap Back; unavailable for sharpness-based patterns), Disperse, Size (default 60), Offset, Tiling Options (Enable Tiling, Cells Horizontal, Cells Vertical), Evolution (revolutions, progressive), Evolution Options (Cycle Evolution, Cycle, Random Seed). The internal noise algorithm is undocumented; NinoCut implements it with a seeded Worley cell field.

## Behavior

- **Cell field (Worley / F1-F2):** For octave `o` (0 for normal patterns, 1 for HQ), cell size in pixels is `scale = size * 2^-o`; pattern coordinates are `(fu, fv) = (x / scale + offset.x, y / scale + offset.y)`. The 3x3 block of grid cells around `(floor(fu), floor(fv))` is searched (9 cells). Each cell `(cx, cy)` has three deterministic hashes `h1, h2, h3 = hash3(...)` seeded by cell coordinates, `random_seed`, and octave. Its feature point sits at `(cx + 0.5 + rad*cos(ang), cy + 0.5 + rad*sin(ang))` with `ang = 2*pi*(evolution_used + h2)` and `rad = disperse * 0.5 * (0.55 + 0.45*h1)` (cell units). Disperse 0 puts every feature at its cell center (gridlike); Disperse 1 allows orbits up to 0.5 cells (full-cell jitter); Disperse 2 reaches up to 1.0 cell and may cross cell borders. The search yields `F1` (nearest feature distance), `F2` (second nearest) and `id = h3` of the nearest feature's cell (all in cell units); `edge = max(F2 - F1, 0)` is the distance to the nearest cell border (0 on borders).
- **Evolution & Cycle Evolution:** `evolution` is in revolutions and orbits every feature around its cell center (one revolution returns the field to its start). Without Cycle Evolution it progresses indefinitely. With `cycle_evolution` on, `evolution_used = mod(evolution, max(cycle, 0.01))`, so the state returns to its starting point every `cycle` revolutions (default 1). `random_seed` re-seeds all feature placement and cell ids without touching Evolution timing.
- **Tiling:** With `enable_tiling` on, cell indices are wrapped modulo `cells_horizontal` / `cells_vertical` before hashing while feature positions stay in the unwrapped neighbor cell, so the cell field repeats seamlessly in tiles of `cells_horizontal x cells_vertical` cells (tile size `cells_horizontal*size` by `cells_vertical*size` pixels). `offset` still shifts the pattern within the tiled field.
- **Cell Pattern types (grayscale value v before contrast):** Let `F1` be the nearest distance, `edge = F2 - F1`, `id` the nearest cell hash in 0..1:
  - `Bubbles`: `v = clamp(1 - 1.35*F1, 0, 1)^0.7` (bright round domes around feature points, dark gaps between them).
  - `Crystals`: `line = clamp(1 - 2.8*edge, 0, 1)`, `v = clamp(line^0.75 + 0.3*id*(1 - line), 0, 1)` (bright faceted borders with cell-id-shaded interiors).
  - `Pillow`: `p = clamp(1 - 1.05*F1, 0, 1)`, `v = p*p*(3 - 2*p)` (soft, smooth-stepped cushions).
  - `Mixed Crystals`: `v = 0.5*Crystals + 0.5*Pillow`.
  - `Tubular`: `v = clamp(1 - |F1 - 0.33| / 0.30, 0, 1)^0.8` (bright rings of radius ~0.33 cells around feature points).
  - `Plates`: `v = smoothstep(0, seam, edge) * (0.72 + 0.28*fract(id + evolution_used))`, with `seam = mix(0.5, 0.005, contrast_sharpness/100)` (bright plates, dark seams, per-cell lightness shifting with Evolution).
  - `Static Plates`: `v = smoothstep(0, seam, edge)` — same geometry and seam mapping as Plates but uniform lightness 1.0 that ignores Evolution.
  - `Crystallize`: `face = smoothstep(0, mix(0.42, 0.004, sharpness/100), edge)`, `v = clamp(face^(1.6 - 0.8*sharpness/100) * (0.6 + 0.4*id), 0, 1)`.
  - `HQ Bubbles`, `HQ Crystals`, `HQ Pillow`, `HQ Mixed Crystals`, `HQ Tubular`: evaluate the same pattern at octave 0 (`size`) and octave 1 (`size/2`), then `v = clamp(0.68*v0 + 0.32*v1, 0, 1)` for more cell definition. HQ variants exist for the contrast-based patterns.
- **Contrast/Sharpness (0..100):** For Bubbles, Crystals, Pillow, Mixed Crystals, Tubular (and HQ variants) it is **Contrast**: `v = (v - 0.5) * gain + 0.5` with `gain = 2^((cs/100 - 0.5) * 4)`, i.e. 0.25x at 0, 1x at 50, 4x at 100. For Plates, Static Plates and Crystallize it is **Sharpness**, narrowing the seam ramp from `0.5` cells (soft) to `0.005` (razor-thin seams) as described above; `Crystallize` uses a base seam of 0.42.
- **Overflow (contrast patterns only):** Remaps contrast results that fall outside 0..1:
  - `Clip`: `clamp(v, 0, 1)`.
  - `Soft Clamp`: `v = 0.5 + 0.5*tanh((v - 0.5) * 2.5)`, smoothly compressing extremes into (0.01, 0.99) so cells stay mostly gray with few pure black/white areas.
  - `Wrap Back`: `w = mod(v, 2); v = w > 1 ? 2 - w : w`, reflecting values back into 0..1 (for example 1.01 -> 0.99 and -0.01 -> 0.01), which lets high Contrast add complexity and detail.
  - For sharpness-based patterns (Plates, Static Plates, Crystallize) Overflow is not available and no contrast/overflow remap is applied.
- **Invert:** After contrast/overflow and HQ blending, `v = 1 - v`.
- **Opacity, grayscale color & Blending Mode:** The generated layer is a full-frame grayscale image: straight color `(v, v, v)`, generated alpha `pa = opacity/100` (not multiplied by v), premultiplied `(v*pa, v*pa, v*pa, pa)`.
  - `None`: output is only the generated grayscale layer (opaque when Opacity is 100).
  - `Normal`, `Add`, `Screen`, `Multiply`, `Overlay`, `Darken`, `Lighten`: the pattern (top, straight color `Cs = v`, alpha `pa`) is composited over the original premultiplied source (backdrop straight color `Cb`, alpha `ab`): `co = pa*Cs*(1-ab) + src_premult*(1-pa) + pa*ab*B(Cb, Cs)`, `ao = pa + ab*(1-pa)`; Normal `Cs`; Add `min(1, Cb+Cs)`; Screen `Cb+Cs-Cb*Cs`; Multiply `Cb*Cs`; Overlay `Cb<0.5 ? 2*Cb*Cs : 1-2*(1-Cb)*(1-Cs)`; Darken `min(Cb,Cs)`; Lighten `max(Cb,Cs)`. `Multiply`, `Screen` and `Overlay` are the natural ways to texture footage with the gray value.
- **Output:** RGBA8, same dimensions as the source, premultiplied, clamped 0..1. The 3x3 cell search runs 9 iterations per octave (18 for HQ patterns), bounded for the 200M fuel budget.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| cell_pattern | enum | "Bubbles" | Bubbles, Crystals, Pillow, Mixed Crystals, Tubular, Plates, Static Plates, Crystallize, HQ Bubbles, HQ Crystals, HQ Pillow, HQ Mixed Crystals, HQ Tubular | Cellular pattern type. HQ variants add a second, half-size octave of cell detail (higher definition) and exist for the contrast-based patterns. |
| invert | bool | false | bool | Inverts the pattern: black areas become white and white areas become black. |
| contrast_sharpness | float | 50 | 0..100 | Contrast for Bubbles, Crystals, Pillow, Mixed Crystals, Tubular and their HQ variants (gain 2^((v/100 - 0.5) * 4), i.e. 0.25x..4x); sharpness (seam hardness) for Plates, Static Plates and Crystallize. |
| overflow | enum | "Clip" | Clip, Soft Clamp, Wrap Back | Remaps contrast values outside 0..1: Clip clamps, Soft Clamp compresses smoothly with tanh, Wrap Back reflects values back into 0..1. Ignored (always Clip) for sharpness-based patterns Plates, Static Plates and Crystallize. |
| disperse | float | 0.5 | 0..2 | How randomly feature points are placed: 0 = uniform gridlike cells, 1 = full-cell jitter, above 1 lets features cross cell borders (more artifacts). |
| size | float | 60 | 4..512 (px) | Cell size in pixels (documented After Effects default: 60). |
| offset | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Shifts the portion of the cell field used for the pattern, in cell-size units (1.0 shifts by one cell). |
| enable_tiling | bool | false | bool | Builds the pattern from repeating seamless tiles of Cells Horizontal x Cells Vertical cells. |
| cells_horizontal | int | 4 | 1..64 | Number of cells across each repeating tile. |
| cells_vertical | int | 4 | 1..64 | Number of cells down each repeating tile. |
| evolution | float | 0 | -100..100 (revolutions) | Evolves the pattern by orbiting every feature point around its cell center; revolutions are progressive unless Cycle Evolution is enabled. |
| cycle_evolution | bool | false | bool | Forces the Evolution state to return to its starting point each Cycle revolutions. |
| cycle | float | 1 | 0.1..10 (revolutions) | Number of Evolution revolutions the pattern cycles through before repeating when Cycle Evolution is on. |
| random_seed | int | 0 | 0..9999 | Seed for cell feature placement and cell brightness; changing it alters the pattern within the same cell pattern type. |
| opacity | float | 100 | 0..100 (percent) | Opacity of the generated grayscale pattern layer (0..100). |
| blending_mode | enum | "None" | None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten | None renders only the generated result. Normal, Add, Screen, Multiply, Overlay, Darken and Lighten composite it over the original layer using Timeline-style blending. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| bubbles_matte | Bubble cells with 24 px size and 0.5 dispersion rendered alone. | cell_pattern="Bubbles", size=24, disperse=0.5, contrast_sharpness=60, overflow="Clip", invert=false, opacity=100, blending_mode="None" |
| crystal_veins | Bright crystal borders with shaded facets and 0.8 dispersion. | cell_pattern="Crystals", size=20, disperse=0.8, contrast_sharpness=70, overflow="Clip", opacity=100, blending_mode="None" |
| soft_pillows | Soft cushion cells with Soft Clamp overflow. | cell_pattern="Pillow", size=16, disperse=0.6, contrast_sharpness=55, overflow="Soft Clamp", opacity=100, blending_mode="None" |
| tubular_rings_screen | Tubular rings screened over the source at 85% opacity. | cell_pattern="Tubular", size=18, disperse=0.4, contrast_sharpness=65, overflow="Clip", opacity=85, blending_mode="Screen" |
| plates_evolved | Sharp plates whose per-cell lightness shifts with 0.35 revolutions of Evolution. | cell_pattern="Plates", size=16, disperse=0.4, contrast_sharpness=80, overflow="Clip", evolution=0.35, opacity=100, blending_mode="None" |
| static_plates_multiply | Static Plates with uniform lightness multiplied over the source. | cell_pattern="Static Plates", size=14, disperse=0.3, contrast_sharpness=75, overflow="Clip", opacity=75, blending_mode="Multiply" |
| mixed_crystals_add | Mixed Crystals pattern added over the source at 80% opacity. | cell_pattern="Mixed Crystals", size=18, disperse=0.7, contrast_sharpness=65, overflow="Clip", opacity=80, blending_mode="Add" |
| tiled_hq_bubbles_screen | Seamless 4x4 tiled HQ Bubbles screened over the source at 75% opacity. | cell_pattern="HQ Bubbles", size=16, disperse=0.6, contrast_sharpness=65, overflow="Clip", enable_tiling=true, cells_horizontal=4, cells_vertical=4, opacity=75, blending_mode="Screen" |
| crystallize_wrap | High-sharpness Crystallize facets; Overflow ignored for sharpness patterns. | cell_pattern="Crystallize", size=16, disperse=0.5, contrast_sharpness=85, overflow="Wrap Back", opacity=100, blending_mode="None" |
| cycle_evolution_overlay | Cycling evolved Crystals with Wrap Back overflow and Random Seed 7, overlaid on the source. | cell_pattern="Crystals", size=14, disperse=0.9, contrast_sharpness=75, overflow="Wrap Back", evolution=1.25, cycle_evolution=true, cycle=1, random_seed=7, opacity=85, blending_mode="Overlay" |

## Defaults and fidelity notes

Adobe documents Size default 60, the grayscale 0..255 range, Overflow behavior (Clip / Soft Clamp / Wrap Back), progressive Evolution revolutions, Cycle Evolution returning to the start each Cycle revolutions, Random Seed, and that Overflow is unavailable for sharpness-based patterns; it does not publish defaults for other controls, the noise algorithm, or the pattern formulas. NinoCut defines: Cell Pattern `Bubbles` (options Bubbles, Crystals, Pillow, Mixed Crystals, Tubular, Plates, Static Plates, Crystallize, HQ Bubbles, HQ Crystals, HQ Pillow, HQ Mixed Crystals, HQ Tubular); Invert `false`; Contrast/Sharpness `50`; Overflow `Clip`; Disperse `0.5` (0..2); Size `60 px`; Offset `[0, 0]` in cell-size units; Enable Tiling `false`; Cells Horizontal/Vertical `4`; Evolution `0` revolutions; Cycle Evolution `false`; Cycle `1` revolution; Random Seed `0`; Opacity `100`; Blending Mode `None`. NinoCut's cell field is a 3x3 hash-Worley search with orbiting feature points, and the per-type grayscale formulas are NinoCut's own closed-form design. AE's Cell Pattern is 8-bpc only; NinoCut outputs RGBA8.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.cell_pattern `
  --effect-preset tiled_hq_bubbles_screen --session-id <ID> --json
```

Animate Evolution for a smooth orbiting cell animation, optionally looping it:

```json
{"cell_pattern":"Crystals","evolution":{"keyframes":[{"frame":0,"value":0},{"frame":60,"value":1}],"interpolation":"linear"},"cycle_evolution":true,"cycle":1,"contrast_sharpness":70,"overflow":"Wrap Back"}
```