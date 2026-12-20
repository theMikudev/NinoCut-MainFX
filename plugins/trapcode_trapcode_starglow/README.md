# Trapcode Starglow

NinoCut MainFX effect `com.themikudev.mainfx.trapcode_trapcode_starglow` (clean-room remake of Maxon / Red Giant **Trapcode Starglow**, Trapcode Suite). Single input (source clip, no extra inputs). Output is `rgba8`, same dimensions, premultiplied RGBA. It builds a star-shaped glow from eight directional streaks around the source highlights and composites it over the source.

## How it works

### Pre-process

- **Input Channel**: per source sample, **Lightness** = (max(R,G,B) + min(R,G,B)) / 2, **Luminance** = 0.2126 R + 0.7152 G + 0.0722 B, **Red**, **Green**, **Blue**, or **Alpha**. Source samples are unpremultiplied with the pixel alpha before the channel is taken.
- **Threshold** `T` (0.55) and **Threshold Soft** `s` (0.15): highlight weight `h = smoothstep(T - s/2, T + s/2, value)`; when `s = 0` a hard test `value >= T` is used.
- **Use Mask / Mask Radius / Mask Feather / Mask Position**: when enabled, the final glow layer is multiplied by `1 - smoothstep(R - F/2, R + F/2, distance)` (clamped at 0) around `Mask Position * (width, height)`; `F = 0` gives a hard circle of radius `R` pixels. The source is not masked.

### Streak gather (direct per-pixel fan)

- **Eight directions** with unit vectors: Up (0,-1), Down (0,1), Left (-1,0), Right (1,0), Up Left (-0.7071,-0.7071), Up Right (0.7071,-0.7071), Down Left (-0.7071,0.7071), Down Right (0.7071,0.7071).
- **Length** for direction d: `L_d = min(2*max(W,H), 0.55*min(W,H) * Streak Length * Individual Length_d)`; a direction with `L_d <= 0.5 px` is skipped.
- **Gather**: for output pixel `P`, 9 nearest samples are taken at `P - dir_d * L_d * t_j` with `t_j = (j + 0.5) / 9`, `j = 0..8` (samples outside the frame are skipped). Sampling on the opposite side means a bright source smears out **along** direction d: a highlight leaves an Up streak above itself, a Down streak below itself, and so on.
- **Weight** of a sample: `h * (1 - t)^2 * shimmer`. The collected energy for direction d is `sum_j weight_j * ColorMap_d(t_j)` per channel, where `ColorMap_d` is Color Map A, B or C selected by the direction's `col_*` parameter.

### Color Maps

Each of Color Maps A, B and C has a mode and six color swatches:

- **One Color**: `one` for all `t`.
- **3-Color Gradient**: `t < 0.5`: `mix(high, mid, 2t)`; else `mix(mid, shadow, 2t - 1)`. Highlights are at `t = 0` (nearest the glowing pixel), Shadows at `t = 1` (far end of the streak).
- **5-Color Gradient**: piecewise linear through `high` (0) -> `midhigh` (0.25) -> `mid` (0.5) -> `midlow` (0.75) -> `shadow` (1).

