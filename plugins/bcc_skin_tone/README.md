# BCC+ Skin Tone

NinoCut MainFX effect `com.themikudev.mainfx.bcc_skin_tone` - clean-room v3 implementation of **BCC+ Skin Tone** (Boris FX Continuum 2027, category *BCC Grads and Tints*; `https://borisfx.com/documentation/continuum/bcc-skin-tone/`). No vendor code was used.

A set of colorization filters that enhance skin tones: a multiplicative tint preset with opacity, highlight protection, exposure compensation and an optional corner-pinnable gradient.

## Documented controls mapped
| Documented control | Group | Implementation |
| --- | --- | --- |
| View (Output / Grad) | Effect Controls | `view`: Output renders the colorized image; Grad renders the effective tint gradient layer over black (premultiplied by source alpha). |
| Skin Tone colorization filters | Color | `skin_tone` enum with clean-room colorization presets: Warm Peach, Golden Honey, Rose, Olive, Bronze, Porcelain, Custom. |
| Color | Color | `color`: tint colour picker multiplied with the selected preset's base tint; white leaves the preset unchanged, and Custom uses Color as the full tint. |
| Opacity | Color | `opacity` 0..100%. |
| Preserve Highlights | Color | `preserve_highlights` 0..100%; attenuates filter weight on bright pixels. |
| Exposure Compensation | Color | `exposure_compensation` -4..4 stops; multiplies tint by 2^stops. |
| Type | Grad | `type`: Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip. |
| Size | Grad | `size` 0..100%. |
| Angle | Grad | `angle` -180..180 degrees. |
| Corner Pin (Upper-Left, Upper-Right, Lower-Right, Lower-Left) | Corner Pin | Four normalized vec2 corners of the grad quad. |
| Mix with Original | Effect Controls | `mix_with_original` 0..100%, 0 = colorized, 100 = original. |
| GPU Rendering | Effect Controls | `gpu_rendering` compatibility enum; no effect on f32 output. |
| — (optional grad switch) | Grad | `grad_enable`: off = full-frame colorization, on = gradient-limited colorization (clean-room reading of "optionally use a gradient"). |
| — (suite stand-in for Pixel Chooser) | Matte | `use_matte` + optional `matte` input. |

Boris FX documents the general colorization/gel control names and modes (the public page does not enumerate individual skin-tone presets or formulas). Numeric defaults, ranges, preset base colors and formulas below are clean-room choices. ND Brightness is not listed for Skin Tone on the public page and is therefore not declared. Mocha, Pixel Chooser, Compare Mode and Beat Reactor are host UI features not part of this shader.

## Parameters
| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | Output | Output, Grad | Effect Controls | Output shows the skin-tone enhanced image; Grad shows the effective tint gradient layer over black (premultiplied by source alpha) as a diagnostic. |
| skin_tone | enum | Warm Peach | Warm Peach, Golden Honey, Rose, Olive, Bronze, Porcelain, Custom | Color | Skin-tone colorization filter preset: Warm Peach, Golden Honey, Rose, Olive, Bronze, Porcelain or Custom (neutral base so Color drives the full tint). Preset colors are clean-room multiplicative tints approximating the named skin-tone looks. |
| color | color | #ffffff | color | Color | Tint colour multiplier applied on top of the selected Skin Tone preset; white leaves the preset tint unchanged. With Skin Tone = Custom this is the full tint colour. |
| opacity | float | 45 | 0..100 (percent) | Color | Opacity of the skin-tone colorization filter inside the active region (grad mask when Enable Grad is on, otherwise the full frame). |
| preserve_highlights | float | 60 | 0..100 (percent) | Color | Reduces the filter weight on bright pixels so white areas stay white (smoothstep over Rec.709 luma 0.5..1.0). |
| exposure_compensation | float | 0.2 | -4..4 (stops) | Color | Adds back brightness lost to the filter by multiplying its colour by 2^stops. |
| grad_enable | bool | false | true / false | Grad | When off, the skin-tone filter applies to the full frame. When on, the optional Grad limits the filter using Type, Size, Angle and the Corner Pin quad. |
| type | enum | Top-to-bottom | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Grad | Gradient direction or symmetric strip orientation. |
| size | float | 50 | 0..100 (percent) | Grad | Extent of the gradient transition as a fraction of the frame; 0 = no effect when Enable Grad is on, 50 = half frame, 100 = spans the full frame. |
| angle | float | 0 | -180..180 (degrees) | Grad | Rotates the gradient direction vector by this angle. |
| upper_left | vec2 | 0,0 | normalized vec2 (0..1 = layer) | Corner Pin | Upper-left corner of the gradient quad in normalized layer coordinates (x right, y down). |
| upper_right | vec2 | 1,0 | normalized vec2 (0..1 = layer) | Corner Pin | Upper-right corner of the gradient quad. |
| lower_right | vec2 | 1,1 | normalized vec2 (0..1 = layer) | Corner Pin | Lower-right corner of the gradient quad. |
| lower_left | vec2 | 0,1 | normalized vec2 (0..1 = layer) | Corner Pin | Lower-left corner of the gradient quad. |
| mix_with_original | float | 0 | 0..100 (percent) | Effect Controls | Blends the colorized result back toward the original source; 0 = filtered, 100 = original. |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect Controls | Compatibility control matching the Continuum GPU Rendering menu; NinoCut always computes in f32, so it does not change output. |
| use_matte | bool | false | true / false | Matte | When enabled, restricts the Output view with the optional matte input (white = full filter, black = original) as a simplified stand-in for Pixel Chooser masking. |

