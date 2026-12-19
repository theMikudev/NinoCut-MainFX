# Foam (native After Effects Simulation effect)

NinoCut MainFX effect `com.themikudev.mainfx.foam` (catalog `fx-native-foam`, v3 image plugin, RGBA8, same dimensions).

Clean-room stateful remake of After Effects' Foam simulation: bubbles are emitted from a rotatable Producer ellipse, live in a persistent particle simulation (up to 128 bubbles across calls), flow, cling, pop and are rendered as procedural preset sprites or as the optional Bubble Texture Layer, with optional Environment Map reflection and an optional luminance Flow Map obstacle/height map.

## After Effects reference
Adobe After Effects 27.0.1 -> Simulation -> Foam. Documented behaviour: time-dependent particle simulation with Producer controls (Producer Point, Producer X/Y Size, Producer Orientation, Zoom Producer Point, Production Rate in average bubbles per 1/30 s), Bubbles controls (Size default 0.5, Size Variance default 0.5, Lifespan, Bubble Growth Speed, Strength, Random Seed), Physics (Initial Speed, Initial Direction, Wind Speed, Wind Direction [keyframable], Turbulence, Wobble Amount, Repulsion, Pop Velocity, Viscosity, Stickiness), Zoom and Universe Size (Zoom, Universe Size default layer size), Rendering (Blend Mode Transparent / Solid Old On Top / Solid New On Top, Bubble Texture presets or User Defined + Bubble Texture Layer, Bubble Orientation Fixed / Physical Orientation / Bubble Velocity, Environment Map, Reflection Strength, Reflection Convergence), Flow Map (luminance height map, white high, black low, first frame only; Flow Map Steepness, Flow Map Fits Layer/Universe, Simulation Quality Normal/High/Intense). Views: Draft (blue bubble ellipses, red producer ellipse, red universe rectangle), Draft + Flow Map (Draft over grayscale flow map), Rendered. Adobe does not publish the internal formulas or most numeric defaults; the formulas and defaults below are a documented clean-room design. AE's 64x64 preset bubble bitmaps are replaced by resolution-independent procedural sprites. Adobe's 8-bpc / MFR flags do not apply to NinoCut's RGBA8 WASM host.

## Persistent state
Manifest `effect.state_bytes = 39456` = 4 * 9864 floats in 15 arrays (each <= 4096, total <= 65536):

| Array | Size | Purpose |
| --- | --- | --- |
| glob | 8 | [0] init flag, [1] last call time, [2] emission carry, [3] ring slot cursor, [4] spawn counter, [5] grid node count, [6] last substep index, [7] reserved |
| ppx, ppy, pvx, pvy | 128 each | particle universe position (u,v in 0..1) and velocity (universe units/s) |
| page, plife, prad, pseed, palive, pori, pspin | 128 each | age, target life, adult radius factor, hash seed, alive flag, physical orientation angle, spin rate |
| ph | 256 | render grid heads: 4 age buckets x 64 cells (8x8 universe cells), -1 = empty |
| pnext, pnode | 4096 each | per-cell insertion nodes (particle index + linked-list next), 4096-node cap per rebuild |

State is host zero-initialized on load/reset and retained across calls with guest status 0; `state NAME[index]` indexed reads/writes have the same rules as buffers (out-of-range read 0, write ignored). A first `pass sim : rgba8` performs the whole simulation update once per call inside `if (x == 0.0 && y == 0.0)` (other pixels write transparent zero); the final `shader` only reads the updated state, so rendering is independent of pixel visit order. Fresh state (`glob[0] == 0`) or a backwards/seeking `time` resets all arrays and runs a pre-roll warm-up of `min(Lifespan, 2.0)` seconds in 1/30 s steps (max 60 steps) so frame 0 already shows developed foam. Later calls advance `dt = time - glob[1]` in `clamp(round(dt * fps), 1, 4) * q` substeps where q = 1 / 2 / 4 for Normal / High / Intense; `--split` chunks and separate render invocations start from fresh zero state.

