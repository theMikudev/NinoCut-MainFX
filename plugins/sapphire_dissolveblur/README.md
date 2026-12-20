# DissolveBlur

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolveblur` (clean-room remake of Boris FX Sapphire 2027 **DissolveBlur**, `S_DissolveBlur`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

Sapphire describes DissolveBlur as blurring each clip during the transition: the first clip is blurred and faded out while the second clip is unblurred and faded in. NinoCut implements this as a clean-room blur-dissolve:

- **Progress** runs **0..1** (Sapphire's documented *Dissolve Percent* range). **Dissolve Off to Bg** (default) maps progress `c` to the amount of `to`: outgoing source contributes `1-c`, incoming `to` contributes `c`. **Dissolve On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of the manual Progress parameter.
- At the transition (`0 < c < 1`), the outgoing source is sampled with blur strength proportional to `c * Blur Rel From` (starts sharp, blurs as it fades out); the incoming `to` is sampled with blur strength proportional to `(1-c) * Blur Rel To` (starts blurred, becomes sharp as it fades in). Setting **Blur Rel From** or **Blur Rel To** to 0 fades that clip without blur. At exact 0/1 the result early-outs to the raw source or `to` (sharp).
- **Blur Amount** (default 2 per docs, 0..10 in NinoCut) and **Blur Rel** X/Y set per-axis blur radius as a fraction of the frame: `r_x = 0.01 * min(Blur Amount * Rel X * Rel From/To * c or (1-c), 10) * width`, and likewise for Y with height. The combined scale per axis is capped at 10% of the frame dimension.
- **Blur Filter** selects the 1D tap weights of the bounded 5-tap cross:
  - Box: center 1, sides 1 (with both axes active each of the 5 taps has weight 1/5; one axis active 1/3 each; neither active center 1).
  - Triangle: center 2, sides 1 (both axes 1/3 center and 1/6 per axial tap; one axis 1/2 center and 1/4 per side).
  - Gauss: center 1, sides `exp(-0.9) = 0.40656966` (both axes about 0.3808 center and 0.1548 per axial tap; one axis about 0.5516 center and 0.2242 per side).
- **Opacity**:
  - **Normal**: straight RGBA is unpremultiplied per tap, blurred and mixed, then premultiplied by the mixed alpha.
  - **All Opaque**: input alpha is ignored (alpha treated as 1) and output alpha is 1.
  - **As Premult**: stored premultiplied RGBA is blurred and mixed directly; output satisfies `0 <= RGB <= A`.
- Early-outs: effective mask 0 returns the source unchanged; mask 1 returns `to` unchanged.

### Documented default [1, 0]

Boris FX's DissolveBlur page documents `Blur Rel` default as **[1 0]** (X=1, Y=0), i.e. horizontal-only blur, unlike most Sapphire blur effects which default to [1 1]. NinoCut keeps the documented default literally; use `blur_rel: [1, 1]` for a 2D blur (several presets do).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition ratio (Sapphire Dissolve Percent, 0..1). |
| transition_dir | enum | "Dissolve Off to Bg" | Dissolve Off to Bg, Dissolve On from Bg | Transition direction. |
| auto_trans | bool | false | bool | Ramp automatically from frame position instead of Progress. |
| blur_amount | float | 2 | 0..10 (% of frame per unit) | Scales blur width; NinoCut caps the combined per-axis radius at 10% of the frame dimension. |
| blur_rel | vec2 | [1, 0] | components clamped 0..4 | Relative horizontal/vertical blur widths (documented default [1, 0] = horizontal-only; [1,1] = 2D). |
| blur_rel_from | float | 1 | 0..4 (x) | Blur scale for the outgoing source clip; 0 fades out with no blur. |
| blur_rel_to | float | 1 | 0..4 (x) | Blur scale for the incoming to clip; 0 fades in with no blur. |
| blur_filter | enum | "Gauss" | Box, Triangle, Gauss | Blur tap-weight shape. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity/alpha handling. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip that fades in while unblurring. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter_2d | 25% with 2D Gaussian blur (Blur Amount 4, [1,1]). |
| half_defaults | 50% using documented default blur settings (horizontal-only Gauss, amount 2). |
| half_2d_gauss | 50% 2D Gaussian blur, both clips blurred. |
| half_box_horizontal | 50% horizontal Box blur (amount 6). |
| three_quarter_triangle | 75% 2D Triangle blur, only the outgoing clip blurred (Blur Rel To 0). |
| on_from_bg_quarter | Reverse direction at 25% (75% to) with 2D Gauss. |
| half_all_opaque | 50% 2D Gauss with All Opaque opacity. |
| full | 100%: to only. |

## Caps, approximations and limits

- **Bounded 5-tap cross blur** per clip in a single direct shader (center + 2 horizontal neighbors when X radius > 0 + 2 vertical neighbors when Y radius > 0). With default `blur_rel=[1,0]` only 3 taps per clip are active; a full 2D blur uses 5 taps per clip (10 taps, 4 nearest channel lookups each = 40 input reads/pixel). No multipass blur and no width-dependent tap loops.
- The 5-tap cross is a clean-room approximation of Sapphire's large-kernel Box/Triangle/Gauss filters: it gives a compact soft blur at moderate widths but has no diagonal taps and can show discrete ghosting at the 10% radius cap. Filter weights differ only in center/side balance.
- Tap sampling uses nearest filtering (`filter=0`) for fuel efficiency, so small radii on small frames snap to whole-pixel offsets.
- Sapphire's exact blur radius formula, unit scale and animated blur ramp are not published; radius scaling, per-clip blur weighting (c and 1-c), filter weights and Opacity workspace math are NinoCut clean-room choices.
- Shared Sapphire Mocha mask/tracking, motion blur, OCIO and Load/Save Preset framework controls are not implemented.
- Single pass, no loops other than two fixed 5-iteration tap loops. All arithmetic deterministic f32.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
