# BCC+ Photographic

NinoCut MainFX effect `com.themikudev.mainfx.bcc_photographic` - clean-room v3 implementation of **BCC+ Photographic** (Boris FX Continuum 2027, category *BCC Grads and Tints*; `https://borisfx.com/documentation/continuum/bcc-photographic/`). No vendor code was used.

Digital counterpart of Kodak Wratten gelatin filters: a multiplicative colour filter with optional gradient, highlight protection, exposure compensation and ND darkening.

## Documented controls mapped
| Documented control | Group | Implementation |
| --- | --- | --- |
| View (Output / Grad) | Effect Controls | `view`: Output renders the filtered image; Grad renders the effective gel gradient tint layer over black (premultiplied by source alpha). |
| Photographic / Color Conversion / Light Balancing / Color Compensating filters | Effect Controls | `filter` enum with 21 selectable buttons (None + five Photographic gels + four Color Conversion + four Light Balancing + seven Color Compensating). Each selects a clean-room RGB transmission triple. |
| Color | Color | `color`: tint colour picker multiplied with the selected filter's transmission (white = filter colour unchanged). |
| Opacity | Color | `opacity` 0..100%. |
| Preserve Highlights | Color | `preserve_highlights` 0..100%; attenuates filter weight on bright pixels. |
| Exposure Compensation | Color | `exposure_compensation` -4..4 stops; multiplies filter colour by 2^stops. |
| ND Brightness | Grad | `nd_brightness` 0..4 stops; multiplies filter colour by 2^-ND. |
| Type | Grad | `type`: Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip. |
| Size | Grad | `size` 0..100%. |
| Angle | Grad | `angle` -180..180 degrees. |
| Corner Pin (Upper-Left, Upper-Right, Lower-Right, Lower-Left) | Corner Pin | Four normalized vec2 corners of the grad quad. |
| Mix with Original | Grad | `mix_with_original` 0..100%, 0 = filtered, 100 = original. |
| GPU Rendering | Grad | `gpu_rendering` compatibility enum; no effect on f32 output. |
| — (optional grad switch) | Grad | `grad_enable`: off = full-frame gel, on = gradient-limited filter (clean-room reading of "optionally use a gradient"). |
| — (suite stand-in for Pixel Chooser) | Matte | `use_matte` + optional `matte` input. |

Boris FX documents control names/modes but not numeric defaults, ranges, individual filter curves or internal formulas. Everything numeric below is clean-room. Mocha, Pixel Chooser, Compare Mode and Beat Reactor are host UI features not part of this shader.

