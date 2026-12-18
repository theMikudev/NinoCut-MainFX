# Lightning

NinoCut MainFX effect `com.themikudev.mainfx.lightning` (After Effects 27.0.1 Obsolete -> Lightning, catalog `fx-native-lightning`).

After Effects keeps Lightning for projects created in older versions and recommends Advanced Lightning for new work. It generates an animated lightning bolt between a Start Point and an End Point on a layer with controllable segments, amplitude, detail, branching, width variation, inner/outer glow colors, motion and blending. Adobe documents the controls and qualitative behavior (for example "Amplitude: percentage of the layer width", "typical Detail Level 2-3, Detail Amplitude 0.3", "Branching 0 produces no branching, 1.0 branches at every segment") but publishes no numeric defaults, formulas, noise algorithm or the full Blending Mode list. NinoCut implements the documented control set with the explicit model below.

## Procedural model

- **Anchors and motion:** `S = (start.x * width, start.y * height)`, `E = (end.x * width, end.y * height)`. Seed `s = round(random_seed)`, phase `wt = time * Speed * 3 + 0.37*s`. With Fixed Endpoint **off**, the end undulates: `E' = E + (sin(1.1*wt + 0.7 + 0.11*s) * 0.05 * width, cos(0.9*wt + 1.3 + 0.17*s) * 0.05 * height)`; with it on, `E' = E`. Axis `u = (E' - S)/L`, perpendicular `p = (-u.y, u.x)`, `L = max(|E' - S|, 1e-4)` px.
- **Noise / phase:** base waves use `ln_ft(v, sd) = 2*noise1(v, sd) - 1` (smooth value noise in [-1, 1]). Seed field `sd = 0.731*s + 1 + (Rerun At Each Frame ? frame * 53.17 : 0)`; noise domain shift `ph = wt + sd`. With Speed 0 and Rerun off the bolt is static; Speed animates the undulation smoothly, Rerun At Each Frame adds a frame-dependent offset to both seed and phase so every frame gets a completely new random bolt. Rendering is deterministic (no ambient clock or unseeded randomness).
- **Main bolt (N = Segments, capped at 20):** with `A = Amplitude/100 * width` px, stability multiplier `B = mix(0.30, 1.60, Stability)` and envelope `env(u) = 4u(1-u)` (zero at both endpoints), vertex `k = 1..N` at `t = k/N` is:
  `V_k = S + u*(t*L) + p * A*B*env(t) * (wave_k + Detail Amplitude * detailGain * detail_k) + pullDir * pullAmount(t)`
  where `wave_k = ln_ft(k*1.13 + 1 + ph, sd)`, `detail_k = ln_detail(k*1.13 + 1 + ph, sd + 5, Detail Level)` sums up to five octaves `0.50*ft(2.11v+1.3) + 0.35*ft(4.37v+5.1) + 0.25*ft(8.71v+9.7) + 0.18*ft(17.13v+15.9) + 0.12*ft(33.71v+21.3)` switched on above Detail Level 0.5, 1.5, 2.5, 3.5, 4.5, with `detailGain = 1 + 0.25*max(Detail Level - 5, 0)`.
