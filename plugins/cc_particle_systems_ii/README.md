# CC Particle Systems II

NinoCut MainFX effect `com.themikudev.mainfx.cc_particle_systems_ii` (SDK 1.7.0, manifest `ninocut.plugin/v3`, ABI `ninocut.effect/v2`, stateful image effect).

Clean-room implementation of the documented Adobe After Effects 27.0.1 / CycoreFX HD **CC Particle Systems II** particle system, based only on public documentation (Adobe Simulation effects / CycoreFX HD 1.8.9 manual notes). No vendor source code was used. The documentation publishes **no numeric defaults, ranges or internal equations**, so every default, range, unit and formula below is an explicit clean-room choice.

## Files

| File | Purpose |
| --- | --- |
| `marketplace.json` | `ninocut.plugin/v3` manifest: 24 typed parameters, 8 presets, `state_bytes = 27264`, output `rgba8` / `same`. |
| `effect.ncut` | DSL v3 source: 14 `state` arrays (6816 floats), 6 expression functions, 191 locals, 724 statements. |
| `plugin.wasm` | Built with SDK 1.7.0 `Build.exe` (25132 bytes). |
| `README.md` | This document. |
| `SKILL.md` | Agent usage guidance listed in `skills`. |

## Persistent state

`effect.state_bytes = 27264` = 4 * 6816 floats. The pool uses 6816 of the 65536 allowed state floats (2.65 %).

| State array | Floats | Meaning |
| --- | --- | --- |
| `s_pos[128]` | 2 x 64 | Particle position in source pixels (x right, y down). |
| `s_vel[128]` | 2 x 64 | Particle velocity in px/s. |
| `s_age[64]` | 64 | Age in seconds. |
| `s_life[64]` | 64 | Lifetime (Longevity) captured at birth in seconds. |
| `s_ctrl[512]` | 8 x 64 | Birth-captured controls: animation index, Velocity (px/s), Gravity (px/s^2), Resistance, Extra, Direction (radians), Birth Size, Death Size. |
| `s_col[512]` | 8 x 64 | Birth-captured colours (unpremultiplied): birth r,g,b,a and death r,g,b,a. |
| `s_seed[64]` | 64 | Per-birth hash seed derived from the birth serial. |
| `s_rot[64]` | 64 | Initial rotation angle in radians. |
| `s_born[320]` | 5 x 64 | Birth-captured render flags: Max Opacity (0..1), size jitter factor, spin rate (rad/s = Direction), Opacity Map index, Particle Type index. |
| `draw[768]` | 12 x 64 | Per-frame compacted draw list: px, py, reach^2, radius px, motion angle, rotation, stretch, r, g, b, a, particle type. |
| `cfg[16]` | 16 | Per-frame render config: [0] draw count, [1] Transfer Mode, [2] composite_with_original, [3] cell width, [4] cell height. |
| `ctl[16]` | 16 | Simulation control: [0] init flag, [1] last frame, [2] birth accumulator, [3] birth serial, [4]/[5] previous producer centre px, [6] last fps, [9]/[10] last width/height, [11] live pool count. |
| `cell_n[64]` | 64 | 8 x 8 spatial grid: number of particles whose bounding square touches each cell. |
| `cell_list[4096]` | 64 x 64 | 8 x 8 spatial grid: per-cell particle index lists (64 entries per cell = pool cap). |

State is one buffer per `WasmEffect` instance, zero-initialised on load/reset and retained across calls that return status 0.

## Stepping semantics (pixel (0,0) + gather)

The DSL shader runs once per output pixel. All simulation work happens at output pixel `(0,0)`; every pixel then gathers the resulting draw list:

1. **Reset / pre-roll.** If the instance is fresh, or `frame != ctl[1] + 1`, or `fps`, `width` or `height` changed, the pool is cleared and re-simulated deterministically with a fixed step `dt = 1 / max(fps, 1)`:
   `steps = min(round(clamp(Longevity, 0.1, 4.0) * max(fps, 1)) + min(max(frame, 0), 240), 400)`.
   The first term pre-fills the steady-state stream (up to 4 s of Longevity); the second fast-forwards a non-sequential frame index (up to 240 frames). Emitter velocity is zero during pre-roll.
