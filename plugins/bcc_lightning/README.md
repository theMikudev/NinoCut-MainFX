# BCC Lightning

NinoCut MainFX effect `com.themikudev.mainfx.bcc_lightning` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC Lightning** (BCC Lights), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC Lightning is documented as part of BCC Lights: it generates photorealistic lightning bolts and plasma streams that automatically flash or move across the image to which the filter is applied. Documented control groups cover Motion Control (Oscillation, Speed, Strike On, Duration), Fork Control (Max Level, Max Length, Max Width, Max Density, Max Angle, Wiggliness, Wiggly Amount), Glow Control (Inner/Outer Width, Color, Opacity), Obstacle Control (Obstacle Type None/Alpha/Luma, Obstacle Amount, Luma Threshold, Obstacle Layer, Mix with Original) and Apply (Source Alpha, Apply Mode, Apply Mix). This clean-room effect is fully procedural, has **no required input**, and therefore also works standalone on any source frame.

### Clean-room model

1. **Input / output**: source is premultiplied RGBA; output is premultiplied RGBA8 at source dimensions. The optional `obstacle` input is only sampled when Obstacle Type is Alpha or Luma. The bolt is generated in a setup pass into segment buffers (max 62 segments: 4 bolts x 8 segments, 6 forks x 3, 6 twigs x 2), then shaded in the final pass.
2. **Main bolts (`bolts`, `start`, `end`, `seed`)**: 1..4 polylines of 8 segments from Start to End in normalized 0..1 frame coordinates. Bolt 0 uses Start/End exactly; further bolts fan out with seeded endpoint offsets. Each interior vertex gets parabolic arc swing `0.36*min(w,h)*oscillation/100*sin(time*speed*2.1 + seed*0.37 + bolt*1.7)`, plus two octaves of pinned sinusoidal noise scaled by `wiggliness`, `wiggly_amount` and frame minimum dimension. Endpoints stay pinned.
3. **Strike On / Duration**: when disabled, bolts are fully drawn and move continuously with time. When enabled, frame progress u = clamp(frame/duration, 0..1): only segments whose position along the main bolt is <= clamp(u/0.62, 0..1) are generated (forks/twigs only if their anchor is before the front), and a glow envelope fades in over u 0..0.12 and out over 0.62..1.0.
4. **Secondary forks**: up to round(`max_level`) capped at 6 forks anchored at seeded positions 0.20..0.78 along the bolts. Fork direction is main direction +/- `max_angle` scaled by seed, length is `max_length` percent of parent length, width factor comes from `max_width`, and three segments bend with noise controlled by Wiggliness/Wiggly Amount.
5. **Tertiary twigs**: round(`max_density`/100*6) twigs capped at 6, each with 2 segments of up to `max_length`*0.10..0.22 of the parent bolt and a thin width factor.
6. **Glow**: each pixel finds the nearest generated segment, with distance normalized by the segment's width factor (main = 1, forks/twigs smaller). Core coverage = `1 - smoothstep(0.30*inner_width, 0.80*inner_width, d)`; inner glow = `exp(-d / max(0.45*inner_width, 0.4))`; outer glow = `exp(-d / max(0.5*outer_width, 0.5))`. Inner strength = clamp(1.15*core + 0.60*innerGlow, 0..1) * inner_opacity * envelope * obstacleAttenuation; outer strength = outerGlow * outer_opacity * envelope * obstacleAttenuation. Layer RGB = inner_color*innerStrength + outer_color*outerStrength; layer alpha = max(innerStrength, outerStrength).
7. **Obstacle**: None ignores obstacles. Alpha uses the optional obstacle input's alpha (or source alpha when absent). Luma uses un-premultiplied obstacle luma (or source luma when absent). Values are passed through smoothstep(threshold-0.12, threshold+0.12, value), threshold = `luma_threshold`/100; attenuation = 1 - obstacle_amount/100 * mask, scaling both glow strengths.
8. **Apply and Mix**: with `source_alpha` on, the lightning layer is multiplied by source alpha, output alpha stays source alpha. With it off, source alpha is ignored for compositing and output alpha = max(source alpha, layerAlpha*(1-mix_with_original)). Apply modes: Normal (mix base with layer by alpha), Add (base + layer*alpha), Screen (base + layer*alpha - base*layer*alpha), Overlay (mix base toward overlay(base, layer) by alpha), Lighten (max(base, layer*alpha)). `apply_mix` blends selected mode with Normal (0 = Normal, 100 = selected). `mix_with_original` blends final straight RGB with source (0 = full effect, 100 = source). Output is re-premultiplied by output alpha.

