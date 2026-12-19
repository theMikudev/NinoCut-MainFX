# CC Particle World

NinoCut MainFX effect `com.themikudev.mainfx.cc_particle_world` (catalog id `fx-native-cc-particle-world`). Clean-room 1:1 remake of the documented Adobe After Effects 27.0.1 / CycoreFX HD **CC Particle World** simulation effect, based only on the public research notes in `research/parts/native_cc-03.md`, the CycoreFX HD 1.8.9 manual and Adobe's Simulation effects documentation; no vendor source code was used. Where the documentation lacks formulas, defaults and numeric ranges, this implementation uses the explicit clean-room model below.

CC Particle World provides a three-dimensional particle environment: a Producer ellipsoid in world space, eleven Physics animation systems, 22 Particle types, colour and opacity evolution over each particle's life, floor interaction (Ice, Glue, Bounce), floor reflection/projection, depth cueing, transfer modes and a built-in effect camera. Because NinoCut v3 plugins are per-pixel shaders, the simulation runs in **persistent per-instance state arrays** (`effect.state_bytes = 5056` = 1264 floats).

## Persistent state model

The manifest declares `state_bytes = 5056` = 4 * 1264 floats, matching the DSL arrays exactly:

| State array | Floats | Meaning |
| --- | --- | --- |
| `sim_pos[96]` | 3 x 32 | Particle world positions (x, y, z). |
| `sim_vel[96]` | 3 x 32 | Particle world velocities. |
| `sim_age[32]` | 32 | Age in seconds (`< 0` = empty slot). |
| `sim_life[32]` | 32 | Lifespan in seconds captured at birth. |
| `sim_seed[32]` | 32 | Deterministic per-birth hash seed. |
| `sim_rot[32]` | 32 | Rotation angle (radians): initial randomness + spin. |
| `sim_born[320]` | 10 x 32 | Birth-captured controls: Velocity, Gravity, Resistance, Extra, Extra Angle, Birth Size, Death Size, Max Opacity, Delay, Animation index. |
| `sim_ext[32]` | 32 | Per-particle size variation hash. |
| `draw[384]` | 12 x 32 | Compacted screen-space draw list: sx, sy, radius px, depth, r, g, b, alpha, angle, stretch, valid, bound^2. |
| `draw2[128]` | 4 x 32 | Texture helpers: crop offset x/y, texture-time shift px. |
| `cfg[64]` | 64 | Per-frame configuration (particle type, transfer, colours, camera, grid, draw count). |
| `ctl[16]` | 16 | init flag, last frame, birth accumulator, birth serial, previous producer position. |

**Stepping.** The shader body runs once per output pixel. Pixel `(0,0)` performs all frame preparation once:

- If the instance is fresh (`ctl[0] == 0`) or the requested frame is not `ctl[1] + 1`, the whole particle pool is reset and re-simulated deterministically with a pre-roll: `warm = round(min(clamp(2*Longevity, 1, 4) * fps, 180))` steps to establish the steady-state stream before frame 0, then `min(frame, 240)` additional steps. Single-frame renders and non-sequential jumps are therefore deterministic and already populated.
- When frames are rendered sequentially on the same instance (CLI multi-frame renders), one step of `dt = 1/fps` is integrated per frame. Guest status stays 0, so the host commits state after each frame.
- A step first advances all live slots (age, delay release, physics, floor collision, spin) and then applies births: `accumulator += Birth Rate * dt`; each whole unit spawns one particle into the lowest empty slot, or overwrites the slot with the largest `age/life` ratio when all 32 slots are live. At most 12 births are processed per step (cap).
- Because the pool holds 32 particles, the steady-state live count is `min(round(Birth Rate * Longevity), 32)`; when `Birth Rate * Longevity > 32` the oldest particles are recycled early (effective lifetime `32 / Birth Rate`), and warm-up can freeze slots if Birth Rate exceeds 32/Longevity.
- Pixel `(0,0)` then projects, colours, depth-cues and compacts the live particles into `draw[]` and writes `cfg[]` (including `draw count`). Every pixel gathers the compacted list with a squared-distance bounding test. State reads see writes made earlier in the same call (tested with the 1.7.0 CLI over sequential frames).

## Behavior and formulas (clean-room definition)

### World, producer and births