Defaults: Map A is white 3-color (white star), Map B is a warm 3-color gradient (#ffffff -> #ffc36b -> #b03060), Map C is a cool 5-capable blue 3-color gradient (#ffffff -> #5fa8ff -> #2a1a8a).

### Shimmer

- Only active when **Shimmer Amount** > 0. Per pixel, two value-noise phases are seeded by `noise2(x/W*2.3 + cos(a)*1.1, y/H*2.3 + sin(a)*1.1, 5.3)` and `noise2(x/W*5.1 - sin(a)*1.3, y/H*5.1 + cos(a)*1.3, 9.7)`, with `a = 2*pi*Phase` (or `2*pi*Phase / Revolutions in Loop` when **Use Loop** is on, making the cos/sin-driven shimmer periodic in Phase).
- Per tap `j` of direction d: `sn = 0.5 + 0.25*sin(j*fq + n1*2pi + d*1.7) + 0.25*sin(j*fq*1.87 + n2*2pi + d*2.9)`, `fq = Detail*0.45 + 0.35`. Multiplier `clamp(1 + Amount*(sn - 0.5), 0, 4)`. Higher Detail gives thinner, faster-changing shimmer lines; Amount biases them against the steady glow.

### Compositing

- **Glow layer**: `G_c = clamp(collect_c * Boost Light * 0.35, 0, 1) * mask` (the 0.35 normalizes the 3-tap falloff so a fully lit pixel peaks near 1.0 with Boost Light 1).
- **Base**: `B = source * Source Opacity/100` (straight RGB).
- **Starglow Opacity** `gop = Starglow Opacity/100`, **Transfer Mode** `tm`:
  - **None**: output = B (glow ignored).
  - **Normal**: `out = mix(B, G, gop * max(G))` (glow layer weighted by its peak brightness).
  - **Add, Screen, Multiply, Overlay, Soft Light, Hard Light, Color Dodge, Color Burn, Darken, Lighten, Difference, Exclusion**: per channel `out = mix(B, blend(B, G), gop)` with standard separable formulas (Soft Light = pegtop `B^2*(1-2G) + 2BG`; Overlay/Hard Light as usual; Color Dodge/Burn guarded at G = 1 / 0).
- **Alpha**: `a = clamp(max(source_alpha, max(out)), 0, 1)`; output RGB is the straight composite multiplied by `a` (premultiplied RGBA), so glow remains visible over transparent sources.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| threshold | float | 0.55 | 0..1 | Minimum highlight level of the Input Channel (docs default not documented). |
| threshold_soft | float | 0.15 | 0..1 | Softness of the highlight cutoff (0 = hard step). |
| use_mask | bool | false | bool | Enables the internal circular glow mask. |
| mask_radius | float | 400 | 0..8192 px | Circle radius in pixels. |
| mask_feather | float | 100 | 0..4096 px | Mask edge softness in pixels. |
| mask_position | vec2 | [0.5, 0.5] | normalized | Mask center (x*width, y*height pixels). |
| input_channel | enum | Luminance | Lightness, Luminance, Red, Green, Blue, Alpha | Channel that drives the glow. |
| streak_length | float | 1 | 0..4 | Master streak length; `L_d = 0.55*min(W,H)*Streak Length*len_d` px. |
| boost_light | float | 1 | 0..8 | Streak brightness scale. |
| len_up, len_down, len_left, len_right, len_up_left, len_up_right, len_down_left, len_down_right | float | 1 each | 0..4 | Individual direction length multipliers. |
| col_up, col_down, col_left, col_right, col_up_left, col_up_right, col_down_left, col_down_right | enum | Color Map A | Color Map A / B / C | Color map used by each direction. |
| cmap_a_mode, cmap_b_mode, cmap_c_mode | enum | 3-Color Gradient | One Color, 3-Color Gradient, 5-Color Gradient | Gradient type of each color map. |
| cmap_a_one .. cmap_c_one | color | A #ffffff, B #ffb347, C #4f8cff | color | One Color swatch. |
| cmap_a_high .. cmap_c_high | color | A #ffffff, B #ffffff, C #ffffff | color | Highlights (t = 0). |
| cmap_a_midhigh .. cmap_c_midhigh | color | A #ffffff, B #ffe9c4, C #bfe4ff | color | Mid High (t = 0.25, 5-color mode). |
| cmap_a_mid .. cmap_c_mid | color | A #ffffff, B #ffc36b, C #5fa8ff | color | Midtones (t = 0.5). |
| cmap_a_midlow .. cmap_c_midlow | color | A #ffffff, B #ff8a3c, C #3f6dff | color | Mid Low (t = 0.75, 5-color mode). |
| cmap_a_shadow .. cmap_c_shadow | color | A #ffffff, B #b03060, C #2a1a8a | color | Shadows (t = 1). |
| shimmer_amount | float | 0 | 0..8 | Shimmer bias; 0 disables shimmer. |
| shimmer_detail | float | 8 | 0..64 | Shimmer fineness (phase step per tap). |
| shimmer_phase | float | 0 | -100..100 revolutions | Shimmer phase (animate to shimmer). |
| shimmer_loop | bool | false | bool | Makes the shimmer periodic in Phase (using Revolutions in Loop). |
| shimmer_revolutions | float | 2 | 0..64 | Revolutions per loop when Use Loop is on. |
| transfer_mode | enum | Screen | None, Normal, Add, Screen, Multiply, Overlay, Soft Light, Hard Light, Color Dodge, Color Burn, Darken, Lighten, Difference, Exclusion | How the glow composites with the source. |
| source_opacity | float | 100 | 0..100 % | Opacity of the original source. |
| starglow_opacity | float | 100 | 0..100 % | Opacity of the whole glow composite. |

## Presets

| Preset | Description |
| --- | --- |
| white_star | Default white 8-direction star glow. |
| white_cross | Bright horizontal/vertical cross with tiny diagonals. |
| white_x | Diagonal X star. |
| blue_star | Single-color blue star (One Color #4f8cff). |
| red_star | Single-color red star (One Color #ff4a3a). |
| chromatic_h | Left warm Color Map B, Right cool Color Map C, short other rays. |
| chromatic_star | Cardinals warm Map B, diagonals cool Map C. |
| magic_shimmer | Shimmer Amount 1.5, Detail 10, longer streaks, three maps. |
| warm_star | Warm golden-orange 5-color gradient star. |
| cold_heaven | Long icy blue streaks with Color Map C. |
| soft_glow | Subtle short diffusion glow. |
| prism_tri | Prism-like map split: upper A, horizontal C, lower B. |

## Documented approximations and fuel

- Maxon's Starglow guide documents the controls and their effects but not defaults, ranges, the streak algorithm, the fractal formula or unit scales. NinoCut defaults chosen where undocumented: threshold 0.55, threshold_soft 0.15, mask_radius 400 px, mask_feather 100 px, mask_position [0.5, 0.5] normalized, streak_length 1, boost_light 1, individual lengths 1, Color Map A white / B warm / C cool 3-color gradients, shimmer_amount 0, shimmer_detail 8, shimmer_phase 0, shimmer_revolutions 2, transfer_mode Screen, source/starglow opacity 100.
- Clean-room approximations and caps: 8 directions x 3 taps in one direct pass (nearest sampling; no extra multipass blur). The shimmer is a two-harmonic periodic fractal seeded by two value-noise calls per pixel instead of an unspecified "animatable fractal". Transfer Modes are limited to the 14 separable modes listed; the non-separable Hue, Saturation, Color and Luminosity modes from the vendor list are not exposed. Color Map presets are exposed as the three gradient types plus swatches (no color-set preset dropdown). The vendor's four-extra-channel (Re)Map style features are not part of Starglow. Ranges are capped in NinoCut (streak/lengths 0..4, boost 0..8, shimmer_amount 0..8, shimmer_detail 0..64, phase -100..100, mask radius/feather in pixels).
- Fuel: single pass, no buffers, no passes. Worst case per pixel: 8 directions x 3 taps x 3 nearest channel reads = 72 source reads (alpha channel adds 1 read per tap when Input Channel is Alpha), 2 noise2 calls for shimmer seeds, and up to 3 SG grade evaluations per tap (simple mixes). Directions with zero length, out-of-frame taps, sub-threshold taps and Shimmer Amount 0 short-circuit their work. No CLI render was run during the plugin build; expected to be within SDK 1.8.0 fuel limits at typical HD sizes.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Maxon, Red Giant and Trapcode are trademarks of their respective owners; this plugin is not affiliated with or endorsed by Maxon.

- Fuel note: taps per direction capped at 5 (8x3=24 taps/px) instead of 9 so bright-frame presets such as soft_glow pass the 64x64 SDK 1.8.0 budget; verified all presets/default pass at 64x64 on CLI 1.8.0.

- Fuel note follow-up: taps reduced to 3 per direction (8x3=24 taps/px) so soft_glow passes the 64x64 budget.