## Parameters
| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | Output | Output, Grad | Effect Controls | Output shows the filtered image; Grad shows the effective gel gradient tint layer over black (premultiplied by source alpha) as a diagnostic. |
| filter | enum | 85 (Color Conversion) | None, 8 Yellow (Photographic), 12 Yellow (Photographic), 25 Red (Photographic), 47 Blue (Photographic), 58 Green (Photographic), 80A (Color Conversion), 80B (Color Conversion), 85 (Color Conversion), 85B (Color Conversion), 81A (Light Balancing), 81B (Light Balancing), 82A (Light Balancing), 82B (Light Balancing), CC05R (Color Compensating), CC10R (Color Compensating), CC10Y (Color Compensating), CC10C (Color Compensating), CC10M (Color Compensating), CC10G (Color Compensating), CC10B (Color Compensating) | Effect Controls | Wratten-style photographic filter selection by family: Photographic (8/12 Yellow, 25 Red, 47 Blue, 58 Green), Color Conversion (80A/80B/85/85B), Light Balancing (81A/81B/82A/82B) and Color Compensating (CC05R, CC10R/Y/C/M/G/B), plus None. Transmission values are clean-room RGB approximations. |
| color | color | #ffffff | color | Color | Tint colour picker multiplied with the selected filter's transmission; white leaves the selected filter colour unchanged. |
| opacity | float | 85 | 0..100 (percent) | Color | Opacity of the colour filter inside the active region (grad mask when Enable Grad is on, otherwise the full frame). |
| preserve_highlights | float | 50 | 0..100 (percent) | Color | Reduces the filter weight on bright pixels so white areas stay white (smoothstep over Rec.709 luma 0.5..1.0). |
| exposure_compensation | float | 0.25 | -4..4 (stops) | Color | Adds back brightness lost to the filter by multiplying its colour by 2^stops. |
| grad_enable | bool | false | true / false | Grad | When off, the filter applies to the full frame. When on, the optional Grad limits the filter using Type, Size, Angle and the Corner Pin quad. |
| nd_brightness | float | 0 | 0..4 (stops) | Grad | Neutral-density darkening of the filtered portion of the grad in stops: filtered colour is multiplied by 2^-ND; 0 = none. |
| type | enum | Top-to-bottom | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Grad | Gradient direction or symmetric strip orientation. |
| size | float | 50 | 0..100 (percent) | Grad | Extent of the gradient transition as a fraction of the frame; 0 = no effect when Enable Grad is on, 50 = half frame, 100 = spans the full frame. |
| angle | float | 0 | -180..180 (degrees) | Grad | Rotates the gradient direction vector by this angle. |
| upper_left | vec2 | 0,0 | normalized vec2 (0..1 = layer) | Corner Pin | Upper-left corner of the gradient quad in normalized layer coordinates (x right, y down). |
| upper_right | vec2 | 1,0 | normalized vec2 (0..1 = layer) | Corner Pin | Upper-right corner of the gradient quad. |
| lower_right | vec2 | 1,1 | normalized vec2 (0..1 = layer) | Corner Pin | Lower-right corner of the gradient quad. |
| lower_left | vec2 | 0,1 | normalized vec2 (0..1 = layer) | Corner Pin | Lower-left corner of the gradient quad. |
| mix_with_original | float | 0 | 0..100 (percent) | Grad | Blends the filtered result back toward the original source; 0 = filtered, 100 = original. |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Grad | Compatibility control matching the Continuum GPU Rendering menu; NinoCut always computes in f32, so it does not change output. |
| use_matte | bool | false | true / false | Matte | When enabled, restricts the Output view with the optional matte input (white = full filter, black = original) as a simplified stand-in for Pixel Chooser masking. |

Optional input: `matte` (role matte, not required), sampled nearest at (x, y); mask = Rec.709 luma of straight matte RGB multiplied by matte alpha; applies to Output view only.

## Clean-room Wratten-style filter table
RGB transmission multipliers (applied in display/sRGB-encoded working space, no spectral conversion). These are approximate clean-room values loosely modelled on filter color and warming/cooling strength, not Kodak or Boris spectral transmission curves.

| Filter option | R | G | B | Family |
| --- | --- | --- | --- | --- |
| None | 1.00 | 1.00 | 1.00 | Neutral |
| 8 Yellow (Photographic) | 1.00 | 0.90 | 0.47 | Photographic |
| 12 Yellow (Photographic) | 1.00 | 0.84 | 0.33 | Photographic |
| 25 Red (Photographic) | 1.00 | 0.28 | 0.22 | Photographic |
| 47 Blue (Photographic) | 0.16 | 0.37 | 1.00 | Photographic |
| 58 Green (Photographic) | 0.24 | 1.00 | 0.46 | Photographic |
| 80A (Color Conversion) | 0.46 | 0.66 | 1.00 | Color Conversion |
| 80B (Color Conversion) | 0.57 | 0.76 | 1.00 | Color Conversion |
| 85 (Color Conversion) | 1.00 | 0.76 | 0.49 | Color Conversion |
| 85B (Color Conversion) | 1.00 | 0.69 | 0.39 | Color Conversion |
| 81A (Light Balancing) | 1.00 | 0.88 | 0.74 | Light Balancing |
| 81B (Light Balancing) | 1.00 | 0.85 | 0.67 | Light Balancing |
| 82A (Light Balancing) | 0.86 | 0.92 | 1.00 | Light Balancing |
| 82B (Light Balancing) | 0.81 | 0.89 | 1.00 | Light Balancing |
| CC05R (Color Compensating) | 1.00 | 0.93 | 0.89 | Color Compensating |
| CC10R (Color Compensating) | 1.00 | 0.86 | 0.78 | Color Compensating |
| CC10Y (Color Compensating) | 1.00 | 0.91 | 0.71 | Color Compensating |
| CC10C (Color Compensating) | 0.72 | 0.94 | 1.00 | Color Compensating |
| CC10M (Color Compensating) | 1.00 | 0.72 | 1.00 | Color Compensating |
| CC10G (Color Compensating) | 0.84 | 1.00 | 0.84 | Color Compensating |
| CC10B (Color Compensating) | 0.84 | 0.90 | 1.00 | Color Compensating |

