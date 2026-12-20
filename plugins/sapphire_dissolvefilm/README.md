# DissolveFilm

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvefilm` (clean-room remake of Boris FX Sapphire 2027 **DissolveFilm**, `S_DissolveFilm`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1** (Sapphire's documented Dissolve Percent range). **Dissolve Off to Bg** (default): progress 0 outputs source and progress 1 outputs `to`. **Dissolve On from Bg** reverses the direction. **Auto Trans** computes `frame/(duration*fps - 1)` clamped to 0..1 instead of reading Progress.
- **Exact early-outs:** effective progress `p <= 0` returns the source RGBA unchanged; `p >= 1` returns the `to` RGBA unchanged, regardless of Gamma or Opacity.
- **Gamma film dissolve:** each RGB channel is mixed in a power-law space, `out = pow(mix(pow(A, Gamma), pow(B, Gamma), p), 1/Gamma)`. At Gamma 2 (default) a white-to-black dissolve sits at 0.707 at the midpoint instead of 0.5, so highlights are preserved longer. Gamma 1 is an exact linear crossfade; Gamma < 1 darkens midtones sooner. Alpha always blends linearly.
- **Opacity:** Normal unpremultiplies both inputs, blends straight RGB, then premultiplies by the blended alpha; All Opaque ignores input alpha and outputs alpha 1; As Premult blends stored premultiplied RGB directly and clamps RGB to the output alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Progress (Dissolve Percent) - Transition ratio 0..1. Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | "Dissolve Off to Bg" | Dissolve Off to Bg, Dissolve On from Bg | Transition Dir - Dissolve Off to Bg transitions from source to to; Dissolve On from Bg reverses from to to source. |
| auto_trans | bool | false | bool | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1). |
| gamma | float | 2 | 0.1..8 | Gamma - Film gamma for the dissolve. 1 is a linear crossfade; higher values preserve more highlights, lower values darken midtones sooner. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity - All Opaque ignores input alpha and outputs alpha 1; Normal processes straight RGBA and outputs premultiplied RGBA; As Premult blends stored premultiplied RGB and clamps RGB to alpha. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) that ends the transition. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_film | 25% film dissolve with default Gamma 2. |
| half_film | 50% film dissolve with default Gamma 2 (highlights preserved). |
| half_linear | 50% linear crossfade (Gamma 1). |
| half_soft | 50% lower Gamma 0.5 for a darker, faster-looking midtone crossfade. |
| three_quarter_strong | 75% with Gamma 3 highlight hold. |
| reverse_half | 50% with reversed transition direction. |
| full | 100%: exact to output. |

## Caps, approximations and limits

- Single pass, no buffers, no loops, no sampling beyond the current pixel (8 nearest reads at most per pixel: source/to RGBA). Exact 0/1 early-outs read nothing. Fuel-friendly.
- Gamma clean-room bounds are 0.1..8.0 (the documented Sapphire range is 0.1 or greater). Higher Gamma is clamped at 8.
- In As Premult mode the power-law blend acts on stored premultiplied RGB; RGB is clamped to output alpha to keep valid premultiplied RGBA. In Normal/All Opaque modes it acts on straight RGB.
- Clean-room choices: power-law blending model, fixed linear alpha blend, Auto Trans normalized by sequence duration.
- Not implemented: shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO) and host on-screen widgets.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
