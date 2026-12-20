# BCC Ripple Dissolve 2

NinoCut MainFX effect `com.themikudev.mainfx.bcc_ripple_dissolve_2` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Ripple Dissolve** (BCC Transitions), implemented from the public control descriptions in `research/docs/bcc/` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

1. **Exact endpoints.** Completion (or Auto progress) at 0 copies the source; 100 returns the nearest `to` pixel before any ripple, light, glow, grade or sampling work.
2. **Progress & envelope.** Ease In/Out blend progress with `p^2` and `1-(1-p)^2`; the bell envelope `4u(1-u)` is raised to `mix(1, 0.45, ease_mid)`. The underlying dissolve uses `D = clamp(0.5 + (u-0.5)/max(dissolve_duration/100, 0.0001), 0, 1)`.
3. **Centre animation.** Each ripple has its own Center Point group: Point Animation = Center holds its Center; Manual Pct Done travels from Center Starts to Center End with Center Ease blending linear and smoothstep motion. Ripples 2 and 3 can be toggled and optionally linked to ripple 1's centre.
4. **Ripple geometry.** For each active ripple the pixel offset from its moving centre is optionally rotated/stretched (Stretch, Stretch Angle), giving the wave-space radius used for wave phase and the image-space radius used for the region envelope. Radius Peak (scaled by Global Radius and the farthest corner distance) sets the maximum radius; the front grows to peak by mid-transition. Inside Radius, Falloff, Width Percent Increase, Speed, Speed Deceleration and Phase drive the expanding wave region and phase. Displacements from active ripples are summed and clamped to 12% of the shorter frame side.
5. **Waveforms.** Waveform Shape offers Sine, Triangle, Square, Sawtooth, Circle, Semi-Circle, Uncircle, Half-Sine and Spectrum Hybrid. Spectrum Hybrid 0..140 selects a 14-entry bank of three-harmonic spectra (10 = Spectrum 1 ... 140 = Spectrum 14, intermediate values mixing adjacent spectra); Spectrum Blend Strength mixes the chosen shape with that spectrum (100 = spectrum only). Wave Distortion warps the phase (`phase + dist*0.015*sin(2*phase)`). Twirl Perp Height scales perpendicular (quarter-phase) displacement with radius (Off/On/Super/Hyper) and Intensity scales both heights by x0.1 / x1 / x10.
6. **Global & Apply Ripple To.** Global Radius/Height/Perpendicular Height/Wave Width/Phase scale all ripples. Pin Width fades distortion near all frame edges. Apply Ripple To = Dissolve warps both clips with the summed displacement; Outgoing or Incoming warps only that clip by Apply Scale; Incoming and Outgoing warps each separately before mixing by D; Off skips distortion. Every branch uses exactly 8 nearest taps (source + `to`).
7. **Light Group.** Base is multiplied by Ambient Light. Crest light uses the primary ripple wave, Light Width/Focus/Elevation/Angle and Light Level, composited with Add, Screen, Multiply, Overlay, Soft Light or Hard Light. Film Glow (optional) gathers 9 nearest taps (centre + 8-tap elliptical ring) of the dissolved clips, thresholds luminance, desaturates, tints by Color, applies RGB scales and intensity, and screen-blends the result. Color Correct (when enabled) grades the final premultiplied result and output is clipped to alpha.

**Color Correct group.** Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green and Blue are applied to the active transition clips; borders are composited afterwards and stay ungraded.

### Clean-room approximations and limitations

