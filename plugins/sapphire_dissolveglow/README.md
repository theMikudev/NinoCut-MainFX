# DissolveGlow

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolveglow` (clean-room remake of Boris FX Sapphire 2027 **DissolveGlow** transition, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Dissolve Off to Bg** (default): 0 = source, 1 = `to`; **Dissolve On from Bg** reverses. **Auto Trans** computes `frame / (duration * fps - 1)` clamped to 0..1. Exact effective-progress early-outs: `p <= 0` returns the source RGBA unchanged and `p >= 1` returns `to` RGBA unchanged.
- **Base dissolve:** `p_d = clamp((p - 0.5) * Dissolve Speed + 0.5, 0, 1)`. Normal crossfades straight RGB, All Opaque ignores alpha and outputs alpha 1, As Premult crossfades stored premultiplied RGB and clamps to alpha.
- **Highlight extraction:** passes `hi_from` and `hi_to` extract straight-RGB highlights from source and `to` using luminance threshold `Glow Threshold + clip offset threshold`, weight `clamp((luma - threshold) / (max(1 - min(threshold, 0.999), 0.05) + 0.08), 0, 1)`, relative brightness, relative color and clip mix weight `(1 - p_d)` / `p_d`.
- **Glow accumulation:** inside `env = sin(pi * p)`, the glow radius is `Glow Width * 0.075 * min(w,h) * (0.25 + 0.75 * env)` times Rel From Width / Rel To Width. Twelve directions (30 degree steps) are sampled on two rings at 0.42 and 0.86 of the radius with weights 0.90 and 0.45, separately for each channel using Width Red / Green / Blue. X and Y offsets are scaled by Width X / Width Y for anamorphic or axis-only glows. A centre tap is always included, so Glow Width 0 still brightens highlights.
- **Combine:** accumulated glow is normalised by 15, then scaled by `env * Glow Brightness * 0.5 * Glow Color` and added to the base dissolve. `Glow Brightness` 0 disables the glow entirely. Added alpha uses the brightest glow channel; Normal premultiplies the result by output alpha, All Opaque outputs alpha 1, As Premult clamps stored premultiplied RGB to alpha.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition | Progress (Dissolve Percent) - Transition ratio 0..1. Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Transition | Transition Dir - Dissolve Off to Bg transitions from source to to; Dissolve On from Bg reverses from to to source. |
| auto_trans | bool | false | bool | Transition | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1). |
| dissolve_speed | float | 3 | 1..10 | Transition | Dissolve Speed - Speed of the clip dissolve. 1 spreads the mix across the whole transition; higher values finish the clip crossfade sooner while the glow still pulses over the full transition. |
| glow_brightness | float | 6 | 0..32 | Glow | Glow Brightness - Overall maximum brightness of the glow at the middle of the transition. |
| glow_threshold | float | 0.2 | 0..2 | Glow | Glow Threshold - Parts of each clip brighter than this luminance are glowed. 0.9 makes only the brightest spots glow; 0 makes every non-black area glow. |
| glow_color | color | #ffffff | color | Glow | Glow Color - Overall RGB color multiplier of the glow. |
| glow_width | float | 0.4 | 0..4 | Glow | Glow Width - Width of the glow. A zero width still enhances the bright areas at the centre; set Glow Brightness to 0 for a pass-through dissolve. |
| width_x | float | 1 | 0..4 | Glow | Width X - Scales horizontal glow spread. Set to 0 for a vertical-only glow. |
| width_y | float | 1 | 0..4 | Glow | Width Y - Scales vertical glow spread. Set to 0 for a horizontal-only glow. |
| width_red | float | 1 | 0..4 | Glow | Width Red - Scales the red glow width. Equal RGB widths preserve the source glow color; unequal widths tint the glow with distance. |
| width_green | float | 1.2 | 0..4 | Glow | Width Green - Scales the green glow width. |
| width_blue | float | 1.4 | 0..4 | Glow | Width Blue - Scales the blue glow width. |
| rel_from_brightness | float | 1 | 0..8 | From Glow | Rel From Brightness - Relative brightness of the glow on the outgoing/source clip. |
| rel_from_width | float | 1 | 0..4 | From Glow | Rel From Width - Relative width of the glow on the outgoing/source clip. |
| from_offset_threshold | float | 0 | -1..2 | From Glow | From Offset Threshold - Extra threshold offset applied to the glow on the source/From clip. |
| rel_from_color | color | #ffffff | color | From Glow | Rel From Color - Relative RGB color of the glow on the source/From clip. |
| rel_to_brightness | float | 1 | 0..8 | To Glow | Rel To Brightness - Relative brightness of the glow on the incoming/to clip. |
| rel_to_width | float | 1 | 0..4 | To Glow | Rel To Width - Relative width of the glow on the incoming/to clip. |
| to_offset_threshold | float | 0 | -1..2 | To Glow | To Offset Threshold - Extra threshold offset applied to the glow on the to/incoming clip. |
| rel_to_color | color | #ffffff | color | To Glow | Rel To Color - Relative RGB color of the glow on the to/incoming clip. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Output | Opacity - All Opaque ignores input alpha and outputs alpha 1; Normal processes straight RGBA and outputs premultiplied RGBA; As Premult blends stored premultiplied RGB and clamps RGB to alpha. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) that ends the transition. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_soft | 25% soft glow rise with default settings. |
| half_defaults | 50% midpoint with documented default glow (brightness 6, threshold 0.2, width 0.4). |
| half_warm_flash | 50% warm orange-white flash with wider green/red halo and lower threshold. |
| half_cool_bloom | 50% cool blue bloom with stronger blue width and a narrower bright core. |
| half_vertical_streak | 50% vertical-only glow streak (Width X 0, Width Y 2.2). |
| half_soft_whiteout | 50% broad soft glow with high threshold and wide source halo. |
| three_quarter_fast | 75% with snappier clip mix (Dissolve Speed 6) and bright flash. |
| reverse_half | 50% with reversed transition direction. |
| full | 100%: exact to output. |

## Caps, approximations and limits

- **Bounded taps:** 2 highlight passes; active final pixels perform at most 12 directions x 2 rings x 3 channels x 2 clips = 144 nearest pass samples plus 6 centre reads. All loops are fixed-bound; no state, no dependencies, no unbounded loops. Exact early-outs skip all glow work at effective progress 0 or 1.
- **Clean-room approximations:** the official documentation does not publish Sapphire's internal glow kernel. This remake uses 24 radial offsets per channel per clip on two rings, straight-RGB thresholding, a +0.08 threshold softness constant, normalisation 15, gain 0.5, and `sin(pi*p)` for the rise/fall envelope. Sparse radial taps can show faint stepping on very wide glows (large Glow Width / Width values) at high contrast edges.
- **Additive alpha model:** glow opacity is the clamped brightest glow channel, added to the base alpha. Unlike DissolveGlare there is no separate Affect Alpha control in DissolveGlow.
- **Not implemented:** shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO) and the host on-screen Show Glow Width widget. Nearest-neighbour pass sampling only.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