- World coordinates: 1.0 unit = source layer width; +X right, +Y up, +Z toward the camera; origin at the layer centre. Producer position = (`producer_x`, `producer_y`, `producer_z`), spawn volume = ellipsoid with radii (`radius_x`, `radius_y`, `radius_z`): uniform direction on the unit sphere times `u^(1/3)`.
- Every birth draws independent hash values from `hash3(serial*1.371+0.113, 7.31, 19.73)` and derived seeds.
- **Birth-captured controls:** Velocity, Gravity, Resistance, Extra, Extra Angle, Animation, Birth Size, Death Size, Max Opacity, Delay Particle Release and initial rotation randomness are stored with the particle at birth; later parameter changes affect only newly born particles (as documented: control values only affect particles at birth). Longevity is static and marked non-animatable. Particle Type, colour, camera, rotation speed, size variation and transfer mode act on rendering/motion each frame.
- **Inherit Velocity %:** at a sequential frame, producer velocity = `(producer(frame) - producer(frame-1)) * fps`; that vector times `Inherit Velocity / 100` is added to every newborn's velocity. It is zero during pre-roll (no history); negative values emit backwards like a rocket flame.

### Animation systems (11)

Main axis **A** = normalized `direction_axis` (default up, +Y); **U, V** are an orthonormal basis perpendicular to A. `golden = 2.39996323` rad. Initial speed factor scales with Velocity `v0`.

| # | Animation | Clean-room initial velocity / motion |
| --- | --- | --- |
| 0 | Explosive | Uniform random sphere direction, speed `v0*(0.75+0.5*h)`. Extra unused. Ballistic integration. |
| 1 | Direction Axis | Direction = `A + (U cos t + V sin t)*w`, `t = radians(Extra Angle) + serial*golden`, `w = clamp(Extra,0,2)*0.55`; speed `v0*(0.85+0.3*h)`. |
| 2 | Cone Axis | Cone half-angle `radians(clamp(|Extra Angle|,0,90))*(0.15+0.85*h)*clamp(1+0.25*Extra,0.2,2)`; azimuth `serial*golden`, direction = `A cos a + radial sin a`; Extra adds randomness to the cone opening. |
| 3 | Viscouse (obsolete) | Uniform random sphere direction, speed `v0*clamp(1-0.15*Extra,0.05,2)`. |
| 4 | Twirl | Tangential start around A; during integration tangential acceleration `v0*3*exp(-max(Extra,0)*0.4*age)/((0.35+rho+0.04)*rho)` around the axis plus inward pull `-perp*max(v0,0)*1.2`; Extra sets rotation deceleration. Ballistic gravity applies. |
| 5 | Twirly | Position-driven rotation of the perpendicular offset around A at `omega = radians(Extra Angle)*(1+0.15*Extra)` (fallback `2.5*sign(v0)` when zero) plus radial expansion `(max(v0,0)*0.55+0.05)` /s and axis drift `0.15*v0`. |
| 6 | Vortex | Perpendicular offset rotates at `omega*exp(-max(|Extra|,0.05)*0.45*age)` (fallback 110 deg/s), expands by `(0.3+0.8|Extra|)` /s and rises along A at `v0*0.55+0.1` /s: accelerating width, decelerating rotation. |
| 7 | Fire | Rises opposite the gravity direction; acceleration `-gdir*Gravity*1.6 + (U*cos(6*age+seed*31)*2.2 + V*sin(5.1*age+seed*17)*1.4)*Extra`. Positive Gravity makes particles rise (documented). |
| 8 | Jet Sideways | Producer velocity is rotated sideways: direction `normalize(-pv.z, 0.15*pv.y, pv.x)` with speed `v0*clamp(0.6+1.2|pv|,0.2,3)`; deterministic sideways fallback when the producer is static; Extra adds random spray. |
| 9 | Fractal Omni | Direction from three `noise3` channels at frequency `clamp(|Extra|,0.05,8)+0.5` and model offset `floor(|Extra Angle| mod 4)*17`; speed `v0*(0.6+0.8*noise)`. |
| 10 | Fractal Uni | Volcanic cone around A: axial component `max(0.3, noise1)`, radial spread from noise (model offset `floor(|Extra Angle| mod 4)*13`), swirl azimuth from noise; speed `v0*(0.7+0.6*noise)`. |

### Physics, floor and rotation

