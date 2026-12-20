# BCC Waves Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_waves_dissolve` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Waves Dissolve** (BCC Transitions), implemented from the public control descriptions in `research/docs/bcc/bcc-waves-dissolve.md` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Two-input transition from the implicit `source` clip (outgoing) to the required image input `to` (incoming), with wave distortion during the dissolve. Output is premultiplied RGBA8 at source dimensions.

1. **Exact endpoints.** Raw progress <= 0 returns source and raw progress >= 1 returns `to` through early-outs before easing, waves, sampling, lighting, grade or extra taps. Progress comes from `progress` (0..1) or, with `animation = Auto`, `frame / (duration_frames - 1)`.
2. **Easing.** `ease_in` blends with `p^2`, `ease_mid` blends with `smoothstep(0,1,p)`, then `ease_out` blends with `1-(1-p)^2`.
3. **Waves Group 1-3.** Each enabled wave has travel angle `radians(wN_direction + global_direction)`, wavelength `max(4, wN_width) x global_width/100` pixels, speed `wN_speed x global_speed/100` cycles/second and phase `2 pi (s / wavelength - speed x time) + radians(wN_phase + global_phase) + peak`. Primary displacement (`wN_height x global_height/100 x intensity`) acts along the travel axis, `wN_perp_height x global_perp_height/100 x intensity` perpendicular; all enabled waves are summed into one displacement vector.
4. **Waveform.** Shared across all enabled waves: Sine, Triangle (`2/pi asin(sin)`), Square, Sawtooth, Half Sine (positive half-wave with DC 1/pi removed); `spectrum_hybrid` x `spectrum_blend_strength` blends a third-harmonic copy (`3 ph + 0.7`); `wave_distortion` adds deterministic value-noise phase jitter up to +/- pi x value/100; `intensity` scales 0.6x / 1x / 1.5x; `peak_point` adds `value/100 x pi` phase; `decay_distance` x `decay_ratio` scales each wave by `1 - decay x fract(ph/2pi)`.
5. **Pinning.** `edge_pin` attenuates over `edge_pin_width` at the chosen edge(s) or centre. `pin1_*` / `pin2_*` point pins attenuate with `1 - strength x (1 - smoothstep(center, range, distance))`; range is a percentage of the short frame side. Attenuation multiplies the wave values.
6. **Apply Waves To.** `Outgoing` warps only `source`; `Incoming` warps only `to`; `Incoming and Outgoing` warps both; `Off` samples both straight (plain dissolve); `Dissolve` (default) warps both at `(x + dx, y + dy)` and mixes the warped samples by eased progress, i.e. waves applied to the composited dissolve. Unwarped clips are sampled with one nearest tap at `(x, y)`.
7. **Edge Mode.** Warped samples use bilinear filtering with Transparent (zero outside), Repeat (clamp), Reflect (mirror) or Wrap (wrapped repeat), with bounds evaluated against each input's own dimensions.
8. **Chromatic Separation Group.** With `chromatic_on` and `spread > 0`, each warped clip is dispersed along the displacement axis (or the last travel axis when displacement is zero) over `0.06 x min(W,H) x spread/100` pixels. Spectral positions: Red +1, Green +0.3, Blue -1, Alpha +0.5, each scaled by its Amount (0..200%). `spectral_blend = 0` uses three discrete channel taps plus an alpha tap; above 0, `samples` (2..8) extra taps across the spread accumulate triangular kernels (half-width 0.30 + 1.10 x spectral_blend) and blend with the discrete taps.
9. **Lights Group.** With `light_level > 0`: relief = displacement projected on fixed upper-left light (-0.6, -0.8); `shade = clamp(0.5 + (0.35 + 2.5 x light_focus) x relief/48, 0, 1)`; a smoothstep band of width `0.08 + 0.92 x light_width/100` around 0.5, floored by `ambient_light`, scales `light_color`; blended into the composited straight colour with `light_blend_mode` (Overlay, Add, Screen, Soft Light, Multiply) at `light_level` strength.
10. **Color Correct Group.** Hue rotation around luma, saturation, temperature (+/-30% red/blue gains), cyan/magenta (+/-25% red/green gains), RGB gains, brightness (+0.5 x value/100), contrast (gain 1 + value/100 around 0.5), gamma (exponent 2^(-value/100)).
11. **Mix with Original.** Blends straight colour and alpha toward the original source, then re-premultiplies.

### Clean-room approximations and limitations

