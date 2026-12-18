# Advanced Lightning

NinoCut MainFX effect `com.themikudev.mainfx.advanced_lightning` (After Effects 27.0.1 Generate -> Advanced Lightning, catalog `fx-native-advanced-lightning`).

After Effects documents Advanced Lightning as an electrical-discharge generator that does not self-animate (you animate Conductivity State or other properties), with contextual Lightning Type controls (Origin, Direction / Outer Radius), Core/Glow settings, Alpha Obstacle, Turbulence, Forking, Decay, Decay Main Core, Composite On Original, Complexity, Min. Forkdistance, Termination Threshold, Main Core Collision Only, Fractal Type, Core Drain, Fork Strength and Fork Variation. Adobe does not publish numeric defaults, formulas or the full option lists; the NinoCut plugin implements the documented control set as typed parameters with the explicit procedural model below.

## Procedural model

- **Anchors:** `start` and `end` are normalized layer coordinates converted to pixels `S = (start.x * width, start.y * height)`, `E = (end.x * width, end.y * height)`. `S` is the AE Origin ("Start Point") and `E` is the AE Direction point ("End Point"). For **Omni**, **Anywhere** and **Direction** with Outer Radius > 0 the main target becomes `T = S + normalize(E - S) * Outer Radius`; otherwise `T = E`. For **Vertical**, `T = (S.x, E.y)` so the axis is vertical and all turbulence offsets are horizontal. Path length is `L = max(|T - S|, 1e-4)` in pixels (fallback 1 when degenerate).
- **Axis frame:** unit axis `u = (T - S) / |T - S|`, perpendicular `p = (-u.y, u.x)`.
- **Fractal turbulence:** every vertex offset is a deterministic hash-noise sum. One octave is `al_ft(v, seed, FractalType)`: **Basic** `2*noise1(v,seed)-1`; **Turbulent Smooth** `2*|2*noise1-1|-1`; **Turbulent Sharp** `2*(1-|2*noise1-1|)^2-1`; **Max** the maximum of two Basic noises (second at `v*1.37+7.3, seed+11`); **Random** `2*hash2(round(v), seed)-1`. Complexity `C` (1..5) sums up to five octaves `al_ft(v) + 0.5*al_ft(2.13v+3.7) + 0.25*al_ft(4.31v+9.1) + 0.125*al_ft(8.57v+15.3) + 0.0625*al_ft(17.11v+21.7)`, with octave `k` enabled when `C > k - 0.5`.
- **Phase / evolution:** Conductivity State `c` (0..100) shifts the noise domain by `ph = 0.37 * c`, reshaping the entire bolt. There is no ambient clock: the render is a pure function of parameters, so keyframing Conductivity State or Turbulence animates it.
- **Envelope and amplitude:** `amp = (Turbulence / 10) * 0.30 * L` pixels. Vertex `k` of `N = Segments` is `V_k = S + u*(k/N * L) + p*amp*env(k/N)*turb_k` with `turb_k = al_turb(k*1.37 + 1 + ph, seed 11, C, FractalType)`; `env(u) = 4u(1-u)` for pinned ends, and `(4u(1-u))^0.35` for **Anywhere** (interior vertices near full amplitude). Vertex 0 is exactly `S` and vertex N is exactly `T`. Main segments are capped at **20**.
- **Lightning Types:**
  - **Vertical:** `T = (S.x, E.y)`, perpendicular offsets are horizontal only.
  - **Strike:** the standard jagged bolt from Start to End.
  - **Omni:** main bolt plus two extra 4-segment radial spokes from Start along `±p` of length `Outer Radius` (or `L` when Outer Radius is 0), brightness 0.75.
  - **Anywhere:** free-floating interior vertices (env exponent 0.35), length from Outer Radius.
  - **Direction:** main bolt continues along the Start -> End direction for `Outer Radius` pixels past Start.
  - **Breaking:** fork directions are blended toward `normalize(E - forkOrigin)` by `bias = 0.15 + 0.7 * clamp(|E - S| / diagonal, 0, 1)`, so forks focus toward the Direction point more strongly as Start and End separate.
  - **Bouncy:** adds `0.11 * L * env(u) * sin(6*pi*u + 0.31*ph)` to the main offsets.
  - **Two-Way Strike:** renders the main chain Start -> End and a second, differently seeded chain (seed +101, phase +53) from End -> Start. Forks attach only to the first chain.
