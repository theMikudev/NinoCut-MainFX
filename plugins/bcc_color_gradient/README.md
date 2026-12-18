# BCC+ Color Gradient

NinoCut MainFX effect `com.themikudev.mainfx.bcc_color_gradient` — clean-room v3 remake of **BCC+ Color Gradient** (Boris FX Continuum 2027, category *BCC Grads and Tints*; catalog `fx-bcc-bcc-grads-and-tints-bcc-color-gradient`).

Colours and/or darkens part of an image like a graduated photographic filter, with a smooth transition back to the untouched image. Useful for enhancing skies, balancing bright tops and adding graduated tints. Built only from the public Boris FX documentation page (`https://borisfx.com/documentation/continuum/bcc-color-gradient/`); no vendor code was used.

## Controls mapped from the documentation
| Documented control | Group | Implementation |
| --- | --- | --- |
| View (Output / Grad) | Effect controls | `view`: Output renders the filtered image; Grad renders the effective gradient tint layer over black (premultiplied by source alpha) as a positioning diagnostic. |
| Color | Effect controls | `color`: multiplies the source colour inside the gradient (photographic filter model). |
| Opacity | Effect controls | `opacity`: 0..100%, scales how strongly the filtered colour replaces the source inside the gradient. |
| Preserve Highlights | Effect controls | `preserve_highlights`: 0..100%, attenuates the filter weight on bright pixels. |
| Exposure Compensation | Effect controls | `exposure_compensation`: stops (-4..4), brightens the filtered colour to add back brightness lost to the filter. |
| ND Brightness | Grad Group | `nd_brightness`: 0..4 neutral-density stops; multiplies the filtered colour by `2^-ND`. |
| Type | Grad Group | `type`: Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip. |
| Size | Grad Group | `size`: 0..100% extent of the gradient transition. |
| Angle | Grad Group | `angle`: -180..180 degrees rotation of the gradient direction. |
| Corner Pin (Upper-Left, Upper-Right, Lower-Right, Lower-Left) | Grad Group / Corner Pin | Four normalised vec2 corners of the gradient quad; identity by default. |
| Mix with Original | Grad Group | `mix_with_original`: 0..100%, 0 = fully filtered, 100 = original source. |
| GPU Rendering | Grad Group | `gpu_rendering` enum (Default, 16 Bit Float, 32 Bit Float, Disabled) kept for control parity; NinoCut always computes f32, so it does not change output. |

Boris FX documents the control names and modes but not numeric defaults, ranges or internal formulas. Defaults, ranges, presets and the formulas below are clean-room choices. Mocha masks, Pixel Chooser and Compare Mode are host UI features and are not part of this shader (no extra image inputs are declared).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Grad | Output shows the filtered image; Grad shows the effective gradient tint layer over black as a diagnostic. |
| color | color | "#7aa0d8" | color | Colour of the graduated photographic filter; multiplies the source colour inside the gradient. |
| opacity | float | 70 | 0..100 (percent) | Opacity of the colour filter inside the gradient region. |
| preserve_highlights | float | 40 | 0..100 (percent) | Reduces the filter weight on bright pixels so white areas stay white (smoothstep over Rec.709 luma 0.5..1.0). |
| exposure_compensation | float | 0 | -4..4 (stops) | Brightens (or darkens) the filtered colour in stops to add back brightness lost to the filter. |
| nd_brightness | float | 0 | 0..4 (stops) | Neutral-density darkening of the coloured portion of the gradient, in stops (multiplier 2^-ND); 0 = none. |
| type | enum | "Top-to-bottom" | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Gradient direction or symmetric strip orientation. |
| size | float | 50 | 0..100 (percent) | Overall extent of the gradient transition as a fraction of the frame; 0 = no effect, 100 = full frame. |
| angle | float | 0 | -180..180 (degrees) | Rotates the gradient direction vector by this angle. |
| upper_left | vec2 | [0,0] | normalised vec2 (0..1 = layer) | Upper-left corner of the gradient quad in normalised layer coordinates (x right, y down). |
| upper_right | vec2 | [1,0] | normalised vec2 (0..1 = layer) | Upper-right corner of the gradient quad. |
| lower_right | vec2 | [1,1] | normalised vec2 (0..1 = layer) | Lower-right corner of the gradient quad. |
| lower_left | vec2 | [0,1] | normalised vec2 (0..1 = layer) | Lower-left corner of the gradient quad. |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the filtered result back toward the original source; 0 = filtered, 100 = original. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility control matching the Continuum GPU Rendering menu; NinoCut always computes in f32, so it does not change output. |

