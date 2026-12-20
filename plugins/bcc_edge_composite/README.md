# BCC Edge Composite

NinoCut MainFX effect `com.themikudev.mainfx.bcc_edge_composite` (clean-room remake of **Boris FX Continuum 2027 -> BCC Key and Blend -> BCC+ Edge Composite**). Implemented only from the public research notes in `research/parts/third_continuum.md` (function and 24-control table). No vendor source, binaries, presets or internal formulas were used.

## Function (documented)

BCC+ Edge Composite automatically creates an edge matte from an existing alpha channel. It lets users color correct or blur just the foreground's edge, and can mix that edge with the background. Documented controls: View (Output, Matte, Edge), Side, Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green, Blue, Blur X, Blur Y, Gang, Opacity, GPU Rendering. No formulas, defaults, ranges or Side options are documented.

## Clean-room model

### Inputs
- Implicit `source` (RGBA8 premultiplied). Source straight RGB is recovered by dividing by alpha (0 when alpha = 0).
- `background` (role background, optional, RGBA8 premultiplied) composited behind the foreground; edge Opacity reveals it. When missing, background is transparent black.

### Edge matte
- `s = clamp(edge_size, 0, 50)`; if `s <= 0` the edge matte is 0. Otherwise radius `r = max(1, s)`; take source alpha `A_c` and 4 axial neighbors at `(±r, 0), (0, ±r)` via clamped `sample_a`, giving `mx = max(taps)`, `mn = min(taps)`.
- `side` (clean-room choice; default Inside): **Both** `e = clamp(mx - mn, 0, 1)`; **Inside** `e = clamp(A_c - mn, 0, 1)` (inner side of the alpha transition); **Outside** `e = clamp(mx - A_c, 0, 1) * A_c` (outer/semi-transparent fringe side, weighted by own alpha so opaque-edge-only sources with binary alpha produce an empty outside matte).

### Edge color (computed only when `e > 1e-4` and source alpha > 0)
1. Optional blur: `bx = blur_x`, `by = blur_gang ? bx : blur_y` (clamped 0..50). When either > 0, 5-tap cross of premultiplied source samples: centre weight 0.4; if `bx > 0`, taps at `(±max(1,bx), 0)` weight 0.15; if `by > 0`, taps at `(0, ±max(1,by))` weight 0.15; the accumulated premultiplied RGB is divided by accumulated alpha. When both are 0, unblurred straight source color is used.
2. Color Correct on the (blurred) straight color: Hue = YIQ rotation (Y/I/Q, rotate I and Q by hue radians, back to RGB); Saturation `c = lum + (c - lum) * (1 + sat/100)` with Rec.709 luma; Brightness/Contrast `(c + brightness/200 - 0.5)*(1 + contrast/100) + 0.5`; additive shifts red `+temperature/1000 + cyan_magenta/1000 + red/200`, green `-cyan_magenta/1000 + green/200`, blue `-temperature/1000 + blue/200`; Gamma `pow(clamp(c), 1/max(0.05, 1 + gamma/100))` (positive lightens). Clamped 0..1.

### Blend and composite
- Output straight color = `mix(source_straight, edge_color, e)` per channel.
- Edge alpha factor = `1 - e * opacity/100`, `fg_alpha = source_alpha * (1 - e * opacity/100)`.
- Premultiplied source-over over background: `rgb = fg_color * fg_alpha + bg_pm * (1 - fg_alpha)`, `a = fg_alpha + bg_a * (1 - fg_alpha)`. With no background input this reduces to the foreground with reduced edge alpha (transparent reveal).
- When `e = 0` and a background is supplied the output is plain source-over background; with no background it equals the untouched source.

### Views
- `Output`: final composite above.
- `Matte`: edge matte `e` as opaque grayscale (early-out before color processing).
- `Edge`: edge-isolated color: premultiplied `edge_color * e * source_alpha`, alpha `e * source_alpha`.

## Clean-room notes and omitted vendor controls
Defaults (Side = Inside, edge_size = 2 px, neutral grade, blur 0, opacity 0) and parameter ranges are NinoCut choices because vendor docs state none. GPU Rendering mode selection and host-specific PixelChooser/Compare Mode are omitted. The Side option list is a clean-room interpretation of the documented phrase "Determines the size of the edge matte".

## Presets, fuel
Presets: `edge_darken`, `edge_warm`, `edge_soften`, `edge_cool_fade`, `edge_both_lighten`, `outside_fringe_tint`, `edge_vignette_fade`, `matte_view`, `edge_only_view`.

Fuel: single shader pass, zero loops. Per pixel: 4 alpha taps for the edge matte; only when `e > 1e-4` and edge alpha > 0: 4 scene taps (RGBA) if blur X is on, 4 more if blur Y is on, zero blur taps when blur is 0. Matte view early-outs before any edge color/blur work. Output RGBA8, same dimensions.
