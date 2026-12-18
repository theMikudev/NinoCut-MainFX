# GlowEdges

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_glowedges` — a **clean-room** 1:1 remake of the catalog entry `fx-sapphire-glowedges` (Boris FX Sapphire 2027, Glow Effects, plug-in identifier `S_GlowEdges`). It was written from public documentation only (no source code was copied or consulted); where the documentation gives no internal formulas, the canonical clean-room math below is used.

Official documentation: https://borisfx.com/documentation/sapphire/ae/glowedges/

## Behavior

GlowEdges creates glowing light from **edges** in the source clip. Unlike a standard glow driven by bright areas, thin or small objects generate just as much edge glow as large ones. The glow colors come only from the Color parameter and are **not** influenced by the source clip's colors.

- **Inputs.** Source is the current layer. Optional **Background** is the clip the glows are combined with; when omitted, the Source is also the background. Optional **Matte** scales the source before edges/glows are generated (a monochrome matte selects a subset of Source areas that generate glows, a color matte selectively adjusts/tints the glow regions channel by channel). Because the matte is applied before the glow is generated, it never clips the resulting glow itself. `invert_matte` inverts the matte.
- **Edge extraction.** The source is first masked by the matte (if supplied) and converted by the Opacity mode (Normal: straight color at coverage alpha; All Opaque: alpha forced to 1; As Premult: raw premultiplied RGB used directly). A 3x3 Scharr gradient with spacing `s = 1 + edges_smooth` pixels is evaluated on Rec.709 luminance `0.2126 R + 0.7152 G + 0.0722 B` and on alpha; kernel weights are `3/16` (corners) and `10/16` (edges), so a 0..1 step edge gives gradient magnitude 1.0:
  - `mag_lum = sqrt(Gx_lum^2 + Gy_lum^2)`, `mag_alpha = sqrt(Gx_a^2 + Gy_a^2)`
  - `e = mix(mag_lum, mag_alpha, glow_from_alpha)` (values between 0 and 1 interpolate between RGB and Alpha edge sources; alpha edges carry no source color)
  - `edge = clamp(max(e - edges_threshold, 0) * edges_brightness, 0, 64)`
  - With `expand_borders` off (default) gradient samples clamp at the frame border; with it on, out-of-frame samples count as transparent black, so edges touching the frame border also glow. Output dimensions always stay equal to the source.
- **Glow generation.** The edge field is spread with a separable 2D Gaussian (9 taps per axis, offsets `k * 0.7 * sigma` for `k = -4..4`, weights `exp(-0.5 (0.7 k)^2)`, normalized; effective sigma equals `sigma`, covering ±2.8 sigma). Each channel uses its own widths:
  - `base = glow_width * 0.25 * max(width, height)` pixels
  - `sigma_x(c) = base * width_x * width_c`, `sigma_y(c) = base * width_y * width_c`, with `width_c` = width_red / width_green / width_blue
  - Because sigma scales with frame size, the glow keeps the same relative size at any resolution. With default RGB widths (1 / 1.2 / 1.4) the halo color shifts with distance (tighter red, widest blue). Setting `width_x` or `width_y` to 0 restricts the glow to one axis. Equal RGB widths give a uniform glow color with distance.
  - **Subpixel** on (default): fractional tap offsets are kept and sampled bilinearly. Off: each tap offset is rounded to whole pixels, so widths change in pixel steps. A zero Glow Width still enhances the edge locations (all taps coincide with the edge field itself); set Glow Brightness to 0 for a pure pass-through.
  - Glow color: `glow_pre(c) = halo(c) * glow_brightness * Color(c)` (unclamped float); clamped glow `glow(c) = clamp(glow_pre(c), 0, 1)` for combining. Glow opacity from brightness: `glow_alpha = clamp(max(glow_pre) * affect_alpha, 0, 1)`.
- **Combine and layering.**
  - Base image: Source is composited (straight alpha, opacity `source_opacity`, alpha `top_a = source_a * source_opacity`) over the optional Background scaled by `bg_brightness`; without a Background input the base is the Source alone. Background therefore shows through partially transparent Source or reduced Source Opacity, and Bg Brightness only matters when a Background input is supplied.
  - Path 0 (default, `glow_under_source = 0`): the glow is combined on top of the base image. Combine operates per channel on base straight color `B` and clamped glow `G`: **Mult** `B*G`; **Add** `min(B+G, 1)`; **Screen** `B + G - B*G` (default); **Difference** `|B - G|`; **Overlay** `B < 0.5 ? 2*B*G : 1 - 2*(1-B)*(1-G)`.
  - **Light Background** `L` (0..1): `lit = clamp(B + L*G*(0.25 + 0.75*B), 0, 1)`, and the combined color is `mix(combine(B, G), lit, L)`. At `L = 1` the result is purely `lit`, so Combine has no effect there (as documented).
  - Combined alpha: `comb_a = clamp(base_a + glow_alpha * (1 - base_a), 0, 1)` (glow opacity is screened into the base alpha; with `affect_alpha = 0` the alpha stays `base_a`). Path 0 output is `combined_c * comb_a` with alpha `comb_a`.
  - Path 1 (`glow_under_source = 1`): the Source layer is composited over the glow layer. The glow layer alpha is `glow_layer_a = clamp(max(glow_pre), 0, 1)`. Without a Background the layout is Source over `(glow_c * glow_layer_a, glow_layer_a)`; with a Background the glow is first combined with the brightened Background (same Combine / Light Background rules, against Background straight color) and the Source layer is then composited over that. `glow_under_source` between 0 and 1 blends path 0 and path 1.
  - `source_opacity = 0` removes the Source from the base and leaves only the glow (combined with the Background when supplied).
- **Show = Edges** outputs only the thresholded, brightness-scaled edge image before any glow is applied, as premultiplied grayscale `(e, e, e, e)` with `e = clamp(edge, 0, 1)`.
- **Alpha & opacity notes.** NinoCut delivers RGBA8 inputs premultiplied, and the output is premultiplied clamped RGBA8 at source dimensions. **Normal** recovers straight color, processes and premultiplies the output. **All Opaque** ignores input alpha, treats the image as fully opaque and outputs alpha 1. **As Premult** treats the raw RGB as already premultiplied and combines directly, which is slightly less correct on partially transparent sources (as the official docs note) and renders faster. **Source Opacity** scales the Source when combining with the glows but does not change glow generation. **Affect Alpha** scales how much glow brightness enters the output alpha.
- **Optional inputs in NinoCut.** Missing optional inputs sample as transparent black. Both optional inputs are detected per pixel by a nonzero RGBA sum: a missing Matte therefore acts as white (no masking), and missing Background falls back to Source. Consequences: a supplied Matte must have nonzero alpha (opaque PNGs) for pure black matte areas to mask the source, and fully transparent-black holes in a supplied Background fall back to Source at those pixels. Everything else follows the formulas above.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| glow_brightness | float | 2 | 0..100 (x) | Overall glow brightness multiplier. Set to 0 for no glow (Source passes through unchanged under the defaults). |
| glow_color | color | "#ffffff" | color | Scales/tints the glow color (default white [1 1 1]). Glow color is independent of the source clip colors. |
| glow_width | float | 0.224 | 0..4 | Scales the glow distance: base sigma = glow_width * 0.25 * max(width, height) pixels. A zero width still enhances the edge locations; set Glow Brightness to 0 for a pure pass-through. |
| width_x | float | 1 | 0..10 (x) | Scales horizontal glow width. Set to 0 for vertical-only glow. |
| width_y | float | 1 | 0..10 (x) | Scales vertical glow width. Set to 0 for horizontal-only glow. |
| width_red | float | 1 | 0..10 (x) | Scales red glow width. Equal RGB widths give a uniform glow color with distance; unequal widths vary glow color with distance. |
| width_green | float | 1.2 | 0..10 (x) | Scales green glow width (default 1.2 gives a wider green halo than red). |
| width_blue | float | 1.4 | 0..10 (x) | Scales blue glow width (default 1.4 gives the widest blue halo, a cool outer fringe). |
| subpixel | bool | true | bool | Enables glowing at subpixel widths for smooth Width animation. Off: glow tap offsets are rounded to whole pixels. |
| edges_smooth | float | 0 | 0..16 (px) | Width of the extracted edges that generate glows; implemented by widening the gradient kernel spacing to 1 + Edges Smooth pixels. |
| edges_brightness | float | 1 | 0..100 (x) | Scales edge brightness before the glows are applied. |
| edges_threshold | float | 0.5 | 0..10 | Removes glows from less sharp edges: edge value = max(gradient_magnitude - threshold, 0). |
| show | enum | "Result" | Result, Edges | Result: glows combined with Source/Background. Edges: output only the extracted edge image before glows are applied. |
| combine | enum | "Screen" | Mult, Add, Screen, Difference, Overlay | How the glow combines with Source/Background. Has no effect when Light Background is 1. |
| affect_alpha | float | 1 | 0..10 (x) | Positive values add opacity from the glows: max(R,G,B glow brightness) * Affect Alpha is screened into the base alpha. |
| glow_from_alpha | float | 0 | 0..1 | 0 = generate glows from RGB edges; 1 = generate from Source alpha edges; between interpolates. Alpha glows carry no source color. |
| glow_under_source | float | 0 | 0..1 | 0 = glow combined on top of the Source/Background base image (default); 1 = Source composited over the glow layer (glow sits over the Background if supplied, otherwise glow alone sits beneath Source). Values between blend both orders. |
| light_bg | float | 0 | 0..1 | 0..1 blends from the Combine result to a light-casting result lit = base + light_bg * glow * (0.25 + 0.75 * base). At 1 Combine is ignored. |
| source_opacity | float | 1 | 0..1 | Scales the opacity of the Source input when combined with the glows; does not affect glow generation. |
| bg_brightness | float | 1 | 0..10 (x) | Scales Background brightness. Only visible when a Background input is supplied and Source is transparent or Source Opacity is below 1. |
| invert_matte | bool | false | bool | Inverts the optional Matte input so the effect applies where the matte is black instead of white. |
| expand_borders | bool | false | bool | Off: gradients clamp at the frame border. On: out-of-frame samples count as transparent black so frame-touching edges also glow (output stays at source dimensions). |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity handling. All Opaque ignores input alpha and outputs alpha 1; Normal unpremultiplies and processes straight colors; As Premult processes raw premultiplied RGB directly. |
| show_glow_width | bool | true | bool | AE/Premiere on-screen Width widget toggle only; kept for control parity and has no pixel effect in NinoCut. |

## Presets

| Preset | Purpose |
| --- | --- |
| `classic_screen` | Documented defaults (Screen, white, brightness 2, width 0.224, RGB widths 1 / 1.2 / 1.4). |
| `crisp_neon` | Tighter, brighter white neon outline with lower edge threshold. |
| `chromatic_halo` | Stronger RGB width spread (cool blue outer fringe) and blue-white tint. |
| `edges_only` | Show = Edges with threshold 0.3, brightness 1.5, smooth 1 px. |
| `gold_add` | Gold Add glow with a 35% Light Background contribution. |
| `mult_soft` | Soft multiply glow (tight blue-white halo that darkens where the glow falls). |
| `overlay_soft` | Overlay combine with a wide cool blue-white tint. |
| `light_background` | Light Background = 1 with blue tint and Source Opacity 0.4 so the background and light-cast glow show through (Combine ignored). |
| `vertical_streak` | Horizontal-only magenta streak glow (Width Y = 0). |

## Inputs

- `background` (image, optional, `--effect-input background=bg.png`): base clip the glows are combined with; omitted → Source is the background.
- `matte` (matte, optional, `--effect-input matte=matte.png`): multiplies Source RGB and alpha before edge extraction; `invert_matte` inverts it.

## Caps, approximations & limits

- Clean-room formulas: edge kernel (Scharr on luminance/alpha), Gaussian tap layout, pixel sigma scale (`glow_width * 0.25 * max(w,h)`), the Light Background formula and the per-pixel nonzero-RGBA presence test for optional inputs are clean-room choices because the public documentation lists controls and behavior but not internal formulas. Only the Color parameter tints glows; matte RGB scales the masked source channels feeding edge extraction (so colored mattes modulate glow region strength channel-wise rather than producing true multicolor glow).
- Edges Smooth widens the gradient kernel spacing instead of running a separate edge blur pass; Expand Borders only changes out-of-frame sampling inside the gradient (no canvas expansion — output stays at source dimensions).
- Show Glow Width is an AE/Premiere on-screen widget toggle and has no pixel effect. The 15 shared Sapphire controls (preset browser, Mocha mask/tracking suite) are host UI features not available in this SDK and are not reproduced.
- Every pass is closed-form or capped: 4 passes + shader (5 ≤ 8), 3x3 gradient loop (9 taps) and 9-tap glow loops per pass, so every pixel uses a fixed, low number of bilinear taps (~67 channel taps total incl. Source, Matte and Background) and stays well inside the 200M fuel budget at 64x64 for every preset and the default.
- Output is RGBA8, dimensions "same" as the source.
