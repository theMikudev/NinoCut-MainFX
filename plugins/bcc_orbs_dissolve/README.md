# BCC+ Orbs Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_orbs_dissolve` - a clean-room remake of Boris FX Continuum 2027 **BCC+ Orbs Dissolve** (BCC Transitions), implemented only from the public control descriptions in `research/parts/third_continuum.md` plus the suite's own transition conventions. No third-party code, binaries, textures or presets were used.

## Behavior

Clean-room BCC+ Orbs Dissolve transition: colored orbs move automatically in random directions throughout the dissolve, with flow control, count, illumination radius/falloff, depth blur, intensity/scale/color randomness, flicker, Add/Screen blending, optional chromatic prism and color correction.

Transition contract: implicit `source` is the outgoing clip, required `--effect-input to=<image>` is the incoming clip, output is `rgba8` at source dimensions. `completion` 0..100 drives the transition; exact 0 returns the untouched source and exact 100 returns `to` through early-outs before any effect math runs. Internal sampling of `to` and internal taps are nearest-neighbour (`filter = 0`).

### Pipeline

- Animation tuning: `ease_in`, `ease_mid`, `ease_out` define `u` and the bell envelope `env = (4u(1-u))^(1+ease_mid)`; `dissolve_duration` times the underlying dissolve mix `d`.
- Pass `od_light` (rgba32f): loops over `count` orbs (clamped 1..24). Each orb derives 5 hashed values from `random_seed` and index: orbit angle, orbit radius (0.10..0.48 short sides, oscillating with time*speed plus transition progress), per-orb size, softness and color/flicker variation.
- Orbs Light Source Group: `source_animation` Source keeps the flow center at the frame center and lets orbs float in coherent orbits (weighted by `coherence`) blended with independent sinusoidal drift; Start -> End moves the flow center from `source_start` to `source_end` using `source_ease` smoothstep, so the whole orb field travels across the frame.
- Orbs Group: orb radius = max(1, scale% * 0.11 * min(w,h) * randomized scale); `depth_blur` and `depth_blur_randomness` set per-orb Gaussian core width plus a faint rim term; `intensity` and `intensity_randomness` scale peak brightness; `color` is mixed toward a per-orb channel-rotated variant by `color_randomness`; `flicker_amount/speed/randomness/smoothness` generate independent brightness flicker (smooth wave vs held hash values). The illumination mask is a radial smoothstep of `illumination_radius` (radius = radius% * 0.55 * short side) around the flow center, edged by `falloff` and optionally inverted by `invert_illumination`.
- Final shader: mixes source and nearest `to` by `d`. If `prism_enable` is on with non-zero `prism_amount`, the transition envelope scales a radial chromatic displacement: red taps are pushed outward and blue inward around the frame center for both base inputs and orb-light pass taps, weighted by `prism_weight`; a Short -> Mid -> Long color fringe gradient tints the displaced channels. Prism strength fades continuously to zero at both endpoints.
- Composite: orb light is multiplied by the automatic envelope `env` and composited over the dissolved base with Screen (default) or Add, using star-light alpha = peak channel. `mix_with_original` and Color Correct (hue, saturation, RGB gains, temperature, cyan/magenta, brightness, contrast, gamma) follow on the composite.

### Clean-room approximations and limitations