Optional input: `matte` (role matte, not required), sampled nearest at (x, y); mask = Rec.709 luma of straight matte RGB multiplied by matte alpha; applies to Output view only.

## Clean-room skin-tone base tints
Multiplicative base tint values (applied in display/sRGB-encoded working space). Effective tint `= base * color` per channel, clamped 0..1.

| Skin Tone option | Base R | Base G | Base B | Hex |
| --- | --- | --- | --- | --- |
| Warm Peach | 1.00 | 0.86 | 0.78 | `#ffdbc7` |
| Golden Honey | 1.00 | 0.83 | 0.62 | `#ffd49e` |
| Rose | 1.00 | 0.80 | 0.84 | `#ffccd6` |
| Olive | 0.95 | 0.89 | 0.72 | `#f2e3b8` |
| Bronze | 0.94 | 0.72 | 0.55 | `#f0b88c` |
| Porcelain | 1.00 | 0.95 | 0.93 | `#fff2ed` |
| Custom | 1.00 | 1.00 | 1.00 | `#ffffff` |

## Clean-room formulas
Let source straight RGB be `src`, `L = 0.2126R + 0.7152G + 0.0722B` (Rec.709 luma), normalized parameters `opacity, preserve_highlights, size, mix_with_original / 100`.

1. **Grad mask.** If `grad_enable` is off, `mask = 1` (gradient and corner-pin math skipped entirely). If on: normalized pixel centers `pu=(x+0.5)/W`, `pv=(y+0.5)/H`; corner pin inverted with 3 fixed Newton iterations on the forward bilinear map when corners differ from the unit square (else `lu=pu, lv=pv`); direction base vector by Type (Top-to-bottom `(0,1)`, Bottom-to-top `(0,-1)`, Left-to-right `(1,0)`, Right-to-left `(-1,0)`, horizontal strip axis `(0,1)`, vertical strip axis `(1,0)`), rotated by Angle as `dir=(bx cos a - by sin a, bx sin a + by cos a)`; `ext=0.5(|dirx|+|diry|)`, `proj=(lu-0.5)dirx+(lv-0.5)diry`; linear `coord=0.5+proj/(2ext)`, strips `coord=|proj|/ext`; `mask = size>0 ? 1 - smoothstep(0, size, clamp(coord,0,1)) : 0`.
2. **Highlight protection.** `hp = 1 - preserve_highlights * smoothstep(0.5, 1.0, L)`.
3. **Weights.** `wf = mask * opacity * hp`; `w = wf * (1 - mix_with_original)`; `gain = 2^exposure_compensation`.
4. **Output view.** `toned = clamp(src * tint * gain, 0, 1)`; `out = mix(src, toned, w)`; optional matte `out = mix(src, out, matte_luma*matte_alpha)`.
5. **Grad view.** `rgb = clamp(tint * gain, 0, 1) * wf` over black, alpha = source alpha; Mix with Original and matte do not alter the diagnostic layer.

## Alpha, limits, performance and fuel
- Premultiplied RGBA8 in/out. Source is unpremultiplied for straight-RGB math, clamped, and re-premultiplied by the unchanged alpha.
- Single `shader` pass, no texture taps, no loops (except the 3-iteration corner-pin Newton solve, skipped for identity corners), no buffers, passes or state. The whole gradient/corner-pin block is skipped unless `grad_enable` is on; the 7 skin-tone enum branches are constant per pixel; optional matte adds 4 nearest taps only when enabled. Deterministic fuel stays well below the host budget (base 200M + 1024 per source pixel, capped at 2B; 960x540 ~731M).
- Clean-room approximations: multiplicative skin-tone tints (not vendor gel/skin-tone curves); whole-image colorization with opacity/highlight protection rather than AI or chroma-key skin detection; highlight protection band on luma 0.5..1.0; 3-step Newton corner pin for convex quads; full-frame vs grad switch. GPU Rendering has no effect on f32 WASM output.
- Presets:
- `warm_peach`: Default Warm Peach skin-tone tint at 45% opacity with highlight protection and +0.2 stop compensation (full frame).
- `golden_honey`: Golden Honey warmth for golden-hour or sunkissed skin tones.
- `soft_rose`: Subtle Rose tint to add healthy pink warmth to pale skin.
- `olive_glow`: Olive tone for warm olive complexions with gently lifted brightness.
- `bronze_sun`: Bronze skin-tone colorization with stronger presence and highlight protection.
- `porcelain_light`: Porcelain light tint for fair skin; gentle with high highlight protection.
- `custom_rose_grad`: Custom color picker driven rose tint (#ff8fa3) limited to a top-to-bottom grad at 60% size.
- `warm_skin_bottom`: Bronze tint graduated from the bottom of the frame upward.
- `grad_preview`: Diagnostic View = Grad showing the Warm Peach tint gradient layer over black at 100% opacity.