2. **Sequential frame.** When `frame == ctl[1] + 1` (multi-frame CLI renders, cached node effects, audio-style frame order), one step of `dt = 1/fps` is integrated. Emitter velocity = `(producer_now - producer_prev) * max(fps, 1)` in px/s (clamped to +/-4000), used by Inherit Velocity % and Jet Sideways.
3. **Per step:**
   - Live particles advance (`age += dt`); particles with `age >= life` die and the pool is compacted in order (oldest first).
   - Births: `accumulator += Birth Rate * dt`; while `accumulator >= 1` and fewer than **8 births** were processed this step, one particle is born (`accumulator -= 1`). The accumulator is capped at 8 after the loop.
   - **Pool cap 64:** when 64 particles are live, the slot with the largest `age / life` ratio (oldest relative age) is recycled for the newborn. Steady-state live count is `min(round(Birth Rate * Longevity), 64)`; above `64 / Longevity` births/s the oldest particles die early.
   - Each birth position is `producer + (Radius X * width, Radius Y * height) * sqrt(h1) * (cos 2pi h2, sin 2pi h2)` (uniform in the producer ellipse). Hashes come from `hash2(serial * 3.11 + attempt * 0.77, k)` (attempt 1..4) and `seed = serial * 1.6180339 + 0.113`; `rnd(a, k) = hash2(a * 1.6180339 + 0.37, k * 0.917 + 2.13)`.
   - Random values are deterministic functions of the birth serial, so identical parameter/frame histories yield identical output. There is no ambient randomness.
4. **Draw list + spatial cells (once per frame at (0,0)).** For each live particle the current size, opacity-map value, colour mix, radius, motion angle, stretch, rotation and particle type are written to `draw[]`. The screen is divided into an 8 x 8 grid (`cell_w = width/8`, `cell_h = height/8`); the particle is appended to every cell overlapping its axis-aligned bounding square `[px - reach, px + reach] x [py - reach, py + reach]`.
5. **Gather (every pixel).** The pixel looks up its cell, iterates only that cell's particle list, rejects with `dx^2 + dy^2 > reach^2`, evaluates the analytic coverage/shading of the particle type, combines the particle into the accumulated particle layer with the Transfer Mode, and finally composites the particle layer over the source (or over transparent black when `composite_with_original` is off).

State reads observe writes made earlier in the same call (verified with the 1.7.0 CLI): `(0,0)` updates the state, all other pixels read the new `cfg[]`, `draw[]` and cell lists.

## Parameters (24 typed v3 params)