- **Forks:** requested count `nf = (Forking < 12.5%) ? 0 : min(floor(Forking*4 + 0.25), 4)`, further limited by `floor(L / max(Min. Forkdistance, 1))` (so a larger Min. Forkdistance removes forks when the path is too short). Fork `b` starts exactly at main vertex index `round((b+1)/(nf+1) * N)` clamped to 1..N-1, leaves along `p * side` (side alternates +1, -1), has length `0.30 * L * (0.75 + 0.35 * hash2(b+3, 23))` and consists of exactly **4** segments with the same turbulence function (amplitude 0.8x, seed `37 + 13b`, per-vertex noise `j*1.43 + 5 + ph + 7.7b`).
- **Segment weights:**
  - Main core, Decay Main Core on: `w = 1 - Decay * t^1.5 * 0.92` at segment midpoint `t`; off: `w = 1`.
  - Core Drain (when nf > 0): main weight is multiplied by `clamp(1 - 0.45 * Core Drain * sum_b exp(-((t - t_b)/0.07)^2), 0.1, 1)` with `t_b = (b+1)/(nf+1)`.
  - Fork base opacity `= clamp(Fork Strength * (1 - 0.4 * Core Drain) * (1 - 0.8 * Fork Variation * hash2(b+7, 31)), 0.03, 1)` (spokes: `0.75 * (1 - 0.5 * Fork Variation * hash2(b+5, 43))`). Fork segment `j` (1..4) at midpoint `v = (j-0.5)/4` has weight `base * (1 - Decay * v * 0.9)` and core radius `Core Radius * (0.80 - 0.35 * v)`.