- Official documentation lists controls but publishes no defaults, ranges, waveform option list, blend option list or formulas. All defaults (wave 1 enabled: height 32, width 140, speed 0.6; waves 2/3 disabled; Apply Waves To = Dissolve; Edge Mode = Reflect; Color Correct 0), bounds, waveform set, blend-mode set, spectral channel positions and light mapping are clean-room choices.
- Waveform controls are shared by all three enabled waves rather than duplicated per wave group, keeping the parameter count compact (78 parameters).
- `Apply Waves To = Dissolve` warps both clips at the displaced coordinate before the dissolve mix; it is not a post-composite resample of an already mixed frame, which is visually equivalent for aligned clips.
- Chromatic positions have no Bias control in this transition (the documented control list has none); positions are fixed at +1 / +0.3 / -1 / +0.5. Samples are capped at 8.
- Lights relief is computed from the displacement field projected on a fixed light direction instead of finite-difference surface normals.
- `edge_pin` options (None, All Edges, Left/Right/Top/Bottom Edge, Center) and `light_blend_mode` options are clean-room enumerations.
- Point pin positions are grouped as vec2 (`pin1_position`, `pin2_position`); "Pin Point 1 X/Y" maps to that vec2.
- Progress corresponds to the documented Percent Done slider, normalized 0..1. "Layer to Reveal: Incoming" maps to the required `to` input. HUD-only `OSC Enable` and shared host controls (Mocha, Pixel Chooser, Compare Mode, GPU Rendering) are omitted or no-op.
- Auto animation follows the NinoCut sequence length (duration x fps) instead of host transition handles.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| `progress` | float | 0 | 0..1 normalized | Transition |
| `animation` | enum | Percent Done | Percent Done, Auto | Transition |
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
| `global_direction`, `global_phase` | float | 0 | -360..360 / -3600..3600 degrees | Global Group |
| `light_level` | float | 0 | 0..100 percent | Lights Group |
| `light_color` | color | #ffffff | color | Lights Group |
| `light_width`, `light_focus`, `ambient_light` | float | 50 / 50 / 15 | 0..100 percent | Lights Group |
| `light_blend_mode` | enum | Overlay | Overlay, Add, Screen, Soft Light, Multiply | Lights Group |
| `chromatic_on` | bool | false | bool | Chromatic Separation Group |
| `spread` | float | 25 | 0..100 percent | Chromatic Separation Group |
| `spectral_blend` | float | 50 | 0..100 percent | Chromatic Separation Group |
| `samples` | int | 4 | 2..8 | Chromatic Separation Group |
| `red_amount`, `green_amount`, `blue_amount`, `alpha_amount` | float | 100 | 0..200 percent | Advanced Sub-Group |
| `edge_pin` | enum | None | None, All Edges, Left Edge, Right Edge, Top Edge, Bottom Edge, Center | Pinning Group |
| `edge_pin_width` | float | 80 | 0..2000 pixels | Pinning Group |
| `pin1_position`, `pin2_position` | vec2 | [0.25,0.25], [0.75,0.75] | normalized XY | Point Pin 1 / 2 |
| `pinN_strength` | float | 0 | 0..100 percent | Point Pin N |
| `pinN_range` | float | 25 | 0..200 percent of min(W,H) | Point Pin N |
| `pinN_center` | float | 20 | 0..100 percent | Point Pin N |
| `edge_mode` | enum | Reflect | Transparent, Repeat, Reflect, Wrap | Edge Mode |
| `apply_waves_to` | enum | Dissolve | Dissolve, Outgoing, Incoming, Incoming and Outgoing, Off | Edge Mode |
| `hue`, `saturation`, `brightness`, `contrast`, `gamma`, `temperature`, `cyan_magenta`, `red`, `green`, `blue` | float | 0 | -180..180 (hue), -100..100 (others) | Color Correct Group |
| `ease_in`, `ease_mid`, `ease_out` | float | 0 | 0..100 percent | Animation Tuning Group |
| `mix_with_original` | float | 0 | 0..100 percent | Animation Tuning Group |
| `gpu_rendering` | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Animation Tuning Group |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming clip), role `image`, `--effect-input to=<image>`.
- Output `rgba8`, dimensions `same` as source.

## Presets

Fourteen presets: `start`, `quarter_waves`, `half_waves`, `three_quarter_waves`, `full`, `half_outgoing`, `half_incoming`, `both_directions`, `dissolve_off`, `prismatic_dissolve`, `lit_surface`, `triple_wave_swell`, `warm_film`, `auto_ease`.

## Fuel and performance

Single pass, no buffers or passes. At endpoints only the source pixel or one nearest `to` tap is touched and all other work is skipped. Mid-transition default cost: closed-form wave sum (three groups, optional value noise) plus two bilinear taps (one per clip; nearest single taps for unwarped clips), closed-form light/relief and color-correct math. Chromatic separation adds 7 taps plus 4 taps per spectral sample (2..8) for each warped clip only when `chromatic_on` and `spread > 0`; `spectral_blend = 0` skips the sample loop. Disabled waves, zero light level and disabled chromatic skip their work. Deterministic, no state, comfortably inside the host fuel budget (200M base + 1024 per source pixel) for defaults and presets.

## Build

```pwsh
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_waves_dissolve' --check --json
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_waves_dissolve' --out 'D:\fx\ninocut-fx-test\wave22\bcc_waves_dissolve\plugin.wasm' --no-package --json
```

MIT License.