## Formulas (clean-room)
Coordinates are normalised pixel centres `(pu, pv) = ((x+0.5)/width, (y+0.5)/height)`.

1. **Corner pin.** With corners UL=(0,0), UR=(1,0), LR=(1,1), LL=(0,1) (all within 1e-5) the gradient space is `(lu, lv) = (pu, pv)`. Otherwise the forward bilinear map `P(s,t) = UL + s(UR-UL) + t(LL-UL) + st(LR-UR-LL+UL)` is inverted with 3 fixed Newton iterations (2x2 Jacobian) starting at `(pu, pv)`; a step is skipped if |det| <= 1e-6.
2. **Direction.** Base vector by Type: Top-to-bottom `(0,1)`, Bottom-to-top `(0,-1)`, Left-to-right `(1,0)`, Right-to-left `(-1,0)`; Horizontal Strip uses axis `(0,1)`, Vertical Strip axis `(1,0)`, both symmetric. Angle `a` rotates it: `dir = (bx cos a - by sin a, bx sin a + by cos a)`.
3. **Gradient coordinate.** `proj = (lu-0.5) dirx + (lv-0.5) diry`, `ext = 0.5(|dirx|+|diry|)`. Linear types: `coord = 0.5 + proj/(2 ext)` (0 at the tinted edge, 1 at the clear edge). Strip types: `coord = |proj|/ext` (0 at the centre line, 1 at the frame extremes).
4. **Mask.** With `s = size/100`: `mask = s > 0 ? 1 - smoothstep(0, s, clamp(coord,0,1)) : 0`. Size 0 disables the effect; Size 100 spans the full frame.
5. **Highlight protection.** Rec.709 luma `L = 0.2126 R + 0.7152 G + 0.0722 B` on straight RGB; `hp = 1 - (preserve_highlights/100) * smoothstep(0.5, 1.0, L)`. At 100% pure white is fully protected; darker midtones are progressively less protected.
6. **Filter weights.** `wf = mask * opacity/100 * hp`; `w = wf * (1 - mix_with_original/100)`.
7. **Filtered colour.** Straight RGB: `tinted = clamp(src * color * 2^(-nd_brightness) * 2^(exposure_compensation), 0, 1)` per channel. Output: `out = mix(src, tinted, w)` per channel.
8. **Grad view.** Displays the tint layer only: `rgb = clamp(color * 2^(-nd_brightness) * 2^(exposure_compensation), 0, 1) * wf`, alpha = source alpha. `wf` includes mask, Opacity and Preserve Highlights, but not Mix with Original.

## Alpha and colour handling
Input and output are premultiplied RGBA8. The shader unpremultiplies the source (`rgb/a` when `a > 1e-6`, else 0), performs all colour math on straight RGB, clamps straight RGB to 0..1 and re-premultiplies by the original alpha. The alpha channel is never changed, so transparent pixels stay transparent and RGB never exceeds alpha.

## Caps, approximations and performance
- Single `shader` pass, no texture taps or passes, constant per-pixel cost well inside the 200M fuel budget; corner pin is the only loop (3 fixed iterations), skipped entirely when corners are identity, and gradients degrade safely (Newton step skipped on singular Jacobian).
- Corner Pin inversion is an iterative approximation (3 Newton steps, accurate for normal convex quads; extreme self-intersecting pins are not supported and simply use the last iterate).
- Numerical ranges: `nd_brightness` 0..4 stops, `exposure_compensation` -4..4 stops, `size`/`opacity`/`preserve_highlights`/`mix_with_original` 0..100%, `angle` -180..180 degrees.
- Highlight preservation uses a smooth luma protection band from Rec.709 luma 0.5 to 1.0; the vendor's exact threshold is undocumented.
- GPU Rendering is a declared compatibility enum and intentionally does not affect the f32 WASM result.