- **Alpha Obstacle:** for each segment the closest point `Q` to the pixel is computed and the source alpha is sampled there. With `|Alpha Obstacle| > 0`: `o = alpha(Q)` for positive values (opaque pixels are obstacles, the bolt wraps around them) and `o = 1 - alpha(Q)` for negative values (the bolt stays inside opaque areas); attenuation `= clamp(1 - |Alpha Obstacle| * mix(1.8, 0.35, Termination Threshold/100) * o, 0, 1)` multiplies the segment weight. Higher Termination Threshold lowers the gain (0.35x at 100%) so the discharge persists longer near obstacles. Main Core Collision Only makes forks ignore obstacles. **Approximation:** NinoCut attenuates segments at obstacle pixels instead of physically re-routing the polyline around alpha boundaries.
- **Core + glow rendering:** for every segment (main, fork, spoke, second two-way chain) the pixel distance `d` to the closest point on the segment is computed (clamped projection). Per segment: core coverage `= clamp(rc + 0.5 - d, 0, 1) * w` (1 px anti-aliased edge around radius `rc`), glow `= Glow Opacity * w * exp(-2.8 * max(d - rc, 0) / Glow Radius)` when Glow Radius > 0. Both are combined across all segments with **max** (no additive blow-up at forks). Final lightning light is `L = coreCov * coreColor.rgb * coreColor.a + (1 - coreCov) * glow * glowColor.rgb * glowColor.a` clamped 0..1, with premultiplied alpha `max(L.r, L.g, L.b)`.
- **Composite:** with Composite On Original off (default) the lightning is output alone on transparent. With it on (and Blending Mode != None) the generated layer `G` is composited over the premultiplied source `B` with straight colors `Cs = G.rgb / G.a`, `Cb = B.rgb / B.a`: `out = G.rgb*(1 - B.a) + B.rgb*(1 - G.a) + G.a*B.a*blend(Cb, Cs)`, `alpha = G.a + B.a*(1 - G.a)`. Blend functions: Normal `Cs`; Add `min(1, Cb+Cs)`; Screen `Cb+Cs-Cb*Cs`; Multiply `Cb*Cs`; Overlay `Cb<0.5 ? 2*Cb*Cs : 1-2*(1-Cb)*(1-Cs)`; Darken `min(Cb,Cs)`; Lighten `max(Cb,Cs)`.
- **Passes / fuel:** Pass `al_build` runs the fractal turbulence and polyline construction once (only on pixel 0,0) and writes the segment table into declared buffers: `AL_AX, AL_AY, AL_BX, AL_BY, AL_W` (weight), `AL_R` (core radius), `AL_FK` (1 for forks/spokes, 0 for the main core) and `AL_META[0]` (segment count), each 64 floats. The final shader loops over `0 .. AL_META[0]-1` and evaluates the distance/coverage model per pixel. Worst case 2*20 main + 4*4 fork + 2*4 spoke = 64 segments per pixel (typical Strike default: 12 + 4 = 16), well inside the 200M fuel budget at 64x64. Segment and fork counts are capped (20 segments, 4 forks, 4 segments per fork/spoke) for bounded fuel.
- **Output:** RGBA8, same dimensions as the source, premultiplied, clamped 0..1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| start | vec2 | [0.12,0.82] | normalized vec2 (0..1 = layer) | Start of the lightning path in normalized layer coordinates (0..1 = layer width/height). This is the AE Origin: the main core starts here and forks/spokes originate from it. |
| end | vec2 | [0.88,0.18] | normalized vec2 (0..1 = layer) | End (target) of the lightning path in normalized layer coordinates. This is the AE Direction point: Direction, Breaking and Omni/Anywhere path length use the Start -> End direction. |
| lightning_type | enum | "Strike" | Vertical, Omni, Anywhere, Direction, Strike, Breaking, Bouncy, Two-Way Strike | Characteristics of the discharge. Vertical: horizontal-only offsets (straight down/up from Start to End.x). Omni: bolt plus two radial spokes from Start of length Outer Radius. Anywhere: free-form path pinned only at the ends, length Outer Radius. Direction: continues past End along the Start->End direction for Outer Radius px. Strike: classic jagged bolt Start->End. Breaking: forks bend toward End (stronger with distance). Bouncy: adds a low-frequency sinusoidal bounce. Two-Way Strike: a second differently seeded bolt from End to Start. |
| outer_radius | float | 96 | 0..512 (pixels) | Distance the discharge travels from Start for Omni, Anywhere and Direction types (sets the main bolt length when > 0 and the Omni spoke length). 0 falls back to the Start->End distance. |
| conductivity_state | float | 0 | 0..100 (percent) | Shifts the turbulence domain to reshape the whole bolt. The effect never self-animates: keyframe Conductivity State (or Turbulence) to animate it. |
| segments | int | 12 | 2..20 | Number of straight segments in the main polyline (capped at 20 for fuel safety). |
| turbulence | float | 2.5 | 0..10 (x) | Amount of turbulence in the path. Peak vertex offset is (Turbulence / 10) * 0.30 * path length; 0 leaves only the type-specific shape (bounce/spokes). |
| complexity | int | 2 | 1..5 | Number of fractal octaves (1..5) summed per vertex offset; higher values add finer jagged detail. |
| fractal_type | enum | "Basic" | Basic, Turbulent Smooth, Turbulent Sharp, Max, Random | Fractal turbulence profile: Basic signed value noise; Turbulent Smooth folded absolute noise; Turbulent Sharp squared ridge; Max the maximum of two noises; Random hashed per-vertex values. |
| forking | float | 35 | 0..100 (percent) | Percentage of the main bolt that is forked. The fork count is floor(Forking * 4 + 0.25), capped at 4 and limited by Min. Forkdistance. |
| min_forkdistance | float | 24 | 0..200 (pixels) | Minimum pixel spacing between forks. Additional forks are dropped when path_length / Min. Forkdistance is smaller than the requested fork count. |
| fork_strength | float | 55 | 0..100 (percent) | Base opacity of a new fork as a percentage, scaled down by Core Drain (factor 1 - 0.4 * Core Drain). |
| fork_variation | float | 40 | 0..100 (percent) | Deterministic per-fork opacity variation: base fork opacity is reduced by up to 80% * Fork Variation using a hash of the fork index. |
| core_drain | float | 25 | 0..100 (percent) | Percentage by which core strength is drained at fork origins: the main core is multiplied by 1 - 0.45 * Core Drain * gaussian(t - t_fork, sigma 0.07) around each fork, and fork opacity is reduced by 1 - 0.4 * Core Drain. |
| decay | float | 25 | 0..100 (percent) | Continuous dissipation: forks fade toward their tips by (1 - Decay * v * 0.9); the main core also fades toward End by (1 - Decay * t^1.5 * 0.92) when Decay Main Core is on. |
| decay_main_core | bool | false | bool | When on, the main core decays along the path with Decay; when off, only forks decay. |
| core_radius | float | 2.5 | 0.5..16 (pixels) | Half-width of the solid anti-aliased core in pixels (coverage = clamp(Core Radius + 0.5 - distance, 0, 1) * segment weight). |
| glow_radius | float | 14 | 0..80 (pixels) | Outward exponential glow falloff length in pixels outside the core: exp(-2.8 * max(distance - core radius, 0) / Glow Radius). 0 disables the glow. |
| glow_opacity | float | 75 | 0..100 (percent) | Opacity of the glow halo. Set to 0 to disable glow rendering entirely. |
| core_color | color | "#f2f7ff" | color | Straight color of the solid core (its alpha scales the core contribution). |
| glow_color | color | "#5b8cff" | color | Straight color of the outer glow halo (its alpha scales the glow contribution). |
| alpha_obstacle | float | 0 | -1..1 | Influence of the source alpha channel on the discharge. Above 0 segments whose closest point lies on opaque pixels (alpha > 0) are attenuated (wraps around opaque obstacles); below 0 segments in transparent areas are attenuated (stays inside opaque areas); 0 disables. NinoCut approximates obstacle avoidance by attenuating segments, not by re-routing the path. |
| termination_threshold | float | 50 | 0..100 (percent) | Resistance level at which a path terminates in obstacles. Obstacle gain = /Alpha Obstacle/ * mix(1.8, 0.35, Threshold/100): lower values terminate more easily, higher values persist around obstacles. |
| main_core_collision_only | bool | false | bool | When on, Alpha Obstacle attenuation is applied only to the main core; forks ignore obstacles. |
| composite_on_original | bool | false | bool | Off: only the lightning is rendered on transparent. On: the lightning is composited over the original layer with Blending Mode (AE default behavior uses Add). |
| blending_mode | enum | "Add" | None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten | None renders only the generated layer on transparent. Normal, Add, Screen, Multiply, Overlay, Darken and Lighten composite the generated layer over the original source using Timeline-style blending. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| classic_strike | White-blue jagged strike diagonally across the layer, added over the original. | lightning_type="Strike", start=[0.12,0.82], end=[0.88,0.18], turbulence=2.5, forking=35, core_radius=2.5, glow_radius=14, glow_opacity=75, composite_on_original=true, blending_mode="Add" |
| storm_vertical | Vertical discharge with strong turbulence and four forks, added over the original. | lightning_type="Vertical", start=[0.5,0.06], end=[0.5,0.94], turbulence=4.2, complexity=3, forking=85, min_forkdistance=8, core_radius=2.5, glow_radius=18, glow_opacity=85, glow_color="#7ab8ff", composite_on_original=true, blending_mode="Add" |
| omni_discharge | Omni discharge with two radial spokes of Outer Radius length from the origin. | lightning_type="Omni", start=[0.5,0.52], end=[0.9,0.52], outer_radius=48, turbulence=3, forking=50, min_forkdistance=6, core_radius=2, glow_radius=16, glow_opacity=80, glow_color="#5b8cff", composite_on_original=true, blending_mode="Screen" |
| breaking_bolt | Breaking type where four forks bend toward the End point, rendered on transparent. | lightning_type="Breaking", start=[0.18,0.16], end=[0.82,0.84], turbulence=2.2, forking=100, min_forkdistance=6, fork_strength=70, core_radius=2, glow_radius=12, glow_color="#8f6bff", composite_on_original=false |
| two_way_clash | Two-way strike with two bolts meeting from opposite ends in warm gold. | lightning_type="Two-Way Strike", start=[0.14,0.24], end=[0.86,0.76], turbulence=3.2, complexity=3, forking=50, min_forkdistance=10, core_color="#fff5d6", glow_color="#ff9d3c", core_radius=2.2, glow_radius=16, composite_on_original=true, blending_mode="Add" |
| alpha_confined | Negative Alpha Obstacle keeps the bolt inside the opaque source region, added over the original. | lightning_type="Bouncy", start=[0.1,0.78], end=[0.9,0.22], turbulence=2.4, forking=35, alpha_obstacle=-0.8, termination_threshold=65, composite_on_original=true, blending_mode="Add" |
| neon_magenta | Magenta glow-only bolt with wide core and no composite, for standalone mattes. | lightning_type="Direction", start=[0.2,0.7], end=[0.8,0.3], outer_radius=48, turbulence=2.8, forking=60, min_forkdistance=8, core_color="#ffe6ff", glow_color="#ff2bd6", core_radius=3, glow_radius=20, glow_opacity=90, composite_on_original=false |