- **Gravity:** acceleration `Gravity * gdir` where `gdir = normalize(gravity_direction)` (default `(0,-1,0)` down; negative values rise).
- **Resistance:** velocity divided by `1 + Resistance*dt` each step (continuous drag).
- **Delay Particle Release:** for the first `Delay * life` seconds a particle remains frozen at its spawn position before its motion starts.
- **Floor (Supervised):** plane `y = floor`. Applied to Explosive, Direction Axis, Cone Axis, Jet Sideways, Fractal Omni, Fractal Uni, and Ice only for Viscouse; Twirl, Twirly, Vortex and Fire ignore floor interaction (documented). Bounce is ignored when Resistance > 0 (documented). When a particle crosses below the floor moving down:
  - **Ice:** clamps y to the floor, zeroes vertical velocity, slides horizontally with mild friction `1-0.8*dt`.
  - **Glue:** clamps y, stops all motion.
  - **Bounce:** reflects vertical velocity with restitution `Bounce Amount * mix(1, 0.35+1.3*hash, Bounce Random/100)` (clamped 0..1); Bounce Spread perturbs horizontal velocity by `(hash-0.5)*2*spread*|v_in|`; speeds below 0.04 rest on the floor.
- **Rotation:** angle advances by `radians(Rotation Speed) * dt * spinDir` (per-particle sign from seed); Initial Rotation scatters the birth angle by `(hash-0.5)*2*pi*Initial Rotation/100`.

### Camera and projection

- Effect camera: `focal = 0.5*width / tan(radians(FOV)/2)`; camera sits at distance `Distance` (layer widths) on +Z looking at the origin, rotated by `Rotation Z` (roll), then `Rotation Y` (yaw), then `Rotation X` (pitch). With defaults (Distance 1.2, FOV 45) 1 world unit at the origin spans about one layer width.
- World point `p` is rolled/yawed/pitched into camera space `(cx, cy, cz)`; depth `d = Distance - cz`; screen position `(width/2 + cx*focal/d, height/2 - cy*focal/d)`; particle radius px = `0.08 * size * focal / d`. Points with depth `<= 0.04` are culled.

### Render preparation (per particle per frame at pixel 0,0)

- **Size:** `size = mix(Birth Size, Death Size, u) * mix(1, 0.4+1.2*hash, Size Variation/100)`, `u = age/life`; world radius = `0.08*size`.
- **Colour Map:** `Custom` samples the five-stop `custom_colors` gradient at `u`; `Birth to Death` mixes Birth Color to Death Color by `smoothstep(u)`; `Origin to Death` mixes the unpremultiplied source colour sampled at the projected particle position toward Death Color; `Birth to Origin` mixes Birth Color toward that source colour; `Origin Constant` uses the sampled source colour for the whole life.
- **Volume Shade:** brightness `1 - VolumeShade/100 * (0.35 - 0.3*zrel)`, `zrel = clamp((z - producer_z)/max(2.5*radius_z, 0.25), -1, 1)` (particles toward the camera are brighter, those behind the producer darker).
- **Opacity Map:** presets over `u`: Constant 1; Linear Fade `1-u`; Fade In `min(1,4u)`; Fade Out `min(1,4(1-u))`; Bell `3u(1-u)` (max 0.75); Triangle `1-|2u-1|`; Pulse `0.55+0.45 cos(4*pi*u)`; Square smooth 0.15..1 plateau. Soften blends toward `smoothstep(raw)` by `Soften/8`; Normalize divides Bell by 0.75 so its peak reaches 1. Particle alpha = Max Opacity * map(u) * colour alpha.
- **Depth Cue:** `cue = clamp((depth - Distance)/Depth Cue Distance, 0, 1)` for particles behind the focus plane; Fade multiplies alpha by `1-cue`, Fog mixes colour toward Fog Color.
- **Render Particles:** Full Render, Above Floor (`y >= floor`), On/Under Floor (`y <= floor`).
- **Render Animation:** Standard; Reflected on Floor mirrors `y` across the floor plane and flips vertical velocity; Projected on Floor projects the particle along the world light direction onto `y = floor` (particles are culled if the light is parallel to the floor).
- **Motion stretch:** Line, Motion Polygon and Motion Square use the screen-space velocity direction and stretch = `clamp(speed_px/fps / max(radius,0.5), 0, 2.5)`. Force Motion Blur applies the same directional stretch to every shape and compensates alpha by `1/(1+0.5*stretch)` (clean-room approximation of motion blur).

### Particle types (22)

