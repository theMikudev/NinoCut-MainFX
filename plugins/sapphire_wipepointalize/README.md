# WipePointalize

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipepointalize` (clean-room remake of Boris FX Sapphire 2027 **WipePointalize**, `S_WipePointalize`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 to place brush-like polygonal shapes filled with source or `to` in a semi-random order sweeping along `angle`.

## Wipe math and pointalize shapes

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`. Exact early-outs: `pe <= 1e-6` returns the raw source (no shapes), `pe >= 1-1e-6` returns raw `to` (no shapes).
- **Grid**: cell size `cw = max(width/Frequency, 1)` px; pixel grid coordinates `u = x/cw`, `v = y/cw`, base cell `(floor(u), floor(v))`.
- **Bounded 3x3 Voronoi search**: the 3x3 neighborhood of grid cells is visited (9 candidates, fixed bound). Each cell has a feature point at its center plus deterministic `hash3` jitter of up to 0.4 cell: `fx = ci+0.5+0.8*(j1-0.5)+0.12*sin(t+2*pi*j2)`, `fy = cj+0.5+0.8*(j2-0.5)+0.12*cos(t+2*pi*j3)`, where `t = time*1.7` when Stroke Length is non-zero and `t = 0` otherwise (doc: non-zero Stroke Length re-paints/variates the shapes over time).
- **Polygon cells and strokes**: each candidate uses the anisotropic distance `d2 = (du/elen)^2 + dv^2`, where `(du, dv)` is the offset from the feature point rotated into a per-cell stroke orientation `oa` and `elen = 1 + 3*|Stroke Length|`. The nearest feature point owns the pixel, giving irregular convex polygonal cells; with Stroke Length non-zero cells stretch into elongated brush strokes. Orientation `oa = mix(wipeAngle + (fl-0.5)*2.4, wipeAngle, Stroke Align) + 0.35*sin(0.7*t + 2*pi*j3)*(1 - 0.5*Stroke Align)`, with `fl` a smooth low-frequency value-noise field — 0 uses a fanned smooth direction field, 1 aligns all strokes with the wipe direction. Negative Stroke Length turns the baseline a quarter turn (+90 degrees).
- **Shape ordering**: the owning cell contributes fine hash `hf = hash3(ci+5.5, cj-3.5, seed')` and clustered coarse hash `hc` on cells `floor((ci+0.5)/K)`, `floor((cj+0.5)/K)`, `K = 1+1.5*Chunky`. Order value `q = mix(hf, 0.75*hc + 0.25*hf, clamp(0.22*Chunky, 0, 0.85))`.
- **Wipe front and Edge Width**: `tproj = clamp((x*dirx + y*diry - pmin)/span, 0, 1)` with `(dirx,diry) = (cos Angle, sin Angle)` and corner projection extremes `pmin/pmax`. Switch time `order = tproj + (q - 0.5) * 0.5 * Edge Width`; the shape shows `to` when `order <= pe`. At the default Edge Width 2 shapes switch with probability `1 - tproj` across the frame; small values (0.05) approach a crisp linear sweep of whole polygons.
- **Colour**: each shape is filled with the nearest (filter 0, clamp) sample of the chosen clip at its feature point: `to` via `input_*(to, sx, sy)` or source via `sample_*(sx-x, sy-y)`. **Opacity** All Opaque unpremultiplies that sample by its alpha and outputs alpha 1; Normal and As Premult output the sampled premultiplied RGBA unchanged.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 (normalized) | Wipe ratio 0..1 (Sapphire's documented Wipe Percent range is 0..1). Wipe Off to Bg: 0 shows source, 1 shows to. Ignored when Auto Trans is on. |
| transition_dir | enum | Wipe Off to Bg | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg: transition from foreground/source to background/to. Wipe On from Bg: reverse direction. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1) across the rendered sequence (Sapphire YES-NO popup documented default No). |
| edge_width | float | 2 | 0.05..8 (x span) | Width of the transition area: shapes switch within +/- 0.25*Edge Width of the linear wipe front in normalized projection units (docs default 2, range 0.05 or greater; NinoCut cap 8). Default 2 gives a probability gradient across the whole frame; small values give a crisp linear sweep. |
| angle | float | 0 | -360..360 (degrees) | Angle of the wipe direction in degrees: 0 sweeps left to right, 90 or -90 vertical, 180 right to left. Also sets the baseline stroke direction (docs default 0, range any; NinoCut -360..360). |
| frequency | float | 20 | 5..100 (cells/frame-width) | Increase for smaller and more polygonal shapes, decrease for fewer and larger ones. Voronoi cell size is width/Frequency, clamped to at least 1 pixel (docs default 20, range 5 or greater; NinoCut cap 100). |
| chunky | float | 0 | 0..10 (x) | Increase to cause the shapes to be added with a more clustered ordering: cluster size 1+1.5*Chunky cells and cluster weight up to 0.85 (docs default 0, range 0 or greater; NinoCut cap 10). |
| stroke_length | float | 0 | -8..8 (x) | Length of the brush-stroke shapes; 0 gives regular polygon cells, positive values elongate cells by 1+3*Stroke Length along the stroke direction, negative values turn the strokes a quarter turn. Non-zero values also animate the shapes over time as if being re-painted (docs default 0, range any; NinoCut -8..8). |
| stroke_align | float | 0.5 | 0..1 (normalized) | Smooths stroke directions so nearby strokes are more parallel: 0 uses a smooth low-frequency direction field, 1 aligns all strokes with the wipe Angle (docs default 0.5, range 0 or greater; NinoCut cap 1). |
| seed | float | 0.23 | 0..1000 (seed) | Random seed for shape placement and ordering; same seed gives repeatable results (docs default 0.23, range 0 or greater; NinoCut cap 1000). |
| opacity | enum | Normal | All Opaque, Normal, As Premult | All Opaque unpremultiplies the sampled shape colour, ignores alpha and outputs alpha 1; Normal and As Premult output the sampled premultiplied RGBA unchanged. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip revealed by the wipe (`--effect-input to=<image>`). |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: raw source (shapes inactive). |
| quarter | 25% polygonal shape wipe along 0 degrees. |
| half | 50% default brush-polygon wipe (Frequency 20, Edge Width 2). |
| crisp_polygons | 50% near-linear polygonal sweep with a very narrow scatter band (Edge Width 0.1). |
| chunky_brushes | 50% clustered ordering with short aligned strokes (Chunky 3). |
| long_strokes | 50% long wavy brush strokes (Stroke Length 4, Stroke Align 0.9, Frequency 14). |
| cross_strokes | 50% negative Stroke Length turning the strokes a quarter turn with looser alignment. |
| fine_confetti | 50% fine shapes with wide scatter and light clustering (Frequency 45, Seed 1.1). |
| vertical_sweep | 50% vertical polygonal sweep (Angle 90, Edge Width 0.8). |
| reverse | Reverse direction at 30% progress (effective 70%) with clustered ordering. |
| full | 100%: raw to (shapes inactive). |

