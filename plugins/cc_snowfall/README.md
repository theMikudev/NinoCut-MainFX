# CC Snowfall

NinoCut MainFX effect `com.themikudev.mainfx.cc_snowfall` (clean-room 1:1 remake of the After Effects 27.0.1 / CycoreFX HD Simulation effect **CC Snowfall**, catalog `fx-native-cc-snowfall`).

CC Snowfall generates a volume of snowflakes (particles) that fall through a perspective scene. Documented controls cover flake count, size and size variation, scene depth, fall speed, wind, random spread, wiggle (amount, frequency, variation and Stochastic Wiggle), Flake Flatness %, flake color and opacity, Background Illumination, transfer mode, compositing with the original layer, and the Extras group (Offset, Ground Level %, Embed Depth %, Random Seed). Output is `rgba8`, same dimensions as the source, premultiplied RGBA.

## Inputs

No required extra inputs. `source` (input 0) is used for compositing, Embed Depth occlusion and Background Illumination; it is never modified otherwise.

## Formula (explicit NinoCut definition)

Adobe/Cycore document the controls and qualitative behavior but not the particle solver, numeric ranges or defaults. NinoCut uses a stateless, deterministic, gather-based snowfield that evaluates every pixel in closed form (no simulation state, no accumulated buffers):

1. **Lattice setup.** Six depth layers `k = 0..5` with `z = (k + 0.5) / 6` (0 = near camera, 1 = far). `depthAmt = clamp(Scene Depth / 400, 0, 1)`, depth factor `df = mix(1.0, 0.3, z * depthAmt)`, perspective scale `persp = mix(1.35, 0.55, z * depthAmt)`. Cell size `cs = min(max(6, 6 * Size), max(width, height))`; expected cells `N = 6 * max(width/cs, 1) * max(height/cs, 1)`; density `p = clamp(Flakes / N, 0, 1)`.
2. **Layer lattice and hashes.** For each layer: `ux = (x + Offset.x + Wind*df*time)/cs + k*0.37`, `uy = (y + Offset.y + Speed*df*time)/cs + k*0.61`; cell `(cx, cy) = (floor(ux), floor(uy))`, local `(fx, fy) = fract`. Four `hash3(cx, cy, Random Seed, k)` values `ha..hd` in `[0,1)` give cell-local position `(0.35 + 0.30*ha, 0.35 + 0.30*hb)`, existence gate `hc < p`, and derived per-flake randoms via `fract(h * const + const)`. The lattice translates with the shared Speed/Wind; per-flake variation is bounded so flakes never leave their cell (no popping, single candidate per layer per pixel).
3. **Per-flake properties.** Size variation `szVar = max(0.05, 1 + SizeVar*(2*hd - 1))`; radius `R = clamp(0.5 * Size * persp * szVar, 0.25, 0.225*cs)` pixels. Wiggle amplitude `A = clamp(Wiggle Amount * persp * (1 + AmtVar*(2*r - 1)), 0, 0.05*cs)`, frequency `F = Wiggle Frequency * (1 + FreqVar*(2*r - 1))`, phase `ph = 2*pi*(F*time + r)`; regular wiggle is `(cos ph, sin ph)`, Stochastic Wiggle is a 3-harmonic fractal sum (weights 1, 0.5, 0.25, normalised by 1.75) on both axes. Spread adds a random-direction triangle-wave drift of amplitude `min(Spread, 0.025*cs)` px; Speed/Wind variation add bounded oscillations of at most `0.012*cs` px each. Total displacement is capped at 0.10 cs, so flake center stays in [0.25, 0.75] cell and the disk (radius <= 0.225 cs) fits inside the cell.
4. **Flake profile.** Flake center in cell units is `(lx + dx, ly + dy)`. Flake Flatness rotates a 3D-disc turning angle `2*pi*(time*0.35*(0.5 + r) + 2*r)`: horizontal aspect `asp = mix(1.0, max(0.15, |cos angle|), Flatness/100)` and a small edge-on brightness boost `1 + 0.22*(1 - asp)*Flatness/100`. Normalised distance `q = hypot(rx/asp, ry / R)`; soft disk profile `prof = smoothstep(0, 1, clamp((1 - q)/0.65, 0, 1))` (1 inside q <= 0.35, 0 at q >= 1).
5. **Opacity and ground fade.** `alpha = prof * (Opacity/100) * (0.55 + 0.45*rOp) * mix(1.0, 0.55, z*depthAmt) * edgeBoost * groundFade`. Ground: `groundY = height * (1 - 0.5 * GroundLevel/100)` (0% = bottom edge, 100% = horizon at half frame height); `groundFade = clamp((groundY - flakeY) / max(0.02*height, 0.5), 0, 1)` fades flakes out softly as they reach the virtual ground.
6. **Layering and compositing.** Layers are accumulated near-to-far with premultiplied "over". Flakes with `z < Embed Depth/100` form the front snow group F, the rest form the back group B. Background Illumination samples the source (center plus horizontal taps at +/- Spread Width and vertical taps at +/- Spread Height, only when Influence > 0; 1, 3 or 5 bilinear taps) and computes average straight RGB; flake color becomes `Color * mix(1, bgLight, Influence/100)`.
   - **Composite With Original off:** result = F over B (snow only, transparent where no flake).
   - **On, Transfer Mode Composite:** result = F over (source over B), so source footage sits at Embed Depth between front and rear flakes.
   - **On, Transfer Mode Lighten:** base = source over B, then premultiplied Lighten of F over base: `outC = Fc*(1-Ba) + Bc*(1-Fa) + max(Fc*Ba, Bc*Fa)`, `outA = Fa + Ba*(1-Fa)`.
   Output channels are clamped to [0, 1] and premultiplied (`r,g,b <= a`).

