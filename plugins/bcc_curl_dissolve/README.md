# BCC Curl Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_curl_dissolve` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Curl Dissolve** (BCC Transitions). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC+ Curl Dissolve creates a flowing, organic transition in the BCC Transitions category: animated curls carry the outgoing clip into the incoming clip, twisting and folding image detail as the transition advances. The documented control list covers Curl Group (12 controls), Bulge/Spherize Light plus chromatic controls (18 controls), Advanced (6 controls), Color Correct Group (10 controls) and Animation Tuning (Ease In/Mid/Out plus UI-only OSC Enable and GPU Rendering).

### Clean-room model

1. **Inputs / output**: source is the outgoing clip (premultiplied RGBA); required input `to` is the incoming clip. Output is premultiplied RGBA8 at source dimensions.
2. **Early-outs**: completion 0 returns source unchanged; completion 100 returns `to` unchanged. Curl, light, chromatic, grade and ease math are bypassed at both endpoints.
3. **Progress and envelope**: `t = completion/100`; Ease In blends toward `t^2`, Ease Out blends toward `1-(1-u)^2`, then Ease Mid blends toward smoothstep `u^2(3-2u)`. The eased value `u` drives the underlying dissolve; `env = clamp(4u(1-u), 0, 1)` scales curl displacement and chromatic spread, so both vanish at the endpoints and peak around the midpoint.
4. **Region field**: Density `D` (1..32) sets square cells of side `max(width,height)/D`; pixel coordinates are converted to cell units `(gx,gy)`. For each of the 9 cells in the 3x3 neighborhood, two `hash2` calls seeded from Random Seed and cell coordinates generate seven derived pseudo-random values (center jitter x/y, flow angle, warp direction, amplitude, flow speed, radius). Region centers drift along Flow Direction plus Flow Direction Randomizer deviation by a bounded sinusoidal offset `0.45 * sin(Flow Speed * speed_factor * time * 1.6 + phase)` cells (with independent per-region speed factors), keeping every region inside the fixed 3x3 search neighborhood for clips of any length.
5. **Region selection**: each candidate center is placed at cell + 0.25..0.75 jitter plus drift. Its radius in cells is `clamp((Radius/100 * 0.5*min(w,h)) / cell, 0.03, 2.5) * mix(1, 0.35..1.65, Radius Randomizer hash)`. Normalized distance `q = dist/radius`; falloff `w = (1-q)^2(3-2(1-q))` inside the region, else 0. The region with the largest falloff wins; amplitude factor is `mix(1, 0.3..1.7, Warp Amplitude Randomizer)` and twist angle randomizer rotates the tangent by up to half a turn times Warp Direction Randomizer.
6. **Warp**: Curl uses tangent twist gain 0.95 with inward radial pull 0.30; Swirl uses twist gain 1.25 and no pull; Ripple uses `radial * sin(2*pi*dist/radius)`. Displacement = `gain * falloff * Warp Amplitude * env * amplitude_factor` pixels.
7. **Apply Curl To and Edge Mode**: Dissolve warps both clips at `(x+dx, y+dy)`; Source warps only the source and samples `to` at `(x,y)`; To does the reverse. Clamp uses wrap 0; Repeat/Wrap use periodic wrap 1; Reflect uses mirror wrap 2; Transparent samples in-bounds and zeroes samples outside the frame. All sampling is nearest.
8. **Chromatic Separation**: when enabled and `spread > 0` with nonzero env, channel positions radiate from the frame center. Let `sep = Spread/100 * 0.12 * min(width,height) * env`; target fractions are R `1+0.5*bias`, G `0.5*bias`, B `-1+0.5*bias`, A `0.5*bias`, each scaled by its channel Amount/100. With Spectral Blend `sb`, Samples `N` (1..8), channel samples at offsets `(target + f*sb)*sep*amount` for `f` spanning -1..1 across N samples are averaged; when `sb = 0` or `N = 1` a single offset is sampled. Neighboring channels therefore overlap softly at high Spectral Blend. Channels are mixed with the same dissolve progress `u`.
9. **Bulge / Spherize Light**: if Warp Amplitude > 0, normal `N = normalize(-(dx/amp)*1.6, -(dy/amp)*1.6, 1)`; otherwise flat `(0,0,1)`. Light vector `L = normalize(cos(dir)cos(elev), sin(dir)cos(elev), sin(elev)+0.08)`; diffuse `ndl = max(N·L,0)` shaped by exponent `1+3*(1-Light Width/100)`; shade weight `Shade Level/100 * (1-ndl)` mixes each channel toward Shade Color; diffuse adds `Light Color * Light Level/100 * 0.65 * shaped_ndl`; specular adds `Specular Color * 0.9 * Specular Level/100 * pow(max(N·H,0), 24)` with `H = normalize(L+(0,0,1))`. Additions are scaled by alpha and clamped to alpha.
10. **Color Correct**: applied to the active output (after lighting/chroma) only when non-neutral: un-premultiply, channel gains + Temperature (+20% red/-20% blue at ±100) + Cyan/Magenta (±10% red/blue vs green), Rec.709 saturation, hue rotation, brightness offset, contrast around 0.5, gamma `pow(x,1/gamma)`, clamp and re-premultiply.
11. **Output**: premultiplied RGBA8, clamped 0..1 and RGB limited to alpha.