| # | Name | Type | Default | Range / options | Group | Animat-able | Description |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `birth_rate` | float | 14 | 0..200 /s | Producer | yes | Particles born per second. |
| 2 | `longevity` | float | 1.6 | 0.1..10 s | Producer | **no** | Particle lifetime; documented as not animatable. |
| 3 | `position` | vec2 | [0.5, 0.5] | -1..2 per axis (clamped) | Producer | yes | Producer centre in normalised layer coordinates. |
| 4 | `radius_x` | float | 0.07 | 0..1 | Producer | yes | Producer ellipse radius as fraction of layer width. |
| 5 | `radius_y` | float | 0.07 | 0..1 | Producer | yes | Producer ellipse radius as fraction of layer height. |
| 6 | `animation` | enum | Explosive | Explosive, Fractal Explosive, Twirl, Twirly, Vortex, Fire, Direction, Direction Normalized, Jet Sideways | Physics | yes | Motion system captured at birth. |
| 7 | `velocity` | float | 45 | -500..500 px/s | Physics | yes | Speed at birth; negative reverses directional emission. |
| 8 | `inherit_velocity` | float | 0 | -200..200 % | Physics | yes | Emitter velocity inherited at birth; negative emits backwards. |
| 9 | `gravity` | float | 35 | -500..500 px/s^2 | Physics | yes | Positive pulls down (+y) except Fire/Vortex where positive lifts. |
| 10 | `resistance` | float | 0.4 | 0..10 1/s | Physics | yes | Drag; also decays whirl angular velocity. |
| 11 | `direction` | float | 90 | -360..360 deg | Physics | yes | Emission/phase-wheel angle (0 = right, 90 = up) and polygon spin rate in rad/s. |
| 12 | `extra` | float | 20 | 0..100 % | Physics | yes | Animation-dependent randomness/amount; unused by Explosive. |
| 13 | `particle_type` | enum | Faded Sphere | Line, Star, Shaded Sphere, Faded Sphere, Shaded & Faded Sphere, Bubble, Motion Polygon, TriPolygon, QuadPolygon, Cube, TetraHedron, Textured TriPolygon, Textured QuadPolygon, Lens Convex, Lens Concave, Lens Fade, Lens Darken Fade, Lens Bubble | Particle | yes | Analytic sprite shape, captured at birth. |
| 14 | `birth_size` | float | 0.6 | 0..4 | Particle | yes | Relative size at birth. |
| 15 | `death_size` | float | 0.25 | 0..4 | Particle | yes | Relative size at death. |
| 16 | `size_variation` | float | 20 | 0..100 % | Particle | yes | Per-particle random size deviation, captured at birth. |
| 17 | `opacity_map` | enum | Fade Out | Constant, Fade Out Sharp, Fade Out, Fade In, Fade In and Out, Oscillate | Particle | yes | Lifetime opacity curve, captured at birth. |
| 18 | `max_opacity` | float | 100 | 0..100 % | Particle | yes | Upper opacity level, captured at birth. |
| 19 | `source_alpha_inherit` | bool | false |  | Particle | yes | Emit only where source alpha >= 0.5 (ignored for Origin Constant). |
| 20 | `color_map` | enum | Birth to Death | Birth to Death, Origin to Death, Birth to Origin, Origin Constant | Particle | yes | Lifetime colour interpolation using Birth/Death Color and the source colour at the origin. |
| 21 | `birth_color` | color | #ffd27a |  | Particle | yes | Colour at birth. |
| 22 | `death_color` | color | #ff5a2a |  | Particle | yes | Colour at death. |
| 23 | `transfer_mode` | enum | Composite | Composite, Screen, Add, Black Matte | Particle | yes | How overlapping particles combine in the particle layer. |
| 24 | `composite_with_original` | bool | true |  | Output | no | Clean-room output switch (not a documented original control): on = particles composite over the source, off = particles only over transparent black. |

All documented controls from the research notes are present. `composite_with_original` is the single additional parameter and is explicitly marked as a clean-room switch.

## Behaviour and clean-room formulas

### Coordinates and units

- Pixel space: `x` right, `y` down, origin at the top-left pixel centre. Producer centre = `(position.x * width, position.y * height)`.
- `Direction` is in degrees, `0` = +X (right), `90` = up (-Y), counter-clockwise; converted with `radians()`.
- `Velocity` in px/s, `Gravity` in px/s^2, `Resistance` in 1/s, `Extra` in percent (0..100).

### Birth-captured versus live controls

Documented: "control values affect only the particle at the time of birth, so each particle follows the settings as they were when it was born".

- **Captured at birth into the pool:** Animation, Velocity, Gravity, Resistance, Extra, Direction (motion + spin), Birth Size, Death Size, Size Variation (jitter factor), Opacity Map, Max Opacity, colour map result (birth/death RGBA), Particle Type, initial rotation, lifetime.
- **Read live each frame:** Birth Rate, Longevity (for new births only), Position, Radius X/Y (producer of new births and rotation centre of Twirl/Twirly/Vortex), Inherit Velocity %, Source Alpha Inheritance gate, Transfer Mode, Composite With Original, source layer (origin colour at birth, textured particle types at render time).

### Initial velocity at birth (h1..h4 = rnd(seed, 21..24), E = emitter velocity px/s, V = Velocity)

