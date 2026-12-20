# DissolveRays

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolverays` (clean-room remake of Boris FX Sapphire 2027 **DissolveRays** transition, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Dissolve Off to Bg** (default): 0 = source, 1 = `to`; **Dissolve On from Bg** reverses. **Auto Trans** computes `frame / (duration * fps - 1)`. Exact effective-progress early-outs: `p <= 0` returns the source RGBA unchanged and `p >= 1` returns `to` RGBA unchanged, skipping rays, blur and glow-like accumulation.
- **Base dissolve (pass `base`):** `p_d = clamp((p - 0.5) * Dissolve Speed + 0.5, 0, 1)`. Normal and All Opaque store straight RGB + alpha; As Premult stores stored premultiplied RGB + alpha. All Opaque uses alpha 1.
- **Ray source (pass `raysrc`):** in **Light Rays** mode, each channel is thresholded by `Threshold + Threshold Add Color[channel]`, weighted by `clamp((c - thr_ch) / max(1 - min(thr, 0.999), 0.05), 0, 1)` or by the alpha threshold when Rays From Alpha is 1, multiplied by the straightened base color, saturation-adjusted around its luma by Use Source Chroma, and multiplied by a deterministic shimmer factor `max(0, 1 + Shimmer Amp * (noise2(nx*Freq + ShiftX + SpeedX*time, ny*Freq + ShiftY + SpeedY*time, Seed) - 0.5) * 1.5)`. In **Dark Rays** mode, a scalar darkness `clamp((thr_eff - mix(luma, alpha, Rays From Alpha)) / thr_eff, 0, 1)` is stored in RGB channels.
- **Ray march (pass `rays`):** ray centre at progress `p` is `(0.5 + Center.x + cos(Angle) * (p - 0.5) * Center Speed) * w`, analogously in Y. From each pixel, 8 fixed taps at `t = (k + 0.5) / 8` march toward the centre (`pixel - dir * Lch * t`) and optionally in reverse (`pixel + dir * Lch * t * Reverse Rays`). `Lch = Rays Length * min(w,h) * ((1 - Rays Shrink) + Rays Shrink * sin(pi*p)) * Length_channel`; each channel uses its own Length Red/Green/Blue. Tap weights follow Bias Outer Bright (0 fades outward, 0.5 flat, 1 brighter outward). Light beams scale by `Rays Brightness * 0.085 * fade * dust * Rays Color` and are summed additively; dark beams scale by `Rays Darkness * 0.085 * fade * dust` into a clamped 0..1 mask stored in alpha (RGB holds Dark Rays Color * mask).
- **Shimmer and atmosphere:** shimmer is one deterministic value-noise lookup per active pixel, shifted at Shimmer Speed * time. Atmosphere Amp > 0 multiplies rays by `max(0.02, 1 + Atmosphere Amp * (cloud - 0.5) * 1.6)`, where cloud mixes 2..4 octave fBm at Atmosphere Freq with finer noise by Atmosphere Detail and evolves with time * Atmosphere Speed.
- **Blur and combine (final shader):** a 5-tap cross (centre 0.4, four neighbours 0.15) smooths the ray pass only when Blur Rays > 0 or Rays Res is Half (0.35 blur units) / Quarter (0.7 blur units), with radius scaled by Blur Rays Rel X/Y. **Light Rays:** additive beams are added to the base; the brightest beam channel scaled by Affect Alpha adds opacity; Normal premultiplies straight base RGB by output alpha, All Opaque outputs alpha 1, As Premult keeps premultiplied RGB clamped to alpha. **Dark Rays:** the blurred mask replaces the base with Dark Rays Color (default black, so beams darken toward black; non-black values tint the dark rays); alpha follows the scaled base alpha. Source Opacity scales the base before combination.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition | Progress (Dissolve Percent) - Transition ratio 0..1. Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| mode | enum | Light Rays | Light Rays, Dark Rays | Rays | Mode - Light Rays generates bright beams from bright areas of the dissolved source; Dark Rays generates beams of darkness from dark areas. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Transition | Transition Dir - Dissolve Off to Bg transitions from source to to; Dissolve On from Bg reverses from to to source. |
| auto_trans | bool | false | bool | Transition | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1). |
| dissolve_speed | float | 3 | 1..10 | Transition | Dissolve Speed - Speed of the clip dissolve. 1 spreads the mix across the whole transition; higher values finish the clip crossfade sooner while rays still ramp up and down over the full transition. |
| rays_center | vec2 | [0, 0] | vec2 | Rays | Rays Center - Location from which rays beam at the midpoint of the transition, in normalized frame offsets (0,0 = centre; +X right, +Y down). |
| rays_center_speed | float | 0.2 | 0..2 | Rays | Rays Center Speed - How far the ray origin travels along Rays Center Angle across the transition (normalized frame units). |
| rays_center_angle | float | 0 | -360..360 | Rays | Rays Center Angle - Angle in degrees of the ray-centre travel path. |
| rays_length | float | 0.75 | 0..2 | Rays | Rays Length - Maximum ray length at the midpoint as a fraction of the minimum frame dimension. |
| length_red | float | 1 | 0..4 | Rays | Length Red - Relative ray length for the red channel; unequal channel lengths create color fringing. |
| length_green | float | 1 | 0..4 | Rays | Length Green - Relative ray length for the green channel. |
| length_blue | float | 1 | 0..4 | Rays | Length Blue - Relative ray length for the blue channel. |
| reverse_rays | float | 0 | 0..2 | Rays | Reverse Rays - Extends rays inward as well as outward by sampling the opposite side scaled by this value; 0 disables reverse rays. |
| rays_shrink | float | 0 | 0..1 | Rays | Rays Shrink - Fraction by which ray length is reduced at the beginning and end of the transition. |
| rays_brightness | float | 8 | 0..32 | Rays | Rays Brightness - Maximum brightness of Light Rays at the midpoint of the transition. |
| rays_darkness | float | 8 | 0..32 | Dark Rays | Rays Darkness - Scales the intensity of dark ray beams in Dark Rays mode. |
| rays_fade | float | 1 | 0..1 | Rays | Rays Fade - Fraction by which ray brightness/darkness is reduced at the beginning and end of the transition. |
| rays_color | color | #ffffff | color | Rays | Rays Color - Scales the RGB color of light ray beams. |
| dark_rays_color | color | #000000 | color | Dark Rays | Dark Rays Color - Target color of dark ray beams; black (default) darkens beams toward black, other colors tint the dark rays. |
| bias_outer_bright | float | 0 | 0..1 | Rays | Bias Outer Bright - Brightness profile along rays: 0 fades toward outer ends, 0.5 is flat, 1 is brightest toward outer ends. |
| threshold | float | 0.5 | 0..2 | Rays Source | Threshold - Ray source threshold. Light Rays emit where image values exceed it; Dark Rays emit from areas darker than it. |
| threshold_add_color | color | #000000 | color | Rays Source | Threshold Add Color - Raises the threshold on the selected color to reduce rays generated from areas containing that color. |
| shimmer_amp | float | 0.5 | 0..4 | Rays Source | Shimmer Amp - Modulates the ray source with noise texture for shimmering beams. 0 disables shimmer. |
| shimmer_freq | float | 40 | 0.01..256 | Rays Source | Shimmer Freq - Spatial frequency of the shimmer noise; higher values give finer grain. |
| shimmer_seed | float | 0.123 | 0..1000 | Rays Source | Shimmer Seed - Seed for the deterministic shimmer noise. |
| shimmer_shift | vec2 | [0, 0] | vec2 | Rays Source | Shimmer Shift - Translation of the shimmer noise in normalized frame units. |
| shimmer_speed | vec2 | [0, 0] | vec2 | Rays Source | Shimmer Speed - Automatic shimmer translation speed in normalized frame units per second. |
| rays_from_alpha | float | 0 | 0..1 | Rays Source | Rays From Alpha - 0 generates rays from RGB, 1 from the source alpha channel; intermediate values interpolate. |
| use_source_chroma | float | 1 | 0..4 | Rays Source | Use Source Chroma - Scales color saturation of the ray source around its luminance. 0 gives monochrome beams; 1 preserves source chroma. |
| atmosphere_amp | float | 0 | 0..4 | Atmosphere | Atmosphere Amp - Amount of dusty-atmosphere modulation applied to rays. 0 gives smooth rays; higher values add light and shadow breakup. |
| atmosphere_freq | float | 1 | 0.1..20 | Atmosphere | Atmosphere Freq - Spatial frequency of the atmospheric cloud noise. |
| atmosphere_detail | float | 0.6 | 0..1 | Atmosphere | Atmosphere Detail - Blends smooth low-frequency cloud fBm toward finer noise detail. |
| atmosphere_speed | float | 1 | -10..10 | Atmosphere | Atmosphere Speed - Speed at which atmospheric clouds evolve over time. 0 keeps the pattern static. |
| blur_rays | float | 0 | 0..4 | Blur | Blur Rays - Bounded 5-tap cross blur applied to the rays only before combining. 0 disables blur. |
| blur_rays_rel | vec2 | [1, 1] | vec2 | Blur | Blur Rays Rel - Relative horizontal and vertical blur widths for rays-only blur. Set X to 0 for vertical-only blur or Y to 0 for horizontal-only blur. |
| rays_res | enum | Full | Full, Half, Quarter | Blur | Rays Res - Full: no extra smoothing. Half / Quarter: add mild rays-only smoothing (0.35 / 0.7 blur units) instead of rendering rays at lower resolution. |
| affect_alpha | float | 1 | 0..4 | Output | Affect Alpha - Scales how much opacity the brightest light ray adds to output alpha. Dark rays do not add opacity. |
| source_opacity | float | 1 | 0..1 | Output | Source Opacity - Scales the opacity/brightness of the dissolved base image before rays are combined. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Output | Opacity - All Opaque ignores input alpha and outputs alpha 1; Normal processes straight RGBA and outputs premultiplied RGBA; As Premult blends stored premultiplied RGB and clamps RGB to alpha. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) that ends the transition. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_default | 25% with default light rays (speed 3, length 0.75, brightness 8, shimmer 0.5). |
| half_defaults | 50% midpoint with documented default light rays. |
| half_blue_fringe | 50% with per-channel ray lengths (red 0.8, green 1.0, blue 1.4) for chromatic fringes and center moved off-axis. |
| half_dark_rays | 50% with Dark Rays mode, threshold 0.6 and 12x darkness. |
| half_dark_tinted | 50% Dark Rays mode with deep blue tinted dark beams and reverse rays. |
| half_reverse_long | 50% outward and inward rays (Reverse Rays 1, Rays Length 0.45, Rays Shrink 0.3). |
| half_dusty | 50% dusty atmosphere breakup (Atmosphere Amp 1.2, Freq 2.5, Detail 0.65) with reverse rays. |
| half_soft_blur | 50% softened rays using Blur Rays 1.0 and Rays Res Half, with a cyan beam color. |
| three_quarter_fast | 75% with snappier clip mix (Dissolve Speed 6) and an off-axis origin path (Center Speed 0.5, Angle 25). |
| reverse_half | 50% with reversed transition direction. |
| full | 100%: exact to output. |

## Caps, approximations and limits

- **Bounded taps / fuel:** 4 passes (base, raysrc, rays, final shader), no state. Per active pixel: `base` 8 input samples; `raysrc` 1 shimmer noise2; `rays` 8 fixed taps x 3 channels x 2 directions = 48 nearest `raysrc` pass reads (or 16 taps with 3 channel reads each for Dark Rays), plus optional 2-4 octave fBm and 1 noise2 when Atmosphere Amp > 0; final up to 5 `rays` samples x 4 channels when blur is active. All loops are constant-bound (8 taps, 2-4 fBm octaves); exact 0/1 early-outs skip combine/blur in the final shader, while the three earlier passes still execute for uniform layout.
- **Clean-room approximations:** Sapphire's exact ray kernel and internal edge/ray-source transforms are undocumented. This remake accumulates a thresholded/shimmering blended-image source along 8 radial taps toward the ray centre, applies bias weights, multiplies by a 0.085 gain, and uses `sin(pi*p)` for ray length/brightness envelopes. Rays are sampled at nearest-neighbour pass pixels, so very long rays show discrete 8-tap stepping; increasing Blur Rays or using Rays Res softens this.
- **Rays Res / Blur Rays:** Rays Res Half/Quarter does not lower the internal ray resolution; it adds 0.35 / 0.7 extra blur units to the bounded 5-tap rays-only cross blur. Blur Rays Rel X/Y scales the cross offsets; zero on an axis repeats the centre tap (axis-only smoothing). Out-of-frame blur taps contribute zero without renormalisation.
- **Dark Rays model:** dark beams use a darkness mask and replace base toward Dark Rays Color; they do not subtract arbitrary color values and do not add opacity. Threshold Add Color is averaged across RGB for Dark Rays (channel-wise threshold shifts apply in Light Rays mode). Use Source Chroma applies to Light Rays source color only.
- **Omitted controls:** host on-screen widgets (Show Rays Length, Show Rays Center Angle) and shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO) are not implemented. Nearest-neighbour sampling only; no separate rays colour control beyond Rays Color and Dark Rays Color.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