## Defaults and fidelity notes

Adobe does not publish numeric defaults for Advanced Lightning. NinoCut defines: Start `[0.12, 0.82]`, End `[0.88, 0.18]`, Lightning Type `Strike`, Outer Radius `96 px`, Conductivity State `0%`, Segments `12` (2..20), Turbulence `2.5`, Complexity `2` (1..5), Fractal Type `Basic`, Forking `35%`, Min. Forkdistance `24 px`, Fork Strength `55%`, Fork Variation `40%`, Core Drain `25%`, Decay `25%`, Decay Main Core off, Core Radius `2.5 px`, Glow Radius `14 px`, Glow Opacity `75%`, Core Color `#f2f7ff`, Glow Color `#5b8cff`, Alpha Obstacle `0`, Termination Threshold `50%`, Main Core Collision Only off, Composite On Original off, Blending Mode `Add`. The AE "Core Settings" group is not itemized in official sources, so Core Radius / Core Color / Glow Radius are NinoCut definitions; the AE Fractal Type and Lightning Type option lists are not enumerated in the consulted docs, so NinoCut uses the documented type names and the five Fractal Types above. Alpha Obstacle path re-routing, atmospheric resistance simulation and fork strength as a literal percentage of Core Drain are modeled by the formulas in this README. Output is RGBA8 (AE Advanced Lightning is 8-bpc).

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:90 `
  --effect-plugin com.themikudev.mainfx.advanced_lightning `
  --effect-preset classic_strike --session-id <ID> --json
```

Animate Conductivity State to make the bolt crackle (Advanced Lightning does not self-animate):

```json
{"conductivity_state":{"keyframes":[{"frame":0,"value":0},{"frame":30,"value":35},{"frame":60,"value":70},{"frame":90,"value":100}],"interpolation":"linear"}}
```