| # | Animation | Newborn velocity (px/s) |
| --- | --- | --- |
| 0 | Explosive | angle `2pi h1`, speed `abs(V) (0.6 + 0.8 h2)`. Extra unused. |
| 1 | Fractal Explosive | `n = fbm2(3.7 h1 + 0.5, 3.7 h2 + 0.5, 23, 3)`; angle `radians(Direction) + 2pi n`; speed `abs(V) (0.45 + 1.0 h3) (1 + Extra/100 * 0.6 (h1 - 0.5))`. |
| 2 | Twirl | `r = birth - producer`; `omega = radians(Direction)`; `v = omega * (-r.y, r.x) + (r/|r|) * 0.15 abs(V)` (r clamped to length >= 1 px). |
| 3 | Twirly | As Twirl with per-particle sign `s = h1 < 0.5 ? -1 : 1` and outward drift `0.15 abs(V) (0.5 + Extra/100)`. |
| 4 | Vortex | `v = omega * (-r.y, r.x) + (r/|r|) * 0.2 abs(V) + (0, sign_lift * 0.35 abs(V))`, `sign_lift = -1` if Gravity >= 0 else +1 (positive Gravity rises). |
| 5 | Fire | `v = ((h1 - 0.5) * 0.3 abs(V), -abs(V) (0.55 + 0.45 h2))` (launches upward). |
| 6 | Direction | angle `radians(Direction) + (2 h1 - 1) * radians(10 + 1.6 Extra)` (half-angle 10..170 deg); speed `V (0.65 + 0.7 h2)` (signed). |
| 7 | Direction Normalized | `v = (cos dir, -sin dir) * V` (all particles identical speed); Extra widens a birth strip perpendicular to Direction: `offset = (h1 - 0.5) * 2 (Extra/100) (Radius X * width |sin dir| + Radius Y * height |cos dir|)`, applied along `(sin dir, cos dir)`. |
| 8 | Jet Sideways | If `|E| > 0.001`: sideways unit `S = (E.y, -E.x)/|E|`, `speed = abs(V) (0.35 + 0.65 Extra/100) + |E| (0.5 + max(Inherit, 0)/100)`; static emitter falls back to `S = (cos dir, -sin dir)`, `speed = abs(V)`. Rotated by `(h1 - 0.5) * 2 * radians(0.6 Extra)`, scaled by `sign(V) (0.8 + 0.4 h2)`. |

Common to all animations: `v += E * Inherit Velocity / 100` (Inherit Velocity in %, so negative values emit opposite to emitter motion, like a rocket flame).

### Per-step motion (dt = 1/fps, age t, r = pos - producer, omega = radians(Direction))

- **Explosive:** `vy += Gravity dt`; `v /= (1 + Resistance dt)`; `pos += v dt`.
- **Fractal Explosive:** `vx += (2 noise2(1.7 t + 0.13 seed, 3, 5) - 1) * turb * dt`, `vy += (2 noise2(1.7 t + 0.13 seed, 8, 9) - 1) * turb * dt + Gravity dt` with `turb = (0.25 + 0.02 Extra) abs(V)`; then drag and ballistic move.
- **Twirl:** `omega(t) = omega exp(-0.5 Resistance t)`; radial rate `vr = (v . r) / max(|r|^2, 1)`; `v = vr r + omega(t) (-r.y, r.x) + (0, Gravity dt)`; then drag `v /= (1 + Resistance dt)`; move.
- **Twirly:** as Twirl with `omega(t) = s * omega exp(-0.5 Resistance t)`.
- **Vortex:** `omega(t) = omega exp(-0.5 Resistance t)`; radial speed `vr = (v . r)/|r|` grows by `(0.35 |Gravity| + 0.15 abs(V)) dt` (funnel widens with Gravity and Velocity); `v = omega(t)(-r.y, r.x) + (r/|r|) vr + (0, -Gravity dt)` (positive Gravity lifts); drag `v /= (1 + 0.5 Resistance dt)`; move.
- **Fire:** phase `phi = (3 + 5 h1) t + 2pi h2`; `vx = (0.12 + 0.018 Extra) abs(V) sin(phi) + (vx_old - osc) exp(-2.5 dt)`; `vy += -Gravity dt` (positive Gravity rises); drag `v /= (1 + Resistance dt)`; move.
- **Direction / Direction Normalized / Jet Sideways:** ballistic: `vy += Gravity dt`, drag `v /= (1 + Resistance dt)`, move.
- "Turbulence" is mentioned only in the Direction prose of the manual and is not a documented parameter; it is represented by Extra (emission cone) and has no separate force here.

