# Wave Warp

NinoCut MainFX effect `com.themikudev.mainfx.wave_warp` (After Effects 27.0.1 Distort, catalog `fx-native-wave-warp`).

Wave Warp propagates a periodic wave across the layer and displaces each pixel by resampling the premultiplied source at a shifted coordinate. The wave animates automatically at a constant speed with no keyframes (Wave Speed), travels along Direction, and can be pinned at edges or the center. Output format is `rgba8`, dimensions unchanged.

## Formula (explicit NinoCut definition)
Adobe documents the controls but not the internal formula, defaults or the full list of wave shapes. NinoCut uses the following deterministic model (screen pixels, y down, pixel centers at integers):

- **Travel frame**: `theta = radians(Direction)`; travel unit vector `D = (cos theta, -sin theta)` (so 225 degrees travels toward lower-left, matching Adobe's example) and perpendicular displacement unit vector `N = (sin theta, cos theta)`.
- **Phase**: for non-Circle waves `s = p . D` (pixels along the travel axis); for **Circle** `s = distance(p, layer center)` with layer center `(width/2, height/2)`. With `A = Wave Height`, `W = max(Wave Width, 1)`, `S = Wave Speed`, `t = time` (seconds = frame / fps) and `P = radians(Phase)`:
  `phi(p, t) = 2*pi*s/W - 2*pi*S*t + P`
  Positive Wave Speed makes crests travel along `+D` (outward from the center for Circle); `S = 0` is static. The phase advance is purely time/frame based and deterministic.
- **Waveforms** `w(phi)`, all with `u = mod(phi / (2*pi), 1)`:
  - **Sine**: `-sin(phi)`. At Phase 0 this is the midpoint of the downward slope; at Phase 90 it is the trough (-1), matching Adobe's documented Phase examples.
  - **Square**: `-1` for `mod(phi, 2*pi) < pi`, else `+1`.
  - **Triangle**: `-4u` for `u < 0.25`; `4u - 2` for `0.25 <= u < 0.75`; `4 - 4u` otherwise (0 descending at u=0, -1 at u=0.25, +1 at u=0.75).
  - **Sawtooth**: `1 - 2*fract(u + 0.5)`: falling ramp, 0 descending at u=0, approaching -1 at half cycle, jumping to +1, returning to 0.
  - **Circle**: concentric radial rings with the sine profile `-sin(phi)`. Displacement is along the radial unit vector `(p - center)/|p - center|`; Direction is ignored and positive Wave Speed expands rings outward.
- **Displacement**: `delta = N * A * w(phi) * atten` (non-Circle) or `delta = radial_unit * A * w(phi) * atten` (Circle). Wave Height is the amplitude: peak-to-peak displacement is `2 * Wave Height`. The output pixel samples the source at `(px, py) + delta` with clamped bilinear filtering, so RGB and alpha are warped together; content edges clamp to the layer border.
- **Pinning attenuation** `atten(p)` (evaluated at the output pixel, margin `M = Wave Width` px):
  - None: `1`
  - All Edges: `smoothstep(0,M,x) * smoothstep(0,M,width-1-x) * smoothstep(0,M,y) * smoothstep(0,M,height-1-y)`
  - Center: `smoothstep(0,M, hypot(x - width/2, y - height/2))` (0 at the center, full at radius M)
  - Left Edge: `smoothstep(0,M,x)`; Right Edge: `smoothstep(0,M,width-1-x)`; Top Edge: `smoothstep(0,M,y)`; Bottom Edge: `smoothstep(0,M,height-1-y)`
- **Antialiasing**: Low = one bilinear source sample per pixel. High = five bilinear sub-taps at `(x,y)`, `(x-0.25,y-0.25)`, `(x+0.25,y-0.25)`, `(x-0.25,y+0.25)`, `(x+0.25,y+0.25)`, with the wave evaluated at each sub-position and the five premultiplied samples averaged (about 5x the sampling cost). No output-space filter beyond this 5-tap supersampling.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| wave_type | enum | "Sine" | Sine, Square, Triangle, Sawtooth, Circle | Waveform shape. Circle produces concentric radial rings around the layer center. |
| wave_height | float | 20 | 0..1000 (pixels) | Wave amplitude in pixels: displacement ranges over +/- Wave Height (peak-to-peak 2 x Wave Height). |
| wave_width | float | 80 | 1..4096 (pixels) | Wavelength in pixels along the travel direction (ring spacing for Circle) and the pinning fade margin. |
| direction | float | 0 | -360..360 (degrees) | Travel direction in degrees (0 = left-to-right, 90 = upward, 225 = upper-right to lower-left). Displacement is perpendicular to travel. Ignored for Circle. |
| wave_speed | float | 1 | -20..20 (cycles/second) | Constant automatic speed in wave cycles per second, driven deterministically by frame time. 0 freezes the wave; negative values reverse travel. |
| pinning | enum | "None" | None, All Edges, Center, Left Edge, Right Edge, Top Edge, Bottom Edge | Attenuates displacement toward the pinned edge(s) or the layer center with a smoothstep fade over one Wave Width. |
| phase | float | 0 | -3600..3600 (degrees) | Phase offset along the waveform. 0 degrees starts at the midpoint of the downward slope; 90 degrees starts at the lowest point (trough). |
| antialiasing | enum | "Low" | Low, High | Low: one bilinear resample per pixel. High: five bilinear sub-taps (center plus four +/-0.25 px diagonals) averaged for smoother distorted edges. |

Default values are NinoCut choices (Adobe does not publish numeric defaults): Sine, Wave Height 20 px, Wave Width 80 px, Direction 0 degrees, Wave Speed 1 cycle/s, Pinning None, Phase 0 degrees, Antialiasing Low.

## Presets
| Preset | Description |
| --- | --- |
| gentle_flag | Soft sine ripple travelling left-to-right, pinned on the left edge like a flag. |
| water_ripple | Concentric sine rings expanding from the layer center with high antialiasing. |
| square_pulse | Banded square wave travelling upward with all edges pinned. |
| diagonal_triangle | Diagonal triangle wave starting at its trough, high antialiasing. |
| static_sawtooth | Frozen falling sawtooth with no automatic animation (Wave Speed 0). |

## Notes and limitations
- To vary speed over time, set `wave_speed` to 0 and keyframe `phase` instead.
- Wave Height 0, Wave Speed 0 with Phase 0 (sine and circle are 0 there) or Wave Width very large produce an (almost) undistorted image.
- Pinning fades over exactly one Wave Width; if Wave Width exceeds half the layer dimension, All Edges and Center attenuate over the whole image.
- Direction uses mathematical convention (+y up): 0 = right, 90 = up, 225 = down-left in screen space.
- Alpha is resampled and displaced with RGB; there is no separate alpha mask.
- NinoCut DSL v3, single pass, at most 5 bilinear taps x 4 channels per pixel.

## Build
`Build.exe --dir plugins\wave_warp --check --json` then `Build.exe --dir plugins\wave_warp --json`.
License MIT. Original NinoCut DSL v3 implementation.