- The official BCC+ Orbs Dissolve page lists 50 controls across 5 groups with no published defaults, ranges, formulas or presets. This clean-room plugin declares 46 parameters: all renderable groups (source animation, orbs, prism with 3 colors, Color Correct) plus `completion` and the 4 Animation Tuning controls; OSC Enable, View Ease Curve and GPU Rendering are host/preview controls and omitted. The separate Color Correct `Enable` toggle from the non-transition Orbs filter is not included (neutral defaults leave the grade inactive).
- Orb motion is analytic: coherent orbital oscillation around a flow center blended with independent sinusoidal drift per orb, not a physics or particle simulation. Depth blur is an analytic Gaussian core plus rim rather than a depth-of-field blur buffer.
- Color randomness mixes the base tint toward a channel-rotated variant per orb instead of sampling a full color wheel; the Prism group is a clean-room 3-tap radial chromatic aberration with Short/Mid/Long tint rather than a 3D prism projection, and prism center is fixed at the frame center.
- The illumination mask radius and orb orbit spread are both derived from `illumination_radius` (mask) and hashed orbits; all defaults, ranges and color choices are original clean-room values.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 % | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter from 0 to 100 to run the transition. Exact 0/100 return source/to through early-outs. |
| `source_animation` | enum | Source | Source / Start -> End | Orbs Light Source Group | Source lets orbs float naturally around the frame center; Start -> End flows the orb field from Source Start to Source End. |
| `source_start` | vec2 | [0.2, 0.5] | normalized XY pair | Orbs Light Source Group | Normalized start point of the orb flow (Start -> End mode). |
| `source_end` | vec2 | [0.8, 0.5] | normalized XY pair | Orbs Light Source Group | Normalized end point of the orb flow (Start -> End mode). |
| `source_ease` | float | 50 | 0..100 % | Orbs Light Source Group | Smooths the Start -> End flow at its endpoints (0 = linear progress, 100 = full smoothstep). |
| `count` | int | 8 | 1..24 orbs | Orbs Group | Number of orbs in the scene; each orb is one bounded loop iteration. |
| `illumination_radius` | float | 75 | 0..200 % | Orbs Group | Radius of the region around the flow center where orbs are visible (percent of the short side). |
| `invert_illumination` | bool | false | - | Orbs Group | When true, orbs appear outside the illuminated region mask instead of inside it. |
| `falloff` | float | 50 | 0..100 % | Orbs Group | Feather of the illumination region edge (0 = hard mask, 100 = wide soft falloff). |
| `depth_blur` | float | 20 | 0..100 % | Orbs Group | Softness of orb edges: higher values give larger, more diffuse orb glows. |
| `depth_blur_randomness` | float | 50 | 0..100 % | Orbs Group | Per-orb variation of the depth blur/softness. |
| `intensity` | float | 60 | 0..200 % | Orbs Group | Peak brightness level of the orbs. |
| `intensity_randomness` | float | 30 | 0..100 % | Orbs Group | Per-orb variation of brightness. |
| `scale` | float | 12 | 0..100 % | Orbs Group | Overall orb size as a percentage of the short side (0.11 * scale% * min(w,h)). |
| `scale_randomness` | float | 50 | 0..100 % | Orbs Group | Per-orb variation of orb scale. |
| `color` | color | #ffd9a0 | - | Orbs Group | Base color of the orbs (white by default in the official docs; warm gold is the clean-room default). |
| `color_randomness` | float | 40 | 0..100 % | Orbs Group | Per-orb color variation, rotating channels between neighboring orbs. |
| `speed` | float | 1 | 0..20 x | Orbs Group | Overall movement speed of the orbs. |
| `coherence` | float | 60 | 0..100 % | Orbs Group | Movement coherence: high values give smooth shared orbital oscillation, low values give independent random drifting. |
| `flicker_amount` | float | 30 | 0..100 % | Orbs Group | Depth of each orb's independent brightness flicker. |
| `flicker_speed` | float | 3 | 0..20 x | Orbs Group | Speed of the orb flicker. |
| `flicker_randomness` | float | 50 | 0..100 % | Orbs Group | Blends steady wave flicker (0) toward hash-random flicker (100). |
| `flicker_smoothness` | float | 50 | 0..100 % | Orbs Group | Controls how smoothly the flicker evolves (higher = smoother, lower = hold/stepped hash values). |
| `blend_mode` | enum | Screen | Screen / Add | Orbs Group | How the orb light combines with the dissolving image. Add clips brighter; Screen retains highlights. |
| `random_seed` | float | 0 | 0..9999 seed | Orbs Group | Starting seed for orb placement, size, color and flicker. |
| `prism_enable` | bool | false | - | Prism Group | Enables chromatic prism displacement and a 3-color fringe on the base and the orb light. |
| `prism_amount` | float | 0 | 0..100 % | Prism Group | Strength of the prism displacement applied while the transition envelope is active. |
| `prism_weight` | float | 50 | 0..100 % | Prism Group | Chromatic separation weight between red and blue prism taps. |
| `prism_short_color` | color | #3366ff | - | Prism Group | First color of the prism fringe gradient (short wavelengths). |
| `prism_mid_color` | color | #33cc66 | - | Prism Group | Middle color of the prism fringe gradient. |
| `prism_long_color` | color | #ff4433 | - | Prism Group | Last color of the prism fringe gradient (long wavelengths). |
| `hue` | float | 0 | -180..180 degrees | Color Correct Group | Overall hue rotation of the transition in degrees (0 = neutral). |
| `saturation` | float | 100 | 0..400 % | Color Correct Group | Overall color saturation (100 = neutral, 0 = grayscale). |
| `brightness` | float | 0 | -100..100 % | Color Correct Group | Additive brightness offset (0 = neutral). |
| `contrast` | float | 100 | 0..400 % | Color Correct Group | Contrast around mid-gray (100 = neutral). |
| `gamma` | float | 1 | 0.1..4 | Color Correct Group | Gamma applied as pow(x, 1/gamma) (1 = neutral). |
| `temperature` | float | 0 | -100..100 % | Color Correct Group | Color temperature: negative cools toward blue, positive warms toward orange. |
| `cyan_magenta` | float | 0 | -100..100 % | Color Correct Group | Cyan/magenta balance: negative adds cyan, positive adds magenta. |
| `red` | float | 100 | 0..400 % | Color Correct Group | Red channel gain in percent (100 = neutral). |
| `green` | float | 100 | 0..400 % | Color Correct Group | Green channel gain in percent (100 = neutral). |
| `blue` | float | 100 | 0..400 % | Color Correct Group | Blue channel gain in percent (100 = neutral). |
| `mix_with_original` | float | 0 | 0..100 % | Color Correct Group | Shared Mix with Original: blends the graded result back toward the plain dissolve (0 = fully processed, 100 = original dissolve). |
| `ease_in` | float | 0 | 0..100 % | Animation Tuning group | Shapes how quickly the effect advances at the start of the transition. |
| `ease_mid` | float | 0 | 0..100 % | Animation Tuning group | Shapes the rate of change during the middle of the transition. |
| `ease_out` | float | 0 | 0..100 % | Animation Tuning group | Shapes how quickly the effect advances at the end of the transition. |
| `dissolve_duration` | float | 100 | 0..100 % | Animation Tuning group | Timing of the underlying dissolve relative to the effect; lower values concentrate the dissolve around the midpoint (100 = same timing as completion). |

