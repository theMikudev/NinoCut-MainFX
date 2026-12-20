# DissolveLuma

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolveluma` (clean-room remake of Boris FX Sapphire 2027 **DissolveLuma**, `S_DissolveLuma`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

Sapphire documents DissolveLuma as blending two clips with a pattern derived from their luminances, so one clip often seems to emerge through the other. The exact formula is undocumented; NinoCut defines a deterministic clean-room pattern:

- **Progress** runs **0..1** (Sapphire's documented *Dissolve Percent* range). **Dissolve Off to Bg** maps progress to the amount of `to`; **Dissolve On from Bg** reverses. **Auto Trans** replaces manual Progress with `frame/(duration_frames-1)`.
- Pattern value `P` in 0..1 uses Rec.709 luma of each clip's working RGB (straight RGB in Normal/All Opaque; stored premultiplied RGB in As Premult). Lower `P` transitions to `to` first:
  - **Difference** (default): `P = |Lf - Lb|` — similar areas transition first, different areas last.
  - **Subtract**: `P = 0.5 + 0.5*(Lb - Lf)` — where the first clip is brighter transitions first, where the second is brighter last.
  - **Mult**: `P = 1 - Lf*Lb` — both bright transition first, either dark last.
  - **Screen**: `P = (1 - Lf)*(1 - Lb)` — either bright transition first (low P), both dark last.
  - **Foreground**: `P = Lf` — dark areas of the first clip disappear first, bright last.
  - **Background**: `P = 1 - Lb` — bright areas of the second clip appear first, dark last.
- **Invert Pattern** sets `P = 1 - P` (reverses order in time).
- **Smooth Pattern** (default 0, 0..10): pre-smooths the pattern over a bounded 5-tap cross (center weight 2, four axial neighbors weight 1, radius = 1% of the larger frame dimension per unit, nearest lookups). 0 uses the center pixel only. This reduces pattern noise and gives clearer transition edges; it does not blur the clips themselves.
- **Softness** (default 0.1, 0..1): with `s = 0`, the reveal mask is the hard cutoff `P <= c ? 1 : 0`. With `s > 0`, the band half-width is `h = 0.5*s*clamp(4*c*(1-c),0,1)`, and `mask_to = 1 - smoothstep(c-h, c+h, P)`. The 4c(1-c) taper narrows the band toward Progress 0/1 so no soft leakage appears at the endpoints; at 50% the band is `c ± 0.5s`.
- **Opacity**: Normal unpremultiplies working colors and premultiplies the blended result; All Opaque ignores input alpha and outputs alpha 1; As Premult works in stored premultiplied RGBA.
- Early-outs: effective mask 0 returns the source unchanged; mask 1 returns `to` unchanged.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition ratio (Sapphire Dissolve Percent, 0..1). |
| transition_dir | enum | "Dissolve Off to Bg" | Dissolve Off to Bg, Dissolve On from Bg | Transition direction. |
| auto_trans | bool | false | bool | Ramp from frame position instead of Progress. |
| softness | float | 0.1 | 0..1 | Softens/widens the pattern transition edge. |
| use_luma_of | enum | "Difference" | Difference, Subtract, Mult, Screen, Foreground, Background | Luminance pattern mode. |
| invert_pattern | bool | false | bool | Reverse the pattern in time. |
| smooth_pattern | float | 0 | 0..10 (% of frame per unit) | Pre-smooth the pattern over a bounded 5-tap cross. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity/alpha handling. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip blended in by the luminance pattern. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| difference_quarter | 25% Difference pattern, Softness 0.1. |
| difference_half_smooth | 50% smoothed Difference pattern (Smooth Pattern 2). |
| subtract_half | 50% Subtract pattern. |
| mult_three_quarter | 75% Mult pattern, smoothed 1. |
| screen_half_inverted | 50% inverted Screen pattern. |
| foreground_half | 50% Foreground pattern, smoothed 2. |
| background_three_quarter | 75% Background pattern, smoothed 1. |
| full | 100%: to only. |

## Documented approximations and limits

- Sapphire documents the six Use Luma Of meanings and control defaults but not the exact pattern formulas, luminance space, invert/smooth/softness math or Opacity interaction. The formulas above are clean-room NinoCut choices built to honor the documented ordering semantics.
- **Smooth Pattern** is approximated by a fixed 5-tap cross (center + 4 axial taps, weights 2/1/1/1/1) with nearest sampling, radius capped at 10% of the larger frame dimension (Smooth Pattern 10). It is not a full 2D Gaussian and large values can show axis-aligned stepping; default 0 costs only the center tap (8 input reads/pixel). With smoothing enabled the worst case is 40 nearest input reads/pixel. No multipass blur loops.
- Rec.709 luma (`0.2126 R + 0.7152 G + 0.0722 B`) is used; alpha is honored via the Opacity workspace before luma.
- Shared Sapphire Mocha mask/tracking, motion blur, OCIO and Load/Save Preset framework controls are not implemented.
- Single direct shader pass; deterministic f32 arithmetic.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