### Size, opacity, colour

- `u = clamp(age / max(life, 0.001), 0, 1)`.
- Size: `size = mix(Birth Size, Death Size, u) * jitter` where `jitter = mix(1, 0.3 + 1.4 rnd(seed, 32), clamp(Size Variation, 0, 100)/100)` is chosen at birth. Radius in pixels `R = max(0.35, size * 0.08 * height)` (clean-room scale: 0.08 of layer height at size 1).
- **Opacity Map** `e(u)` (captured at birth):
  - Constant: `1`
  - Fade Out Sharp: `1 - smoothstep(0.78, 1, u)`
  - Fade Out: `1 - u`
  - Fade In: `u`
  - Fade In and Out: `sin(pi u)`
  - Oscillate: `0.5 + 0.5 cos(4pi u)`
  - Particle alpha = `e(u) * Max Opacity * color_alpha(u)`.
- **Color Map** (captured at birth; origin sampled with bilinear filter at the clamped birth pixel, alpha >= 0.5 gate not applied here):
  - Origin colour is unpremultiplied: `origin_rgb = clamp(source_premult_rgb / max(origin_a, 0.0001), 0, 1)`, `origin_a = source_a`.
  - Birth to Death: birth = Birth Color, death = Death Color.
  - Origin to Death: birth = (origin_rgb, origin_a), death = Death Color.
  - Birth to Origin: birth = Birth Color, death = (origin_rgb, origin_a).
  - Origin Constant: birth = death = (origin_rgb, origin_a).
  - Current colour = per-channel `mix(birth, death, u)`.
- **Source Alpha Inheritance:** active only when the checkbox is on and Color Map is not Origin Constant (documented). A birth attempt is accepted only if the birth position lies inside `[0, width-1] x [0, height-1]` and nearest source alpha at that position is >= 0.5; up to 4 attempts are made per birth tick with independent hashes; if all fail, no particle is born (serial still advances).

### Particle types (18, analytic coverage in premultiplied RGBA; `d = |pixel - centre|`, `rho = d / R`)

