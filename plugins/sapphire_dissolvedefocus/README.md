# DissolveDefocus

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvedefocus` (clean-room remake of Boris FX Sapphire 2027 **DissolveDefocus**, `S_DissolveDefocus`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Dissolve Off to Bg** (default): the outgoing source is sharp at 0 and defocuses as it fades out with radius `Defocus Width * 0.01 * min(w,h) * Defocus Rel From * p`; the incoming `to` clip starts defocused and sharpens as it fades in with radius `Defocus Width * 0.01 * min(w,h) * Defocus Rel To * (1-p)`. Each radius is capped at 25% of the min frame dimension. **Dissolve On from Bg** reverses the roles. **Auto Trans** uses `frame/(duration_frames-1)`.
- Early-outs: `p <= 1e-6` returns source; `p >= 1-1e-6` returns `to` (unless Show Shape is on).
- **Show Shape** bypasses the transition and renders the iris shape centred in the frame (radius `clamp(Defocus Width * 0.04, 0.02, 0.45) * min(w,h)`, scaled vertically by Rel Height, rotated by Rotate) as a grey-scale mask with alpha 1; Bokeh slightly darkens the centre region.
- Defocus uses a bounded **5-tap cross kernel** per clip: one centre tap plus four ring taps at angles `Rotate + k*90 deg`, at radius `R * iris_r(angle)` with vertical component scaled by **Rel Height**. `iris_r` is 1 for Circle; for 3..8-sided shapes it is the radial distance to the regular polygon blended toward 1 by `clamp(Roundness, 0, 1)`; Roundness < 0 lengthens vertices (star), Roundness > 1 shortens corners (flowery).
- Tap weights: centre `wc = 1 + Bokeh * (Bokeh >= 0 ? 0.8 : -1.5)`, each ring tap `wr = 1 - Bokeh * 0.1`; weights are accumulated and normalized. Positive Bokeh favours the centre (softer edge), negative Bokeh drives `wc` negative for a ring-like defocus. **Lens Noise** multiplies each tap weight by `max(0, 1 + 0.8 * lens_noise * (noise2(...) - 0.5))` at `Noise Freq` / `Noise Freq Rel X` / `Noise Seed`.
- **Use Gamma** (`g = clamp(use_gamma, 0.1, 4)`) averages tap RGB in a power-law space (`pow(c, g)`, result `pow(avg, 1/g)`). **Boost Highlights** multiplies each tap by `1 + boost * hlw`, where `hlw = clamp((luma - threshold)/(1 - threshold), 0, 1)` for threshold < 1 and `max(luma - threshold, 0)` otherwise. **Brightness** multiplies the mixed RGB.
- **Edge Mode** applies per tap to both clips: Transparent = zero outside the image, Repeat = wrap, Reflect = mirror. **Opacity**: Normal (default) unpremultiplies taps, blurs straight RGBA and outputs premultiplied RGBA; All Opaque ignores input alpha and outputs alpha 1; As Premult blurs stored premultiplied RGBA directly and keeps `0 <= RGB <= A`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Progress (Dissolve Percent) - Transition ratio 0..1 (Sapphire's documented Dissolve Percent range). Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Transition Dir - Dissolve Off to Bg: transition from source (foreground) to to (background). Dissolve On from Bg: reverse direction, from to to source. |
| auto_trans | bool | false | bool | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1) across the rendered sequence. |
| defocus_width | float | 0.8 | 0..10 | Defocus Width - Width of the defocus. Clean-room radius is 1% of the min frame dimension per unit (combined radius capped at 25% per clip). |
| defocus_rel_from | float | 1 | 0..4 | Defocus Rel From - Scales the defocus applied to the outgoing first/source clip as it fades out; 0 fades out with no defocus. |
| defocus_rel_to | float | 1 | 0..4 | Defocus Rel To - Scales the defocus applied to the incoming second/to clip as it fades in; 0 fades in with no defocus. |
| rel_height | float | 1 | 0.01..8 | Rel Height - Relative height of the iris shape; values other than 1 stretch circles into ellipses. |
| shape | enum | Circle | Circle, 3 sides, 4 sides, 5 sides, 6 sides, 7 sides, 8 sides | Shape - Simulated camera iris shape: round circle, or a polygon with 3..8 sides. |
| show_shape | bool | false | bool | Show Shape - Show the iris shape (centred, scaled to 4% of min frame dimension per Defocus Width unit) instead of the defocused image. |
| roundness | float | 0 | -1..2 | Roundness - 1 = circle, 0 = flat-sided polygon. Below 0 pushes vertices outward into a star; above 1 squeezes corners inward into a flowery shape. No effect for Circle. |
| rotate | float | 0 | -360..360 | Rotate - Rotates the iris shape and ring taps. |
| bokeh | float | 0 | -1..1 | Bokeh - Positive softens the outer edge of the iris; negative darkens the centre of the kernel for a ring-like defocus. |
| lens_noise | float | 0 | 0..4 | Lens Noise - Adds noise to the iris tap weights, dirtying the defocus. |
| noise_freq | float | 40 | 0.01..200 | Noise Freq - Spatial frequency of the lens noise. |
| noise_freq_rel_x | float | 1 | 0.01..16 | Noise Freq Rel X - Relative horizontal frequency of the lens noise. |
| noise_seed | float | 0.123 | 0..1000 | Noise Seed - Seed for the lens noise. |
| use_gamma | float | 1 | 0.1..4 | Use Gamma - Values above 1 preserve highlight brightness through the defocus (taps are averaged in a power-law space and converted back). |
| boost_highlights | float | 0 | 0..4 | Boost Highlights - Brightens pixels above Highlight Threshold before defocus. |
| highlight_threshold | float | 0.9 | 0..2 | Hilight Threshold - Minimum luma for highlights boosted by Boost Highlights. |
| brightness | float | 1 | 0..4 | Brightness - Scales the brightness of the result. |
| edge_mode | enum | Reflect | Transparent, Repeat, Reflect | Edge Mode - Out-of-bounds access for kernel taps: Transparent (zero), Repeat (wrap) or Reflect (mirror). |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity - All Opaque ignores input alpha and outputs alpha 1; Normal processes straight RGBA and outputs premultiplied RGBA; As Premult processes stored premultiplied RGBA. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) that starts defocused and comes into focus as Progress advances. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter_default | 25% with default circular defocus (Defocus Width 0.8). |
| half_defaults | 50% with documented default settings. |
| half_hex_bokeh | 50% hexagonal iris rotated 15 degrees with ring-like negative bokeh. |
| half_triangle_ellipse | 50% triangular iris stretched vertically (Rel Height 1.5). |
| half_highlights | 50% with gamma highlight preservation and boosted highlights. |
| half_soft_wide | 50% wider softer defocus with positive bokeh. |
| three_quarter | 75% with default circular defocus. |
| reverse_half | Reverse direction at 50%. |
| show_pentagon | Show Shape preview of a 5-sided iris. |
| full | 100%: to only. |

## Caps, approximations and limits

- Bounded 5-tap kernel per clip (10 taps total, each tap 4 nearest channel reads = at most 40 channel reads/pixel), two fixed 5-iteration loops, no multipass buffers and no radius-dependent tap loops. Optional Lens Noise adds 10 `noise2` calls/pixel. Written for NinoCut 1.8.0 fuel safety; exact endpoints early-out (Show Shape performs no input reads).
- The 5-tap kernel is a clean-room approximation of Sapphire's large iris convolution: it produces a compact soft bokeh with at most four ring directions, no diagonal mid-ring taps and possible ghosting at large widths. Hexagon/star/flower shapes modulate the four ring taps only; Show Shape displays the fuller radial shape. Smooth shading is not identical to a true disc/polygon convolution.
- Clean-room choices: radius scale (1% min frame dimension per unit), 25% radius cap, 4% Show Shape scale, bokeh centre/ring weight formulas, polygon radial blend and roundness factors, noise coordinate scale, highlight normalization, gamma applied to RGB only.
- Not implemented: shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO) and on-screen widgets. In As Premult opacity mode the gamma and highlight operations act on premultiplied RGB; with Normal/All Opaque they act on straight RGB.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