All shapes are antialiased analytically (no source taps except textured types); pixel coverage is premultiplied RGBA. `rho = dist/radius`.

| # | Type | Clean-room shape |
| --- | --- | --- |
| 0 | Line | Antialiased segment of half-length `3*rad*(1+stretch)`, thickness `max(1, 0.55*rad)`, oriented along motion/rotation. |
| 1 | Star | Four-pointed star: `sqrt(|x|/R)+sqrt(|y|/R) <= 1`, `R = 1.7*rad`. |
| 2 | Shaded Sphere | Disc lit by the directional light in camera space: `0.30+0.72*max(0,dot(n,L))` plus a `pow(ndl,18)*0.55` specular. |
| 3 | Faded Sphere | Disc alpha `1-rho^2`. |
| 4 | Darkened & Faded Sphere | As Faded Sphere with brightness `0.35+0.65*sqrt(1-rho^2)`. |
| 5 | Bubble | Alpha `rho^2` (faded centre, bright rim), brightness `0.75+0.6*rho^2`. |
| 6 | Motion Polygon | Triangle stretched along velocity by `1+1.6*stretch`, height `0.8`. |
| 7 | Motion Square | Quad stretched along velocity by `1+1.3*stretch`, height `0.8`. |
| 8 | TriPolygon | Regular triangle, circumradius `1.2*rad`, rotated by particle angle. |
| 9 | QuadPolygon | Regular square, circumradius `1.2*rad`, rotated by particle angle. |
| 10 | Textured TriPolygon | Triangle mask with the source layer mapped across its bounding box, multiplied by particle colour. |
| 11 | Textured QuadPolygon | Square mask with the source layer mapped across its bounding box, multiplied by particle colour. |
| 12 | Tetrahedron | Approximate rotating triangular silhouette with facet shade `0.32+0.68*|cos(angle+0.9)|`. |
| 13 | Cube | Rotating square silhouette with linear facet shading. |
| 14 | Lens Convex | Disc, brightness `1.22-0.5*rho^2`. |
| 15 | Lens Concave | Disc, brightness `0.5+0.75*rho^2`. |
| 16 | Lens Fade | Disc alpha `1-rho^2`. |
| 17 | Lens Darken Fade | As Lens Fade with brightness `0.4+0.6*sqrt(1-rho^2)`. |
| 18 | Lens Bubble | Alpha `rho^2`, brightness `0.75+0.6*rho^2`. |
| 19 | Textured Square | Axis-aligned square (side `2.5*rad`), source layer mapped across it and multiplied by particle colour; no rotation. |
| 20 | Textured Disc | Rotating disc textured from the source layer: diameter `min(width,height)`, random crop scaled by `cropScale = clamp(1-Scatter/150, 0.05, 1)` (Scatter 75 crops a quarter-area window) and shifted by Scatter offsets; samples with repeat wrap; colour = texture * particle colour. |
| 21 | Textured Faded Disc | Textured Disc with `1-rho^2` alpha fade toward the edge. |

Align to direction orients textured discs along screen velocity; Texture Time shifts the texture lookup (Current = none, Birth = fixed per-particle offset, From Start = offset proportional to age). NinoCut cannot select arbitrary layers as a Texture Layer, so textured particles always sample the effect's source layer (`texture_layer` only offers `Source`).

### Transfer, composite, grid and output

- **Transfer Mode** combines overlapping sprites in the gather loop: Composite = premultiplied source-over; Screen = premultiplied screen; Add = additive colour with clamped alpha; Black Matte = particles render black while still occluding (usable for shadows/mattes).
- **Composite with Original (2D):** when enabled, the accumulated particles composite over the source layer (premultiplied source-over); otherwise the output contains particles only over transparent black (CC Particle World is a generator-style effect). Source pixels are also used for Origin colour maps.
- **Grid (static guide):** Floor Grid intersects the camera ray with the plane selected by View Axis (Y: floor plane, X: x=0, Z: z=0) and draws antialiased lines with Divisions cells across Gridsize; Horizon projects a far floor point; Position draws a "+" at the producer; Axes draws an X/Y/Z reference box (red/green/blue) in the upper-left corner. Grid guidance should be Off for final output.
- **Output:** same dimensions as the source, premultiplied RGBA8.

## Parameters (62 typed v3 parameters)