### Clean-room approximations and omitted controls

- The research notes confirm the control names, groups and purposes but no warp formulas, defaults, ranges, region noise generator, gradient/chromatic kernel or shading equations. The 3x3 region field, derived pseudo-random values, warp fallouts/gains, radial chromatic offsets, spectral averaging, lighting normal/diffuse/specular/exponent formulas, Color Correct constants and ease curves are original clean-room models; all numeric defaults are MainFX choices. Warp Type menu entries are not documented: Curl, Swirl and Ripple are provided.
- The Bulge / Spherize light is applied as a direct additive/shaded lighting approximation on the curl field rather than a true 3D bulge normal solve. Chromatic separation is implemented as spectral radial sampling of the warped dissolve, not per-channel post-warp resampling of an intermediate image.
- Documented UI-only controls `OSC Enable` and `GPU Rendering` (Default / 16 Bit Float / 32 Bit Float / Disabled) are not exposed; host framework controls (Mocha/Pixel Chooser, Compare Mode, Beat Reactor, Mix with Original/Preserve Alpha shared UI) are omitted. The transition is driven by `completion`, not hidden clip-length auto-animation.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. Exact 0/1 return source/to untouched. |
| `warp_type` | enum | Curl | Curl / Swirl / Ripple | Geometric distortion family: Curl (tangential twist with slight inward pull), Swirl (pure stronger vortex) or Ripple (radial sine wave inside each region). |
| `density` | int | 8 | 1..32 regions | Number of warp regions along the longer frame side (square cell grid); higher values create more, smaller curls. |
| `warp_amplitude` | float | 45 | 0..300 pixels | Peak pixel displacement of a full-strength curl at the transition midpoint; 0 leaves geometry undistorted. |
| `warp_amplitude_randomizer` | float | 30 | 0..100 percent | Random variation of per-region displacement strength; 0 makes all regions equal. |
| `warp_direction_randomizer` | float | 30 | 0..100 percent | Random rotation of each region's twist direction in percent of a full turn range. |
| `radius` | float | 18 | 1..100 percent | Base warp-region radius as a percent of half the shorter frame side; larger values make overlapping regions. |
| `radius_randomizer` | float | 30 | 0..100 percent | Random variation of each region's radius; 0 makes all regions the same size. |
| `flow_direction` | enum | Right | Right / Left / Up / Down | Primary drift direction of the warp regions over time. |
| `flow_direction_randomizer` | float | 25 | 0..100 percent | Random deviation of each region's drift direction from Flow Direction. |
| `flow_speed` | float | 1 | 0..10 x | Speed at which warp regions drift across the frame (in cells per second); 0 stops the drift. |
| `flow_speed_randomizer` | float | 25 | 0..100 percent | Random variation of per-region drift speed. |
| `random_seed` | int | 1 | 0..9999 seed | Deterministic seed for region centers, radii, amplitudes, directions and flow variation. |
| `light_level` | float | 50 | 0..200 percent | Intensity of the simulated diffuse light added to curled bulges; 0 disables the diffuse contribution. |
| `light_direction` | float | -45 | -180..180 degrees | Horizontal direction from which the simulated light illuminates the warped surface. |
| `light_elevation` | float | 35 | 0..90 degrees | Elevation angle of the simulated light above the image plane; 90 is overhead. |
| `light_width` | float | 40 | 0..100 percent | Spread of the illuminated regions; lower values concentrate light into narrower highlights, higher values light broadly. |
| `light_color` | color | #ffffff | color | Color of the simulated diffuse light. |
| `shade_level` | float | 30 | 0..100 percent | Intensity of shading applied to surface areas facing away from the light. |
| `shade_color` | color | #101018 | color | Color mixed into shaded regions facing away from the light; near-black darkens them. |
| `specular_level` | float | 35 | 0..200 percent | Intensity of simulated specular highlights on the warped surface. |
| `specular_color` | color | #ffffff | color | Color of the simulated specular highlights. |
| `chromatic_separation` | bool | false | true / false | Enables channel-offset chromatic fringes over the warped dissolve. |
| `spread` | float | 25 | 0..100 percent | Maximum channel separation distance as a percent of 12% of the shorter frame side at the transition midpoint. |
| `bias` | float | 0 | -100..100 percent | Shifts the distribution of separated color channels toward positive or negative offset positions. |
| `spectral_blend` | float | 50 | 0..100 percent | Blends separated spectral samples together; 0 places each channel at one hard offset, 100 averages a spread of neighboring offsets using Samples. |
| `samples` | int | 3 | 1..8 samples | Number of spectral samples used per channel when Spectral Blend is above 0; higher values are smoother but cost more fuel. |
| `red_amount` | float | 100 | 0..100 percent | Amount of chromatic separation applied to the red channel. |
| `green_amount` | float | 100 | 0..100 percent | Amount of chromatic separation applied to the green channel. |
| `blue_amount` | float | 100 | 0..100 percent | Amount of chromatic separation applied to the blue channel. |
| `alpha_amount` | float | 0 | 0..100 percent | Amount of separation applied to the alpha channel; 0 keeps alpha sampled at the unshifted center position. |
| `edge_mode` | enum | Clamp | Clamp / Transparent / Repeat / Reflect / Wrap | How samples outside the frame are handled: Clamp edge pixels, Transparent outside pixels, Repeat/Wrap periodic wrap, or Reflect mirrored wrap. |
| `apply_curl_to` | enum | Dissolve | Dissolve / Source / To | Which transition component receives the curl warp: Dissolve (both clips at the warped coordinate), Source (only outgoing source is warped), or To (only incoming to is warped). |
| `hue` | float | 0 | -180..180 degrees | Rotates hue of the active transition output in degrees; 0 leaves colors unchanged. |
| `saturation` | float | 100 | 0..400 percent | Saturation of the active transition output; 100 is neutral. |
| `brightness` | float | 0 | -100..100 percent | Additive brightness offset applied to the active transition output; 0 is neutral. |
| `contrast` | float | 100 | 0..400 percent | Contrast around mid-gray applied to the active transition output; 100 is neutral. |
| `gamma` | float | 1 | 0.1..4 x | Gamma exponent applied to the active transition output; 1 is neutral. |
| `temperature` | float | 0 | -100..100 percent | White-balance shift of the active transition output: negative cools (blue), positive warms (red). |
| `cyan_magenta` | float | 0 | -100..100 percent | Color balance shift of the active output: negative adds cyan, positive adds magenta. |
| `red` | float | 100 | 0..400 percent | Red channel gain of the active transition output; 100 is neutral. |
| `green` | float | 100 | 0..400 percent | Green channel gain of the active transition output; 100 is neutral. |
| `blue` | float | 100 | 0..400 percent | Blue channel gain of the active transition output; 100 is neutral. |
| `ease_in` | float | 0 | 0..100 percent | Slows the start of the transition by blending progress toward a quadratic ease-in. |
| `ease_mid` | float | 0 | 0..100 percent | Blends progress toward smoothstep, changing how quickly the middle of the transition advances. |
| `ease_out` | float | 0 | 0..100 percent | Slows the end of the transition by blending progress toward a quadratic ease-out. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `liquid_curl` | Halfway Curl dissolve with 8 medium regions, 55 px displacement and soft white lighting. | `{"completion":50,"warp_type":"Curl","density":8,"warp_amplitude":55,"radius":22,"flow_speed":1,"light_level":60,"shade_level":30,"specular_level":40}` |
| `tiny_swirl_down` | 40% Swirl with many small regions drifting downward quickly and brighter highlights. | `{"completion":40,"warp_type":"Swirl","density":14,"warp_amplitude":70,"radius":10,"flow_direction":"Down","flow_speed":2,"flow_direction_randomizer":45,"light_level":75,"specular_level":65,"light_elevation":50}` |
| `chromatic_curl` | 55% Curl with chromatic separation, 5 spectral samples and a warm saturated grade. | `{"completion":55,"warp_type":"Curl","density":9,"warp_amplitude":60,"radius":24,"chromatic_separation":true,"spread":35,"bias":10,"spectral_blend":70,"samples":5,"red_amount":100,"green_amount":100,"blue_amount":100,"alpha_amount":0,"light_level":65,"hue":12,"saturation":125,"temperature":20}` |
| `soft_ripple` | Halfway gentle radial Ripple with wide soft regions, slow drift and subdued lighting. | `{"completion":50,"warp_type":"Ripple","density":5,"warp_amplitude":34,"radius":36,"radius_randomizer":40,"flow_speed":0.5,"light_level":38,"shade_level":40,"specular_level":22,"light_width":70}` |
| `transparent_source` | Halfway curl applied only to the Source clip with transparent edges and no chromatic fringing. | `{"completion":50,"warp_type":"Curl","density":10,"warp_amplitude":80,"radius":16,"edge_mode":"Transparent","apply_curl_to":"Source","light_level":55,"specular_level":45}` |
| `full` | 100%: output is the to image only. | `{"completion":100}` |

## Fuel budget and verification

SDK 1.8.0 gives `min(2,000,000,000, 200,000,000 + width*height*1024)` fuel per call. Exact completion 0 and 100 take early-outs (source return / four nearest `to` taps) and skip the region search, chroma, light and grade. The active path is a single pass with no extra passes: a fixed 3x3 = 9-cell region loop (2 `hash2` calls per cell, 18 hashes total, plus direct arithmetic), then:
- non-chromatic path: 4 nearest RGBA taps (source and `to`, 8 input calls) plus direct light/grade math;
- chromatic path (Chromatic Separation on, Spread > 0, env > 0): `N` spectral samples (N = Samples when Spectral Blend > 0, else 1; max 8) with 8 nearest channel taps per sample (R/G/B/A for source and `to`), i.e. max 64 input calls (Transparent edge masks are coordinate checks, not extra taps); no extra image passes.

Fuel is bounded and constant per pixel for fixed parameters. `Samples` above 4 and `Chromatic Separation` on large frames are the heaviest configuration; the 9-cell search always runs during the active transition. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.

License MIT.
