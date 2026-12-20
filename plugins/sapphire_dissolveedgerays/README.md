# DissolveEdgeRays

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolveedgerays` (clean-room remake of Boris FX Sapphire 2027 **DissolveEdgeRays**, `S_DissolveEdgeRays`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Dissolve Off to Bg** (default): 0 = source, 1 = `to`; **Dissolve On from Bg** reverses. **Auto Trans** uses `frame/(duration*fps-1)`. Exact effective-progress early-outs: `p <= 0` returns source RGBA unchanged and `p >= 1` returns `to` RGBA unchanged (Show = Edges is a preview and bypasses them).
- **Dissolve Speed** (1..10, default 3) accelerates the clip crossfade around the midpoint: `p_d = clamp((p - 0.5) * speed + 0.5, 0, 1)`. Rays still ramp over the full transition with `env = sin(pi * p)`.
- **Rays envelope:** ray centre sits at normalized `Rays Center` at the midpoint and travels along `Rays Center Angle` by `(p - 0.5) * Rays Center Speed` in normalized screen units. Ray length is `Rays Length * min(w,h) * ((1 - Rays Shrink) + Rays Shrink * env)`; brightness factor is `((1 - Rays Fade) + Rays Fade * env)`; per-channel lengths multiply red, green and blue ray reaches independently.
- **Edge source pass:** a luminance gradient magnitude is taken at offset `max(1, Edge Thickness * min(w,h))` around the blended pixel using 4 neighbours (bilinear when Edge Subpixel is on, nearest otherwise). `Rays From Alpha` interpolates the gradient field from RGB luminance to alpha. Edge magnitude is scaled by Edge Brightness and shimmer modulation `max(0, 1 + Shimmer Amp * 2 * (noise2(...) - 0.5))` at `Shimmer Freq` / `Shimmer Seed` / `Shimmer Shift` / `Shimmer Speed * time`. Edge color is the centre blended pixel color (straight unless As Premult).
- **Ray pass:** 8 bounded radial taps march from the pixel toward the ray centre at fractions 0..1 of each channel's ray length; weights follow `Bias Outer Bright` (0 fades outer ends, 0.5 flat, 1 brightest at outer ends). `Reverse Rays` adds an optional 8-tap march on the opposite side scaled by Reverse Rays. Summed edge samples are scaled by `Rays Brightness * 0.35 * brightness-envelope * atmosphere`.
- **Atmosphere:** when Atmosphere Amp > 0, rays are multiplied by `max(0.02, 1 + Atmosphere Amp * 1.8 * (noise - 0.5))`, where noise blends a 4-octave fBm at Atmosphere Freq with a finer noise by Atmosphere Detail and evolves with `time * Atmosphere Speed`.
- **Blur / Res:** `Blur Rays` applies a bounded 3x3 binomial smoothing to the rays only, radius scaled by `2 * min(w,h)/540`, separately weighted by `Blur Rays Rel` X/Y. `Rays Res` does not lower the render resolution in this clean-room implementation; Half/Quarter add 0.35 / 0.7 of mild rays-only smoothing instead.
- **Combine:** `Rays Color` scales ray RGB. `Source Opacity` scales the base image opacity. `Affect Alpha` scales the added alpha from the brightest ray channel. Normal premultiplies straight base RGB plus additive rays and clamps RGB to output alpha; All Opaque outputs alpha 1; As Premult blends stored premultiplied base RGB and clamps to alpha. With `Enable Dark Rays`, dark Rays Color values also subtract a fraction `0.5 * (1 - ray_luma) * (1 - max_color)` from the base.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Progress (Dissolve Percent) - Transition ratio 0..1. Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | "Dissolve Off to Bg" | Dissolve Off to Bg, Dissolve On from Bg | Transition Dir - Dissolve Off to Bg transitions from source to to; Dissolve On from Bg reverses from to to source. |
| auto_trans | bool | false | bool | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1). |
| dissolve_speed | float | 3 | 1..10 | Dissolve Speed - Speed of the clip dissolve. 1 spreads it across the whole effect; higher values finish the clip mix sooner while rays still ramp up and down across the full transition. |
| rays_center | vec2 | [0,0] | bool | Rays Center - Ray origin at the midpoint of the transition, in normalized [-1,1] screen offsets (0,0 = frame centre). |
| rays_center_speed | float | 0.2 | 0..2 | Rays Center Speed - How far the ray centre travels along Rays Center Angle across the transition. |
| rays_center_angle | float | 0 | -360..360 | Rays Center Angle - Direction of the ray-centre travel, in degrees. |
| rays_length | float | 0.75 | 0..2 | Rays Length - Maximum ray length at the midpoint as a fraction of the min frame dimension. |
| length_red | float | 1 | 0..4 | Length Red - Relative length of the red ray component (colour fringing when channels differ). |
| length_green | float | 1 | 0..4 | Length Green - Relative length of the green ray component. |
| length_blue | float | 1 | 0..4 | Length Blue - Relative length of the blue ray component. |
| reverse_rays | float | 0 | 0..2 | Reverse Rays - Adds rays extending inward from edges (sampled on the opposite side of the pixel); 0 disables reverse rays. |
| rays_shrink | float | 0 | 0..1 | Rays Shrink - Fraction by which ray length is reduced at the beginning and end of the transition. |
| rays_brightness | float | 8 | 0..32 | Rays Brightness - Brightness multiplier for the rays at the midpoint. |
| rays_fade | float | 1 | 0..1 | Rays Fade - Fraction by which ray brightness is reduced at the beginning and end of the transition. |
| blur_rays | float | 0 | 0..2 | Blur Rays - Bounded 3x3 smoothing radius applied to the rays only before combining. |
| blur_rays_rel | vec2 | [1,1] | bool | Blur Rays Rel - Relative horizontal and vertical weighting of the rays-only blur. Zero on an axis suppresses blur along that axis. |
| rays_color | color | "#ffffff" | bool | Rays Color - Scales the RGB color of the ray beams. |
| enable_dark_rays | bool | false | bool | Enable Dark Rays - When on, dark Rays Color values subtract from the base via the ray luminance while bright colors continue to add. |
| bias_outer_bright | float | 0 | 0..1 | Bias Outer Bright - Brightness profile along the rays: 0 fades toward outer ends, 0.5 is flat, 1 is brightest at the outer ends. |
| rays_res | enum | "Full" | Full, Half, Quarter | Rays Res - Full: no extra smoothing. Half/Quarter: apply a mild rays-only smoothing approximation instead of rendering rays at lower resolution. |
| show | enum | "Result" | Result, Edges | Show - Result outputs the transition with rays. Edges outputs only the edge image (preview; bypasses the progress early-outs). |
| edge_thickness | float | 0.022 | 0..0.25 | Edge Thickness - Thickness of the edges that generate rays, as a fraction of the min frame dimension (used as the gradient sample offset). |
| edge_brightness | float | 1 | 0..4 | Edge Brightness - Scales the brightness of the edge source image. |
| edge_subpixel | bool | true | bool | Edge Subpixel - On: edge gradient samples use continuous subpixel positions (bilinear). Off: nearest edge samples. |
| shimmer_amp | float | 0.5 | 0..2 | Shimmer Amp - Modulates the edge source image with noise to make the rays shimmer. |
| shimmer_freq | float | 40 | 0.01..200 | Shimmer Freq - Spatial frequency of the shimmer noise. |
| shimmer_seed | float | 0.123 | 0..1000 | Shimmer Seed - Seed for the shimmer noise. |
| shimmer_shift | vec2 | [0,0] | bool | Shimmer Shift - Translation of the shimmer noise in normalized frame units. |
| shimmer_speed | vec2 | [0,0] | bool | Shimmer Speed - Automatic shimmer translation speed in normalized frame units per second. |
| atmosphere_amp | float | 0 | 0..2 | Atmosphere Amp - Amount of dusty-atmosphere modulation of rays; 0 gives smooth rays, higher values add light and shadow breakup. |
| atmosphere_freq | float | 1 | 0.1..20 | Atmosphere Freq - Spatial frequency of the atmospheric cloud noise. |
| atmosphere_detail | float | 0.6 | 0..1 | Atmosphere Detail - Blends smooth low-frequency cloud noise toward finer detail. |
| atmosphere_speed | float | 1 | -10..10 | Atmosphere Speed - Speed at which atmospheric clouds evolve over time; 0 keeps the pattern static. |
| affect_alpha | float | 1 | 0..4 | Affect Alpha - Scales how much opacity the brightest ray channel adds to output alpha. |
| rays_from_alpha | float | 0 | 0..1 | Rays From Alpha - 0 generates edge rays from RGB luminance, 1 from alpha edges; intermediate values interpolate. |
| source_opacity | float | 1 | 0..1 | Source Opacity - Scales the opacity of the dissolved base image before rays are combined. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity - All Opaque ignores input alpha and outputs alpha 1; Normal processes straight RGBA and outputs premultiplied RGBA; As Premult processes stored premultiplied RGBA. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) that ends the transition. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_default | 25% with default edge rays (speed 3, rays length 0.75, brightness 8, shimmer 0.5). |
| half_defaults | 50% midpoint with documented default rays. |
| half_blue_fringe | 50% with per-channel ray lengths (red 0.8, green 1.0, blue 1.4) for chromatic fringes. |
| half_dark_rays | 50% with dark blue-tinted rays enabled. |
| half_atmosphere | 50% dusty atmosphere breakup (amp 0.8, freq 2.5) with reverse rays. |
| half_soft_blur | 50% softer smoothed rays using Blur Rays 0.8 and Rays Res Half. |
| three_quarter_fast | 75% with snappy dissolve speed 6 and widened ray origin offset. |
| reverse_half | 50% with reversed transition direction. |
| edges_preview | Edge-source preview image only. |
| full | 100%: exact to output. |

## Caps, approximations and limits

- Bounded taps: edge pass reads 4 blended neighbours (bilinear when subpixel) plus centre; ray pass performs at most 8 outward + 8 reverse taps (24 or 48 pass-channel reads); final blur reads at most 3x3 ray samples per channel. All loops have fixed constant bounds (8 taps, 4 fBm octaves). No state, no unbounded radius loops.
- The ray pass is a clean-room 8-tap radial accumulation of a gradient edge image, not Sapphire's exact internal edge-ray convolution; short/very long rays show discrete tap stepping, and edge colour is inherited from the centre pixel rather than a full colour gradient.
- Clean-room choices: gradient offset = Edge Thickness * min(w,h), 0.35 ray gain, sin(pi*p) envelope, linear centre travel, edge-source shimmer formula, 2-noise atmosphere, 3x3 binomial ray blur, and Rays Res implemented as extra ray smoothing rather than reduced-resolution rendering.
- Ray Centre uses normalized screen offsets (0,0 centre, +X right, +Y up) and is clamped only by parameter bounds (-360..360 degrees for angle). Rays Center / Rays Res are not rendered as separate UI widgets.
- Show = Edges bypasses the early-outs and outputs the coloured edge source with alpha 1. Opacity All Opaque still reads stored premultiplied RGB for edge generation.
- Not implemented: shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO) and host on-screen widgets.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