| Name | Type | Default | Range / Options | Group | Animatable | Description |
| --- | --- | --- | --- | --- | --- | --- |
| producer_x | float | 0 | -2..2 | Producer | yes | Producer world X position (Particle World units, 1.0 = source layer width). |
| producer_y | float | 0.12 | -2..2 | Producer | yes | Producer world Y position (up is positive). |
| producer_z | float | 0 | -2..2 | Producer | yes | Producer world Z position (toward the camera is positive). |
| radius_x | float | 0.08 | 0..2 | Producer | yes | Producer ellipsoid radius along X. |
| radius_y | float | 0.08 | 0..2 | Producer | yes | Producer ellipsoid radius along Y. |
| radius_z | float | 0.08 | 0..2 | Producer | yes | Producer ellipsoid radius along Z. |
| animation | enum | Explosive | Explosive, Direction Axis, Cone Axis, Viscouse, Twirl, Twirly, Vortex, Fire, Jet Sideways, Fractal Omni, Fractal Uni | Physics | yes | Particle motion system captured at each particle's birth. |
| velocity | float | 0.8 | -10..10 | Physics | yes | Speed of particles at birth; negative reverses direction. |
| inherit_velocity | float | 0 | -200..200 | Physics | yes | Percentage of the animated producer's velocity inherited at birth. |
| gravity | float | 0.35 | -5..5 | Physics | yes | Acceleration along Gravity Direction; positive pulls along the axis, negative reverses it. Fire rises for positive Gravity. |
| resistance | float | 0 | 0..5 | Physics | yes | Continuous drag slowing particle velocity. |
| extra | float | 0 | -5..5 | Physics | yes | Animation-dependent randomness/amount (unused by Explosive). |
| extra_angle | float | 0 | -360..360 | Physics | yes | Animation-dependent angle/rotation speed/model selector. |
| floor | float | -0.55 | -2..2 | Physics | yes | Relative floor height (world Y) used by floor physics, filters and reflections. |
| particle_type | enum | Faded Sphere | Line, Star, Shaded Sphere, Faded Sphere, Darkened & Faded Sphere, Bubble, Motion Polygon, Motion Square, TriPolygon, QuadPolygon, Textured TriPolygon, Textured QuadPolygon, Tetrahedron, Cube, Lens Convex, Lens Concave, Lens Fade, Lens Darken Fade, Lens Bubble, Textured Square, Textured Disc, Textured Faded Disc | Particle | yes | Sprite shape rendered for each particle. |
| texture_layer | enum | Source | Source | Particle | no | Texture source for textured particle types. NinoCut plugins cannot select arbitrary layers, so the effect's source layer is always used. |
| scatter | float | 0 | 0..100 | Particle | yes | Random cropping of the texture for Textured Disc / Textured Faded Disc particles. |
| texture_time | enum | Current | Birth, Current, From Start | Particle | yes | Texture addressing mode (clean-room uv shift; the source layer is a still image in NinoCut). |
| align_to_direction | bool | false |  | Particle | yes | Orient Textured Disc / Textured Faded Disc particles along their screen motion path. |
| rotation_speed | float | 0 | -1440..1440 | Particle | yes | Spin speed for particle types that rotate individually. |
| initial_rotation | float | 0 | 0..100 | Particle | yes | Randomness of the initial rotation angle at birth. |
| birth_size | float | 0.5 | 0..5 | Particle | yes | Relative particle size at birth (radius = 0.08 * size world units). |
| death_size | float | 0.35 | 0..5 | Particle | yes | Relative particle size at death. |
| size_variation | float | 30 | 0..100 | Particle | yes | Per-particle deviation from the Birth-to-Death size progression. |
| max_opacity | float | 100 | 0..100 | Particle | yes | Upper opacity level during the particle's lifetime. |
| color_map | enum | Birth to Death | Custom, Birth to Death, Origin to Death, Birth to Origin, Origin Constant | Particle | yes | How particle colour is interpolated over life. |
| birth_color | color | #fff0a8 | color | Particle | yes | Particle colour at birth. |
| death_color | color | #e0340f | color | Particle | yes | Particle colour at death. |
| volume_shade | float | 30 | 0..100 | Particle | yes | Approximate depth shading relative to the producer. |
| transfer_mode | enum | Composite | Composite, Screen, Add, Black Matte | Particle | yes | How overlapping particles combine. |
| distance | float | 1.2 | 0.2..10 | Camera | yes | Distance from the effect camera to the world centre (layer widths). |
| rotation_x | float | 0 | -360..360 | Camera | yes | Effect camera pitch around its own X axis. |
| rotation_y | float | 0 | -360..360 | Camera | yes | Effect camera yaw around its own Y axis. |
| rotation_z | float | 0 | -180..180 | Camera | yes | Effect camera roll/bank around its own Z axis. |
| fov | float | 45 | 5..170 | Camera | yes | Virtual lens angle of view; lower zooms in, higher gives wide angle. |
| birth_rate | float | 16 | 0..100 | Emitter | yes | Number of particles born per second. |
| longevity | float | 1.5 | 0.1..10 | Emitter | no | Particle lifetime in seconds; must remain static (not animatable). |
| grid | enum | Off | Off, Floor Grid, Horizon, Position, Axes, All | Options - Grid | no | Visual guidance overlay. Switch Off before rendering to output. |
| grid_divisions | int | 8 | 1..64 | Options - Grid | no | Number of grid cells along one side. |
| grid_size | float | 1 | 0.1..10 | Options - Grid | no | Extent of the guidance grid in world units. |
| grid_view_axis | enum | Y | X, Y, Z | Options - Grid | no | Plane the floor/wall grid appears on. |
| grid_color | color | #7fd0ff | color | Options - Grid | no | Colour of grid lines, horizon and markers. |
| render_particles | enum | Full Render | Full Render, Above Floor, On/Under Floor | Options - Rendering | no | Which particles are rendered relative to the floor. |
| render_animation | enum | Standard | Standard, Reflected on Floor, Projected on Floor | Options - Rendering | no | Standard, mirrored on the floor, or projected onto the floor along the light direction. |
| depth_cue | enum | Disabled | Disabled, Fade, Fog | Options - Rendering | no | Depth cueing mode for particles behind the focus plane. |
| depth_cue_distance | float | 1 | 0.05..10 | Options - Rendering | no | Depth over which Fade/Fog reaches full strength. |
| fog_color | color | #808080 | color | Options - Rendering | no | Colour blended in by Fog depth cueing. |
| floor_is | enum | Ignored | Ignored, Ice, Glue, Bounce | Options - Rendering | no | Floor reaction: pass through, slide (Ice), stick (Glue) or bounce. |
| bounce_amount | float | 0.55 | 0..1 | Options - Rendering | no | Restitution / maximum bounce height for Bounce floors. |
| bounce_random | float | 25 | 0..100 | Options - Rendering | no | Per-particle variety in bounce height. |
| bounce_spread | float | 25 | 0..100 | Options - Rendering | no | Per-particle variety in bounce direction. |
| delay_particle_release | float | 0 | 0..0.95 | Options - Rendering | no | Fraction of the lifespan a particle clings to its birth place before moving. |
| composite_with_original | bool | false |  | Options - Rendering | no | Composites the source layer inside the particle world. |
| force_motion_blur | bool | false |  | Options - Rendering | no | Directional stretch smear approximating motion blur on all particles. |
| opacity_map_preset | enum | Bell | Constant, Linear Fade, Fade In, Fade Out, Bell, Triangle, Pulse, Square | Options - Opacity Map | no | Opacity-over-life curve preset. |
| opacity_soften | float | 0 | 0..8 | Options - Opacity Map | no | Softens the opacity curve toward a smoothstep shape. |
| opacity_normalize | bool | false |  | Options - Opacity Map | no | Rescales the opacity curve to the full 0..1 range (affects Bell). |
| custom_colors | gradient | [{"position":0,"color":"#fffbe0"},{"position":0.25,"color":"#ffe066"},{"position":0.5,"color":"#ff9a1f"},{"position":0.75,"color":"#f03b0c"},{"position":1,"color":"#5a0a00"}] | gradient (2..8 stops) | Options - Color Map | no | Five-stop gradient used when Color Map is Custom. |
| gravity_direction | vec3 | [0,-1,0] | vec3 | Options - Gravity | no | Axis along which positive Gravity pulls. |
| direction_axis | vec3 | [0,1,0] | vec3 | Options - Direction | no | Main axis for Direction Axis, Cone Axis, Swirl and Fractal systems. |
| light_direction | vec3 | [-0.4,0.6,0.75] | vec3 | Options - Light | no | Direction toward the light; also drives Projected on Floor. |
| rotation_axis | vec3 | [1,1,1] | vec3 | Options - Rotation | no | Axis weighting for polygon particle rotation. |