## Clean-room formulas
- Coordinates: universe coords (u,v) in [0,1]^2. Screen pixel position: `sx = W*(0.5 + (u-0.5)*U*Z)`, `sy = H*(0.5 + (v-0.5)*U*Z)` with U = Universe Size, Z = Zoom. Producer point in universe coords: `p = 0.5 + (ProducerPoint - 0.5) / (ZoomProducerPoint ? U : U*Z)` (selected: moves with the universe while zooming; unselected: pinned to the layer).
- Emission: per substep `carry += ProductionRate * 30 * dt`, spawn `floor(carry)` bubbles (max 64/substep), `carry -= 1`. Spawn position = producer point + rotated ellipse offset with radius `sqrt(h2)`, angle `2*pi*h3`, semi-axes ProducerXSize*W/2 and ProducerYSize*H/2 rotated by Producer Orientation. Per-spawn hashes `h1..h7 = hash2(spawn, RandomSeed + {11,23,37,41,53,67,79})`. A ring cursor picks the first dead slot of 128; when all 128 are alive the spawn is dropped.
- Bubble attributes: adult radius factor `rad = clamp(Size * (1 + SizeVariance*(2*h1 - 1)) * 0.25, 0.004, 0.75)` (fraction of min(W,H)); growth `g(age) = 1 - 0.85*exp(-BubbleGrowthSpeed*age)`; screen radius `R = rad * g * min(W,H)`; life `Lifespan * (0.6 + 0.8*h5)`; initial direction `InitialDirection + (h4 - 0.5)*0.5 rad` (degrees CCW from +X, +Y up); initial speed `InitialSpeed / U` universe units/s.
- Forces per substep (universe units/s^2): wind acceleration = wind vector `(cos(WindDirection), -sin(WindDirection)) * WindSpeed / U`; turbulence = `(noise2(3.1u + 0.7t, 3.1v, seed+3)*2-1, noise2(3.1u+53, 3.1v-0.7t, seed+19)*2-1) * Turbulence * 2`; flow map force = `-gradient(luma) * FlowMapSteepness * 400` divided by the layer span (W*U*Z / H*U*Z for Layer fit, W / H for Universe fit), luma = 0.299r + 0.587g + 0.114b sampled bilinearly with finite-difference step 2 / 1 / 0.5 px for Normal / High / Intense; gradient is zero when the flow_map input is absent, and bubbles accelerate downhill away from white.
- Drag / integration: `v = v * exp(-(0.8*Viscosity + 0.05)*dt) + f*dt`, speed clamped to 4 universe units/s, semi-implicit Euler position update. Early-pop hazard: `p = (1 - Strength) * (0.06 + 2*|f|*U + 0.6*Turbulence) * 0.8 * dt` compared with `hash2(seed*1.37 + age*3.1, 2.3t)`; Strength = 1 never pops early. Bubbles pop when age >= life or when their disc has completely left the universe [0,1]^2.
- Neighbor interactions: each particle scans its own previous-grid cell (4 buckets x up to 2 nodes, at most 6 neighbors) with physical height-unit distances. Overlap (`d < r_i + r_j`): repulsion acceleration `Repulsion * 3 * (r_i+r_j-d)/(r_i+r_j)`, 0 = pass-through. Stickiness: attraction `Stickiness * 0.9 * clamp(1.6 - d/(r_i+r_j), 0, 1)` plus relative-velocity damping `Stickiness * 2 * dt`. A popping bubble pushes neighbors by `PopVelocity * 5 * clamp(1.2 - d/(r_i+r_j), 0, 1) * 0.15` universe units/s and pops a neighbor with probability `clamp(PopVelocity * 0.06, 0, 0.45)` per contact. Physical orientation spin is buffeted by turbulence, clamped to +/-8 rad/s.
- Render grid: after each substep the 256 heads are cleared and every alive particle is inserted (particle index + next link) into every 8x8-universe-cell overlapped by its screen-space AABB times age bucket `floor(clamp(age/life,0,0.9999)*4)`, until the 4096-node cap. Each output pixel thus reads only the 4 bucket heads of its own cell (nearest-candidate lookup, never misses a bubble whose AABB covers the pixel unless the node cap overflowed).
- Shading: each candidate is transformed into sprite space (rotation by Bubble Orientation: Fixed = 0 and sprite stays upright, Physical = stored spin angle, Bubble Velocity = screen velocity angle + 90 degrees), wobbled into an ellipse with eccentricity `WobbleAmount * 0.45 * (2*hash2(seed,7) - 1)` and axis angle `hash2(seed,11)*2pi` (spin*1.3 for Physical), coverage `clamp((1-d)*R*(1-|ecc|) + 0.5, 0, 1)`. Candidate visits are capped at 6 per age bucket (<= 24 per pixel).
- Texture formulas (u,v = sprite-local coordinates, d = normalized radius, hl = exp(-k*((u+0.3..0.36)^2 + (v+0.3..0.36)^2)) highlight, rim = smoothstep(...)): Soft Bubble alpha = 0.16 + 0.42(1-d) + 0.35*rim + 0.55*hl, pale blue to white. Glossy Bubble (default) alpha = 0.24 + 0.5*rim + 0.7*hl + 0.3*hl2 + 0.12(1-d), blue-white with darker blue rim and lower-right hl2 caustic. Soap Bubble: alpha = 0.10 + 0.42*rim + 0.38*hl + 0.10(1-d), RGB = cosine palette over d*1.6 + hash(seed,3) with white highlight. Spit: alpha = 0.05 + 0.22*rim + 0.30*hl + 0.04(1-d) (very transparent). Flock Bird: opaque dark navy V-wing + body silhouette. Ant: opaque brown three-lobe bug silhouette. Crowd Dot: opaque disc with hash hue color and highlight. User Defined: samples `bubble_texture_layer` bilinearly for RGBA at `((0.5+0.5u)*(W-1), (0.5+0.5v)*(H-1))` and unpremultiplies RGB.
- Reflection (only when Reflection Strength > 0): samples `environment_map` bilinearly at `(px + u*conv*R*2, py + v*conv*R*2)` (conv = Reflection Convergence; 0 = flat layer projection, 1 = spherical mapping), weight = ReflectionStrength * sprite alpha ("only opaque pixels reflect"), mixed into sprite RGB. Without an environment_map input the samples are 0. Default Reflection Strength is 0.
- Blending: Transparent draws age buckets 0..3 with premultiplied-over using sprite alpha * coverage; Solid Old On Top draws buckets 0,1,2,3 (oldest last/on top); Solid New On Top draws buckets 3,2,1,0 (youngest last/on top) and replaces colour opacity by coverage. Ordering inside one bucket is arbitrary. The result starts from the premultiplied source layer.
- Draft views: ignore source and sprites; opaque background is black (Draft) or the grayscale luma of `flow_map` sampled nearest at each pixel (Draft + Flow Map, black when absent); blue rings = deformed bubble outlines, red ring = producer ellipse, red rectangle border = universe bounds.
- Limits / approximations: max 128 live particles; 4096 grid nodes per frame (excess insertions skipped); <= 6 candidate visits per age bucket per pixel (<= 24); neighbor scan only own cell up to 6 neighbors; age-bucket ordering only approximates exact age sorting; pre-roll warm-up on fresh state is a clean-room choice; preset sprites are procedural, not Adobe's 64x64 assets; Bubble Texture Layer is mapped to the inscribed disc rather than layering the source; flow map uses only current frame; RGBA8 only; fuel 200M/frame. At large resolutions with dense particles the host fuel budget or candidate cap can truncate the densest areas.
## Parameters
| Name | Type | Default | Range / options | Description |
| --- | --- | --- | --- | --- |
| view | enum | Rendered | Draft, Draft + Flow Map, Rendered | Preview mode. |
| producer_point | vec2 | [0.5, 0.82] | normalized layer coords | Emission ellipse center. |
| producer_x_size | float | 0.25 | 0.001..2.0 | Horizontal diameter / layer width. |
| producer_y_size | float | 0.06 | 0.001..2.0 | Vertical diameter / layer height. |
| producer_orientation | float | 0 | -180..180 deg | Screen-space producer rotation. |
| zoom_producer_point | bool | true | on/off | Producer point zooms with the universe or stays on screen. |
| production_rate | float | 1.0 | 0..20 | Average bubbles emitted per 1/30 s. |
| size | float | 0.5 | 0.05..2.0 | Average adult radius (Size * 0.25 * min(W,H) px). |
| size_variance | float | 0.5 | 0..1 | Adult radius range 1 +/- variance about Size. |
| lifespan | float | 3.0 | 0.1..30 s | Target maximum life (x0.6..1.4 per bubble). |
| bubble_growth_speed | float | 1.5 | 0.05..20 | Exponential growth rate from 15% to 100%. |
| strength | float | 0.85 | 0..1 | Resistance to early popping under forces. |
| random_seed | int | 1 | 0..65535 | Deterministic hash seed. |
| initial_speed | float | 0.15 | 0..2 layer heights/s | Emission speed. |
| initial_direction | float | 90 | -360..360 deg | Emission direction, CCW from +X, 90 = up. |
| wind_speed | float | 0.03 | 0..2 layer heights/s | Wind strength (0 disables wind). |
| wind_direction | float | 0 | -360..360 deg | Wind direction, CCW from +X; keyframable. |
| turbulence | float | 0.05 | 0..2 | Smooth random forces and spin buffeting. |
| wobble_amount | float | 0.2 | 0..1 | Ellipse shape deformation (eccentricity up to 0.45*wobble). |
| repulsion | float | 0.3 | 0..1 | Overlap push; 0 lets bubbles pass through. |
| pop_velocity | float | 0.4 | 0..3 | Push and chain-pop strength of popping bubbles. |
| viscosity | float | 0.2 | 0..10 | Drag rate (0.8*viscosity + 0.05 per second). |
| stickiness | float | 0.2 | 0..1 | Attraction and relative damping between neighbors. |
| zoom | float | 1.0 | 0.1..8 | Magnification about universe center. |
| universe_size | float | 1.0 | 0.1..4 | Universe size relative to the layer. |
| blend_mode | enum | Transparent | Transparent, Solid Old On Top, Solid New On Top | Intersection rendering. |
| bubble_texture | enum | Glossy Bubble | Soft Bubble, Glossy Bubble, Soap Bubble, Spit, Flock Bird, Ant, Crowd Dot, User Defined | Sprite preset or input layer. |
| bubble_orientation | enum | Fixed | Fixed, Physical Orientation, Bubble Velocity | Sprite rotation source. |
| reflection_strength | float | 0.0 | 0..1 | Environment reflection weight (needs environment_map). |
| reflection_convergence | float | 0.5 | 0..1 | 0 = flat projection, 1 = spherical mapping. |
| flow_map_steepness | float | 0.5 | -4..4 | Flow map gradient force gain; negative reverses flow. |
| flow_map_fits | enum | Layer | Layer, Universe | Flow map coordinate space. |
| simulation_quality | enum | Normal | Normal, High, Intense | Substeps 1/2/4 and flow gradient step 2/1/0.5 px. |

