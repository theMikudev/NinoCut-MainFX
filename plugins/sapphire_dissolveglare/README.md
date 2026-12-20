# DissolveGlare

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolveglare` (clean-room remake of Boris FX Sapphire 2027 **DissolveGlare**, `S_DissolveGlare`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Dissolve Off to Bg** (default): 0 = source, 1 = `to`; **Dissolve On from Bg** reverses. **Auto Trans** uses `frame/(duration*fps-1)`. Exact effective-progress early-outs: `p <= 0` returns source RGBA unchanged and `p >= 1` returns `to` RGBA unchanged.
- **Dissolve Speed** (1..10, default 3): `p_d = clamp((p - 0.5) * speed + 0.5, 0, 1)`. Glares use the full-transition pulse `env = sin(pi * p)`.
- **Highlight extraction (hi pass):** the blended base color is computed in straight RGB; per channel `hi_c = c * clamp((c - Threshold - AddColor_c) / (max(1 - Threshold, 0.05) + 2 * soft), 0, 1)` where `soft = Threshold Blur`. Alpha highlights are `clamp((a - Threshold)/denom, 0, 1) * a`. `Glare From Alpha` interpolates RGB highlights toward white alpha highlights.
- **Threshold smoothing (bright pass):** when Threshold Blur > 0 the highlight buffer is also smoothed by a bounded 5-tap cross (centre 0.4, four neighbours 0.15) with radius `6 * Threshold Blur * min(w,h)/540`; otherwise it copies the highlight buffer.
- **Glare accumulation (glare pass):** base radius `R = max(Size * 0.05 * min(w,h) * (0.25 + 0.75 * env), 0.5)`. Halo: 6 samples around the outer ring at Radius R (vertical scaled by Rel Height) plus 4 samples on an inner ring at 0.45 R, with style-specific outer/inner weights: Soft Halo (1.0 / 0.55), Star Burst (0.35 / 0.15), Anamorphic (0.5 / 0.0), Cross Flare (0.3 / 0.1), Ring Halo (1.3 / -0.6, hollow centre), Wide Burst (0.3 / 0.1). Rays: 4 directions at `Rotate + k*90 deg`, 2 radial taps at 0.35 and 0.85 of `R * Rays Length` with weights 0.7 and 0.35. Style ray weights: Soft Halo 0.22, Star Burst 1.0, Anamorphic horizontal 1.5 / vertical 0.15, Cross Flare 1.0, Ring Halo 0.15, Wide Burst 0.75; multiplied by Rays Num Scale, a per-direction constant (0.65..1.0), and the Rays Thickness factor `0.5*min(th,2) + 0.5*min(th,1)`.
- **Colour and tone:** accumulated glare is scaled by `env * Brightness * 0.35`, then Scale Colors, then Saturation around Rec.709 luma, then Hue Shift implemented as a Rodrigues rotation of RGB around the neutral (1,1,1) axis (1 revolution = 360 degrees).
- **Blur / Res:** `Blur Glare` applies a bounded 5-tap cross blur (centre 0.4, neighbours 0.15) with radius `3 * Blur Glare * min(w,h)/540` before combining. `Glare Res` does not reduce glare render resolution in this clean-room implementation; Half/Quarter add 0.4 / 0.85 of extra smoothing radius instead.
- **Expand Borders:** output dimensions stay the same; when enabled, glare taps outside the frame contribute zero instead of clamping to the border pixel.
- **Combine / Opacity:** `Convolve` off adds glare (base + glare); on uses screen-like base + glare*(1 - base). `Affect Alpha` adds `clamp(max(glare RGB), 0, 1) * Affect Alpha` to base alpha. Normal premultiplies straight base RGB, All Opaque outputs alpha 1, As Premult uses stored premultiplied base RGB; RGB is clamped to output alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Progress (Dissolve Percent) - Transition ratio 0..1. Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | "Dissolve Off to Bg" | Dissolve Off to Bg, Dissolve On from Bg | Transition Dir - Dissolve Off to Bg transitions from source to to; Dissolve On from Bg reverses from to to source. |
| auto_trans | bool | false | bool | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1). |
| dissolve_speed | float | 3 | 1..10 | Dissolve Speed - Speed of the clip dissolve. 1 spreads it over the whole effect; higher finishes the clip mix sooner while glares still rise and fall over the full transition. |
| size | float | 2.4 | 0..12 | Size - Scales the size of the glares. Clean-room base radius is Size * 0.05 * min(w,h) * (0.25 + 0.75 * envelope). |
| rel_height | float | 1 | 0.05..8 | Rel Height - Scales the vertical dimension of the glares, making them elliptical instead of circular. |
| glare_style | enum | "Soft Halo" | Soft Halo, Star Burst, Anamorphic, Cross Flare, Ring Halo, Wide Burst | Style - Clean-room glare style: Soft Halo, Star Burst, Anamorphic (horizontal rays), Cross Flare, Ring Halo or Wide Burst. |
| convolve | bool | false | bool | Convolve - Off: add glare to the dissolved base. On: screen-like convolve blend base + glare * (1 - base), reducing hard clipping. |
| threshold | float | 0.5 | 0..2 | Threshold - Highlights are extracted from locations brighter than this value per channel; 0.9 extracts only the brightest spots, 0 extracts every non-black area. |
| threshold_add_color | color | "#000000" | bool | Threshold Add Color - Raises the extraction threshold per channel to reduce glares generated by a specific colour. |
| threshold_blur | float | 0 | 0..1 | Threshold Blur - 0..1: widens the highlight threshold ramp (softening and slightly darkening glares) and, when above 0, applies a bounded 5-tap cross smoothing to the highlight buffer. |
| brightness | float | 3 | 0..20 | Brightness - Scales the brightness of all glares. |
| scale_colors | color | "#ffffff" | bool | Scale Colors - Scales the RGB color of the glares. |
| saturation | float | 1 | -2..8 | Saturation - Scales glare color saturation around luma; 0 gives monochrome glares. |
| rotate | float | 0 | -360..360 | Rotate - Rotates halo angles and ray directions in degrees. |
| rays_num_scale | float | 1 | 0..4 | Rays Num Scale - Increases or decreases ray energy/count weighting; 0 disables ray samples. |
| rays_length | float | 1 | 0..4 | Rays Length - Scales radial ray sample distances without changing halo size. |
| rays_thickness | float | 1 | 0..4 | Rays Thickness - Scales ray thickness/energy weighting; 0 disables rays. |
| blur_glare | float | 0 | 0..2 | Blur Glare - Bounded 5-tap cross smoothing radius applied to the glare before combining. |
| hue_shift | float | 0 | -2..2 | Hue Shift - Rotates glare hue around the neutral luma axis, in revolutions (1 = full 360 degree rotation). |
| glare_res | enum | "Full" | Full, Half, Quarter | Glare Res - Full: no extra smoothing. Half/Quarter: apply a mild extra glare smoothing approximation instead of rendering glares at lower resolution. |
| affect_alpha | float | 1 | 0..4 | Affect Alpha - Scales how much opacity the brightest glare channel adds to output alpha. |
| glare_from_alpha | float | 0 | 0..1 | Glare From Alpha - 0 extracts glares from RGB, 1 from the alpha channel (white, colourless highlights); intermediate values interpolate. |
| expand_borders | bool | false | bool | Expand Borders - Off: glare taps clamp at the frame edge. On: glare taps outside the frame are treated as transparent (zero) for softer borders; output dimensions stay the same. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity - All Opaque ignores input alpha and outputs alpha 1; Normal processes straight RGBA and outputs premultiplied RGBA; As Premult processes stored premultiplied RGBA. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) that ends the transition. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| half_defaults | 50% midpoint with default Soft Halo glare (Size 2.4, Threshold 0.5, Brightness 3). |
| half_star_burst | 50% Star Burst rays with slightly smaller size and warm tint. |
| half_anamorphic | 50% horizontal Anamorphic flare with stretched Width via Rel Height low. |
| half_ring_halo | 50% Ring Halo with high threshold and soft threshold blur. |
| half_cross_screen | 50% Cross Flare with Screened convolve combination and hue shift. |
| quarter_soft | 25% early soft glare with reduced size and brightness. |
| three_quarter_wide | 75% late Wide Burst glare with threshold add colour suppressing green. |
| reverse_half | 50% with reversed transition direction. |
| full | 100%: exact to output. |

## Caps, approximations and limits

- Four passes (`hi`, `bright`, `glare`, final `shader`), no state, fixed loops only. Glare pass performs at most 10 halo samples (6 outer + 4 inner) and 8 ray samples (4 directions x 2 taps), i.e. 18 spatial samples (54 pass-channel reads) per pixel; final blur at most 5 glare samples per channel. At exact 0/1 early-outs the final shader returns source/to immediately and `hi`/`glare` skip extraction/accumulation.
- This is a clean-room glare approximation: the glare is synthetic radial sampling of a thresholded highlight buffer rather than Sapphire's full glare/convolution engine; small highlights produce soft cross/ring flares instead of exact star-ray kernels. `Rel Height` stretches halo/ray offsets vertically.
- Clean-room choices: per-channel threshold formula, 6 named styles replacing the numeric Style/glare-table system, 0.05*min(w,h) base radius, 0.35 accumulation gain, 5-tap cross blur for threshold/glare, Glare Res as extra smoothing, screen-like Convolve blend, and neutral-axis hue rotation that does not preserve Rec.709 luma exactly.
- `Expand Borders` cannot enlarge the output because output dimensions are `same`; it zeroes out-of-frame glare taps to soften borders instead of adding transparent border padding.
- Not implemented: shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO), external `s_glares.text` custom glare tables, and on-screen Show Size widget.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