## Presets (8)

| Name | Summary |
| --- | --- |
| fountain | Upward spark fountain arcing down under gravity. |
| fireworks | Explosive bursts of glowing stars with fire gradient and additive transfer. |
| rising_fire | Rising oscillating fire particles using the Fire system with negative gravity falloff. |
| snow | Slow drifting snowflakes falling from a wide producer volume. |
| bouncing_balls | Shaded spheres bouncing on the floor with reflections of height and direction. |
| vortex_galaxy | Vortex funnel of stars accelerating outward while rotation decays. |
| floor_reflection | Cone jet of spinning quads with mirrored floor reflection, fog and additive glow. |
| textured_bubbles | Source-textured bubbly discs swirled by a Twirly system with scatter cropping. |

## Limits and clean-room approximations

- **Documented defaults/ranges:** Cycore/Adobe do not publish numeric defaults or ranges for most Particle World controls; all defaults, ranges, units and the formulas above are explicit clean-room choices. Controls the documentation marks "Supervised" (Floor, Rotation Speed, Initial Rotation, Birth/Death Color, Volume Shade) are implemented as ordinary sliders. The interactive Scrubbers palette is a UI-only convenience and is represented by the Producer, Radius and Camera parameters. The Options dialog is exposed as static (`animatable: false`) parameter groups (Grid, Rendering, Opacity Map, Color Map, Gravity, Direction, Light, Rotation); Open/Save/Default/Cancel buttons are UI-only and not parameters.
- **Particle pool cap:** 32 live particle slots; at most 12 births processed per simulation step. Steady-state count = `min(Birth Rate * Longevity, 32)`; when Birth Rate * Longevity exceeds 32 the oldest particles are recycled early. Very high Birth Rate (> 32/Longevity) therefore stops increasing density. This is the principal approximation vs. the unbounded particle count of the original.
- **Simulation timing:** the simulation is evaluated in `1/fps` steps once per frame at pixel (0,0). Sequential renders keep state; a single-frame render or non-sequential frame jump resets and pre-rolls deterministically (pre-roll capped at 180 steps, fast-forward capped at 240 steps). Motion blur is an anisotropic stretch/alpha approximation rather than true temporal supersampling. Rendering the same frame index twice on one instance triggers a deterministic reset.
- **Camera / AE camera:** AE comp camera selection and the Camera scrubber hiding are not applicable to NinoCut shaders; the built-in effect camera (Distance, Rotation X/Y/Z, FOV) is always used. FOV adjusts the focal length directly (no automatic distance adjustment).
- **Texture Layer:** always the effect source layer; arbitrary layer selection and animated texture movies are unavailable. Texture Time is approximated by uv shifts of the still source. Textured TriPolygon/QuadPolygon map the whole source across the polygon; Textured Disc/Faded Disc use the documented minimum-dimension diameter with random Scatter cropping.
- **Animation types:** Viscouse (obsolete) is implemented as documented (random burst with speed reduced by Extra). Twirl/Twirly/Vortex/Fire/Jet Sideways/Fractal Omni/Fractal Uni follow the manual's behavioural descriptions with clean-room equations above; the original internal equations are undocumented.
- **Grid:** Floor Grid, Horizon, Position, Axes and All are clean-room visual guides; the per-line colours for Horizon/Position/Motionpath and the Axis Box details of the original Options dialog are simplified to the Grid Color and the corner RGB reference box. Motionpath drawing is not implemented.
- **Fuel budget / resolution:** image plugins get 200M fuel per frame. The per-pixel gather loops over the live draw list (<= 32 particles) with a squared-distance bounding test, and cleanup/stepping happens once at pixel (0,0). At 64x64 the default and all presets render well inside the budget; the default 24-particle setting also passes at 256x256, while 320x320 and above exhaust the 200M budget. For larger frames lower `birth_rate` or `longevity` (fewer live particles). No bilinear source taps occur per pixel except inside textured particle shapes (<= 1 tap per covered particle per pixel).
- **Determinism:** there is no ambient clock or unseeded randomness; all results depend only on parameters, frame index and sequential state history.

## Build

`Build.exe --dir plugins\cc_particle_world --check --json` then `Build.exe --dir plugins\cc_particle_world --json` (SDK 1.7.0, manifest v3, `state_bytes = 5056`). License MIT. Original NinoCut DSL v3 implementation, no third-party assets.
