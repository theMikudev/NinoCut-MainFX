# BCC Waves

NinoCut MainFX effect `com.themikudev.mainfx.bcc_waves` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Waves** (BCC Warp), implemented from the public control descriptions in `research/docs/bcc/bcc-wave-1.md` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Single-input warp effect that distorts the source with up to three independent parallel travelling waves summed into one displacement field. Output is premultiplied RGBA8 at source dimensions.

1. **Wave groups 1-3.** Each enabled wave has a travel direction `angle = radians(wN_direction + global_direction)`, travel axis `t = (cos, sin)`, wavelength `max(4, wN_width) x global_width/100` pixels, speed `wN_speed x global_speed/100` cycles/second and phase `2 pi (s / wavelength - speed x time) + radians(wN_phase + global_phase) + peak`. Here `s` is the pixel coordinate along the travel axis measured from the frame centre. Primary displacement `wN_height x global_height/100 x intensity` acts along `t`; `wN_perp_height x global_perp_height/100 x intensity` acts along the perpendicular `(-sin, cos)`, both multiplied by the waveform value. Displacements sum over the three groups.
2. **Waveform.** `wave_shape` selects Sine, Triangle (`2/pi asin(sin)`), Square, Sawtooth (rising `2 fract(ph/2pi) - 1`) or Half Sine (positive half-wave with its DC term 1/pi removed). `spectrum_hybrid` x `spectrum_blend_strength` blends in a third-harmonic copy (`3 ph + 0.7`). `wave_distortion` adds deterministic value-noise phase jitter of up to +/- pi x value/100. `intensity` scales amplitude Low 0.6x / Normal 1.0x / Super 1.5x. `peak_point` adds `value/100 x pi` radians of phase. `decay_distance` x `decay_ratio` scales each wave by `1 - decay x fract(ph/2pi)` across every cycle.
3. **Pinning.** `edge_pin` applies a smoothstep attenuation over `edge_pin_width` at the selected edge(s) or centre. Each point pin (`pinN_position`, `pinN_strength`, `pinN_range`, `pinN_center`) attenuates displacement with `1 - strength x (1 - smoothstep(center, range, distance))`; range is a percentage of the short frame side. The combined attenuation multiplies the wave values.
4. **Sampling and Edge Mode.** The source is sampled at `(x + dx, y + dy)` with bilinear filtering on a 1.0 wrap index: Transparent = zero outside the source, Repeat = clamp, Reflect = mirrored, Wrap = wrapped.
5. **Chromatic Separation Group.** With `spread > 0` the dispersion axis follows the displacement vector (or the last enabled wave's travel axis when displacement is zero) and spans `0.06 x min(W,H) x spread/100` pixels. Spectral positions are Red `+1 + bias`, Green `+0.3 + bias`, Blue `-1 + bias`, Alpha `+0.5 + bias`, each scaled by its amount (0..200%). `spectral_blend = 0` uses three discrete channel taps; above 0 a loop over `samples` (2..8) taps across the spread accumulates triangular channel kernels (half-width 0.30 + 1.10 x spectral_blend) and mixes the reconstruction with the discrete taps.
6. **Lights Group.** With `light_level > 0`, relief = displacement projected on a fixed upper-left light direction (-0.6, -0.8); `shade = clamp(0.5 + (0.35 + 2.5 x light_focus) x relief/48, 0, 1)`; a smoothstep band of width `0.08 + 0.92 x light_width/100` around 0.5, floored by `ambient_light`, scales `light_color`. The light is blended into the straight warped colour by `light_blend_mode` (Overlay, Add, Screen, Soft Light, Multiply) at `light_level` strength.
7. **Views.** `Output` shows the result. `Grid` shows a 48 px reference grid evaluated in the displaced sample coordinates (dark background, white lines, warped by the waves). `Grid over Source` overlays that grid at 85% over the distorted output.
8. **Mix with Original.** Blends straight colour and alpha toward the original source; 100 returns the exact source through an early-out.

### Clean-room approximations and limitations

- Official documentation lists controls but publishes no defaults, ranges, waveform option list, blend option list or formulas. All defaults (wave 1 enabled: height 32, width 140, speed 0.6; waves 2/3 disabled), bounds, waveform set, blend-mode set, position of spectral channels, relief/lighting mapping and grid spacing are clean-room choices.
- The Lights relief is computed from the displacement field projected on a fixed light direction instead of finite-difference surface normals, and uses a single light direction.
- Chromatic separation is a two-stage approximation (three discrete channel taps blended with a triangular multi-sample spectral reconstruction); `samples` is capped at 8 for fuel safety.
- `edge_pin` mode options (None, All Edges, Left/Right/Top/Bottom Edge, Center) are a clean-room enumeration; "Repeat" clamps, "Reflect" mirrors and "Wrap" repeats, as documented.
- `Grid` / `Grid over Source` are diagnostic views; Mix with Original still applies to them.
- Shared host controls (Mocha, Pixel Chooser, Compare Mode, Beat Reactor, GPU Rendering) are omitted or accepted as no-op enum values.
- Point Pin parameters are grouped as vec2 positions (`pin1_position`, `pin2_position`) plus Strength, Radius (Range) and Center %.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| `view` | enum | Output | Output, Grid, Grid over Source | Effect controls |
| `wN_enable` | bool | w1 true, w2/w3 false | bool | Waves Group N |
| `wN_height` | float | 32 / 20 / 12 | -400..400 pixels | Waves Group N |
| `wN_perp_height` | float | 0 / 8 / 0 | -400..400 pixels | Waves Group N |
| `wN_width` | float | 140 / 90 / 56 | 4..4096 pixels | Waves Group N |
| `wN_speed` | float | 0.6 / 0.9 / -0.7 | -20..20 cycles/second | Waves Group N |
| `wN_direction` | float | 0 / 38 / -32 | -360..360 degrees | Waves Group N |
| `wN_phase` | float | 0 | -3600..3600 degrees | Waves Group N |
| `wave_shape` | enum | Sine | Sine, Triangle, Square, Sawtooth, Half Sine | Waveform |
| `spectrum_hybrid` | float | 0 | 0..100 percent | Waveform |
| `spectrum_blend_strength` | float | 50 | 0..100 percent | Waveform |
| `wave_distortion` | float | 0 | 0..100 percent | Waveform |
| `intensity` | enum | Normal | Low, Normal, Super | Waveform |
| `peak_point` | float | 0 | -100..100 percent | Waveform |
| `decay_distance` | float | 0 | 0..100 percent | Waveform |
| `decay_ratio` | float | 50 | 0..100 percent | Waveform |
| `global_height`, `global_perp_height`, `global_width`, `global_speed` | float | 100 | 0..400 (width 10..400) percent | Global Group |
| `global_direction` | float | 0 | -360..360 degrees | Global Group |
| `global_phase` | float | 0 | -3600..3600 degrees | Global Group |
| `light_level` | float | 0 | 0..100 percent | Lights Group |
| `light_color` | color | #ffffff | color | Lights Group |
| `light_width`, `light_focus`, `ambient_light` | float | 50 / 50 / 15 | 0..100 percent | Lights Group |
| `light_blend_mode` | enum | Overlay | Overlay, Add, Screen, Soft Light, Multiply | Lights Group |
| `spread` | float | 0 | 0..100 percent | Chromatic Separation Group |
| `bias` | float | 0 | -100..100 percent | Chromatic Separation Group |
| `spectral_blend` | float | 50 | 0..100 percent | Chromatic Separation Group |
| `samples` | int | 4 | 2..8 | Chromatic Separation Group |
| `red_amount`, `green_amount`, `blue_amount`, `alpha_amount` | float | 100 | 0..200 percent | Advanced |
| `edge_pin` | enum | None | None, All Edges, Left Edge, Right Edge, Top Edge, Bottom Edge, Center | Pinning Group |
| `edge_pin_width` | float | 80 | 0..2000 pixels | Pinning Group |
| `pin1_position`, `pin2_position` | vec2 | [0.25,0.25], [0.75,0.75] | normalized XY | Point Pin 1 / 2 |
| `pinN_strength` | float | 0 | 0..100 percent | Point Pin N |
| `pinN_range` | float | 25 | 0..200 percent of min(W,H) | Point Pin N |
| `pinN_center` | float | 20 | 0..100 percent | Point Pin N |
| `edge_mode` | enum | Repeat | Transparent, Repeat, Reflect, Wrap | Edge Mode |
| `mix_with_original` | float | 0 | 0..100 percent | Effect controls |
| `gpu_rendering` | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect controls |

## Inputs and output

- Implicit `source` RGBA8 premultiplied only; no extra inputs.
- Output `rgba8`, dimensions `same` as source.

## Presets

Eight presets: `gentle_ripple`, `triple_swell`, `flag_triangle`, `rainbow_prism`, `relief_light`, `center_pin_ripple`, `super_waves`, `grid_view`.

## Fuel and performance

Single pass, no buffers or passes. Without chromatic separation each pixel costs the closed-form wave sum (three wave groups with optional value noise) plus one bilinear source tap. With `spread > 0` it adds seven discrete channel taps, plus four bilinear taps per spectral sample (2..8 samples) only when `spectral_blend > 0`. Lights are closed-form from the already computed displacement; disabled waves, zero light level and `mix_with_original = 100` skip their work. Deterministic, no state, comfortably inside the host fuel budget (200M base + 1024 per source pixel) for default presets.

## Build

```pwsh
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_waves' --check --json
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_waves' --out 'D:\fx\ninocut-fx-test\wave22\bcc_waves\plugin.wasm' --no-package --json
```

MIT License.