## Defaults and NinoCut choices

Adobe/Cycore do not publish numeric defaults or ranges. NinoCut clean-room defaults: Flakes 80, Size 2 px, Variation % (Size) 40, Scene Depth 400 px, Speed 80 px/s, Variation % (Speed) 30, Wind 20 px/s, Variation % (Wind) 30, Spread 8, Wiggle Amount 8 px, Variation % (Amount) 40, Wiggle Frequency 0.5, Variation % (Frequency) 30, Stochastic Wiggle off, Flake Flatness 0%, Color #ffffff, Opacity 100%, Influence 0%, Spread Width/Height 8 px, Transfer Mode Composite, Composite With Original on, Embed Depth 50%, Offset (0, 0), Ground Level 0%, Random Seed 1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| flakes | int | 80 | 1..2000 | Number of snowflakes requested (cell density adapts; see caps). |
| size | float | 2 | 0.2..30 (px) | Base flake diameter at the far plane. |
| size_variation | float | 40 | 0..100 (%) | Per-flake Size randomness. |
| scene_depth | float | 400 | 0..2000 (px) | Perspective depth span (400 px = full near/far range). |
| speed | float | 80 | -500..500 (px/s) | Shared downward fall speed. |
| speed_variation | float | 30 | 0..100 (%) | Per-flake vertical speed deviation. |
| wind | float | 20 | -500..500 (px/s) | Shared sideways drift. |
| wind_variation | float | 30 | 0..100 (%) | Per-flake sideways drift deviation. |
| spread | float | 8 | 0..200 (px) | Random per-flake direction offset amplitude (capped to 0.025 cs). |
| wiggle_amount | float | 8 | 0..100 (px) | Maximum wiggle deviation from path. |
| wiggle_amount_variation | float | 40 | 0..100 (%) | Per-flake wiggle amount randomness. |
| wiggle_frequency | float | 0.5 | 0..10 (Hz) | Wiggle rate. |
| wiggle_frequency_variation | float | 30 | 0..100 (%) | Per-flake wiggle frequency randomness. |
| stochastic_wiggle | bool | false | bool | Fractal (3-harmonic) wiggle instead of a regular wave. |
| flake_flatness | float | 0 | 0..100 (%) | 3D disc turning: 0 = round, 100 = fully turning/squashed. |
| color | color | #ffffff | color | Flake color (blends with background light when lit). |
| opacity | float | 100 | 0..100 (%) | Flake opacity. |
| influence | float | 0 | 0..100 (%) | Background Illumination strength. |
| spread_width | float | 8 | 0..100 (px) | Horizontal source-light tap distance. |
| spread_height | float | 8 | 0..100 (px) | Vertical source-light tap distance. |
| transfer_mode | enum | Composite | Composite, Lighten | Composite method with source when Composite With Original is on. |
| composite_with_original | bool | true | bool | Composite flakes with source; required for Embed Depth. |
| embed_depth | float | 50 | 0..100 (%) | 0% = all flakes in front of source, 100% = source in front of all flakes. |
| offset | vec2 | [0, 0] | pixels | Offsets the whole flake volume (X, Y). |
| ground_level | float | 0 | 0..100 (%) | Virtual ground height: 0% bottom edge, 100% horizon at half frame height. |
| random_seed | int | 1 | 0..9999 | Random seed (not animatable). |

## Presets

- **gentle_snow**: balanced light snowfall, 80 flakes, Size 2, Speed 60, Wind 10, soft wiggle, Opacity 90.
- **blizzard**: dense fast diagonal snow, 900 flakes, Size 3.5, Scene Depth 700, Speed 220, Wind 140, Spread 40, stochastic wiggle, Flake Flatness 60.
- **sparse_drift**: sparse slow drift, 22 flakes, Speed 35, Wind -25, high size variation, Opacity 85.
- **flat_turn**: 220 flakes Size 4 with Flake Flatness 100 (flakes tumble front/side/back).
- **ground_fade**: 400 flakes with Ground Level 55 (disappear near the horizon) and Embed Depth 70, stochastic wiggle.
- **lit_snow**: 260 flakes tinted 80% by Background Illumination (Spread Width/Height 14), Transfer Mode Lighten, Embed Depth 45.

## Caps, approximations and fuel

- **Clean-room model:** Adobe/Cycore do not document the particle solver, defaults or ranges. The layered hashed lattice with shared velocity and bounded per-flake variation is an explicit clean-room approximation of the documented particle volume; it is deterministic, stateless and identical on every frame for identical inputs.
- **Flake count capacity:** every flake needs one cell of at least `6 * Size` pixels; visible flakes are approximately `min(Flakes, 6 * max(width/cs,1) * max(height/cs,1))`. On small frames dense requests saturate (e.g. 64x64 with Size 2 caps near 171 flakes). Flake radius is clamped to `0.225 * cs` and displacement to 0.10 cs so each flake stays inside its own cell; one candidate is tested per layer per pixel.
- **Bounded variation:** Speed/Wind Variation and Spread are bounded oscillations/drifts around the shared lattice motion (amplitudes 0.012 cs and min(Spread, 0.025 cs)); they approximate per-particle randomness without per-particle state or wrap popping.
- **Ground Level:** 0% = bottom edge, 100% = horizon at half the frame height; flakes fade over a soft zone of 2% of the frame height.
- **Embed Depth:** applied only when Composite With Original is checked; flakes are split by layer depth z < Embed Depth/100. Transfer Mode Lighten is applied between front snow and (source over back snow); without Composite With Original it falls back to normal over.
- **Fuel:** six layer iterations per pixel, four `hash3` calls per layer, trig only when the matching effect is non-zero, and 1/3/5 optional source taps only when Influence > 0. Closed-form, no passes, buffers or extra inputs.