- Documentation lists 142 controls across 15 groups without defaults, ranges, formulas or presets; this remake implements a clean-room representative subset (101 parameters). Defaults, bounds, tap counts, waveform formulas and the light/glow model are clean-room choices.
- Omitted documented controls: Secondary Film Glow sub-group, Lens Distortion warp group (only Pin Width and Apply Ripple Scale/To are kept under Extras Group), Edge Mode, HUD/host-only controls (OSC Enable, View Ease Curve, GPU Rendering), the host Layer to Reveal popup and Continuum shared host controls; the reveal layer is always the required `to` input.
- Waveform formulas are clean-room definitions: Triangle = 1-4|frac(phase/2pi)-0.5|, Square = +/-1, Sawtooth = 2*frac-1, Circle = 2*sqrt(1-(2frac-1)^2)-1, Semi-Circle = sqrt(1-(2frac-1)^2), Uncircle = negative Semi-Circle, Half-Sine = sin on the first half-cycle else 0; the 14 spectra are three-harmonic sine mixes.
- Twirl Perp Height multipliers are clean-room choices (On 1+1.5*r/peak, Super Twirl 1+3*r/peak, Hyper Twirl 1+5*r/peak, clamped radius ratio 0..2).
- Film Glow uses a single 9-tap ring gather on the mixed inputs rather than separate passes on the warped output; light and glow are computed analytically in the same shader.
- Auto animation uses NinoCut sequence length (duration x fps); dissolve_duration and ease_mid are included as clean-room working controls consistent with the suite.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 | Transition |
| `animation` | enum | Percent Done | Percent Done, Auto | Transition |
| `point1_anim` | enum | Center | Center, Manual Pct Done | Center Point 1 Group |
| `center1` | vec2 | [0.5, 0.5] | vec2 XY | Center Point 1 Group |
| `center1_start` | vec2 | [0.15, 0.5] | vec2 XY | Center Point 1 Group |
| `center1_end` | vec2 | [0.85, 0.5] | vec2 XY | Center Point 1 Group |
| `center1_ease` | float | 30 | 0..100 | Center Point 1 Group |
| `point2_anim` | enum | Center | Center, Manual Pct Done | Center Point 2 Group |
| `center2` | vec2 | [0.28, 0.64] | vec2 XY | Center Point 2 Group |
| `center2_start` | vec2 | [0.2, 0.7] | vec2 XY | Center Point 2 Group |
| `center2_end` | vec2 | [0.8, 0.3] | vec2 XY | Center Point 2 Group |
| `center2_ease` | float | 30 | 0..100 | Center Point 2 Group |
| `point3_anim` | enum | Center | Center, Manual Pct Done | Center Point 3 Group |
| `center3` | vec2 | [0.74, 0.36] | vec2 XY | Center Point 3 Group |
| `center3_start` | vec2 | [0.8, 0.25] | vec2 XY | Center Point 3 Group |
| `center3_end` | vec2 | [0.25, 0.75] | vec2 XY | Center Point 3 Group |
| `center3_ease` | float | 30 | 0..100 | Center Point 3 Group |
| `r1_radius_peak` | float | 100 | 1..300 | Ripple 1 Group |
| `r1_height` | float | 40 | 0..300 | Ripple 1 Group |
| `r1_perpendicular_height` | float | 15 | 0..300 | Ripple 1 Group |
| `r1_wave_width` | float | 30 | 1..200 | Ripple 1 Group |
| `r1_width_pct_increase` | float | 25 | 0..300 | Ripple 1 Group |
| `r1_speed` | float | 55 | -300..300 | Ripple 1 Group |
| `r1_speed_decel` | float | 35 | 0..100 | Ripple 1 Group |
| `r1_phase` | float | 0 | -360..360 | Ripple 1 Group |
| `r1_inside_radius` | float | 0 | 0..100 | Ripple 1 Group |
| `r1_falloff` | float | 55 | 0..100 | Ripple 1 Group |
| `ripple2_enable` | bool | false | true / false | Ripple 2 Group |
| `ripple2_link_center` | bool | false | true / false | Ripple 2 Group |
| `r2_radius_peak` | float | 80 | 1..300 | Ripple 2 Group |
| `r2_height` | float | 28 | 0..300 | Ripple 2 Group |
| `r2_perpendicular_height` | float | 12 | 0..300 | Ripple 2 Group |
| `r2_wave_width` | float | 24 | 1..200 | Ripple 2 Group |
| `r2_width_pct_increase` | float | 15 | 0..300 | Ripple 2 Group |
| `r2_speed` | float | 70 | -300..300 | Ripple 2 Group |
| `r2_speed_decel` | float | 25 | 0..100 | Ripple 2 Group |
| `r2_phase` | float | 60 | -360..360 | Ripple 2 Group |
| `r2_inside_radius` | float | 10 | 0..100 | Ripple 2 Group |
| `r2_falloff` | float | 50 | 0..100 | Ripple 2 Group |
| `ripple3_enable` | bool | false | true / false | Ripple 3 Group |
| `ripple3_link_center` | bool | false | true / false | Ripple 3 Group |
| `r3_radius_peak` | float | 65 | 1..300 | Ripple 3 Group |
| `r3_height` | float | 22 | 0..300 | Ripple 3 Group |
| `r3_perpendicular_height` | float | 8 | 0..300 | Ripple 3 Group |
| `r3_wave_width` | float | 19 | 1..200 | Ripple 3 Group |
| `r3_width_pct_increase` | float | 10 | 0..300 | Ripple 3 Group |
| `r3_speed` | float | 85 | -300..300 | Ripple 3 Group |
| `r3_speed_decel` | float | 20 | 0..100 | Ripple 3 Group |
| `r3_phase` | float | 120 | -360..360 | Ripple 3 Group |
| `r3_inside_radius` | float | 15 | 0..100 | Ripple 3 Group |
| `r3_falloff` | float | 45 | 0..100 | Ripple 3 Group |
| `global_radius` | float | 100 | 10..300 | Global Group |
| `global_height` | float | 100 | 10..300 | Global Group |
| `global_perp_height` | float | 100 | 10..300 | Global Group |
| `global_wave_width` | float | 100 | 10..300 | Global Group |
| `global_phase` | float | 0 | -360..360 | Global Group |
| `waveform_shape` | enum | Sine | Sine, Triangle, Square, Sawtooth, Circle, Semi-Circle, Uncircle, Half-Sine, Spectrum Hybrid | Waveform Group |
| `spectrum_hybrid` | float | 0 | 0..140 | Waveform Group |
| `spectrum_blend_strength` | float | 0 | 0..100 | Waveform Group |
| `wave_distortion` | float | 0 | -100..100 | Waveform Group |
| `twirl_perp_height` | enum | Off | Off, On, Super Twirl, Hyper Twirl | Waveform Group |
| `intensity` | enum | Normal | Low, Normal, Super | Waveform Group |
| `stretch` | float | 0 | 0..100 | Waveform Group |
| `stretch_angle` | float | 0 | -180..180 | Waveform Group |
| `light_level` | float | 60 | 0..400 | Light Group |
| `light_color` | color | #fff4d6 | color | Light Group |
| `light_width` | float | 35 | 0..100 | Light Group |
| `light_focus` | float | 55 | 0..100 | Light Group |
| `light_angle` | float | 45 | -360..360 | Light Group |
| `light_elevation` | float | 70 | 0..200 | Light Group |
| `ambient_light` | float | 100 | 0..200 | Light Group |
| `light_blend_mode` | enum | Screen | Add, Screen, Multiply, Overlay, Soft Light, Hard Light | Light Group |
| `glow_enable` | bool | false | true / false | Film Glow Group |
| `glow_intensity` | float | 60 | 0..400 | Film Glow Group |
| `glow_color` | color | #ffffff | color | Film Glow Group |
| `glow_radius` | float | 30 | 0..100 | Film Glow Group |
| `glow_radius_x` | float | 100 | 0..200 | Film Glow Group |
| `glow_radius_y` | float | 100 | 0..200 | Film Glow Group |
| `glow_desaturation` | float | 20 | 0..100 | Film Glow Group |
| `glow_threshold` | float | 70 | 0..100 | Film Glow Group |
| `glow_red` | float | 100 | 0..200 | Film Glow Group |
| `glow_green` | float | 100 | 0..200 | Film Glow Group |
| `glow_blue` | float | 100 | 0..200 | Film Glow Group |
| `pin_width` | float | 20 | 0..100 | Extras Group |
| `apply_ripple_to` | enum | Dissolve | Dissolve, Outgoing, Incoming, Incoming and Outgoing, Off | Extras Group |
| `apply_scale` | float | 100 | 0..300 | Extras Group |
| `color_correct_enable` | bool | true | true / false | Color Correct Group |
| `hue` | float | 0 | -180..180 | Color Correct |
| `saturation` | float | 100 | 0..400 | Color Correct |
| `brightness` | float | 0 | -100..100 | Color Correct |
| `contrast` | float | 100 | 0..400 | Color Correct |
| `gamma` | float | 1 | 0.1..4 | Color Correct |
| `temperature` | float | 0 | -100..100 | Color Correct |
| `cyan_magenta` | float | 0 | -100..100 | Color Correct |
| `red` | float | 100 | 0..400 | Color Correct |
| `green` | float | 100 | 0..400 | Color Correct |
| `blue` | float | 100 | 0..400 | Color Correct |
| `ease_in` | float | 0 | 0..100 | Animation Tuning Group |
| `ease_mid` | float | 35 | 0..100 | Animation Tuning Group |
| `ease_out` | float | 0 | 0..100 | Animation Tuning Group |
| `dissolve_duration` | float | 100 | 0..100 | Animation Tuning Group |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming/reveal clip), role `image`.
- Output `rgba8`, dimensions `same`; nearest sampling only.

