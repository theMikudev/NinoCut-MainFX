# Wave World

NinoCut MainFX stateful clean-room effect `com.themikudev.mainfx.wave_world` (catalog id `fx-native-wave-world`).

Clean-room remake of the documented After Effects 27.0.1 Simulation effect **Wave World**. It runs a persistent-grid 2D liquid wave simulation driven by two wave producers (Ring/Line) over a ground elevation layer, and outputs either a grayscale **Height Map** (for displacement/Caustics/Colorama/Input Phase workflows) or a 3D **Wireframe Preview**. All formulas below are original clean-room math chosen from the public behavior descriptions; Adobe's internal implementation is not documented and was not copied.

## After Effects reference

After Effects 27.0.1 -> Simulation -> Wave World. Documented behavior used as the specification: grayscale height map (white = highest wave, black = lowest); Height Map vs Wireframe Preview; wireframe-only Horizontal/Vertical Rotation and Vertical Scale; Brightness, Contrast, Gamma Adjustment (Height Map only); Render Dry Areas As; Transparency (alpha in shallower areas); Grid Resolution and Grid Res Downsamples; Wave Speed, Damping, Reflect Edges; Pre-roll (seconds; 0 = still surface without waves/ripples, settings at the first frame apply during pre-roll); Ground layer brightness = elevation (white high, black low), first frame only; Steepness; Height; Wave Strength (waves from animated ground height/steepness, 0 = none); Producer 1/2 Type (Ring/Line), Position, Height/Length, Width, Angle, Amplitude, Frequency (waves per second), Phase (0 deg first disturbance convex/upward, 180 deg concave). Wireframe: white water-surface grid, green ground grid, cyan rectangle = pure white, violet rectangle = pure black; wireframe controls never change the grayscale output.

## Parameters

| Name | Type | Default | Range / options | Notes |
| --- | --- | --- | --- | --- |
| view | enum | Height Map | Height Map, Wireframe Preview | Output mode. |
| horizontal_rotation | float | 20 | -180..180 deg | Wireframe only (pitch). |
| vertical_rotation | float | 20 | -180..180 deg | Wireframe only (yaw). |
| vertical_scale | float | 1.0 | 0.05..5.0 | Wireframe only height exaggeration. |
| brightness | float | 0.0 | -1..1 | Height Map height shift around 0.5. |
| contrast | float | 1.0 | 0..4 | Scales peaks/troughs around 0.5; can clip. |
| gamma_adjustment | float | 1.0 | 0.1..5 | Height Map only; output pow(gray, 1/gamma). |
| render_dry_areas_as | enum | Same as Water | Same as Water, Transparent, Black, White | Dry = ground elevation >= water rest level. |
| transparency | float | 0.0 | 0..100 % | Alpha reduction in shallow water/dry areas. |
| grid_res_x | int | 40 | 8..60 | Horizontal simulation divisions. |
| grid_res_y | int | 40 | 8..60 | Vertical simulation divisions. |
| grid_res_downsamples | int | 1 | 1..8 | For short side < 64 px, divides grid resolution by clamp(floor(64/shortSide), 1, value). |
| wave_speed | float | 1.0 | 0..3 | Scales wave propagation; depth- and CFL-clamped. |
| damping | float | 10.0 | 0..100 | Per-step velocity retention 1 - 0.003*damping, clamped 0.4..1. |
| reflect_edges | bool | true | - | true = mirror boundary, false = zero-displacement absorbing border. |
| pre_roll | float | 0.0 | 0..10 s | Steps simulated before frame 0 using first-call settings (capped at 240 steps). |
| ground_layer | enum | Source Layer | Source Layer, Ground Input | Ground elevation from source luma or optional "ground" map input. |
| steepness | float | 0.5 | 0..2 | Ground elevation = luma * steepness (locked at black = 0). |
| height | float | 0.5 | 0.05..1.5 | Water rest level above black ground (deeper = faster waves). |
| wave_strength | float | 0.0 | 0..4 | Impulse gain for animated steepness/height. |
| prod1_type | enum | Ring | Ring, Line | Producer 1 shape. |
| prod1_position | vec2 | [0.35, 0.5] | normalized | Producer 1 center. |
| prod1_height_length | float | 0.45 | 0..2 | Ring vertical diameter / Line length. |
| prod1_width | float | 0.25 | 0..2 | Ring horizontal width / Line band thickness. |
| prod1_angle | float | 0 | -360..360 deg | Line orientation. |
| prod1_amplitude | float | 0.6 | 0..3 | Produced wave height (0 disables). |
| prod1_frequency | float | 0.8 | 0..10 Hz | Waves per second. |
| prod1_phase | float | 0 | 0..360 deg | 0 = convex first, 180 = concave first. |
| prod2_type | enum | Ring | Ring, Line | Producer 2 shape. |
| prod2_position | vec2 | [0.68, 0.42] | normalized | Producer 2 center. |
| prod2_height_length | float | 0.3 | 0..2 | Producer 2 height/length. |
| prod2_width | float | 0.2 | 0..2 | Producer 2 width. |
| prod2_angle | float | 45 | -360..360 deg | Producer 2 angle. |
| prod2_amplitude | float | 0.4 | 0..3 | Producer 2 wave height (0 disables). |
| prod2_frequency | float | 0.6 | 0..10 Hz | Producer 2 waves per second. |
| prod2_phase | float | 0 | 0..360 deg | Producer 2 phase. |

