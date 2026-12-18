# Levels

NinoCut MainFX effect `com.themikudev.mainfx.levels` (After Effects 27.0.1 **Levels**, Color Correction).

## Behavior
Levels remaps input color or alpha channel levels onto a new range of output levels, with the distribution of values determined by a gamma power curve, much like the Levels adjustment in Photoshop. A Channel menu selects the modified channel(s), including Alpha, which lets you convert opaque or transparent areas of a matte to semitransparent or semitransparent areas to opaque.

For a mapped value v in 0..1 and parameters Input Black = ib, Input White = iw, Gamma = gamma, Output Black = ob, Output White = ow:

1. Normalized input: t = (v - ib) / (iw - ib); if |ib - iw| <= 1e-6 the mapping is a step: t = 1 when v >= ib, else 0.
2. Clipping: if **Clip To Output Black** is on, t = max(t, 0); if **Clip To Output White** is on, t = min(t, 1).
3. Signed power: u = sign(t) * |t|^(1/max(gamma, 0.01)).
4. Output: out = ob + u * (ow - ob), clamped to 0..1 in the RGBA8 output.

With both clip options on this is the standard Levels formula: pixels at or below Input Black map to Output Black, pixels at or above Input White map to Output White, and gamma redistributes the values in between (gamma > 1 brightens midtones, gamma < 1 darkens them). With **Clip To Output White off**, t > 1 continues past Output White (toward 1 after output clamp). With **Clip To Output Black off**, negative t extrapolates below Output Black using a sign-preserving power, so gamma still affects those values. Swapping Input Black above Input White (e.g. 1 and 0) inverts the channel.

### Channel behavior
- **RGB** (default): the controls are applied to R, G and B together; alpha is unchanged.
- **Red / Green / Blue**: the controls are applied only to that channel; the other two channels and alpha are unchanged.
- **Alpha**: the controls are applied to the alpha channel (complete transparency = black 0, complete opacity = white 1). RGB is kept in straight space and re-premultiplied by the new alpha. This gives the four documented AE alpha recipes: Output Black > 0 converts completely transparent areas to semitransparent; Output Black = 0 with Input Black > 0 converts a range of semitransparent areas to transparent; Output White = 1 with Input White < 1 converts semitransparent areas to opaque; Output White < 1 converts opaque areas to semitransparent.

Input pixels are unpremultiplied to straight RGB before remapping and re-premultiplied by the (possibly new) alpha at the end.

## NinoCut choices and differences
- Adobe does not document numeric defaults, ranges, or keyframability for Levels controls. NinoCut defaults are identity: `input_black` 0, `input_white` 1, `gamma` 1, `output_black` 0, `output_white` 1, both clip options on, `channel` = RGB. Ranges: input/output levels 0..1, gamma 0.1..10.
- The **Histogram** shown in After Effects is a UI display aid and has no plugin parameter.
- In After Effects, the Channel menu switches between stored per-channel level sets that are all active. NinoCut's flat parameter list exposes a single set of controls: the `channel` enum chooses which channel(s) this effect instance modifies. For independent RGB composite + per-channel R/G/B + Alpha sets in one effect, use the separate `levels_individual_controls` plugin.
- Clip To Output Black off implements real extrapolation below Output Black via sign-preserving power; the output stage still clamps final RGBA8 values to 0..1.
- Works on 8-bpc RGBA8 input; no 16/32-bpc color pipeline.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| channel | enum | "RGB" | RGB, Red, Green, Blue, Alpha | Channel(s) modified: RGB applies the controls to R, G and B together; Red/Green/Blue apply to that channel only; Alpha remaps alpha (transparent = black, opaque = white) and re-premultiplies RGB. |
| input_black | float | 0 | 0..1 | Input level mapped to Output Black. |
| input_white | float | 1 | 0..1 | Input level mapped to Output White. |
| gamma | float | 1 | 0.1..10 | Exponent of the power curve distributing output levels between Output Black and Output White. |
| output_black | float | 0 | 0..1 | Output level assigned to Input Black (and to lower values when Clip To Output Black is on). |
| output_white | float | 1 | 0..1 | Output level assigned to Input White (and to higher values when Clip To Output White is on). |
| clip_to_output_black | bool | true | bool | On: values below Input Black are clamped to Output Black. Off: values extrapolate below Output Black (Gamma still applies). |
| clip_to_output_white | bool | true | bool | On: values above Input White are clamped to Output White. Off: values extrapolate above Output White. |

## Presets
| Preset | Description |
| --- | --- |
| `identity` | Identity values. |
| `crush_blacks` | Input Black 0.08. |
| `lifted_blacks` | Output Black 0.08, Output White 0.95. |
| `gamma_bright` | Gamma 1.5. |
| `invert` | Input Black 1, Input White 0. |
| `alpha_matte_cleanup` | Channel Alpha, Input Black 0.1, Input White 0.9. |
| `red_channel_gamma` | Channel Red, gamma 1.2. |

## Notes and limitations
- Closed-form per pixel, no loops or buffers; minimal fuel cost.
- All numeric controls are animatable floats; `channel` and clip bools are static (not keyframable).
- When Channel = Alpha, alpha is clamped to 0..1 and RGB is re-premultiplied by the new alpha, so straight colors are preserved.
