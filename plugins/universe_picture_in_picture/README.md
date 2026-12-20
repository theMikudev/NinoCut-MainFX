# Picture in Picture

NinoCut MainFX effect `com.themikudev.mainfx.universe_picture_in_picture` - clean-room remake of Maxon / Red Giant **Universe - Picture in Picture** (Universe | Utilities, catalog `fx-rg-universe-picture-in-picture`). Output: source-sized premultiplied `rgba8`.

Written from the public research notes (`research/parts/redgiant_u03.md`); no Red Giant code, binaries or presets were used. Maxon documents the controls qualitatively only, so all formulas, defaults and ranges are explicit clean-room choices.

## Behavior

The source layer is the full-frame **base** image. The inset picture comes from the optional image input `picture`; if that input is not supplied, the source is used for both base and inset (the documented "Picture Source: None" fallback).

1. **Transform.** `position` is the inset frame center (normalized frame coordinates). `scale_x` scales width relative to the base frame; with `scale_proportional` on, `scale_y` follows `scale_x`, otherwise `scale_y` is independent. `rotate_x`/`rotate_y` tilt the frame in 3D and `rotate_z` spins it in-plane. Each output pixel is inverse-rotated (Z, then Y, then X) and projected with a 1200 px pinhole approximation (near-plane denominator clamped to 120 px to stay finite) to find its local inset coordinate; the inset picture is bilinearly sampled at that coordinate.
2. **Drop shadow.** The outer frame silhouette (including border extent) is offset by `shadow_offset` pixels along `shadow_direction` (0 = right, 90 = down), scaled by `shadow_scale`, and evaluated analytically as a box SDF. `shadow_softness` is the half-width of the smoothstep around the silhouette edge. The tinted shadow is composited over the base with `shadow_opacity`.
3. **Border.** The border is a rectangular ring around the inset frame; originals where the picture is visible do not matter because the border is composited last.
   - **Outside** (default): outer half-extents = frame + border; the full inset image is preserved and the border sits outside it.
   - **Centered**: outer half-extents = frame + border/2; the ring is centered on the original frame edge, covering border/2 of the image.
   - **Inside**: outer half-extents = frame; the ring lies inside the frame and covers border pixels of the image (crops the most).
   Border color and opacity are independent. Border width 0 or opacity 0 disables the ring.

Compositing is premultiplied. Source alpha is preserved outside the inset/shadow/border; border and shadow are treated as opaque premultiplied coverage scaled by opacity.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `picture` | image | no | Inset layer (`--effect-input picture=<image>`). Sampled bilinearly across the inset frame; omitted falls back to the base source itself. |

## Parameters

| Name | Type | Default | Range | Group | Description |
| --- | --- | --- | --- | --- | --- |
| position | vec2 | [0.2, 0.2] | free | Superimposed Picture | Inset frame center in normalized coordinates. |
| scale_x | float | 30 | 1..1000 % | Superimposed Picture | Inset width relative to base width. |
| scale_proportional | bool | true | bool | Superimposed Picture | Lock vertical scale to horizontal. |
| scale_y | float | 30 | 1..1000 % | Superimposed Picture | Inset height when proportional is off. |
| rotate_x | float | 0 | -75..75 deg | Superimposed Picture | Tilt around horizontal axis. |
| rotate_y | float | 0 | -75..75 deg | Superimposed Picture | Turn around vertical axis. |
| rotate_z | float | 0 | -180..180 deg | Superimposed Picture | In-plane clockwise spin. |
| border_type | enum | Outside | Outside / Centered / Inside | Border | Border placement relative to the picture. |
| border_color | color | #ffffff | color | Border | Border tint. |
| border_width | float | 8 | 0..500 px | Border | Border stroke width. |
| border_opacity | float | 100 | 0..100 % | Border | Border opacity. |
| shadow_direction | float | 135 | -360..360 deg | Drop Shadow | Direction of shadow offset (0 right, 90 down). |
| shadow_color | color | #000000 | color | Drop Shadow | Shadow tint. |
| shadow_scale | float | 100 | 1..500 % | Drop Shadow | Shadow silhouette scale. |
| shadow_softness | float | 18 | 0..300 px | Drop Shadow | Analytic box-shadow edge softness. |
| shadow_offset | float | 10 | -500..500 px | Drop Shadow | Distance shadow is pulled from the picture. |
| shadow_opacity | float | 60 | 0..100 % | Drop Shadow | Shadow opacity. |

## Presets

| Preset | Look |
| --- | --- |
| `upper_left` | 30% bug at (0.2, 0.2), white 8 px outside border, soft lower-right shadow. |
| `upper_right` | Same bug at top-right (0.8, 0.2). |
| `lower_left` | Same bug at bottom-left (0.2, 0.8). |
| `lower_right` | Same bug at bottom-right (0.8, 0.8). |
| `top_banner` | Wide 46% x 24% top strip with 6 px border and downward shadow. |
| `centered_inset` | 46% centered inset with a 10 px inside border. |
| `lower_third` | 60% x 22% lower-third inset with a centered 8 px border. |
| `tilted_card` | 36% card rotated 8/18/-7 degrees, 14 px border, deep soft shadow. |

## Clean-room approximations and fuel

- Documented by Maxon: Picture Source selection/None fallback, position, proportional/independent scales, X/Y/Z rotation, border type placement semantics, and drop-shadow controls. No algorithms, defaults, units or range limits are published.
- Clean-room choices: normalized position, percent scales default 30%, 1200 px perspective for 3D rotations, analytic rounded-edge-free box SDF shadow with `shadow_softness` as smoothstep half-width, border widths in pixels, and preset geometry. 3D rotation is an approximate inverse-Euler projection rather than a calibrated camera model; extreme X/Y tilts are clamped at +/-75 degrees.
- Alpha: base source alpha is kept; shadow, border and inset are composited premultiplied. The inset picture is assumed premultiplied RGBA8.
- Fuel: one direct shader, no named passes, no loops. For each pixel: one analytic shadow SDF, at most 4 bilinear taps when inside the inset frame, plus border coverage. Early-outs skip border math when border width/opacity is zero and skip inset sampling outside the transformed frame. The base composes cheaply at any resolution.