Optional input: `ground` (role `map`, not required). Used only when `ground_layer = Ground Input`; the source layer is the default ground. Only the first frame of the ground is sampled (stored in persistent state).

## Clean-room simulation math

- Grid: effective divisions `nx, ny` (4..60 after downsample clamp; defaults 40x40) with a 1-cell padded border; `stride = nx + 2`; cell (ix, iy), ix = 1..nx, iy = 1..ny. Physical domain X in [0, aspect], Y in [0, 1] with `aspect = width / height`, spacing dx = aspect/nx, dy = 1/ny.
- Ground: cell luma `L = clamp(0.2126*R + 0.7152*G + 0.0722*B, 0, 1)` sampled bilinearly at cell centers from the ground layer on first call. Ground elevation `Gz = L * steepness`; water rest level `H = max(height, 0.01)`. A cell is **dry** when `Gz >= H` (water pinned to zero displacement). Depth ratio `dr = clamp((H - Gz) / max(H, 0.05), 0, 1)`.
- Wave state: displacement `w` (current) and previous displacement `wprev`, leapfrog finite-difference wave equation per step:
  - `lap = ((wL + wR - 2w) * wx + (wU + wD - 2w) * wy) / (2 * (wx + wy))`, `wx = 1/dx^2`, `wy = 1/dy^2`.
  - `c2 = clamp(wave_speed^2 * 0.9 * dr, 0, 0.95)` (CFL-stable for the 5-point stencil; deeper water is faster).
  - `damp = clamp(1 - 0.003 * damping, 0.4, 1)`.
  - `w_new = clamp(w + (w - wprev) * damp + c2 * lap + force, -8, 8)`; dry cells stay 0. Reflecting borders copy the adjacent interior row/column; non-reflecting borders are zero.
- Producers: forcing `force = 0.0025 * amplitude * sin(2*pi*frequency*t + radians(phase))` per producer inside its footprint (wet cells only). Ring footprint: ellipse centered at `(pos.x*aspect, pos.y)` with radii `max(0.5*width*aspect, 0.008)` and `max(0.5*height_length, 0.008)`. Line footprint: band around the segment through the center at `angle`, half-length `max(0.5*height_length*max(aspect,1), 0.02)`, half-width `max(0.5*width, 0.008)`. Phase 0 starts with positive (convex/up) forcing; 180 deg starts negative (concave).
- Time: on the first call the grid is initialized and pre-roll steps run with `t = j / fps` for `j = 1..round(pre_roll*fps)` (0..240 steps). Each later call advances `clamp(frame - lastFrame, 0, 240)` steps with producer time `t = pre_roll + (lastFrame + j) / fps`. Frame 0 with pre-roll 0 is therefore a still surface (flat gray 0.5 with defaults).
- Ground animation: when steepness or height differ between calls, one impulse `dw = wave_strength * 0.15 * (L * dSteepness - dHeight)` is added to wet cells (dry cells reset to 0) before the frame's steps. Static settings produce no impulse.
- Height Map output: bilinear samples of displacement `w` and ground luma `L` at output pixel centers: `z = clamp(H + w, 0, 1)`; `g = clamp((z - 0.5) * contrast + 0.5 + brightness, 0, 1)`; `gray = pow(g, 1 / max(gamma_adjustment, 0.05))` (gamma is Height Map only). Shallow factor `s = clamp(1 - max(H - Gz, 0) / max(H, 0.05), 0, 1)`; `alpha = clamp(1 - (transparency/100) * s, 0, 1)`. Dry pixels: `Same as Water` keeps gray and sets `alpha = 1 - transparency/100`; `Transparent` sets alpha 0; `Black` opaque black; `White` opaque white. Output is premultiplied RGBA8: `r = g = b = gray * alpha`, `a = alpha`.
- Wireframe Preview: internal 64x64 raster (upscaled nearest to output size) on black: violet rectangle (Z = 0), cyan rectangle (Z = 1), green ground grid, white water grid. Orthographic projection of world points `mx = (u - 0.5)*aspect`, `my = v - 0.5`, `mz = (Z - 0.5) * vertical_scale * 0.6`: yaw by `vertical_rotation`, then pitch by `horizontal_rotation`, auto-fit scale so the whole unit box stays inside the 64x64 preview. Grid lines are decimated to at most 16x16 polylines per surface. Wireframe alpha is 1.