### Inputs (all optional)
- `flow_map` (role map): still luminance height map (white high, black low; first frame). Absent -> zero gradient.
- `bubble_texture_layer` (role image): sprite for Bubble Texture = User Defined, mapped onto the bubble disc. Absent -> transparent (nothing drawn for that mode).
- `environment_map` (role image): reflected layer for Reflection Strength > 0. Absent -> black reflection contribution.

## Presets
`glossy_foam` (default-look clean recipe), `soap_bubbles`, `spit_froth`, `flock`, `ants_columns`, `oil_clusters`, `crowd_entry`, `soft_foam`, `reflective`, `intense_flow`, `draft_wireframe`, `draft_flow_map`.

## Behaviour notes
- Best used in sequential renders (`--frames 0:N`) so one instance advances frame by frame; a single-frame render still shows pre-rolled foam from state.
- Animatable parameters: all floats/vec2 except enum/bool/int types; wind_direction and producer_point are keyframable.
- Every preset and the default render with no extra inputs (optional inputs sample as zero when absent).

## Build
`Build.exe --dir plugins\\foam --check --json` then `Build.exe --dir plugins\\foam --json`. Local test: `ninocut plugin install plugins\\foam --version 1.7.0 --json`, `plugin enable com.themikudev.mainfx.foam --json`, `render start project.json --frame 0 --effect-plugin com.themikudev.mainfx.foam [--effect-preset NAME] --session-id <ID> --json`.

License MIT. Original NinoCut DSL v3 implementation, no third-party assets.