## Presets

8 presets:

- **`start`** - 0%: source only.
- **`half_pond`** - 50% default single ripple with crest light.
- **`twin_ripples`** - 50% two ripples: linked second origin with opposite phase offset and extra height.
- **`triple_cascade`** - 50% three independent ripples from different origins using the Triangle shape and soft stretch.
- **`hybrid_spectrum`** - 50% two ripples using the Spectrum Hybrid waveform blended fully with twirl and glow.
- **`outgoing_only`** - 50% distortion applied only to the outgoing source clip with extra wave distortion.
- **`traveling_origin`** - 50% ripple 1 origin travels left to right while ripple 2 travels the opposite diagonal.
- **`full`** - 100%: to image only.

## Fuel and performance

Single pass, no buffers or named passes. Active pixels always take 8 nearest channel taps for Apply Ripple To (source and `to` at one coordinate each; every mode uses the same bounded 8-tap count). Ripple 2/3 math runs only when enabled (branch-guarded, no loops). Film Glow, only when enabled, runs one fixed 9-iteration loop with 8 nearest channel reads per iteration (72 reads) plus its own 2 centre reads; light and waveform math are closed-form. Endpoints skip all work. Deterministic, non-temporal; worst case (3 ripples + glow + light + grade) stays comfortably inside the host budget of 200M base + 1024 fuel per source pixel.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_ripple_dissolve_2' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_ripple_dissolve_2' --out 'D:\fx\ninocut-fx-test\wave18\bcc_ripple_dissolve_2\plugin.wasm' --no-package --json
```

MIT License.