## Persistent state

`effect.state_bytes = 114752` = 4 x 28688 floats: `cur[4096]`, `prv[4096]`, `show[4096]`, `grd[4096]`, `wfr[4096]`, `wfg[4096]`, `wfb[4096]` and `meta[16]` (8 arrays, each <= 4096, total 28688 <= 65536 floats). `meta` stores init flag, last frame, grid geometry, last steepness/height, ping-pong parity, and runtime grid size. The simulation update runs once per call at raster pixel (0,0); the remaining pixels read the shared state arrays (verified: pixel shaders execute in raster order and state writes are visible to later pixels in the same call). State carries wave motion, ground and parity across sequential frames; single-frame renders start from a fresh zero state. List/detail order of outputs for frames rendered in one sequential CLI call share one instance; cached node effects keep state per plugin/node/effect slot (not supported for outputs with custom dimensions, which this plugin does not use).

## Limits and clean-room approximations

- Undocumented Adobe ranges/defaults (grid resolution default, rotations, damping scale, wave speed, height/steepness units, transparency default, render-dry modes) are clean-room choices listed above; documented facts (default pre-roll = still surface, phase 0 convex / 180 concave, first-frame-only ground, gamma Height Map only, wireframe rectangles/colors, wireframe controls inert for gray output) are honored.
- Grid capacity is 60x60 (padded 62x62 = 3844 cells <= 4096 per state array). Larger requested divisions are clamped to 60.
- Pre-roll and per-call catch-up steps are capped at 240 steps. Rendering frames out of order or jumping frames backwards starts from the stored state without negative steps; a fresh instance always starts at pre-roll with frame-0 parameters.
- Ground is sampled once at initialization. Changing grid_res_x/grid_res_y (or downsample divisor) re-initializes the simulation grid and re-samples ground; steepness/height/other params animate without reset.
- Wave field is hard-clamped to +/-8 to avoid numerical blow-up; Brightness/Contrast/Gamma still clip at 0..1 before RGBA8 quantization.
- Wireframe preview always rasterizes at 64x64 internally and is nearest-upscaled; it decimates grid lines to at most 16 per axis and uses an auto-fit orthographic camera, not Adobe's exact perspective camera. Ties paint violet -> cyan -> ground -> water (last wins).
- Producer Line length uses `max(aspect, 1)` as its physical scale; producer ellipse/band limits are clean-room approximations.
- Only the documented 8-bpc grayscale height-map usage is modeled; output is always premultiplied RGBA8 (source-sized).
- Fuel: per frame the simulation performs at most 240 x 3844 cell updates plus one 64x64 wireframe rasterization, and each output pixel does 8 state reads plus scalar math, staying within the 200M fuel / frame budget in tests.

## Presets

`calm_rings`, `line_swell`, `shallow_shore`, `pulsing_ground`, `wireframe_preview`, `dense_60`.

## Build and test

```powershell
Build.exe --dir plugins\wave_world --check --json
Build.exe --dir plugins\wave_world --json
```

License MIT. Original NinoCut DSL v3 implementation, no third-party assets.