# BCC Ripple Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_ripple_dissolve` — a clean-room remake of the Boris FX Continuum 2027 **BCC Ripple Dissolve** (BCC Transitions), implemented from the public control descriptions in `research/docs/bcc/bcc-ripple-dissolve.md` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Two-input transition that applies a pond-like radial ripple distortion whose amplitude automatically rises and falls across the transition while an underlying dissolve reveals the required `to` image.

1. **Exact endpoints.** Completion (or Auto progress) at 0/100 copies source/returns nearest `to` before any wave, light, grade or sampling work.
2. **Envelope & dissolve.** Ease In/Out blend progress with `p^2` and `1-(1-p)^2`; the bell envelope is `4u(1-u)`. The underlying dissolve uses `D = clamp(0.5 + (p-0.5)/max(dissolve_duration/100, 0.0001), 0, 1)`.
3. **Ripple shape.** Center defines the emanator. `radius_peak` (percentage of the farthest corner) sets the maximum ripple radius; the front grows to Radius Peak by mid-transition. Inside Radius grows a damped inner region; Fall Off widens the inner/outer radial fade. Wave Width sets the wavelength (percent of the shorter frame side), Width Percent Increase stretches it over time, Speed moves the wave phase outward, Speed Deceleration slows it, and Phase offsets the cycle. Pin Width fades distortion to zero near all four frame edges.
4. **Displacement.** Radial displacement is `sin(phase) * height * wavelength * 0.55`; Perpendicular Height adds a quarter-phase lateral displacement. Height is enveloped by the bell, radial region and edge pin, and clamped to 12% of the shorter frame side.
5. **Apply Ripple To.** Dissolve warps both clips with the master displacement after the timed dissolve; Source Layer warps only source using A scales; Reveal Layer warps only `to` using B scales; Source and Reveal warps both clips separately before mixing by D; Off skips distortion. A/B Height scales amplitude, A/B Width scales wavelength, A/B Speed scales ripple travel. All sampling is nearest (filter 0, clamp wrap).
6. **Color Group.** Brightness Peak and Contrast Peak (100 neutral) are gain/contrast factors interpolated from neutral by the bell envelope.
7. **Crest Light.** The wave phase produces a crest highlight shaped by Light Width, Light Focus, Light Angle (alignment of the radial wave direction with the light origin), and Light Elevation (gain and breadth). Light Level scales the result; Apply Mode composites it over the graded image using Add, Screen, Multiply, Overlay, Soft Light or Hard Light. Light is confined to the active ripple region and edge pin.
8. **Alpha.** Output alpha is the dissolved alpha; RGB is clamped to alpha (premultiplied RGBA8).

### Clean-room approximations and limitations

- Documentation lists 26 controls/notes in 4 groups plus working controls, with no defaults, ranges, formulas or presets. Defaults, bounds and the specific radial wave/light model are clean-room choices.
- The HUD-only `View Ease Curve` control is omitted; Continuum shared host controls are omitted.
- Apply Mode offers a representative set of six light blend modes rather than every host apply mode.
- In Dissolve mode the A/B scale controls are unused (the master wave warps the dissolved output); in Source Layer mode B scales are unused, and vice versa. This is documented clean-room behavior.
- Auto animation uses NinoCut sequence length (duration x fps). Light does not increase alpha on transparent frames.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Transition |
| `animation` | enum | Percent Done | Percent Done, Auto | Transition |
| `radius_peak` | float | 100 | 1..300 percent | Transition |
| `center` | vec2 | [0.5, 0.5] | normalized XY | Transition |
| `height` | float | 35 | 0..300 percent | Transition |
| `perpendicular_height` | float | 0 | 0..300 percent | Transition |
| `wave_width` | float | 30 | 1..200 percent | Transition |
| `width_pct_increase` | float | 25 | 0..300 percent | Transition |
| `speed` | float | 50 | -300..300 percent | Transition |
| `speed_decel` | float | 35 | 0..100 percent | Transition |
| `phase` | float | 0 | -360..360 degrees | Transition |
| `inside_radius` | float | 0 | 0..100 percent | Transition |
| `falloff` | float | 55 | 0..100 percent | Transition |
| `light_level` | float | 70 | 0..400 percent | Light Parameter Group |
| `light_color` | color | #fff4d6 | color | Light Parameter Group |
| `light_width` | float | 35 | 0..100 percent | Light Parameter Group |
| `light_focus` | float | 55 | 0..100 percent | Light Parameter Group |
| `light_angle` | float | 45 | -360..360 degrees | Light Parameter Group |
| `light_elevation` | float | 70 | 0..200 percent | Light Parameter Group |
| `apply_mode` | enum | Screen | Add, Screen, Multiply, Overlay, Soft Light, Hard Light | Light Parameter Group |
| `pin_width` | float | 20 | 0..100 percent | Light Parameter Group |
| `brightness_peak` | float | 108 | 0..200 percent | Color Group |
| `contrast_peak` | float | 108 | 0..200 percent | Color Group |
| `apply_ripple_to` | enum | Dissolve | Dissolve, Source Layer, Reveal Layer, Source and Reveal, Off | Extras Group |
| `a_height_scale` | float | 100 | 0..300 percent | Extras Group |
| `b_height_scale` | float | 100 | 0..300 percent | Extras Group |
| `a_width_scale` | float | 100 | 10..300 percent | Extras Group |
| `b_width_scale` | float | 100 | 10..300 percent | Extras Group |
| `a_speed_scale` | float | 100 | 0..300 percent | Extras Group |
| `b_speed_scale` | float | 100 | 0..300 percent | Extras Group |
| `ease_in` | float | 0 | 0..100 percent | The Animation Tuning Group |
| `ease_out` | float | 0 | 0..100 percent | The Animation Tuning Group |
| `dissolve_duration` | float | 100 | 0..100 percent | The Animation Tuning Group |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming/reveal clip), role `image`.
- Output `rgba8`, dimensions `same`; nearest sampling only.

## Presets

Eight presets: `start`, `quarter_pond`, `half_pool`, `source_waves`, `reveal_waves`, `twin_ripples`, `no_distortion`, `full`.

## Fuel and performance

Single pass, no buffers or passes. Active pixels execute exactly one branch with 8 nearest channel taps (source and `to` at one coordinate each); Dissolve/source/reveal/both/off branches all make the same bounded 8-tap count. Wave, light and grade math are closed-form (sin/cos/exp/smoothstep) with no loops. Endpoints skip all work. Deterministic, non-temporal, comfortably inside the host budget of 200M base + 1024 fuel per source pixel.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_ripple_dissolve' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_ripple_dissolve' --out 'D:\fx\ninocut-fx-test\wave14\bcc_ripple_dissolve\plugin.wasm' --no-package --json
```

MIT License.