## Inputs and output

- Implicit `source` (RGBA8 premultiplied): outgoing / from clip.
- `to` (role `image`, required): incoming / reveal clip, supplied with `--effect-input to=<image>`.
- Output: `rgba8`, dimensions `same` as source; alpha follows the blended clips (premultiplied).

## Presets

- `soft_dust_motes`: Many small, soft, warm orbs floating gently with low speed. (`completion=50, count=14, scale=6, intensity=45, depth_blur=65, illumination_radius=85, falloff=75, speed=0.6, color_randomness=20`)
- `bokeh_particles`: Large diffuse bokeh-style orbs with wide softness and bright flicker. (`completion=50, count=16, scale=16, depth_blur=78, intensity=55, flicker_amount=22, color_randomness=35, falloff=70, illumination_radius=90`)
- `golden_orbs`: Coherent golden orbs with bright Screen blending. (`completion=50, count=10, scale=13, intensity=80, color="#ffcf70", color_randomness=25, coherence=70, flicker_amount=35, blend_mode="Screen"`)
- `lens_droplets`: Fewer, crisper droplets with high per-orb softness variation and low coherence. (`completion=50, count=7, scale=22, depth_blur=40, depth_blur_randomness=70, intensity=65, color_randomness=15, coherence=30`)
- `flow_start_to_end`: Orbs flow from the left side to the right side across the transition. (`completion=50, source_animation="Start -> End", source_start=[0.15,0.5], source_end=[0.85,0.5], source_ease=70, count=18, speed=1.6, scale=10`)
- `neon_club_add`: Dense magenta-biased additive orbs with fast random flicker. (`completion=50, blend_mode="Add", count=20, scale=9, intensity=75, color="#ff5ad8", color_randomness=85, flicker_amount=55, flicker_speed=8, flicker_randomness=80, flicker_smoothness=35`)
- `prism_orbs`: Orbs with the chromatic prism stage enabled for a rainbow-fringed look. (`completion=50, prism_enable=true, prism_amount=45, prism_weight=70, count=12, scale=14, color_randomness=60, blend_mode="Screen"`)
- `full`: Fully transitioned: exact completion 100 returns the incoming image. (`completion=100`)

## Fuel and determinism

- Two passes. Pass `od_light` runs one loop of `count` (clamped 1..24) iterations per pixel, each with a handful of hash/trig/exp operations and no image taps; skipped entirely at endpoints or when intensity is zero. Final shader does 8 nearest input reads for the base dissolve, 3 pass reads for orb light, and at most 4 extra input reads + 2 extra pass reads when prism is enabled, followed by the shared Color Correct block. Endpoints skip everything.
- Lowering `count` reduces pass cost linearly; `prism_enable` off skips the prism branch.
- All randomness comes from explicit `hash1/hash2/noise2/fbm2` seeds plus `time`/`frame`; there is no ambient clock. Endpoints skip the entire effect path.

## Build (SDK 1.8.0)

```powershell
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_orbs_dissolve' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_orbs_dissolve' --out 'D:\fx\ninocut-fx-test\wave17\bcc_orbs_dissolve\plugin.wasm' --no-package --json
```


