# DissolveVortex

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvevortex` (clean-room remake of Boris FX Sapphire 2027 **DissolveVortex**, `S_DissolveVortex`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

Sapphire describes DissolveVortex as a two-clip transition with a vortex warping function: the first clip warps away while fading out and the second clip unwinds into place while fading in.

- **Progress** runs **0..1** (Sapphire's documented *Dissolve Percent* range). **Dissolve Off to Bg** (default) shows source at 0 and `to` at 1; **Dissolve On from Bg** reverses. **Auto Trans** uses `frame/(duration_frames-1)`.
- **Slow In / Slow Out** (defaults 0.5 each) shape the transition with a cubic Hermite ratio curve whose endpoint slopes are `1 - slow_in` and `1 - slow_out`.
- At exact effective progress 0 or 1 the shader early-outs to the raw source or `to` (no warp, no opacity changes).
- At intermediate progress, let `p` be the eased/reversed ratio and `env = sin(pi*p)`. The vortex centre is the frame centre offset by **Center** x fraction of width and y fraction of height. With `rho = distance(centre)/(0.5*min(W,H))`:
  - `phase = smoothstep(0, Inner Radius, rho)` when Inner Radius > 0, else 1.
  - **Outgoing source** sampling coordinates rotate about the centre by `radians(Vortex Amount * p * phase / max(rho, 0.08) + Rotate Amount * env)`. Its twist ramps in as it fades.
  - **Incoming to** sampling coordinates rotate by `radians(Vortex Amount * Rel Amount2 * (1-p) * phase / max(rho, 0.08) + Rotate Amount * env)`. With default Rel Amount2 = -1 it starts vortexed and unwinds to zero at p = 1; positive values unwind from the opposite direction.
  - **Rotate Amount** adds a `sin(pi*p)`-enveloped rotation to both warps. Negative values turn inner and outer regions in opposite senses relative to the vortex twist.
- **Wrap X / Wrap Y** select **No** (zero/transparent outside the source or `to` image border), **Tile** (repeat) or **Reflect** (mirrored repeat, default). The `to` image uses its own dimensions.
- **Opacity**: **Normal** unpremultiplies straight taps, mixes by `p`, then premultiplies by the mixed alpha; **All Opaque** ignores input alpha and outputs alpha 1; **As Premult** mixes stored premultiplied taps and clamps RGB to alpha.
- **Filter** is accepted for documented parity but is a no-op: sampling is always a single nearest tap (filter 0).

## Parameters

| Name | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition | Transition ratio 0..1 (Sapphire documents Dissolve Percent 0..1). Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | "Dissolve Off to Bg" | "Dissolve Off to Bg", "Dissolve On from Bg" | Transition | Dissolve Off to Bg transitions from source (foreground) to to (background); Dissolve On from Bg reverses the direction. |
| auto_trans | bool | false | bool | Transition | Off: drive the transition with Progress. On: ramp automatically using frame/(duration_frames-1). |
| center | vec2 | [0,0] | x, y (clamped in shader) | Vortex | Vortex centre offset from frame centre as a fraction of frame width (X) and height (Y); [0,0] is centre. Components clamped -8..8 in the shader. |
| vortex_amount | float | 72 | -1440..1440 | Vortex | Vortex rotation in approximate degrees at the frame edge (phase-weighted by radius and Inner Radius). Negative values reverse the twist. Docs range any; clean-room cap +/-1440. |
| rel_amount2 | float | -1 | -16..16 | Vortex | Relative vortex amount for the incoming to clip. Negative (default -1) unwinds the incoming clip, positive unwinds it from the opposite direction. |
| rotate_amount | float | 0 | -1440..1440 | Vortex | Additional rotation added to both warps with a sin(pi*progress) envelope; negative values rotate inner and outer regions in opposite senses relative to the vortex twist. |
| inner_radius | float | 0.04 | 0..8 | Vortex | Radius from the vortex centre (units of 0.5*min(W,H)) over which vortexing phases in via smoothstep(0, Inner Radius, rho), calming the centre. 0 disables the phase-in; clean-room cap 8. |
| slow_in | float | 0.5 | 0..1 | Timing | Gradually slows the start of the transition via a cubic Hermite curve with endpoint slope 1 - slow_in. |
| slow_out | float | 0.5 | 0..1 | Timing | Gradually slows the end of the transition via a cubic Hermite curve with endpoint slope 1 - slow_out. |
| wrap_x | enum | "Reflect" | "No", "Tile", "Reflect" | Wrap | Horizontal out-of-bounds access: No = transparent/zero beyond the border, Tile = repeat, Reflect = mirrored repeat. |
| wrap_y | enum | "Reflect" | "No", "Tile", "Reflect" | Wrap | Vertical out-of-bounds access: No = transparent/zero beyond the border, Tile = repeat, Reflect = mirrored repeat. |
| filter | bool | true | bool | Quality | Documented adaptive resampling toggle. Accepted for parity but a no-op here: sampling is always a single nearest tap (filter 0) for compact fuel use. |
| opacity | enum | "Normal" | "All Opaque", "Normal", "As Premult" | Output | All Opaque ignores input alpha and outputs alpha 1; Normal unpremultiplies, mixes and premultiplies; As Premult mixes stored premultiplied RGBA and clamps RGB to alpha. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip that unwinds into place as Progress advances. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output (Off to Bg). |
| quarter_twist | 25% with defaults. |
| half_defaults | 50% with documented vortex defaults. |
| half_strong_vortex | 50% with a 180 degree vortex and 30 degree added rotation. |
| half_calm_center | 50% with a larger 0.25 inner radius so the centre stays calm. |
| half_opposite_unwind | 50% with positive Rel Amount2 = 1 (incoming clip unwinds from the opposite direction). |
| half_added_rotation | 50% with Rotate Amount -90 for counter-rotating inner and outer zones. |
| reverse_quarter | Reverse direction (Dissolve On from Bg) at 25% progress. |
| three_quarter | 75% with defaults. |
| full | 100%: exact to output (Off to Bg). |

## Clean-room approximations, caps and fuel

- The vortex kernel is a clean-room inverse radial rotation, not Sapphire's proprietary warp: angular displacement is `Vortex Amount` at `rho = 1` and scales with `phase/rho` toward the centre (bounded at `rho >= 0.08`). `rho` is measured from the vortex centre, so moving the centre changes the effective radius. The shader clamps Center components to +/-8, Vortex/Rotate Amount to +/-1440 and Rel Amount2 to +/-16.
- `Filter` (adaptive filtering), shared Mocha/mask/tracking, motion blur, OCIO, crop inputs and Load/Save Preset framework controls are not implemented. Sampling is nearest only.
- Single shader pass; no loops, buffers, state or multipass work. Two nearest lookups per channel per pixel (one source, one `to`), four channels each. Stereo/sequence frames independent.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
