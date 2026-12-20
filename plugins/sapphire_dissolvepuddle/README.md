# DissolvePuddle

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvepuddle` (clean-room remake of Boris FX Sapphire 2027 **DissolvePuddle** transition, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Dissolve Off to Bg** (default): 0 = source, 1 = `to`; **Dissolve On from Bg** reverses. **Auto Trans** computes `frame / (duration * fps - 1)`. **Slow In** / **Slow Out** (default 0.2 each) blend the dissolve curve with the cubic Hermite ease `(p^3 - 2p^2 + p)(1 - slow_in) + (-2p^3 + 3p^2) + (p^3 - p^2)(1 - slow_out)`. Exact effective-progress early-outs: `p <= 0` returns the source RGBA unchanged and `p >= 1` returns `to` RGBA unchanged.
- **Puddle coordinates:** the centre is `(0.5 + Center.x) * width, (0.5 + Center.y) * height`. The pixel offset is stretched vertically by Rel Height (`ey = dy / Rel Height`), then rotated by Rotate Puddle. Normalized radius `r = hypot(rx, ry) / min(w,h)`.
- **Wave field:** `phase = 2*pi*(Frequency * r - Phase Speed * p + Phase Start)`, `wave = sin(phase)`, strength envelope `env = sin(pi * p)`. Radial envelope fades in around Inner Radius with Inner Softness (disabled when Inner Radius is 0) and fades out around Outer Radius with Outer Softness using smoothstep of half-width softness * 0.5.
- **Warping:** displacement is radial in screen space along the unit vector from the puddle centre: `disp = Amplitude * env * radial_envelope * wave * 0.09 * min(w,h)`. The source is sampled at `pixel + unit * disp`; `to` is sampled at `pixel + unit * disp * Rel Amp2` (default -1, opposite direction). Both clips are warped while crossfading with the eased progress `p`; when a clip's weight is zero its warp no longer contributes to the output.
- **Wrap and sampling:** Wrap X / Wrap Y choose **No** (clamp-to-edge read but transparent black outside the image), **Tile** (repeat via floor modulo) or **Reflect** (mirror at edges). Sampling is nearest-neighbour only. Out-of-bounds pixels under No contribute zero RGBA.
- **Opacity:** Normal crossfades un-premultiplied straight RGB then outputs premultiplied RGBA; All Opaque ignores input alpha and outputs alpha 1; As Premult crossfades stored premultiplied RGB and clamps RGB to the mixed alpha.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition | Progress (Dissolve Percent) - Transition ratio 0..1. Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Transition | Transition Dir - Dissolve Off to Bg transitions from source to to; Dissolve On from Bg reverses from to to source. |
| auto_trans | bool | false | bool | Transition | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1). |
| center | vec2 | [0, 0] | vec2 | Puddle | Center - Location of the puddle center in normalized screen offsets relative to the frame center (0,0 = centre; +X right, +Y down). |
| frequency | float | 5 | 0.01..64 | Puddle | Frequency - Frequency of the concentric puddle wave pattern. Increase for more, smaller rings; decrease for fewer, larger rings. |
| rel_height | float | 0.75 | 0.01..10 | Puddle | Rel Height - Relative height of the elliptical concentric wave pattern before Rotate Puddle is applied. |
| amplitude | float | 0.2 | -4..4 | Puddle | Amplitude - Scales the amount of warping distortion applied to the outgoing/source clip. |
| rel_amp2 | float | -1 | -4..4 | Puddle | Rel Amp2 - Relative amplitude for the incoming/to clip warp. Negative values warp it from the opposite direction, so it unwraps into place. |
| rotate_puddle | float | 0 | -360..360 | Puddle | Rotate Puddle - Rotates the elliptical puddle pattern by this many degrees after Rel Height stretching. No visual effect when Rel Height is 1. |
| phase_start | float | 0 | -64..64 | Puddle | Phase Start - Phase offset of the concentric waves in wave cycles. |
| phase_speed | float | 1 | -16..16 | Puddle | Phase Speed - Speed of the wave phase travel across the transition. Positive values move the waves outward from the puddle centre. |
| inner_radius | float | 0 | 0..4 | Puddle | Inner Radius - Distance from the puddle centre where wave distortion fades in; no waves inside this radius. 0 disables the inner fade. |
| inner_softness | float | 0.1 | 0.0056..4 | Puddle | Inner Softness - Width of the transition region around Inner Radius over which the wave distortion phases in. |
| outer_radius | float | 1.4 | 0..4 | Puddle | Outer Radius - Distance from the puddle centre where wave distortion has faded out; no waves outside this radius. |
| outer_softness | float | 0.42 | 0.0056..4 | Puddle | Outer Softness - Width of the transition region around Outer Radius over which wave distortion phases out. |
| slow_in | float | 0.2 | 0..1 | Transition | Slow In - If positive, causes the transition to start more gradually via a smooth ease on the dissolve curve. |
| slow_out | float | 0.2 | 0..1 | Transition | Slow Out - If positive, causes the transition to end more gradually via a smooth ease on the dissolve curve. |
| wrap_x | enum | Reflect | No, Tile, Reflect | Sampling | Wrap X - Horizontal out-of-bounds sampling: No gives transparent black beyond the border, Tile repeats the image, Reflect mirrors the image at edges. |
| wrap_y | enum | Reflect | No, Tile, Reflect | Sampling | Wrap Y - Vertical out-of-bounds sampling: No gives transparent black beyond the border, Tile repeats the image, Reflect mirrors the image at edges. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Output | Opacity - All Opaque ignores input alpha and outputs alpha 1; Normal processes straight RGBA and outputs premultiplied RGBA; As Premult blends stored premultiplied RGB and clamps RGB to alpha. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) that ends the transition. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_ripple | 25% ripple with all documented defaults. |
| half_defaults | 50% midpoint with default amplitude 0.2, frequency 5, Rel Height 0.75 and Reflect wrapping. |
| half_strong | 50% with stronger warping (Amplitude 0.45) and slightly denser rings (Frequency 4.5). |
| half_rings | 50% with more, tighter circular rings (Frequency 9, Rel Height 1.4, Rotate Puddle 25). |
| half_center_clear | 50% with a calm central eye (Inner Radius 0.18, Inner Softness 0.2, Outer Radius 1.05, Amplitude 0.35). |
| half_tall_ripple | 50% with tall elliptical waves rotated -20 degrees and reversed to-clip warp direction. |
| three_quarter_fast | 75% with Phase Speed 2.5 and a tighter outer radius 1.1. |
| reverse_half | 50% with reversed transition direction. |
| full | 100%: exact to output. |

## Caps, approximations and limits

- **Bounded cost / fuel:** single shader pass, no intermediate buffers, no state, no loops. Per active pixel: 2 centre/wave trig evaluations, at most 8 nearest input samples (4 channels x 2 clips), constant arithmetic. Exact 0/1 early-outs return source or to directly, skipping all puddle math.
- **Clean-room approximations:** the official documentation does not disclose Sapphire's internal wave kernel. This remake uses `sin` of linearly spaced radial phase, smoothstep half-width radial envelopes, radial displacement of 0.09 * min(w,h) * amplitude, and screen-space radial unit vectors. Wave rings are circular/elliptical sine ripples rather than a full physical puddle refraction. At low Frequency and high Amplitude the warp can produce visible discrete pixel steps because sampling is nearest-neighbour.
- **Omitted controls:** the documented **Filter** (adaptive resampling) is not implemented; sampling is always nearest-neighbour. Crop-input controls and host on-screen widgets (Show Outer Radius, Show Inner Radius, Show Center, Show Rotate Puddle, Show Frequency) are omitted, as are shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO).
- **Positive Rel Amp2:** when Rel Amp2 is positive, `to` warps in the same radial direction as the source instead of the opposite direction; the exact Sapphire "unwarped from opposite direction" phase relationship is approximated by this sign flip.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
