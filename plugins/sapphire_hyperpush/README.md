# HyperPush

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_hyperpush` (clean-room remake of Boris FX Sapphire 2027 **HyperPush**, `S_HyperPush`, category Other Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

Sapphire describes HyperPush as a hyper transition that **moves the foreground closer along z before it dissolves into the background**, with extra color and shake effects for style.

- **Progress** runs **0..1** (Sapphire's documented *Dissolve Percent* range). **Dissolve Off to Bg** (default) shows raw source at 0 and raw `to` at 1; **Dissolve On from Bg** reverses the timeline. **Auto Trans** uses `frame/(duration_frames-1)`.
- **Exact effective progress 0 or 1 early-outs**: the base pass and final shader return raw source or raw `to`, and all glow passes output zero. No warp, glow, blur or brightness is applied at the endpoints.
- At intermediate progress `q`:
  - Eased progress `e = clamp(Hermite(q, slow_in, slow_out), 0, 1)`; endpoint slopes are `1 - slow_in` and `1 - slow_out`. With the documented defaults (1, 1) this is smoothstep.
  - Dissolve ratio `d = clamp((e - 0.5)*Dissolve Speed + 0.5, 0, 1)`. Default speed 5 completes the cross-fade between e = 0.4 and 0.6 while the z/rotation warps continue across the full transition; speed 1 dissolves over the whole transition.
  - `env = sin(pi*e)` envelopes glows, chroma warp and camera shake.
- **Foreground (From/source) transform**: `z_f = mix(1, Z Dist From, e)` (default **0.001**), sampling rotation `Rotate From * e` about **Center XY From** (frame centre plus X fraction of width, Y fraction of height).
- **Background (To) transform**: `z_t = mix(Z Dist To, 1, e)` (default **5**), sampling rotation `Rotate To * (1 - e)` about **Center XY To**, so the incoming clip unwinds to upright and normal scale at e = 1. (Clean-room choice: Sapphire's docs say the angle ramps to Rotate To; here the outgoing clip ramps up to Rotate From and the incoming clip unwinds from Rotate To so it settles to the raw `to` image at progress 1.)
- **Radial mapping**: for a clip, let centre-relative output vector `(dx,dy)`, rotated sampling vector `(rx,ry) = (dx*cos(a)+dy*sin(a), -dx*sin(a)+dy*cos(a))` and `rn2 = min((rx^2+ry^2)/(0.5*min(W,H))^2, 4)`. The fish-eye radial factor for channel `k` is `q_k = max(1 - 0.25 * Distortion Amount * (1 + 2*Distort RGB Amount*k) * rn2, 0.2)` with `k = +1` for R, `0` for G and `-1` for B. Sampling coordinate for channel `k` = `centre + rotated * z * q_k`. With Distortion Amount -1 the base factor is `1 + 0.25*rn2` (centre magnified relative to edges, a barrel/fish-eye look). The Green channel carries alpha.
- **Warp Chroma** (on, Warp Amount 0.6, Steps 10): with `Warp Amount * env > 0`, each channel's sample coordinate is additionally scaled about the clip centre by `1 + 0.06 * Warp Amount * env * sin(phase + offset)`, with `phase = radius * Steps * 0.7 + 3*e + (0 for From, 1.047 for To)` and channel offsets 0, 2.094, 4.189 rad for R, G, B. Steps are clamped 3..12. Set Warp Amount 0 or Warp Chroma off to disable the spectral fringe.
- **Wrap From/To X/Y**: **No** zeroes a channel when its sample coordinate falls outside `[0, size-1]`; **Tile** repeats; **Reflect** mirrors (default). The `to` clip wraps in its own dimensions.
- **Motion Blur** (on): each clip is sampled at 3 taps along the line between its main transform and a blur-reference transform (weights 0.6 main, 0.25 midpoint, 0.15 reference) using nearest lookups. From blur reference uses `z = mix(1, Blur From Z Dist, e)` (default 0.7), rotation `Blur From Rotate * e`; To blur reference uses `z = mix(Blur To Z Dist, 1, e)` (default 0.9), rotation `Blur To Rotate * (1 - e)`. Motion Blur off uses one tap per clip.
- **Camera Shake** (off): adds `sin/cos` sample-coordinate offsets to both clips: amplitude `Amplitude * 0.01 * min(W,H) * env` pixels, phase `2*pi*Frequency*e + frame*0.17`, with a 1.13 frequency ratio and phase offset between X and Y.
- **Glow Brights** (on, Brightness 3, Threshold 0.2): a bounded 5-tap separable Gaussian-like bloom (weights 0.1, 0.2, 0.4, 0.2, 0.1 at offsets -r, -0.5r, 0, +0.5r, +r) applied horizontally in `hp_bright_h` and vertically in `hp_bright_v`. Tap radius `r_x = 0.25 * Glow Width * min(W,H) * Width X`, `r_y` with Width Y. Each tap is unpremultiplied, thresholded in straight Rec.709 luma with weight `clamp((luma - thr)/max(1 - min(thr,0.99), 0.05), 0, 2)`, weighted by tap RGB, and the horizontal pass applies `Glow Brightness * env`. Width 0 still blooms via the centre tap.
- **Glow Darks** (off, Darkness 0.5, Threshold 0.5): identical 5-tap separable structure using `Dark Width`, `Dark Width X/Y`; dark weight `clamp((thr - luma)/max(min(thr,0.99), 0.05), 0, 2)`, gain `Darkness * env`; subtracted from the base.
- **Output**: `net = bright bloom - dark glow`; `a = clamp(baseA + clamp(max(net RGB), 0, 1) * (1 - baseA), 0, 1)`; `RGB = clamp((baseRGB + net) * Brightness, 0, a)` (premultiplied). Brightness is clamped 0..8.

## Parameters

| Name | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition | Transition progress 0..1 (Sapphire documents Dissolve Percent 0..1). Dissolve Off to Bg: 0 = raw source, 1 = raw to. Ignored when Auto Trans is on. Exact effective progress 0/1 early-outs return raw source/to. |
| transition_dir | enum | "Dissolve Off to Bg" | "Dissolve Off to Bg", "Dissolve On from Bg" | Transition | Dissolve Off to Bg transitions from source (foreground) to to (background); Dissolve On from Bg reverses the timeline. |
| auto_trans | bool | false | bool | Transition | Off: drive the transition with Progress. On: ramp automatically using frame/(duration_frames-1). |
| slow_in | float | 1 | 0..1 | Timing | Gradually slows the start of both the warp ramp and dissolve via a cubic Hermite curve with endpoint slope 1 - slow_in. Default 1 (zero slope, smoothstep); 0 is linear. |
| slow_out | float | 1 | 0..1 | Timing | Gradually slows the end via a cubic Hermite curve with endpoint slope 1 - slow_out. Default 1 (smoothstep); 0 is linear. |
| dissolve_speed | float | 5 | 1..10 | Timing | Compresses the foreground/background cross-fade around mid-transition: ratio = clamp((eased_progress - 0.5)*speed + 0.5, 0, 1). Speed 1 dissolves over the whole transition; default 5 completes the cross-fade between eased progress 0.4 and 0.6 while z/rotation warps continue. Docs default 5; clean-room cap 10. |
| z_dist_from | float | 0.001 | 0.001..64 | From Transform | Foreground z distance reached at the end of the warp ramp: z = mix(1, Z Dist From, eased_progress). Default 0.001 moves the foreground toward the camera and enlarges it (HyperPush). Values > 1 move farther away/shrink. Docs default 0.001, range 0.001 or greater; cap 64. |
| center_xy_from | vec2 | [0,0] | x, y (clamped in shader) | From Transform | Centre of the foreground fish-eye/zoom/rotation mapping as an offset from frame centre in fractions of width (X) and height (Y); [0,0] is centre. Components clamped -8..8 in the shader. |
| rotate_from | float | 0 | -1440..1440 | From Transform | Foreground rotation about Center XY From. The sampling angle ramps from 0 to Rotate From as eased progress goes 0 -> 1 (picture rotates opposite to the sampling rotation). Docs default 0, range any; cap +/-1440. |
| wrap_from_x | enum | "Reflect" | "No", "Tile", "Reflect" | From Transform | Horizontal out-of-bounds access for the foreground: No = transparent/zero beyond the border, Tile = repeat, Reflect = mirrored repeat (default). |
| wrap_from_y | enum | "Reflect" | "No", "Tile", "Reflect" | From Transform | Vertical out-of-bounds access for the foreground: No = transparent/zero, Tile = repeat, Reflect = mirrored repeat (default). |
| z_dist_to | float | 5 | 0.001..64 | To Transform | Background z distance at the start of the transition: z = mix(Z Dist To, 1, eased_progress), so the incoming to clip approaches from far/small to normal. Default 5 (HyperPush); cap range 0.001..64. |
| center_xy_to | vec2 | [0,0] | x, y (clamped in shader) | To Transform | Centre of the background fish-eye/zoom/rotation mapping as an offset from frame centre in fractions of width (X) and height (Y); [0,0] is centre. Components clamped -8..8 in the shader. |
| rotate_to | float | 0 | -1440..1440 | To Transform | Background rotation about Center XY To. Clean-room ramp: the sampling angle unwinds from Rotate To at eased progress 0 to 0 at eased progress 1, so the incoming clip settles upright. Docs default 0; cap +/-1440. |
| wrap_to_x | enum | "Reflect" | "No", "Tile", "Reflect" | To Transform | Horizontal out-of-bounds access for the background to clip: No = transparent/zero, Tile = repeat, Reflect = mirrored repeat (default). |
| wrap_to_y | enum | "Reflect" | "No", "Tile", "Reflect" | To Transform | Vertical out-of-bounds access for the background to clip: No = transparent/zero, Tile = repeat, Reflect = mirrored repeat (default). |
| motion_blur | bool | true | bool | Motion Blur | On: blend 3 nearest taps per clip along the path between the main transform and the blur reference transform (weights 0.6 current, 0.25 midpoint, 0.15 blur reference). Off: one tap per clip. |
| blur_from_z_dist | float | 0.7 | 0.001..64 | Motion Blur | Z distance of the foreground blur-reference transform: mix(1, Blur From Z Dist, eased_progress). Used only when Motion Blur is on. Docs default 0.7, range 0.001 or greater; cap 64. |
| blur_from_rotate | float | 0 | -1440..1440 | Motion Blur | Sampling rotation of the foreground blur-reference transform: Blur From Rotate * eased_progress. Docs default 0, range any; cap +/-1440. |
| blur_to_z_dist | float | 0.9 | 0.001..64 | Motion Blur | Z distance of the background blur-reference transform: mix(Blur To Z Dist, 1, eased_progress). Used only when Motion Blur is on. Docs default 0.9, range 0.001 or greater; cap 64. |
| blur_to_rotate | float | 0 | -1440..1440 | Motion Blur | Sampling rotation of the background blur-reference transform: Blur To Rotate * (1 - eased_progress). Docs default 0, range any; cap +/-1440. |
| camera_shake | bool | false | bool | Camera Shake | On: adds both clips with a deterministic sinusoidal sample-coordinate shake enveloped by sin(pi*eased_progress). Docs default off. |
| amplitude | float | 2 | 0..64 | Camera Shake | Shake amplitude in percent of the minimum frame dimension: coordinate offset = Amplitude * 0.01 * min(W,H) * sin(pi*eased_progress). Active only when Camera Shake is on. Docs default 2, range 0 or greater; cap 64. |
| frequency | float | 2 | 0..64 | Camera Shake | Shake oscillation frequency across the transition (2*pi*Frequency*eased_progress), with a small per-frame phase offset. Higher = faster shaking. Docs default 2, range 0 or greater; cap 64. |
| glow_brights | bool | true | bool | Glow Brights | On: enables a bounded 5-tap separable highlight bloom over the warped dissolve result. Docs default on. |
| glow_brightness | float | 3 | 0..32 | Glow Brights | Maximum brightness multiplier of the bright glow, further enveloped by sin(pi*eased_progress). Docs default 3, range 0 or greater; clean-room cap 32. |
| glow_threshold | float | 0.2 | 0..2 | Glow Brights | Straight Rec.709 luminance above which pixels contribute to the bright glow; contribution weight = clamp((luma - threshold)/max(1-min(threshold,0.99),0.05), 0, 2). Docs default 0.2, range 0 or greater; cap 2. |
| glow_width | float | 0 | 0..4 | Glow Brights | Glow tap spread: horizontal/vertical tap radius = 0.25 * Glow Width * min(W,H) * Width X/Y (taps at -r, -0.5r, 0, +0.5r, +r). A zero width still blooms bright areas via the centre tap. Docs default 0; cap 4. |
| width_x | float | 1 | 0..4 | Glow Brights | Scales the horizontal bright-glow tap radius. Set 0 for vertical-only blur. Docs default 1, range 0 or greater; cap 4. |
| width_y | float | 1 | 0..4 | Glow Brights | Scales the vertical bright-glow tap radius. Set 0 for horizontal-only blur. Docs default 1, range 0 or greater; cap 4. |
| glow_darks | bool | false | bool | Glow Darks | On: enables a bounded 5-tap separable dark glow that subtracts energy from pixels darker than Dark Threshold. Docs default off. |
| darkness | float | 0.5 | 0..8 | Glow Darks | Magnitude multiplier of the dark glow, further enveloped by sin(pi*eased_progress). Docs default 0.5, range 0 or greater; clean-room cap 8. |
| dark_threshold | float | 0.5 | 0..2 | Glow Darks | Straight Rec.709 luminance below which pixels contribute to the dark glow; weight = clamp((threshold - luma)/max(min(threshold,0.99),0.05), 0, 2). Docs default 0.5, range 0 or greater; cap 2. |
| dark_width | float | 0 | 0..4 | Glow Darks | Dark-glow tap spread: tap radius = 0.25 * Dark Width * min(W,H) * Dark Width X/Y. A zero width still affects dark areas via the centre tap; set Darkness to 0 to disable. Docs default 0; cap 4. |
| dark_width_x | float | 1 | 0..4 | Glow Darks | Scales the horizontal dark-glow tap radius. Set 0 for vertical only. Docs default 1, range 0 or greater; cap 4. |
| dark_width_y | float | 1 | 0..4 | Glow Darks | Scales the vertical dark-glow tap radius. Set 0 for horizontal only. Docs default 1, range 0 or greater; cap 4. |
| warp_chroma | bool | true | bool | Chroma | On: enables radial sinusoidal RGB spectral fringing scaled by Warp Amount * sin(pi*eased_progress). Docs default on. |
| warp_amount | float | 0.6 | 0..4 | Chroma | Overall radial chroma warp strength: each channel's sample coordinate is scaled about the clip centre by 1 + 0.06 * Warp Amount * env * sin(phase + channel offset), with phases 0, 2.094 and 4.189 rad for R, G and B. 0 leaves chroma unchanged. Docs default 0.6, range 0 or greater; cap 4. |
| steps | int | 10 | 3..12 | Chroma | Number of spectral samples along the chroma warp: controls angular fringe frequency in phase = radius * Steps * 0.7 + 3*eased_progress. Docs default 10, range 3..100; clean-room cap 12 for fuel. |
| brightness | float | 1 | 0..8 | Output | Scales the brightness of the final combined result (base + bright bloom - dark glow) before clamping. Docs default 1, range 0 or greater; clean-room cap 8. |
| distortion_amount | float | -1 | -8..8 | Distortion | Fish-eye radial distortion amplitude. q(rn) = max(1 - 0.25 * Distortion Amount * rn^2, 0.2), where rn^2 = rotated radius^2/(0.5*min(W,H))^2 is capped at 4. Default -1 gives 1 + 0.25*rn^2 barrel/fish-eye magnification at the centre. Docs default -1, range any; clean-room cap +/-8. |
| distort_rgb_amount | float | 0.2 | -4..4 | Distortion | Scales per-channel lens distortion: R uses factor (1 + 2*value), G uses (1, unaffected) and B uses (1 - 2*value) inside the radial q formula, producing bounded RGB fringing. Negative values swap/invert the channel direction. Docs default 0.2, range any; clean-room cap +/-4. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip that unwinds into place as Progress advances. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact raw source output (Off to Bg). |
| quarter_push | 25% with documented defaults. |
| half_defaults | 50% midpoint with documented defaults. |
| half_linear | 50% with Slow In/Out 0 (linear warp and dissolve timing). |
| half_slow_dissolve | 50% with Dissolve Speed 1 so the clips cross-fade over the whole transition. |
| half_no_motion_blur | 50% with Motion Blur off (single nearest tap per clip). |
| half_shake | 50% with Camera Shake on, Amplitude 4 and Frequency 4. |
| half_glow_darks | 50% with Glow Darks on (Darkness 1, Dark Threshold 0.6, Dark Width 0.8). |
| half_warp_chroma_heavy | 50% with stronger chroma/lens fringing: Warp Amount 1.5, Steps 12, Distortion Amount -2, Distort RGB Amount 0.5. |
| half_plain_warp | 50% pure z warp: Glow Brights off, Warp Chroma off, Distort RGB Amount 0, Motion Blur off, Camera Shake off. |
| reverse_quarter | Reverse direction (Dissolve On from Bg) at 25% progress. |
| three_quarter | 75% with documented defaults. |
| full | 100%: exact raw to output (Off to Bg). |

## Clean-room approximations, caps and fuel

- **Clean-room kernels**: the fish-eye mapping `q = 1 - 0.25*Distortion Amount*rn^2` (capped at rn^2 = 4, lower bound 0.2), the per-channel Distort RGB scaling `1 + 2*value*k`, the 3-tap motion-trail weights (0.6/0.25/0.15), the sinusoidal chroma warp phase/scale (0.06, 0.7 radius factor, 3*e drift), 5-tap glow weights/radii and the To rotation unwrap are NinoCut clean-room designs; Sapphire's proprietary hyper-transition warp, RGB distortion and glow kernels are unpublished. `steps` is capped at 12 instead of the documented 3..100 for per-pixel fuel. Numeric caps: centers +/-8, z distances 0.001..64, rotations +/-1440 degrees, dissolve speed 1..10, glow brightness 32, darkness 8, glow widths 0..4, width scalers 0..4, shake amplitude/frequency 0..64, warp amount 0..4, brightness 0..8, distortion +/-8, distort RGB +/-4.
- **Shared controls**: Mocha/mask/tracking, motion-blur temporal accumulation beyond the fixed 3 taps, OCIO, separate crop inputs and Load/Save Preset framework controls are not implemented. All sampling is nearest.
- **Fuel profile**: 5 named float passes + final shader = 6 stages (SDK limit 8 passes). `hp_base` reads 3 taps per clip when Motion Blur is on (1 when off); with per-channel mode (Warp Chroma on or Distort RGB Amount nonzero) each tap performs 3 single-channel lookups plus 1 alpha lookup (24 input reads/pixel for 2 clips x 3 taps; 8 reads with Motion Blur off and single-tap mode). `hp_bright_h` and `hp_bright_v` each perform 5 pass taps x 4 channels = 20 pass reads when Glow Brights is on; `hp_dark_h`/`hp_dark_v` do zero tap work by default because Glow Darks is off (when on, add 40 pass reads). The final shader reads base, bright and dark passes (12 reads). No loops over image dimensions, no state, no buffers.
- Preset values include every parameter so presets are self-contained.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
