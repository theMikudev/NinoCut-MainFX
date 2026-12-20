# DissolveGlintRainbow

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolveglintrainbow` (clean-room remake of Boris FX Sapphire 2027 **DissolveGlintRainbow** transition, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Dissolve Off to Bg** (default): 0 = source, 1 = `to`; **Dissolve On from Bg** reverses. **Auto Trans** computes `frame / (duration * fps - 1)` clamped to 0..1. Exact effective-progress early-outs: `p <= 0` returns the source RGBA unchanged and `p >= 1` returns `to` RGBA unchanged.
- **Base dissolve:** `p_d = clamp((p - 0.5) * Dissolve Speed + 0.5, 0, 1)`. Normal crossfades straight RGB, All Opaque ignores alpha and outputs alpha 1, As Premult crossfades stored premultiplied RGB and clamps to alpha.
- **Highlight extraction:** pass `hi_from` extracts source highlights and pass `hi_to` extracts `to` highlights. Each uses straight RGB luminance `0.2126 R + 0.7152 G + 0.0722 B`, threshold `Glint Threshold + clip offset threshold`, selection weight `clamp((luma - threshold - 0.5 * blur) / (max(1 - threshold, 0.05) + 2 * blur), 0, 1)`, relative brightness and relative color, weighted by `(1 - p_d)` for source and `p_d` for `to`.
- **Rainbow glint:** inside `env = sin(pi * p)`, the glint reaches `Glint Size * 0.035 * min(w,h) * ((1 - Glint Shrink) + Glint Shrink * env)`, multiplied by Rel From Size / Rel To Size, per-axis sizes and brightnesses. Four axes (X, Y, both diagonals, optionally swapped) are sampled on two sides at radial fractions 0.28, 0.62 and 0.96. Per-channel shifts are `Shift Out * max(1 + 0.35 * shift, 0.05)` with shift = Shift Red for red, `0.5 * (Shift Red + Shift Blue)` for green and Shift Blue for blue, producing rainbow spectral separation. A centre glow tap is added from both highlight buffers.
- **Combine:** glint RGB is scaled by `env * Glint Brightness * 0.13 * Glint Scale Colors` and added to the base dissolve. Opacity follows the standard Normal / All Opaque / As Premult rules; `Affect Alpha` scales the added alpha from the brightest glint channel. `Expand Borders` only disables the explicit frame mask (taps still read the pass buffers at the output frame).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition | Progress (Dissolve Percent) - Transition ratio 0..1. Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Transition | Transition Dir - Dissolve Off to Bg transitions from source to to; Dissolve On from Bg reverses from to to source. |
| auto_trans | bool | false | bool | Transition | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1). |
| dissolve_speed | float | 3 | 1..10 | Transition | Dissolve Speed - Speed of the clip dissolve. 1 spreads the mix across the whole transition; higher values finish the clip crossfade sooner while the glint still pulses over the full transition. |
| glint_brightness | float | 1.5 | 0..16 | Glint | Glint Brightness - Maximum brightness of the glint at the middle of the transition. |
| glint_threshold | float | 0.7 | 0..2 | Glint | Glint Threshold - Highlights brighter than this luminance generate glints. 0.9 restricts glints to the brightest spots; 0 glints every non-black area. |
| glint_threshold_blur | float | 0.0896 | 0..1 | Glint | Glint Threshold Blur - Softens highlight selection and widens the transition band around the threshold to suppress speckle glints. |
| glint_scale_colors | color | #ffffff | color | Glint | Glint Scale Colors - Scales the RGB color of all glint rays. |
| brightness_x | float | 1 | 0..8 | Glint | Brightness X - Scales the brightness of the horizontal glint rays. |
| brightness_y | float | 1 | 0..8 | Glint | Brightness Y - Scales the brightness of the vertical glint rays. |
| brightness_diag1 | float | 1 | 0..8 | Glint | Brightness Diag1 - Scales the brightness of the top-right to bottom-left diagonal glint rays. |
| brightness_diag2 | float | 1 | 0..8 | Glint | Brightness Diag2 - Scales the brightness of the top-left to bottom-right diagonal glint rays. |
| glint_size | float | 2 | 0..8 | Glint | Glint Size - Maximum size of the glint at the middle of the transition. |
| glint_shrink | float | 0.8 | 0..1 | Glint | Glint Shrink - Fraction by which the glint size is reduced at the beginning and end of the transition. |
| size_x | float | 1 | 0..4 | Glint | Size X - Scales the length of the horizontal glint rays. |
| size_y | float | 1 | 0..4 | Glint | Size Y - Scales the length of the vertical glint rays. |
| size_diag1 | float | 0.75 | 0..4 | Glint | Size Diag1 - Scales the length of the top-right to bottom-left diagonal rays. |
| size_diag2 | float | 0.75 | 0..4 | Glint | Size Diag2 - Scales the length of the top-left to bottom-right diagonal rays. |
| shift_out | float | 1 | -4..4 | Rainbow | Shift Out - Shifts the glint rays outwards from their source highlights relative to glint size; 0 collapses the rays to the centre glow. |
| shift_red | float | 0.3 | -4..4 | Rainbow | Shift Red - Shifts the red component of the glint rays in or out relative to blue; green stays centred between red and blue for a full spectrum. |
| shift_blue | float | -0.3 | -4..4 | Rainbow | Shift Blue - Shifts the blue component of the glint rays in or out relative to red and green. |
| rel_from_brightness | float | 1 | 0..8 | From Glint | Rel From Brightness - Relative brightness of the glint generated from the source/From clip. |
| rel_from_size | float | 1 | 0..8 | From Glint | Rel From Size - Relative size of the glint generated from the source/From clip. |
| from_offset_threshold | float | 0 | -1..2 | From Glint | From Offset Threshold - Extra threshold offset applied to the source/From highlight extraction. |
| rel_from_color | color | #ffffff | color | From Glint | Rel From Color - Relative RGB color for the glint generated from the source/From clip. |
| rel_to_brightness | float | 1 | 0..8 | To Glint | Rel To Brightness - Relative brightness of the glint generated from the to/incoming clip. |
| rel_to_size | float | 1 | 0..8 | To Glint | Rel To Size - Relative size of the glint generated from the to/incoming clip. |
| to_offset_threshold | float | 0 | -1..2 | To Glint | To Offset Threshold - Extra threshold offset applied to the to/incoming highlight extraction. |
| rel_to_color | color | #ffffff | color | To Glint | Rel To Color - Relative RGB color for the glint generated from the to/incoming clip. |
| affect_alpha | float | 1 | 0..4 | Output | Affect Alpha - Scales how much opacity the brightest glint channel adds to output alpha. |
| expand_borders | bool | false | bool | Output | Expand Borders - Off: glints are clipped at the frame boundary. On: out-of-frame glint taps are masked to zero and all reads stay inside the output frame. |
| swap_diagonals | bool | false | bool | Glint | Swap Diagonals - Flips the two diagonal glint axes vertically for a consistent look. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Output | Opacity - All Opaque ignores input alpha and outputs alpha 1; Normal processes straight RGBA and outputs premultiplied RGBA; As Premult blends stored premultiplied RGB and clamps RGB to alpha. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) that ends the transition. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_default | 25% with default rainbow glint. |
| half_defaults | 50% midpoint with documented default rainbow glint. |
| half_rainbow_wide | 50% with a wide spectral spread (Shift Out 1.5, Shift Red 0.9, Shift Blue -0.9). |
| half_soft_sparkles | 50% with a high threshold and softer highlight selection for isolated sparkles. |
| half_magenta_cyan | 50% with magenta-to-cyan chromatic rays and tinted glints. |
| three_quarter_fast | 75% with snappier clip mix (Dissolve Speed 6) and horizontally stretched rays. |
| reverse_half | 50% with reversed transition direction. |
| full | 100%: exact to output. |

## Caps, approximations and limits

- **Bounded taps:** 2 highlight passes; final glint accumulation reads at most 4 axes x 2 sides x 3 radial taps x 3 channels x 2 clips = 144 nearest pass samples plus 6 centre reads per active pixel. Loops are fixed-bound (4 axes, 2 sides, 3 taps); no state, no unbounded loops, no dependencies. Exact early-outs skip all glint work at effective progress 0 or 1.
- **Clean-room approximations:** the official documentation lists the controls and external behavior but not the internal kernel. This implementation uses three radial taps per ray, a gain of 0.13, `sin(pi*p)` for the rise/fall envelope, straight-RGB luminance highlight extraction, and nearest-neighbour pass sampling only. Highlight scatter is read from pass buffers, so glints only form around highlights that remain inside the output frame.
- **Rainbow model:** per-channel radial scaling shifts red, green and blue ray extents; exact Sapphire spectral dispersion is not documented and is approximated by linear 0.35 x shift factors.
- **Not implemented:** shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO), host on-screen widgets (Show Glint Size), and true transparent border expansion beyond the output dimensions.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
