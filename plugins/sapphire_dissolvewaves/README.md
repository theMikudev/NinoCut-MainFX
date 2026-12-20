# DissolveWaves

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvewaves` (clean-room remake of Boris FX Sapphire 2027 **DissolveWaves**, `S_DissolveWaves`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

Sapphire describes DissolveWaves as a two-clip transition with a wave-based warping function: the first clip warps away as it fades out and the second clip is unwarped into position as it fades in.

- **Progress** runs **0..1** (Sapphire's documented *Dissolve Percent* range). **Dissolve Off to Bg** (default) shows source at 0 and `to` at 1; **Dissolve On from Bg** reverses. **Auto Trans** uses `frame/(duration_frames-1)`.
- **Slow In / Slow Out** (defaults 0.5 each) shape the ratio with a cubic Hermite curve whose endpoint slopes are `1 - slow_in` and `1 - slow_out`.
- At exact effective progress 0 or 1 the shader early-outs to the raw source or `to` (no warp, no opacity changes).
- At intermediate progress, let `p` be the eased/reversed ratio and `env = sin(pi*p)`. With frame-centre coordinates `dx,dy` and minimum frame dimension `minwh`:
  - Pattern coordinate along **Angle**: `s = (dx*cos(Angle) + dy*sin(Angle)) / minwh`.
  - Wave phase: `2*pi*(Frequency*s - Phase Speed*p + Phase Start)` cycles; the sine wave travels along Angle as `p` advances.
  - Displacement direction is `Angle + Displace Angle` (90 degrees gives side-to-side waves, 0 gives compression-expansion waves).
  - Displacement magnitude: `Amplitude * env * wave * 0.09 * minwh` pixels for the outgoing **source**. The incoming **to** clip uses `Rel Amp2 * (1-p) * env * wave * ...` (default Rel Amp2 = -1) so it unwraps into place from the opposite direction.
- **Wrap X / Wrap Y** select **No** (zero/transparent beyond the source or `to` border), **Tile** (repeat) or **Reflect** (mirrored repeat, default). `to` uses its own dimensions.
- **Opacity**: **Normal** unpremultiplies straight taps, mixes by `p`, then premultiplies by the mixed alpha; **All Opaque** ignores input alpha and outputs alpha 1; **As Premult** mixes stored premultiplied taps and clamps RGB to alpha.
- **Filter** is accepted for documented parity but is a no-op: sampling is always a single nearest tap (filter 0).

## Parameters

| Name | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition | Transition ratio 0..1 (Sapphire documents Dissolve Percent 0..1). Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | "Dissolve Off to Bg" | "Dissolve Off to Bg", "Dissolve On from Bg" | Transition | Dissolve Off to Bg transitions from source (foreground) to to (background); Dissolve On from Bg reverses the direction. |
| auto_trans | bool | false | bool | Transition | Off: drive the transition with Progress. On: ramp automatically using frame/(duration_frames-1). |
| frequency | float | 3 | 0.01..64 | Waves | Spatial frequency of the wave pattern in cycles across the frame's minimum dimension. Increase for more, smaller waves; decrease for fewer, larger waves. Docs default 3, range 0.01 or greater; clean-room cap 64. |
| amplitude | float | 0.3 | -4..4 | Waves | Scales the wave warp displacement applied to the outgoing source clip (0.09*min(W,H) pixels per unit at the wave crest, times the sin(pi*progress) envelope). Negative values invert the wave phase. |
| rel_amp2 | float | -1 | -4..4 | Waves | Relative amplitude for the incoming to clip warp. Negative (default -1) warps it from the opposite direction so it unwraps into place; positive warps it in the same direction. |
| angle | float | 45 | -360..360 | Waves | Rotation of the overall wave pattern in degrees; wave crests are perpendicular to this travel axis. |
| displace_angle | float | 90 | -360..360 | Waves | Warp displacement direction in degrees relative to Angle. 0 gives compression-expansion waves along the pattern axis; 90 gives side-to-side waves. |
| phase_start | float | 0 | -64..64 | Waves | Phase shift of the waves in cycles; translates the pattern along Angle. |
| phase_speed | float | 0 | -16..16 | Waves | Phase travel per unit of transition progress. Non-zero values make the pattern automatically travel along Angle as the dissolve proceeds. |
| slow_in | float | 0.5 | 0..1 | Timing | Gradually slows the start of the transition via a cubic Hermite curve with endpoint slope 1 - slow_in. |
| slow_out | float | 0.5 | 0..1 | Timing | Gradually slows the end of the transition via a cubic Hermite curve with endpoint slope 1 - slow_out. |
| wrap_x | enum | "Reflect" | "No", "Tile", "Reflect" | Wrap | Horizontal out-of-bounds access: No = transparent/zero beyond the border, Tile = repeat, Reflect = mirrored repeat. |
| wrap_y | enum | "Reflect" | "No", "Tile", "Reflect" | Wrap | Vertical out-of-bounds access: No = transparent/zero beyond the border, Tile = repeat, Reflect = mirrored repeat. |
| filter | bool | true | bool | Quality | Documented adaptive resampling toggle. Accepted for parity but a no-op here: sampling is always a single nearest tap (filter 0) for compact fuel use. |
| opacity | enum | "Normal" | "All Opaque", "Normal", "As Premult" | Output | All Opaque ignores input alpha and outputs alpha 1; Normal unpremultiplies, mixes and premultiplies; As Premult mixes stored premultiplied RGBA and clamps RGB to alpha. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip that unwraps into place as Progress advances. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output (Off to Bg). |
| quarter_waves | 25% with documented wave defaults. |
| half_defaults | 50% with documented defaults (Frequency 3, Amplitude 0.3, Angle 45, Displace Angle 90). |
| half_strong | 50% with doubled amplitude (0.6) for stronger waves. |
| half_fine | 50% with Frequency 8 for finer, tighter waves. |
| half_compress | 50% with Displace Angle 0 (compression-expansion waves along Angle). |
| half_phase_travel | 50% with Phase Start 0.25 cycles and Phase Speed 1 cycle/transition. |
| reverse_quarter | Reverse direction (Dissolve On from Bg) at 25% progress. |
| three_quarter | 75% with defaults. |
| full | 100%: exact to output (Off to Bg). |

## Clean-room approximations, caps and fuel

- The wave field is a clean-room single sine `sin(2*pi*(freq*s - phase_speed*p + phase_start))` along Angle, with spatially uniform displacement direction. It is not Sapphire's proprietary multi-harmonic wave kernel, so the pattern reads as parallel rippling bands rather than organic waves. Frequency/Amplitude/Angle/Displace Angle/Phase ranges are capped in the shader (Frequency 0.01..64, Amplitude and Rel Amp2 +/-4, angles +/-360, Phase Start +/-64, Phase Speed +/-16).
- The `0.09*minwh` displacement scale, `sin(pi*p)` warp envelope, `(1-p)` incoming unwrap ramp and phase sign are clean-room choices; Sapphire's exact amplitude units and phase motion are unpublished.
- `Filter` (adaptive filtering), shared Mocha/mask/tracking, motion blur, OCIO, crop inputs and Load/Save Preset framework controls are not implemented. Sampling is nearest only.
- Single shader pass; no loops, buffers, state or multipass work. Two nearest lookups per channel per pixel (one source, one `to`), four channels each.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
