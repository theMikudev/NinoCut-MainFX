# Reframe

NinoCut MainFX effect `com.themikudev.mainfx.universe_reframe` - clean-room remake of Maxon / Red Giant **Universe - Reframe** (Universe | Motion Graphics, catalog `fx-rg-universe-reframe`). Output: source-sized premultiplied `rgba8`.

Written from the public research notes (`research/parts/redgiant_u03.md`); no Red Giant code, binaries or presets were used. Maxon documents the controls qualitatively only, so all formulas, defaults and ranges are explicit clean-room choices.

## Behavior

**Base layer.** The optional image input `background` is stretched bilinearly over the frame as the base. If it is omitted, the original untransformed source is the base. The effect then composites a **framed copy of the source** above that base.

**Animation / timing.**
- **Manual** (default): Completion directly sets placement progress `p` (0 = full screen, 1 = placed frame). Default `p = 1` with 100% centered scale is an identity.
- **Automatic**: at time `t`, progress starts at 0 before Intro Start Time when Intro Animation is on, rises to 1 over Animation Duration, stays 1, then when Outro Animation is on and `t >= Outro Start Time`, returns from 1 to 0 over Animation Duration. Outro takes precedence if the ranges overlap.
- Placement progress is shaped by the tween: Linear, Ease In (`p^2`), Ease Out (`1-(1-p)^2`), Ease In Out (smoothstep), Overshoot (back-out, clamped to 1.08) or Bounce (piecewise ease-out bounce).
- Geometry interpolates from full frame at `p = 0` to `scale_x/scale_y` and `position` at `p = 1`. 3D rotation is multiplied by progress. Position is normalized frame center coordinates; width/height scales are percentages of the source frame, with `scale_proportional` making `scale_y` follow `scale_x`.

**Frame transform.** Frame half-extents are `(W * scaled_x / 2, H * scaled_y / 2)`. Each pixel is inverse-rotated (Z, then Y, then X) and projected with a 1200 px pinhole approximation (near-plane denominator clamped to 120 px to stay finite). This gives approximate 3D tilt/turn plus in-plane spin.

**Border.** A solid or diagonal-gradient ring is drawn outside the frame rectangle, with width in pixels and independent opacity. For gradients `g = clamp((u+v)/2 + (gradient_adjust/100 - 0.5), 0, 1)` over the outer ring, color = `mix(color_2, color_1, g)`: lower Gradient Adjust lets Border Color 2 dominate, higher emphasizes Border Color 1.

**Crop and feather.**
- Crop X / Crop Y are the visible fraction (0..100%) of the source shown inside the frame. 100% shows the whole source; tiny values grow from a thin center slice, so animating 0 -> 100 grows a dot into the full image. Source sampling is bilinear.
- X Offset / Y Offset shift the sampled image inside the frame by percent of frame size. Sampling clamps at source edges (no wrap), producing edge streaks when shifted far, matching the documented streak behavior.
- Feather fades the framed image near chosen edges. **Vertical** fades left/right edges of the frame (positive -> fades toward the right edge, negative -> toward the left edge). **Horizontal** fades top/bottom edges (positive -> bottom, negative -> top). Feather is the signed percent amount; effective fade width = `|feather|/100 * (0.25 + 1.75 * falloff/100)`, applied with smoothstep. 0 disables feather.

**Compositing.** Base -> border ring -> feathered overlay (source RGB and alpha multiplied by the feather mask), premultiplied RGBA8.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `background` | image | no | Larger base layer (`--effect-input background=<image>`), stretched bilinearly over the frame. Omitted falls back to the original source as base. |

## Parameters

| Name | Type | Default | Range | Group |
| --- | --- | --- | --- | --- |
| position | vec2 | [0.5, 0.5] | free normalized | Superimposed Picture |
| scale_x | float | 100 | 1..1000 % | Superimposed Picture |
| scale_proportional | bool | true | bool | Superimposed Picture |
| scale_y | float | 100 | 1..1000 % | Superimposed Picture |
| rotate_x / rotate_y | float | 0 | -85..85 deg | Superimposed Picture |
| rotate_z | float | 0 | -180..180 deg | Superimposed Picture |
| animation_timing | enum | Manual | Manual / Automatic | Animation Timing |
| completion | float | 1 | 0..1 | Animation Timing |
| intro_animation / outro_animation | bool | false | bool | Animation |
| intro_start / outro_start | float | 0 / 5 | 0..600 s | Animation |
| animation_duration | float | 1 | 0.01..60 s | Animation |
| animation_tween | enum | Ease In Out | Linear, Ease In, Ease Out, Ease In Out, Overshoot, Bounce | Animation |
| border_width | float | 0 | 0..500 px | Border |
| border_color_type | enum | Solid | Solid / Gradient | Border |
| border_color_1 / border_color_2 | color | #ffffff / #000000 | color | Border |
| gradient_adjust | float | 50 | 0..100 % | Border |
| border_opacity | float | 100 | 0..100 % | Border |
| crop_x / crop_y | float | 100 | 0..100 % | Crop and Feather |
| feather_direction | enum | Vertical | Vertical / Horizontal | Crop and Feather |
| feather | float | 0 | -100..100 % | Crop and Feather |
| falloff | float | 50 | 0..100 % | Crop and Feather |
| offset_x / offset_y | float | 0 | -100..100 % | Crop and Feather |

Every numeric/enum/color control is animatable in the manifest. Full labels/units/descriptions are in `marketplace.json`.

## Presets

| Preset | Look |
| --- | --- |
| `intro_upper_right` | Automatic 1.5 s ease-in-out intro into a 32% white-bordered upper-right frame. |
| `intro_lower_left` | Automatic 1.2 s ease-out intro into a 34% lower-left frame, 8 px black border. |
| `intro_outro_lower_left` | Intro at 0 s and outro at 4 s (1.5 s each) to lower-left 34%, white border. |
| `manual_upper_left` | Static 32% upper-left frame with 12 px white border. |
| `split_reveal` | Manual Completion 0.5, right-side 40% x 85% frame, gradient white/blue border. |
| `soft_feather_card` | 42% card rotated 4 deg, diagonal gradient border, 85% horizontal crop and soft left-edge feather. |
| `full_width_banner` | 70% x 28% top banner with independent scales and 8 px white border. |
| `identity` | Neutral full-size centered frame, no border, full crop. |

## Clean-room approximations and fuel

- Documented by Maxon: position, proportional/independent scale, X/Y/Z rotation, Manual/Automatic timing, Completion, Intro/Outro toggles and start times, duration, tween, solid/gradient border with gradient adjust, opacity, Crop X/Y, feather direction/amount/falloff, X/Y offsets and streak artifacts. Exact algorithm, defaults, tween list, units and gradient mapping are not published.
- Clean-room choices: normalized position, percent scales, 1200 px perspective, six tweens, Crop X/Y as visible fraction (0 -> 100 grows a dot), signed directional feather with Vertical = left/right edges, falloff as length multiplier, 0..500 px border width, diagonal 45-degree gradient, and these default values/ranges.
- 3D rotation is an approximate inverse-Euler projection rather than a calibrated camera; X/Y tilt is clamped to +/-85 degrees.
- Fuel: one direct shader, no passes or loops. Each pixel performs one background bilinear sample (only when `background` is supplied), at most 4 source bilinear taps inside the frame, plus analytic border math. Early-outs skip border work above opacity/width zero and skip overlay sampling outside the transformed frame. Constant cost per pixel.
