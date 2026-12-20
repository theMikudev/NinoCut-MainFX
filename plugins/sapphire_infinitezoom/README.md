# InfiniteZoom

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_infinitezoom`. Clean-room remake of Boris FX Sapphire 2027 "InfiniteZoom" (`S_InfiniteZoom`, Warps & Shake / Distort) from public documentation only; no vendor source was used. Output is premultiplied `rgba8`, same dimensions.

## Documented behavior

Zooms into endlessly repeating copies of an image, reminiscent of M.C. Escher. Works best with clips that have transparent edges (clocks, plates) or a transparent center (picture frames). Transparency can come from the source alpha or the Mask input.

- **Transparent Area**: Outside for transparent edges / opaque images (smaller copies appear in front of the original); Inside for transparent centers (copies appear behind the original).
- **Shrink Per Level** (0.001..0.9, default 0.5): size ratio between consecutive copies.
- **Zoom** (default 1, 0.001 or greater): overall zoom; animate linearly for the infinite zoom.
- **Zoom Center** (default [0 0]): center of the zoom.
- **Twist** (default 0, -5 or greater): twist between levels; 30 degrees per unit in No Spiral mode, nonlinear in spiral modes.
- **Spiral Strands**: No Spiral, 1 Clockwise, 1 Counterclockwise (default), 2 Clockwise, 2 Counterclockwise. Spiral modes warp copies so levels join into ever-decreasing spiral strands.
- **Rotate**, **Shift**: overall rotation and translation of the result.
- **Wrap**: No (black outside), Tile, Reflect.
- **Matte Use** (Luma/Alpha), **Invert Matte**, **Opacity** (All Opaque / Normal / As Premult).

## Clean-room math (approximations documented)

Frame center `c0 = ((width-1)/2, (height-1)/2)`; zoom center `zc = c0 + zoom_center * width` (components clamped +/-8 frame widths). Output pixel `p` is rotated by -Rotate about `zc`; shift is in frame widths.

- **No Spiral**: level `k` has scale `zoom * r^k` and rotation `k * twist * 30deg`; inverse sample `q = c0 + R(-k*phi)*(p - zc)/(zoom*r^k) - shift*width`. Outside mode computes the smallest covering copy index analytically (`k_cover = floor(log(rho/(zoom*half_diagonal))/log(r))`, clamped to 20) and walks down to larger copies (at most 8 tries) until one has content. Inside mode starts at the original (k=0) and walks to smaller copies behind it (at most 12 tries, k<=11). With Wrap Tile/Reflect, level 0 is always a candidate.
- **Spiral modes**: log-polar fold inside the inscribed source circle (radius = 0.5*min(width,height)). With `N` strands (1 or 2), `r = shrink`, `t = N*ln(rho/(zoom*Rmax))/ln(r)`, fractional `f = mod(t,1)`: source radius `Rmax*r^f`, source angle `atan2 - dir*twist*30deg*(t/N)` (`dir = +1` clockwise, -1 counterclockwise). Up to 8 deeper folds (t+1) are tried until content is found. The spiral is a seamless-looking approximation, not Boris' internal formula; it uses the inscribed circle and therefore not the source corners.
- **Content selection**: single nearest source sample per tried level (filter 0); a level counts as content when `source_alpha * matte > 0.0015`. The first accepted level is returned (no per-level blending); if no level has content the pixel is transparent black. This layered "frontmost content wins" rule reproduces the Outside/Inside ordering without multi-layer compositing.
- **Matte**: sampled at the same source coordinate as the candidate level (the docs call it a Mask defining the transparent area of the source) with the same wrap. Luma = Rec.709 luminance, Alpha = alpha; Invert Matte uses `1-m`. Optional matte is applied only when an input is actually connected (`input_available("matte")`); without it the effect works from source alpha alone.
- **Opacity**: All Opaque forces output alpha 1 (transparent areas become opaque black); Normal and As Premult both process the stored premultiplied RGBA identically.
- Not implemented: Mocha tracking/masks, Load/Save Preset UI, AE-only Show Zoom Center widget.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| transparent_area | enum | "Outside" | Outside, Inside | Outside: transparent edges or opaque source; Inside: transparent center (picture frames). |
| shrink_per_level | float | 0.5 | 0.001..0.9 | Size ratio between consecutive copies. |
| zoom | float | 1 | 0.001..64 | Overall zoom (animate linearly). |
| zoom_center | vec2 | [0,0] | frame-width offset from center (clamped +/-8) | Center of the infinite zoom. |
| twist | float | 0 | -5..100 | Twist between levels (30 deg/unit in No Spiral; -5 or greater in docs). |
| spiral_strands | enum | "1 Counterclockwise" | No Spiral, 1 Clockwise, 1 Counterclockwise, 2 Clockwise, 2 Counterclockwise | Direct copies or warped seamless spiral strands. |
| rotate | float | 0 | -3600..3600 deg | Overall rotation of the result (clockwise positive). |
| shift | vec2 | [0,0] | frame-width units | Overall shift of the result. |
| wrap | enum | "No" | No, Tile, Reflect | Access outside the source image. |
| matte_use | enum | "Luma" | Luma, Alpha | How the optional Mask/Matte becomes monochrome. |
| invert_matte | bool | false | bool | Invert the matte (no effect without a matte input). |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity handling. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| matte | matte | no | Optional Mask/Matte (`--effect-input matte=<image>`) that defines the transparent area of the source. Ignored when not supplied. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| default_zoom | Documented defaults. | {} |
| frame_inside | Picture-frame mode: Inside, No Spiral, zoom 1.25, twist 0.5. | transparent_area="Inside", spiral_strands="No Spiral", zoom=1.25, twist=0.5 |
| spiral_twirl | Two counterclockwise strands, stronger twist, reflected borders. | spiral_strands="2 Counterclockwise", twist=1.2, zoom=1.5, shrink_per_level=0.6, wrap="Reflect" |
| clockwise_tunnel | One clockwise strand, negative twist, 20 deg rotation. | spiral_strands="1 Clockwise", twist=-1, zoom=1.4, rotate=20, shrink_per_level=0.55 |
| tile_zoom | Tiled outside copies with slower shrink. | transparent_area="Outside", spiral_strands="No Spiral", shrink_per_level=0.7, zoom=1.2, wrap="Tile", twist=0.25 |
| nested_frames | Static nested picture frames with Inside + No Spiral. | transparent_area="Inside", spiral_strands="No Spiral", twist=0.5, zoom=1.0, shrink_per_level=0.6, wrap="Reflect" |

## Fuel limits and edge cases

- Single shader, no passes/buffers. Typical opaque pixel uses **one nearest source sample**. Transparent areas trigger fallback tries, hard-capped: Outside 8 tries, Inside 12 tries, Spiral 8 tries (each try = 4 nearest channel samples plus 1..4 matte samples only when a matte is connected).
- `k_cover` is capped at 20 levels and loop counters are constant-bounded, so fuel stays linear in pixel count regardless of Shrink Per Level or Zoom. With very small shrink near the zoom center, levels deeper than the cap are approximated by the capped level.
- Wrap No checks source bounds per try and returns transparent black without sampling when outside; Wrap Tile/Reflect use native repeat/mirror sampling.
- Very large Twist and 2-strand spirals may alias because resampling is nearest-neighbor and folded copies compress source pixels.
