# DissolveGlint

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolveglint` (clean-room remake of Boris FX Sapphire 2027 **DissolveGlint**, `S_DissolveGlint`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Dissolve Off to Bg** (default): 0 = source, 1 = `to`; **Dissolve On from Bg** reverses. **Auto Trans** uses `frame/(duration*fps-1)`. Exact effective-progress early-outs: `p <= 0` returns source RGBA unchanged and `p >= 1` returns `to` RGBA unchanged.
- **Dissolve Speed** (1..10, default 3): `p_d = clamp((p - 0.5) * speed + 0.5, 0, 1)`. The outgoing (From) glint is weighted by `1 - p_d`, the incoming (To) glint by `p_d`; both pulse with `env = sin(pi * p)` across the whole transition.
- **Highlight pass (`hi`):** both clips are unpremultiplied to straight RGB. For each clip, `luma = 0.2126 R + 0.7152 G + 0.0722 B`, effective threshold is `max(Glint Threshold + clip Offset Threshold, 0)`, and `w = clamp((luma - threshold - 0.5 * soft) / (max(1 - threshold, 0.05) + 2 * soft), 0, 1)` where `soft = Glint Threshold Blur`. This is a smooth luma threshold that softens/darkens near-threshold glints; it does not spatially blur the source. The buffer stores `from_rgb * Rel From Color * Rel From Brightness * (1 - p_d) * w_from + to_rgb * Rel To Color * Rel To Brightness * p_d * w_to`.
- **Glint accumulation:** glint radius is `L = Glint Size * 0.035 * min(w,h) * ((1 - Glint Shrink) + Glint Shrink * env) * mix(Rel From Size, Rel To Size, p_d)`. The centre reads one highlight sample. Then 4 axes (horizontal, vertical, Diag1 top-left to bottom-right, Diag2 top-right to bottom-left) are sampled on both sides at radial fractions 0.38 and 0.82 of the axis length, with weights 0.75 and 0.38. Axis size and brightness multiply the reach/weight (`Size X/Y/Diag1/Diag2`, `Brightness X/Y/Diag1/Diag2`). Red, green and blue channels sample at their own reach scaled by `Size Red/Green/Blue` (defaults 0.5 / 1 / 1.5), producing chromatic glint rays. That is 4 axes x 2 sides x 2 taps = 16 spatial positions (48 pass-channel reads) plus the centre per pixel.
- **Swap Diagonals:** mirrors the vertical component of both diagonal axes, swapping Diag1 and Diag2 directions.
- **Tone:** accumulated glint is multiplied by `env * Glint Brightness * 0.10` and then by `Glint Scale Colors`.
- **Expand Borders:** output dimensions stay the same; when enabled, ray samples outside the frame are treated as zero instead of clamping to the border pixel.
- **Combine / Opacity:** glint RGB is added to the base dissolve. `Affect Alpha` adds `clamp(max(glint RGB), 0, 1) * Affect Alpha` to base alpha. Normal premultiplies straight base RGB plus glint; All Opaque outputs alpha 1; As Premult uses stored premultiplied base RGB; output RGB is always clamped to output alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Progress (Dissolve Percent) - Transition ratio 0..1. Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | "Dissolve Off to Bg" | Dissolve Off to Bg, Dissolve On from Bg | Transition Dir - Dissolve Off to Bg transitions from source to to; Dissolve On from Bg reverses from to to source. |
| auto_trans | bool | false | bool | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1). |
| dissolve_speed | float | 3 | 1..10 | Dissolve Speed - Speed of the clip dissolve. 1 spreads it over the whole effect; higher finishes the clip mix sooner while glint ramp-up/ramp-down still spans the full transition. |
| glint_brightness | float | 1.5 | 0..16 | Glint Brightness - Maximum brightness of the glint at the midpoint of the transition. |
| glint_threshold | float | 0.7 | 0..2 | Glint Threshold - Glints are generated from clip locations whose luma is brighter than this value; 0.9 restricts to the brightest spots, 0 enables every non-black area. |
| glint_threshold_blur | float | 0.0896 | 0..1 | Glint Threshold Blur - Widens the smooth luma threshold transition to soften glints and suppress small speckles; higher values darken near-threshold glints. |
| glint_scale_colors | color | "#ffffff" | bool | Glint Scale Colors - Scales the RGB color of the glints. |
| brightness_x | float | 1 | 0..8 | Brightness X - Scales the brightness of the horizontal glint rays. |
| brightness_y | float | 1 | 0..8 | Brightness Y - Scales the brightness of the vertical glint rays. |
| brightness_diag1 | float | 1 | 0..8 | Brightness Diag1 - Scales the brightness of diagonal rays from top left to bottom right. |
| brightness_diag2 | float | 1 | 0..8 | Brightness Diag2 - Scales the brightness of diagonal rays from top right to bottom left. |
| glint_size | float | 2 | 0..8 | Glint Size - Maximum glint radius (in min frame dimension units of 0.035) at the midpoint of the transition. |
| glint_shrink | float | 0.8 | 0..1 | Glint Shrink - Fraction by which the glint size is reduced at the beginning and end of the transition. |
| size_x | float | 1 | 0..4 | Size X - Scales the length of horizontal glint rays. |
| size_y | float | 1 | 0..4 | Size Y - Scales the length of vertical glint rays. |
| size_diag1 | float | 0.75 | 0..4 | Size Diag1 - Scales the length of diagonal rays from top left to bottom right. |
| size_diag2 | float | 0.75 | 0..4 | Size Diag2 - Scales the length of diagonal rays from top right to bottom left. |
| size_red | float | 0.5 | 0..4 | Size Red - Scales the length of the red ray component; unequal RGB sizes tint glint rays along their length. |
| size_green | float | 1 | 0..4 | Size Green - Scales the length of the green ray component. |
| size_blue | float | 1.5 | 0..4 | Size Blue - Scales the length of the blue ray component. |
| rel_from_brightness | float | 1 | 0..4 | Rel From Brightness - Relative brightness of the glint generated from the outgoing source clip. |
| rel_from_size | float | 1 | 0..4 | Rel From Size - Relative size scale for the outgoing clip; folded into the effective glint size as a dissolve-weighted mix with Rel To Size. |
| from_offset_threshold | float | 0 | -2..2 | From Offset Threshold - Extra threshold added to Glint Threshold for the outgoing source clip (negative includes dimmer highlights). |
| rel_from_color | color | "#ffffff" | bool | Rel From Color - Relative RGB color of the glint on the outgoing clip. |
| rel_to_brightness | float | 1 | 0..4 | Rel To Brightness - Relative brightness of the glint generated from the incoming to clip. |
| rel_to_size | float | 1 | 0..4 | Rel To Size - Relative size scale for the incoming clip; folded into the effective glint size as a dissolve-weighted mix with Rel From Size. |
| to_offset_threshold | float | 0 | -2..2 | To Offset Threshold - Extra threshold added to Glint Threshold for the incoming to clip. |
| rel_to_color | color | "#ffffff" | bool | Rel To Color - Relative RGB color of the glint on the incoming clip. |
| affect_alpha | float | 1 | 0..4 | Affect Alpha - Scales how much opacity the brightest glint channel adds to output alpha. |
| expand_borders | bool | false | bool | Expand Borders - Off: glint taps clamp at the frame edge. On: glint taps outside the frame are treated as transparent (zero) for softer borders; output dimensions stay the same. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity - All Opaque ignores input alpha and outputs alpha 1; Normal processes straight RGBA and outputs premultiplied RGBA; As Premult processes stored premultiplied RGBA. |
| swap_diagonals | bool | false | bool | Swap Diagonals - Flips the diagonal glint rays vertically, swapping Diag1 and Diag2 directions. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) that ends the transition. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_early | 25% early glint with default color split. |
| half_defaults | 50% midpoint with documented default glint (Brightness 1.5, Size 2, Shrink 0.8, RG/B sizes 0.5/1/1.5). |
| half_white_glint | 50% equal RGB lengths, cleaner white glint with higher brightness. |
| half_warm_from | 50% warm outgoing glint and cool incoming glint with swapped diagonals. |
| half_star_big | 50% large 6-unit glint with longer X/Y/diagonal rays and lower shrink. |
| three_quarter_incoming | 75% late transition emphasising the incoming glint with higher threshold and stronger Rel To brightness. |
| reverse_half | 50% with reversed transition direction. |
| full | 100%: exact to output. |

## Caps, approximations and limits

- One highlight pass (`hi`) plus the final shader; no state, no dynamic loops. Highlight pass reads source and to once each (8 reads/pixel). Glint accumulation has fixed nested bounds 4 axes x 2 sides x 2 taps = 16 positions; at most 48 `hi` pass-channel reads plus 3 centre reads and 8 base input reads per pixel. Exact 0/1 early-outs return source/to without any glint loop reads.
- Clean-room approximations: the glint is a synthetic four-axis 16-sample radial star over a combined highlight buffer, not Sapphire's exact ray/glint kernel; with 2 taps per side, long rays show discrete stepping. `Rel From Size` and `Rel To Size` cannot vary per clip inside the shared highlight buffer, so they are folded into the effective radius as a dissolve-weighted mix. `Glint Threshold Blur` is a soft luma ramp (with darkening) rather than a spatial blur. Hue/colour lengths are only separate per RGB component along ray reach, and highlight thresholding uses luma rather than per-channel thresholds.
- Clean-room choices: 0.035*min(w,h) base radius scale, 0.10 glint gain, 0.38/0.82 tap fractions with 0.75/0.38 weights, luma threshold formula, per-axes direction layout, and alpha = base alpha + Affect Alpha * max glint.
- `Expand Borders` cannot enlarge the output because dimensions are `same`; it zeroes out-of-frame ray taps to soften borders instead of adding transparent border padding.
- Not implemented: shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO) and on-screen Show Glint Size widget.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