## Documented approximations and limits

- Sapphire documents controls and defaults but not the internal shape generator or random sequence. NinoCut's clean-room model places jittered Voronoi grid sites with a bounded 3x3 search, renders irregular polygonal cells as flat-colour shapes filled from the owning site, and switches them with hash3 ordering; the exact polygon silhouettes, brush repaint motion and ordering differ from the commercial plug-in.
- Stroke Length elongates the Voronoi metric along a smoothly varying per-cell orientation field (mix of a low-frequency noise field and the wipe Angle by Stroke Align). Negative Stroke Length rotates the baseline by +90 degrees; |Stroke Length| clamps at 8.
- Edge Width is modelled as a normalized scatter band: shapes switch within +/-0.25*Edge Width (in wipe-span units) of the front, capped at Edge Width 8. Frequency is capped at 100 cells per frame width so the 9-candidate search stays bounded.
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: angle -360..360, frequency 5..100, chunky 0..10, stroke_length -8..8, stroke_align 0..1, seed 0..1000, edge_width 0.05..8.
- WipePointalize documents no Border/Glow controls, so none are exposed. The AE-only on-screen toggle Show Wipe (default on) and the shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are host features and are not exposed.
- Single direct shader pass, no sampling loops. Bounded work per pixel during the transition: 3x3 Voronoi candidates (per candidate 3 jitter hash3 + 1 noise2 + 3 trig for jitter/angle, plus 2 order hashes for the winner), 4 nearest samples of the chosen clip (RGBA); exact 0/1 early-outs skip all shape work and return raw pixels.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