| # | Type | Coverage / alpha | Brightness / shading |
| --- | --- | --- | --- |
| 0 | Line | Oriented along motion angle; half-length `3R`, thickness `max(1, 0.5R)`: `cov = clamp(half_thick + 0.5 - |ly|) * clamp(3R + 0.5 - |lx|)`. | `0.65 + 0.35 (1 - |lx|/(3R))`. |
| 1 | Star | Four-point star `f = sqrt(|dx|/(1.7R)) + sqrt(|dy|/(1.7R))`, `cov = clamp((1 - f) * 4 + 0.5)`. | 1 |
| 2 | Shaded Sphere | Disc `cov = clamp(R - d + 0.5)`. | `0.30 + 0.80 max(0, (-0.45 dx - 0.55 dy)/R + 0.70 sqrt(1-rho^2))`. |
| 3 | Faded Sphere | Disc * `(1 - rho^2)`. | 1 |
| 4 | Shaded & Faded Sphere | Disc * `(1 - rho^2)`. | as Shaded Sphere. |
| 5 | Bubble | Disc * `rho^2`. | `0.80 + 0.40 rho^2`. |
| 6 | Motion Polygon | Triangle pointing along motion: nose `a = 0.9R(1 + 1.6 s)`, rear `b = 0.6R(1 + s)`, half-height `h = 0.6R`; `s = clamp(|v|/max(R,0.5) * 0.35, 0, 2.5)` (size grows with velocity). | 1 |
| 7 | TriPolygon | Equilateral triangle, circumradius `1.35R`, rotated; half-plane AA coverage. | `0.45 + 0.55 |cos rot|`. |
| 8 | QuadPolygon | Square, circumradius `1.35R` (half-side `0.955R`), rotated. | `0.45 + 0.55 |cos rot|`. |
| 9 | Cube | Square, circumradius `1.40R`, rotation `0.85 rot`. | `0.35 + 0.65 |cos(0.85 rot + 0.25)|`. |
| 10 | TetraHedron | Triangle, circumradius `1.45R`, rotation `1.1 rot`. | `0.35 + 0.65 |cos(1.1 rot + 0.5)|`. |
| 11 | Textured TriPolygon | Triangle as #7; source mapped across local bbox via `u = 0.5 + lx/(2.7R)`, `v = 0.5 + ly/(2.7R)` (bilinear, clamped). | `0.45 + 0.55 |cos rot|` times texture. |
| 12 | Textured QuadPolygon | Square as #8; source mapped via `u = 0.5 + lx/(1.91R)`, `v = 0.5 + ly/(1.91R)` (covers the square exactly). | `0.45 + 0.55 |cos rot|` times texture. |
| 13 | Lens Convex | Disc. | `1.25 - 0.55 rho^2`. |
| 14 | Lens Concave | Disc. | `0.55 + 0.75 rho^2`. |
| 15 | Lens Fade | Disc * `(1 - rho^2)`. | 1 |
| 16 | Lens Darken Fade | Disc * `(1 - rho^2)`. | `0.40 + 0.60 sqrt(1 - rho^2)`. |
| 17 | Lens Bubble | Disc * `rho^2`. | `0.75 + 0.50 rho^2`. |

- Rotation of polygon types: `rot = rot0 + spin * age`, `rot0 = 2pi rnd(seed, 31)`, `spin = radians(Direction)` rad/s captured at birth (the Direction phase wheel).
- Textured types sample the effect's source layer (bilinear) with premultiplied RGB multiplied by the particle colour, texture alpha and coverage.
- Bounding reach per particle: `R * f + m` px with (type: f, m): Line (3.3, 1.0), Star (2.2, 0.75), spheres/bubble (1.0, 0.75), Motion Polygon (`0.9 * (1 + 1.6 * stretch)`, 1.0), TriPolygon (1.35, 1.0), QuadPolygon (1.35, 0.75), Cube (1.40, 0.75), TetraHedron (1.45, 1.0), Textured TriPolygon (1.35, 1.0), Textured QuadPolygon (1.35, 0.75), lenses (1.35, 1.0). The reach is stored squared in the draw record and used both for the 8 x 8 cell overlap range and the per-pixel circle reject.

### Transfer modes, compositing, output

Particles are gathered in draw order (oldest first, newest on top) into a premultiplied particle layer `acc = (r, g, b, a)`; each particle contributes premultiplied `src = (rgb * shade * ca, ca)` with `ca = coverage * particle_alpha` (clamped 0..1). Transfer Mode applies only among overlapping particles:

- **Composite:** `acc = src + acc (1 - sa)`.
- **Screen:** `acc = src + acc - src * acc` per channel.
- **Add:** `acc.rgb += src.rgb`, `acc.a = min(1, acc.a + sa)`.
- **Black Matte:** particle RGB forced to 0, alpha/occlusion combined as Composite (black occluding shadows/matte).

Final output (premultiplied RGBA8, same dimensions as the source, no custom bounds):

- `composite_with_original = true`: `out = acc + source_premult * (1 - acc.a)` (channel-wise, clamped 0..1).
- `composite_with_original = false`: `out = acc` over transparent black (clamped 0..1).

## Presets (8)