- **Pull Force / Pull Direction (Jacob's Ladder analog):** `pullDir = (cos(radians(Pull Direction)), sin(radians(Pull Direction)))` in screen pixels (0° right, 90° down); `pullAmount(t) = Pull Force * 0.09 * width * sin(pi*t) * (0.55 + 0.45*sin(1.7*wt + 2))`. Stability scales the noise bounce; Pull Force arcs the interior vertices toward Pull Direction and oscillates with phase, approximating the stretch/snap-back behavior.
- **Branches (forking):** requested forks `nf = clamp(floor(Branching * (N - 1) + 0.5), 0, 4)` when `Branch Segments >= 1`, `Branch Width > 0` and `Branching > 0.01` (so Branching 0 gives none; high values saturate at 4 because of the fuel cap). Fork `b = 0..nf-1` starts at the main vertex `k0 = clamp(round((b+1)/(nf+1) * N), 1, N-1)` (segment ends, evenly spaced), leaves at angle `side * Branch Angle` from the main axis (side alternates +1, -1, positive angles rotate clockwise in screen coordinates), has length `BL = Branch Seg. Length * (L/N) * Branch Segments` and is built from `B = Branch Segments` segments (capped at 6): `O + dir*(v*BL) + perp * A*B*0.65*env(v) * (ft(j*1.31 + 3 + ph_b, sd_b) + detail*detailGain)` with `v = j/B`, per-fork seed `sd + 41 + 7b`, domain `ph + 9.7b`.
- **Rebranching:** `nt = min(round(Rebranching * 2), nf, 2)` secondary twig chains (at most 2, fuel cap). Twig `i = 0..nt-1` reuses fork `b = i`'s origin and length fraction, leaves at `side * Branch Angle * 1.55`, has 2 segments, 0.55x the fork length, 0.60x branch width and its own seed offset. This produces a treelike silhouette without recursive explosion.
- **Widths:** `W = clamp(Width, 0.5, 24)` px, outer half-width `ro = W/2 * factor`. Main segment factor `= 1 - Width Variation * 0.75 * hash2(k+1, sd+17)`; branch segment factor `= Branch Width * (1 - 0.5*Width Variation*hash2(j + 7b + 11, sd + 23)) * (1 - 0.45 * v)` (tapering toward the tip; twigs use 0.60x). 0 Width Variation gives constant widths; 1 gives the maximum thinning.
- **Core / outer glow (Inside Color, Outside Color):** inner radius `ri = ro * Core Width` (Core Width is the fraction of the total bolt width occupied by Inside Color). For pixel distance `d` to the closest point on a segment (clamped projection):
  - inner coverage `cin = clamp(ri - d + 0.5, 0, 1)` (1 px anti-aliased edge);
  - outer total coverage `cout = smoothstep(clamp((ro - d) / max(ro - ri, 0.001), 0, 1))` (1 at the core boundary, 0 at `ro`);
  - outer rim `rim = max(cout - cin, 0)`.
  Coverage is combined across all segments with **max** per accumulator. With `opacity = Opacity/100`, generated premultiplied light is `G.rgb = opacity * (accIn * InsideColor.rgb * InsideColor.a + accRim * OutsideColor.rgb * OutsideColor.a)`, `G.a = opacity * (accIn * InsideColor.a + accRim * OutsideColor.a)`, clamped 0..1. Both colors are added over the existing composition colors through the blend step (Add outputs `Cb + Cs`).
- **Blending Mode:** `None` outputs the generated lightning alone on transparent. Normal, Add, Screen, Multiply, Overlay, Darken and Lighten composite `G` over the premultiplied source `B` with straight colors `Cs = G.rgb / G.a`, `Cb = B.rgb / B.a`: `out = G.rgb*(1 - B.a) + B.rgb*(1 - G.a) + G.a*B.a*blend(Cb, Cs)`, `alpha = G.a + B.a*(1 - G.a)`. Blend functions: Normal `Cs`; Add `min(1, Cb+Cs)`; Screen `Cb+Cs-Cb*Cs`; Multiply `Cb*Cs`; Overlay `Cb<0.5 ? 2*Cb*Cs : 1-2*(1-Cb)*(1-Cs)`; Darken `min(Cb,Cs)`; Lighten `max(Cb,Cs)`.
- **Passes / fuel:** Pass `ln_build` runs the noise/phase and polyline construction once (only on pixel 0,0) and writes the segment table into declared buffers: `LN_AX, LN_AY, LN_BX, LN_BY, LN_RO` (outer half-width), `LN_RI` (inner core half-width) and `LN_META[0]` (segment count), each 64 floats. The final shader loops over `0 .. LN_META[0]-1` and evaluates the coverage model per pixel. Worst case 20 main + 4*6 fork + 2*2 twig = 48 segments per pixel, well inside the 200M fuel budget at 64x64. Caps: 20 segments, 4 forks, 6 branch segments, 2 rebranch twigs.
- **Output:** RGBA8, source dimensions, premultiplied, clamped 0..1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| start | vec2 | [0.1,0.8] | normalized vec2 (0..1 = layer) | Where the lightning bolt begins in normalized layer coordinates (0..1 = layer width/height). |
| end | vec2 | [0.9,0.2] | normalized vec2 (0..1 = layer) | Where the bolt ends in normalized layer coordinates. The end undulates around this point unless Fixed Endpoint is selected. |
| segments | int | 12 | 2..20 | Number of segments forming the main lightning bolt (capped at 20). Higher values add detail but reduce smoothness of motion. |
| amplitude | float | 15 | 0..100 (percent of layer width) | Size of undulations in the bolt: peak vertex offset = (Amplitude/100) * width pixels, scaled by Stability and the 4u(1-u) envelope. |
| detail_level | float | 3 | 0..8 (levels) | Amount of extra high-frequency detail added to the bolt and branches. Octaves switch on above 0.5, 1.5, 2.5, 3.5 and 4.5; levels above 5 boost detail gain by 1 + 0.25*(level - 5). Typical values 2-3. |
| detail_amplitude | float | 0.3 | 0..1 | Strength of the detail octaves relative to the base wave; typical value 0.3. |
| branching | float | 0.3 | 0..1 | Amount of branching: 0 produces no branches, 1.0 would branch at every segment. NinoCut fork count = clamp(floor(Branching * (Segments - 1) + 0.5), 0, 4); branches start at the ends of evenly spaced segments. |
| rebranching | float | 0.2 | 0..1 | Amount of branching from branches. NinoCut adds round(Rebranching * 2) up to 2 secondary twig chains (55% length, 60% width, 2 segments) that leave the same fork origins at 1.55x Branch Angle for a treelike bolt. |
| branch_angle | float | 35 | -180..180 (degrees) | Angle between a branch and the main bolt axis. Fork sides alternate (+angle, -angle) in screen coordinates (positive = clockwise). |
| branch_seg_length | float | 0.6 | 0.05..2 (fraction) | Length of each branch segment as a fraction of the average main segment length (L / Segments). Branch length = Branch Seg. Length * (L / Segments) * Branch Segments. |
| branch_segments | int | 4 | 0..6 | Maximum number of segments per branch (0..6). 0 disables branches. |
| branch_width | float | 0.5 | 0..1 (fraction) | Average width of each branch as a fraction of the main bolt Width; 0 hides branches. |
| width | float | 4 | 0.5..24 (pixels) | Total width of the main bolt in pixels. Inside Color fills the inner core of radius Width/2 * Core Width; Outside Color fills the soft outer region out to Width/2. |
| width_variation | float | 0.3 | 0..1 | Random width variation per segment: main width factor = 1 - Width Variation * 0.75 * hash2(segment, seed); 0 gives constant width, 1 gives the maximum thinning. |
| core_width | float | 0.5 | 0.05..1 (fraction of width) | Width of the inner glow (Inside Color) relative to the total bolt width: inner radius = Width/2 * Core Width. |
| inside_color | color | "#f5f8ff" | color | Color of the inner glow/core (straight RGBA, added over the existing composition colors). |
| outside_color | color | "#3b6bff" | color | Color of the outer glow surrounding the core (straight RGBA, added over the existing composition colors). |
| speed | float | 1 | 0..10 (x) | How fast the bolt undulates: phase = time * Speed * 3.0 + seed. With Speed 0 the bolt is static for a given seed; the bolt never uses randomness outside its parameters. |
| stability | float | 0.5 | 0..1 | How closely the bolt follows the start-end line: amplitude multiplier = mix(0.30, 1.60, Stability). Lower values keep the bolt close to the line, higher values bounce more. |
| fixed_endpoint | bool | true | bool | On: the bolt ends exactly at End Point. Off: the end undulates around End Point by up to 5% of layer width/height driven by Speed and Random Seed. |
| pull_force | float | 0 | 0..10 (x) | Strength of a force pulling interior vertices toward Pull Direction: displacement = Pull Force * 0.09 * width * sin(pi*u) * (0.55 + 0.45*sin(1.7*phase + 2)) pixels along the direction vector. |
| pull_direction | float | 90 | 0..360 (degrees) | Direction of the pull force in degrees (0 = right, 90 = down, 180 = left, 270 = up in screen pixel coordinates). |
| random_seed | int | 1 | 0..9999 | Seed for the deterministic noise generator that defines the bolt pattern and its motion phase. |
| rerun_at_each_frame | bool | false | bool | Off: the bolt evolves smoothly with time through Speed. On: frame * 53.17 is added to the noise seed and phase, generating a completely new random bolt on every frame. |
| opacity | float | 100 | 0..100 (percent) | Overall opacity of the generated lightning (scales premultiplied color and alpha before compositing). |
| blending_mode | enum | "Add" | None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten | None renders only the generated layer on transparent. Normal, Add, Screen, Multiply, Overlay, Darken and Lighten composite the generated layer over the original source using Timeline-style blending. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| classic_bolt | Classic white-blue bolt diagonally across the layer, added over the original. | start=[0.1,0.8], end=[0.9,0.2], segments=12, amplitude=15, detail_level=3, detail_amplitude=0.3, branching=0.3, rebranching=0.2, branch_angle=35, branch_seg_length=0.6, branch_segments=4, branch_width=0.5, width=4, width_variation=0.3, core_width=0.5, inside_color="#f5f8ff", outside_color="#3b6bff", opacity=100, blending_mode="Add" |
| jacobs_ladder | Vertical arc pulled downward with high Stability and Pull Force, screened over the source. | start=[0.5,0.94], end=[0.52,0.1], stability=0.85, pull_force=1.2, pull_direction=90, branching=0.25, branch_angle=25, width=5, inside_color="#f2f7ff", outside_color="#7a5cff", speed=1.5, blending_mode="Screen" |
| branching_tree | Dense treelike bolt with many forks and both rebranch twigs. | start=[0.12,0.78], end=[0.88,0.22], amplitude=18, branching=0.9, rebranching=1, branch_angle=50, branch_seg_length=0.8, branch_segments=5, branch_width=0.55, width=3.5, inside_color="#ffffff", outside_color="#39c6ff", blending_mode="Add" |
| thick_neon | Wide cyan-glowing bolt with a narrow white core, screened over the source. | start=[0.12,0.72], end=[0.88,0.28], width=10, core_width=0.4, inside_color="#ffffff", outside_color="#00e5ff", branching=0.2, amplitude=12, width_variation=0.2, blending_mode="Screen" |
| still_matte | Pink-red bolt rendered alone on transparent with extra detail for stills. | start=[0.15,0.8], end=[0.85,0.2], detail_level=4, detail_amplitude=0.45, width=4, outside_color="#ff3366", inside_color="#ffe6ea", opacity=100, blending_mode="None" |
| horizon_strike | Horizontal strike with strong width variation and violet glow, screened over the source. | start=[0.06,0.5], end=[0.94,0.5], amplitude=22, width_variation=0.8, detail_level=4, detail_amplitude=0.5, outside_color="#7a5cff", inside_color="#ffffff", blending_mode="Screen" |

## Defaults and fidelity notes

Adobe does not publish numeric defaults for Lightning. NinoCut defines: Start `[0.1, 0.8]`, End `[0.9, 0.2]`, Segments `12` (2..20), Amplitude `15` (% of layer width), Detail Level `3` (0..8), Detail Amplitude `0.3` (0..1), Branching `0.3` (0..1), Rebranching `0.2` (0..1), Branch Angle `35°` (-180..180), Branch Seg. Length `0.6` (0.05..2), Branch Segments `4` (0..6), Branch Width `0.5` (0..1), Width `4 px` (0.5..24), Width Variation `0.3` (0..1), Core Width `0.5` (0.05..1), Inside Color `#f5f8ff`, Outside Color `#3b6bff`, Speed `1.0` (0..10), Stability `0.5` (0..1), Fixed Endpoint on, Pull Force `0` (0..10), Pull Direction `90°`, Random Seed `1` (0..9999), Rerun At Each Frame off, Opacity `100%`, Blending Mode `Add`. AE's Lightning documents Width / Core Width / Inside Color / Outside Color rather than separate glow radii; NinoCut models them as the inner/outer band formulas above. Branching at "every segment" and Rebranching are capped (4 forks, 2 twigs) for fuel safety; the noise generator, detail octaves, width variation and pull-force motion are NinoCut's own deterministic approximations. Output is RGBA8 (AE Lightning is 8-bpc).

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:90 `
  --effect-plugin com.themikudev.mainfx.lightning `
  --effect-preset classic_bolt --session-id <ID> --json
```

The bolt self-animates with render time (Speed); enable `rerun_at_each_frame` for a completely new strike every frame, or keep it off for smooth undulation.