### Clean-room approximations and omitted controls

- Public research notes list the controls and option names but not internal formulas, numeric defaults (except where stated), segment counts, noise functions or the exact obstacle deflection algorithm. Start/End points, Bolts, Seed, all defaults, noise turbulence, fork/twig caps, segment limits, glow exponentials, obstacle attenuation and apply formulas are clean-room MainFX parameterizations.
- The documented Obstacle Layer selector is modeled as an optional `obstacle` image input with fallback to the source clip; obstacle avoidance is approximate attenuation rather than path re-routing around obstacles.
- Glow inner/outer widths are in pixels; fork/twig segments use a smaller width factor for thinner, dimmer branches.
- Gap/timing: `strike_on` defaults to false so stills and frame 0 show the full animated bolt; enable it (or use `timed_strike`) for frame-driven growth/fade.
- Shared Continuum host features (Mocha, PixelChooser, Compare Mode, GPU Rendering, Beat Reactor) are not exposed.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `bolts` | int | 2 | 1..4 bolts | Number of primary lightning bolts generated across the frame; additional bolts fan out from the same Start/End region. |
| `seed` | float | 0.123 | 0..10000 seed | Deterministic random seed for bolt jaggedness, forks, twigs and colors; identical seeds give repeatable bolts. |
| `start` | vec2 | [0.12, 0.25] | - | Normalized (0..1) frame coordinates where the primary bolts start. |
| `end` | vec2 | [0.88, 0.75] | - | Normalized (0..1) frame coordinates where the primary bolts end. |
| `oscillation` | float | 35 | 0..100 percent | Sets the maximum width of the arc that the middle of each bolt can swing through; 0 pins the centerline straight between Start and End. |
| `speed` | float | 2 | 0..20 x | Sets the velocity of the bolt as it swings through the invisible arc and how fast turbulence evolves; higher values move faster. |
| `strike_on` | bool | false | true / false | When enabled, each bolt grows from Start to End during the first 62% of Duration, then fades off for the remainder; driven by frame/duration. |
| `duration` | float | 24 | 1..1000 frames | Total time of the strike effect in frames, including strike-on and fade-off; used when Strike On is enabled. |
| `max_level` | int | 4 | 0..6 forks | Maximum number of secondary forks along the primary bolts (rendered cap 6; each fork has 3 segments). |
| `max_length` | float | 35 | 0..100 percent | Maximum length of secondary forks and tertiary twigs as percent of the parent bolt length. |
| `max_width` | float | 60 | 0..100 percent | Maximum relative width/brightness of secondary forks and tertiary twigs compared with the main bolt. |
| `max_density` | float | 50 | 0..100 percent | Amount of tertiary twigs generated off the bolt structure; 100 gives up to six twigs. |
| `max_angle` | float | 45 | 0..180 degrees | Maximum angle any secondary fork or tertiary twig can take away from the parent direction. |
| `wiggliness` | float | 50 | 0..100 percent | Amount of turbulence in the main bolt and forks; higher values give a more kinked bolt. |
| `wiggly_amount` | float | 50 | 0..100 percent | Used with Wiggliness to control extra turbulence in forks and tertiary twigs; higher values make branches more kinked. |
| `inner_width` | float | 4 | 0.05..200 px | Width of the bright inner core glow in pixels. |
| `inner_color` | color | "#eef4ff" | - | Color of the bright inner core glow. |
| `inner_opacity` | float | 100 | 0..100 percent | Opacity of the inner core glow in percent. |
| `outer_width` | float | 18 | 0.05..400 px | Width of the soft outer halo glow in pixels. |
| `outer_color` | color | "#4f7cff" | - | Color of the soft outer halo glow. |
| `outer_opacity` | float | 70 | 0..100 percent | Opacity of the outer halo glow in percent. |
| `obstacle_type` | enum | "None" | None / Alpha / Luma | How lightning interacts with the obstacle channel: None ignores it, Alpha uses alpha, Luma uses the luminance thresholded around Luma Threshold. |
| `obstacle_amount` | float | 100 | 0..100 percent | Amount of obstacle-channel information used to attenuate the lightning glow; 0 disables obstacle attenuation. |
| `luma_threshold` | float | 50 | 0..100 percent | 50/50 threshold point of the obstacle channel used to suppress lightning (smoothstep transition +/-12%). |
| `mix_with_original` | float | 0 | 0..100 percent | Blends the lightning result with the original clip: 0 = full effect, 100 = original source. |
| `source_alpha` | bool | false | true / false | When enabled, lightning is masked by the original clip alpha and output alpha; when disabled, source alpha is ignored for compositing and lightning can extend output alpha. |
| `apply_mode` | enum | "Add" | Normal / Add / Screen / Overlay / Lighten | How the lightning layer is composited over the source: Normal, Add, Screen, Overlay or Lighten. |
| `apply_mix` | float | 100 | 0..100 percent | Blends the selected Apply Mode back toward Normal: 100 uses the chosen apply mode fully, 0 uses Normal only. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `obstacle` | image | no | Optional obstacle layer sampled for Obstacle Type Alpha/Luma; fallback is the source clip. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `classic_storm` | Two additive bolts with moderate oscillation, four forks, tertiary twigs and a blue halo. | bolts=2, start=[0.12,0.25], end=[0.88,0.75], oscillation=35, speed=2, seed=0.123, max_level=4, max_density=50, inner_width=4, outer_width=18, apply_mode=Add |
| `single_bolt` | One steep diagonal bolt with few forks and a narrow halo. | bolts=1, start=[0.15,0.12], end=[0.85,0.88], oscillation=20, speed=1.5, seed=7, max_level=2, max_length=25, max_width=45, max_density=20, inner_width=3, outer_width=12, apply_mode=Add |
| `forked_thunder` | Dense, heavily kinked forks and twigs with a thick core and broad outer glow. | bolts=2, oscillation=45, speed=2.5, seed=42, max_level=6, max_length=55, max_width=75, max_density=100, max_angle=65, wiggliness=70, wiggly_amount=75, inner_width=5, outer_width=26, inner_opacity=100, outer_opacity=85, apply_mode=Add |
| `plasma_stream` | Three rapidly oscillating violet-haloed bolts composited with Screen. | bolts=3, oscillation=80, speed=5, seed=19, max_level=2, max_length=30, max_density=30, wiggliness=30, wiggly_amount=90, inner_color=#ffffff, outer_color=#b75cff, inner_width=6, outer_width=34, inner_opacity=100, outer_opacity=85, apply_mode=Screen |
| `timed_strike` | Single bolt that grows from Start to End over 30 frames and fades off; animate across a sequence. | bolts=1, strike_on=true, duration=30, oscillation=30, speed=3, seed=3, max_level=5, max_length=45, max_angle=55, inner_width=4, outer_width=22, outer_opacity=80, apply_mode=Add |
| `obstacle_luma` | Two cyan-haloed Screen bolts attenuated around bright luma obstacles. | bolts=2, seed=0.5, oscillation=35, speed=2, max_level=4, max_density=60, inner_width=4, outer_width=22, outer_color=#62d0ff, outer_opacity=80, obstacle_type=Luma, obstacle_amount=85, luma_threshold=55, apply_mode=Screen |
| `soft_overlay` | Restrained Overlay blend at 80% Apply Mix with lower opacity and 15% original mixed back. | bolts=2, seed=5.1, oscillation=40, max_level=4, inner_width=3, inner_opacity=80, outer_width=16, outer_opacity=50, apply_mode=Overlay, apply_mix=80, mix_with_original=15 |

## Fuel budget and verification

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Two passes total (`bl_build` + final `shader`, under the 8-pass limit). `bl_build` only writes segment buffers on pixel (0,0); the final pass loops once over the generated segments (default 34, hard cap 62) doing nearest-segment distance per pixel and one optional obstacle fetch. No external textures, loops over neighborhoods, or recursion. Build validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is left to the suite harness.

License MIT.