| Name | Summary |
| --- | --- |
| `spark_fountain` | Upward Direction sparks (Line, Add, Fade Out Sharp) arcing under gravity from the bottom centre. |
| `fireworks` | Explosive burst of additive stars from a compact producer. |
| `smoke_plume` | Buoyant Direction smoke (negative Gravity) with growing Shaded & Faded Spheres and Fade In and Out. |
| `twirl_bubbles` | Twirl whirlpool of Screen-blended bubbles with decaying rotation. |
| `vortex_stars` | Rising Vortex funnel of additive stars widening with positive Gravity. |
| `source_twirl` | Twirly source-textured rotating quads, Origin to Death colour map, source alpha inheritance on. |
| `matte_shadows` | Black Matte bubbles darkening the plate as a particle shadow matte. |
| `transparent_confetti` | Direction Normalized stream of Origin Constant textured triangles with Composite With Original off. |

## Caps, limits and clean-room approximations

- **Particle pool cap:** 64 live particles; **8 births per simulation step**; **4 source-alpha birth attempts**; 1 slot recycled (oldest relative age) when the pool is full. Birth Rate * Longevity above 64 saturates density.
- **State caps:** 14 state arrays, 6816 floats, 27264 bytes (limits: 32 arrays, 4096 floats per array, 65536 floats, 1 MiB). `cell_list[4096]` is exactly at the per-array limit and holds 64 cells x 64 entries.
- **Draw / gather:** 12 floats per draw record; 8 x 8 cells of `width/8` x `height/8` pixels; per-cell list order equals birth order.
- **Pre-roll cap:** at most 400 simulation steps per reset; steady-state pre-fill covers at most 4 s of Longevity plus up to 240 frames of frame index. With Longevity > 4 s at frame 0 the pool starts partially filled and fills over the next frames. A single-frame render resets and pre-rolls; a non-consecutive frame on the same instance also resets and pre-rolls deterministically. Rendering the same frame twice resets.
- **Sequential state:** frames are expected in increasing order on one instance (CLI multi-frame renders do this). `--split` workers and independent single-frame renders start from fresh state and rely on deterministic pre-roll. During pre-roll and single-frame renders the emitter velocity is zero, so Inherit Velocity % and Jet Sideways' emitter inheritance only act on sequential frames with an animated `position` (or when params change between sequential frames).
- **Origin colour maps:** colours/alpha are sampled from the source frame present when the particle is born (the current source during pre-roll). Source Alpha Inheritance has no effect for Origin Constant (documented).
- **Original defaults, ranges, units:** undocumented by Cycore/Adobe; all numbers above are clean-room choices. "Supervised" colours (Birth/Death Color) are ordinary colour parameters. The Options dialog / Scrubbers palette are not separate UI; `composite_with_original` is the only added clean-room switch. Motion Blur, AE camera/lights and layer selection for textures are out of scope; textured particles always use the effect source layer.
- **Fuel budget (200M per frame):** measured with SDK 1.7.0 on the 64x64 test project. Default parameters (22 live Faded Spheres) pass at 64x64, 256x256 and 512x512; 1024x1024 exhausts the budget. At 512x512 smaller particles (`birth_size 0.2, death_size 0.1`) also pass. For large frames or dense settings keep particle count and pixel radius modest (`birth_rate * longevity`, `birth_size`, `death_size`). The spatial grid makes the per-pixel cost depend on particles overlapping the pixel's cell instead of the whole pool.
- **Determinism:** output depends only on parameters, frame index, fps, source dimensions/content and sequential state history; no ambient clock or unseeded randomness.

## Build and test

```powershell
& D:\fx\ninocut-sdk-v1.7.0\plugin-sdk\Build.exe --dir D:\fx\NinoCut-MainFX\plugins\cc_particle_systems_ii --check --json
& D:\fx\ninocut-sdk-v1.7.0\plugin-sdk\Build.exe --dir D:\fx\NinoCut-MainFX\plugins\cc_particle_systems_ii --json
```

SDK 1.7.0 check/build result: `ok: true`, diagnostics `[]`, statements 724, locals 191, params 24, state_bytes 27264, skills 1, wasm_bytes 25132. License MIT. Original NinoCut DSL v3 implementation, no third-party assets.