Effective tint: `tint = filter_rgb * color_rgb` (each clamped 0..1). For `filter = None`, tint is just the Color picker.

## Clean-room formulas
Let source straight RGB be `src`, `L = 0.2126R + 0.7152G + 0.0722B` (Rec.709 luma), normalized parameters `opacity, preserve_highlights, size, mix_with_original / 100`.

1. **Grad mask.** If `grad_enable` is off, `mask = 1` (the gradient/corner-pin math is skipped entirely). If on: normalized pixel centers `pu=(x+0.5)/W`, `pv=(y+0.5)/H`; corner pin is inverted with 3 fixed Newton iterations on the forward bilinear map when corners differ from the unit square (else `(lu,lv)=(pu,pv)`); direction base vector by Type (Top-to-bottom `(0,1)`, Bottom-to-top `(0,-1)`, Left-to-right `(1,0)`, Right-to-left `(-1,0)`, horizontal strip axis `(0,1)`, vertical strip axis `(1,0)`), rotated by Angle as `dir=(bx cos a - by sin a, bx sin a + by cos a)`; `ext=0.5(|dirx|+|diry|)`, `proj=(lu-0.5)dirx+(lv-0.5)diry`; linear `coord=0.5+proj/(2ext)`, strips `coord=|proj|/ext`; `mask = size>0 ? 1 - smoothstep(0, size, clamp(coord,0,1)) : 0`.
2. **Highlight protection.** `hp = 1 - preserve_highlights * smoothstep(0.5, 1.0, L)`.
3. **Weights.** `wf = mask * opacity * hp`; `w = wf * (1 - mix_with_original)`; gain `g = 2^exposure_compensation * 2^(-nd_brightness)`.
4. **Output view.** `toned = clamp(src * tint * g, 0, 1)`; `out = mix(src, toned, w)`; optional matte `out = mix(src, out, matte_luma*matte_alpha)`.
5. **Grad view.** `rgb = clamp(tint * g, 0, 1) * wf` over black, alpha = source alpha; Mix with Original and matte do not alter the diagnostic layer.

## Alpha, limits, performance and fuel
- Premultiplied RGBA8 in/out. Source is unpremultiplied for straight-RGB math, clamped, and re-premultiplied by the unchanged alpha.
- Single `shader` pass, no loops (except the 3-iteration corner-pin Newton solve, skipped for identity corners), no texture taps, buffers, passes or state. The entire corner-pin/gradient block is skipped unless `grad_enable` is on; the 21 filter enum branches are constant per pixel; optional matte adds 4 nearest taps only when enabled. Deterministic fuel is far below the host budget (base 200M + 1024 per source pixel, capped at 2B; 960x540 ~731M).
- Clean-room approximations: approximate RGB filter triplets instead of spectral curves; multiplicative photographic filter model; highlight protection band on luma 0.5..1.0; 3-step Newton corner pin (convex quads, singular steps skipped); corner-pin/gradient-space choice; full-frame vs grad switch. GPU Rendering has no effect on f32 WASM output.
- Presets:
- `wratten_85_warm`: Default 85 Color Conversion gel: full-frame warm tungsten-balance amber with highlight protection and +0.25 stop compensation.
- `wratten_80a_cool`: 80A Color Conversion blue gel for cooling tungsten-lit images toward daylight.
- `wratten_81a_skylight`: Subtle 81A Light Balancing warm skylight filter.
- `cc10m_balance`: CC10M Color Compensating magenta gel to fine-tune green-heavy light.
- `red_25_contrast`: 25 Red Photographic gel for dramatic monochrome-style sky contrast.
- `blue_47_sky_grad`: 47 Blue Photographic gel limited to a top-to-bottom grad for sky mood.
- `golden_81b_grad`: 81B warming grad from the top with mild ND darkening.
- `custom_gel_diagonal`: No Wratten base; custom teal colour picker with diagonal grad, angle -25 degrees and ND 0.3.
- `cc_teal_strip`: CC10C cyan gel in a symmetric horizontal strip.
- `grad_preview`: Diagnostic View = Grad showing the 85 gel gradient layer alone for positioning.
