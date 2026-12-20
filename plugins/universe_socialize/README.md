# Socialize

NinoCut MainFX effect `com.themikudev.mainfx.universe_socialize` - clean-room remake of Maxon / Red Giant **Universe - Socialize** (Universe | Utilities, catalog `fx-rg-universe-socialize`). Output: source-sized premultiplied `rgba8`.

Written only from the public research notes (`research/parts/redgiant_u03.md`) and public control names. No Red Giant code, binaries or presets were used. Maxon documents the controls qualitatively only, so every formula, default and range here is an explicit clean-room choice.

## Behavior

The effect is a single-source utility with three stages.

1. **Crop window.** Ratio Width / Ratio Height define a target aspect ratio; only the ratio between them matters. The largest rectangle with that aspect ratio that fits inside the source frame is computed (`cropW = min(W, H*targetAR)`, `cropH = cropW/targetAR`). Horizontal Offset and Vertical Offset shift its center by a percentage of frame width/height.
2. **Inside the crop.** The selected source region is sampled bilinearly with **mirror** wrapping, so pushing offsets beyond the source produces mirrored repetition instead of black edges.
   - `stretch_to_fit = true`: the crop window is treated as a selection in the source and mapped across the entire crop rectangle.
   - `stretch_to_fit = false`: source pixels map 1:1 to output pixels; shifting the window reveals the mirrored surroundings.
   - With `stroke_overlay` on, a solid stroke of `stroke_width` pixels is drawn inward from the crop boundary over the cropped image, with a one-pixel antialiased edge.
3. **Outside the crop (matte).** The original source is blurred by a separable 5-tap Gaussian (two named `rgba32f` passes, step = `background_blur * 0.1` px per tap), scaled by Background Opacity, then the matte color is composited over it at Overlay Opacity. Setting Background Opacity and Overlay Opacity to 0 makes the matte area transparent; setting Background Opacity to 0 and Overlay Opacity to 100 gives a pure color matte.

Output is premultiplied RGBA8. Pixels inside the crop are clamped source RGBA; matte pixels are `overlay*overlayA + bg*background_opacity*(1-overlayA)`.

## Parameters

| Name | Type | Default | Range | Group | Description |
| --- | --- | --- | --- | --- | --- |
| ratio_width | float | 1 | 0.1..100 | Crop Ratio | Target aspect ratio horizontal term. |
| ratio_height | float | 1 | 0.1..100 | Crop Ratio | Target aspect ratio vertical term. |
| horizontal_offset | float | 0 | -100..100 % | Crop Position | Shifts the crop window horizontally. |
| vertical_offset | float | 0 | -100..100 % | Crop Position | Shifts the crop window vertically. |
| stroke_overlay | bool | false | bool | Stroke | Enables the inside border stroke. |
| stroke_color | color | #ffffff | color | Stroke | Stroke tint. |
| stroke_width | float | 8 | 0..200 px | Stroke | Inward stroke thickness. |
| overlay_color | color | #000000 | color | Matte | Matte tint outside the crop. |
| overlay_opacity | float | 100 | 0..100 % | Matte | Matte opacity. |
| background_opacity | float | 100 | 0..100 % | Background | Opacity of the blurred background inside the matte area. |
| background_blur | float | 0 | 0..100 px-slider | Background | Blur strength; 100 = 10 px Gaussian step (sigma about 12 px). |
| stretch_to_fit | bool | false | bool | Background | Stretch the crop-window mapping to fill the crop rectangle (on) or map source pixels 1:1 (off). |

## Presets

| Preset | Look |
| --- | --- |
| `instagram_square` | 1:1 crop, 85% black matte, 35% dimmed blurred background, 8 px white inside stroke. |
| `instagram_portrait` | 4:5 crop, soft #101014 matte, blurred background, 8 px white stroke. |
| `stories_9x16` | 9:16 crop, solid black outside, no background or stroke. |
| `youtube_16x9` | 16:9 crop, no matte, full background. |
| `cinema_2_39` | 2.39:1 cinema crop with black letterbox matte. |
| `classic_4x3` | 4:3 crop with nearly solid dark matte. |
| `framed_story` | 9:16 crop, transparent matte and background, 14 px white inside stroke. |

## Clean-room approximations and fuel

- Documented by Maxon: ratio-only aspect behavior, horizontal/vertical offset, inside stroke overlay, color/opacity matte, background opacity/blur, stretch-to-fit, and mirroring with excessive offsets. No algorithm, default or unit is published.
- Clean-room choices: max-fit crop rectangle, percent-of-frame offsets, mirror wrap, 5-tap Gaussian background blur (0..100 mapped to 0..10 px tap step), 1:1 vs crop-window sampling for Stretch to Fit, and default 1:1 ratio with no blur/stroke.
- Socialize has no extra image inputs; it only transforms/mattes the source.
- Fuel: two 5-tap separable blur passes (10 source taps + 1 center per pixel) plus a direct final shader with at most 4 bilinear source samples. Blur step 0 takes an identity early-out in both passes.
