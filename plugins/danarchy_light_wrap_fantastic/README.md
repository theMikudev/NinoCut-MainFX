# Light Wrap Fantastic

NinoCut MainFX clean-room effect `com.themikudev.mainfx.danarchy_light_wrap_fantastic` (Digital Anarchy Light Wrap Fantastic approximation, slug `danarchy_light_wrap_fantastic`, type effect).

## Clean-room note

Digital Anarchy Light Wrap Fantastic integrates keyed or masked foregrounds by sampling background colors around the foreground alpha edge, expanding/blurring that outline and compositing it back over the foreground. The public 2015 manual documents Render (Composite / Wrap), Background Layer, Background Color, Scale Background, Size, Background Blur, Brightness, Blend Mode (Soft Light, Overlay, Add, Multiply, Screen, Color), Mask Style (Gradient / Layer / Path), Gradient Center Point/Width/Angle, Layer mask channel, and Path controls. No formulas, defaults, ranges or kernels are published, and the Path mask is After Effects-specific. Every formula, constant, bound, default, preset and the compact kernels here are original clean-room choices; no vendor code, presets or assets were used.

## Behavior

1. **Edge band (4-tap probe kernel)**: let `sa` be source alpha (clamped 0..1) and `s = size` px (0..48). For `s >= 0.5`, sample source alpha nearest at `(-s,0), (+s,0), (0,-s), (0,+s)` (border-clamped), take `m = min` of the four probes, and compute raw edge weight `sa * clamp(1 - m, 0, 1)`. Pixels whose ±Size axis probe reaches transparency/semi-transparency receive wrap; deeper interior pixels do not. `s < 0.5` early-outs with zero wrap.
2. **Masking (before edge and background work)**: `mask_style = None` gives factor `mf = 1`. `Gradient` computes image-space coordinates `gx = (x+0.5) - center_x*width`, `gy = (y+0.5) - center_y*height`, rotates by `angle` radians (image y-down), projects `p = gx*cos(a) + gy*sin(a)`, sets `span = max((gradient_width/100)*max(width,height)*0.5, 0.5)`, and `mf = 1 - smoothstep(0, span, |p|)`: white along the center line, black at ±half the requested width (so total gradient width = `gradient_width`% of the larger layer dimension). `Layer` uses the optional `mask` input nearest-sampled: `mask_channel = Luma` uses Rec.709 luma of the premultiplied mask RGB; `Alpha` uses mask alpha. If Layer style is selected without a mask input, `mf = 1`.
3. **Wrap weight**: `wt = clamp(sa * (1 - m) * mf, 0, 1)`. If `mf <= 0.0001` (gradient or layer mask) or `wt <= 0.0001`, the shader early-outs before sampling the background.
4. **Wrap color (5-tap nearest kernel)**: if no `background` input is connected, the wrap color is Background Color (and no background taps are read). If connected and `scale_background` is on, composition pixel coordinates `(cx, cy)` map to background coordinates `bx = (cx+0.5)*(bw/width)-0.5`, `by = (cy+0.5)*(bh/height)-0.5`; with scaling off, `bx = cx, by = cy`. Kernel radius `rad = max(size*0.25, background_blur*0.5)` px (in composition pixels, scaled by `bw/width` and `bh/height` for offsets). If `rad >= 0.5`, sample the background nearest at the center (weight 0.4) and four cross arms at `(±rad_x, 0), (0, ±rad_y)` (weight 0.15 each); otherwise read only the center tap. Gather premultiplied RGBA, then unpremultiply RGB by gathered alpha when alpha > 0.0001; transparent gathered background falls back to Background Color. This realizes "Size automatically blurs the background more as it grows; Background Blur adds further blur" in compact form.
5. **Brightness**: `b = clamp(brightness/100, 0, 3)`; wrap RGB is multiplied by `b` and clamped 0..1.
6. **Composite render**: foreground straight RGB `f` is recovered from the premultiplied source by `1/sa`. The wrap color `w` is blended over `f` using:
   - Soft Light: `(1 - 2w) f^2 + 2 w f`
   - Overlay: `f < 0.5 ? 2 f w : 1 - 2(1-f)(1-w)`
   - Add: `f + w`
   - Multiply: `f * w`
   - Screen: `1 - (1-f)(1-w)`
   - Color: `ClipColor(w + (Lum(f) - Lum(w)))` (wrap hue/chroma with foreground Rec.709 luminance; ClipColor maps out-of-range channels back into 0..1 while preserving luminance).
   Output straight RGB is `mix(f, blended, wt)`, premultiplied by source alpha `sa`; alpha stays `sa`. The background input is a light source only and is not composited underneath, so the effect output remains a keyed foreground.
7. **Wrap render**: hides the foreground and outputs an opaque wrap layer. With `wrap_backdrop = Black` the result is `mix(black, w, wt) = w*wt` (screen-ready). With `wrap_backdrop = Background Color` it is `mix(background_color, w, wt)`. Blend Mode is ignored in Wrap render because the layer is intended to be screen-composited separately.
8. **Early-outs**: `size < 0.5` skips the edge kernel and background gather; zero mask factor skips edge/bg work; zero edge weight skips background gather/blend; no background input skips all background taps; `rad < 0.5` uses one center background tap; Composite with zero weight returns the clamped source unchanged (Wrap returns its opaque backdrop).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `render_mode` | enum | `"Composite"` | Composite, Wrap | Main Controls | Composite = wrapped keyed foreground; Wrap = opaque wrap layer over the Wrap Backdrop. |
| `wrap_backdrop` | enum | `"Black"` | Black, Background Color | Main Controls | Wrap-mode backdrop: black (screen-ready `w*wt`) or Background Color crossfaded by weight. |
| `background_color` | color | `"#ffffff"` | color | Main Controls | Solid wrap color when no background input is connected; also the optional Wrap Backdrop color. |
| `scale_background` | bool | `true` | true/false | Main Controls | Normalize-map the background input to composition coordinates; off samples 1:1. |
| `size` | float | `12` | 0..48 px | Light Wrap Appearance | Edge probe distance / wrap width and base of the automatic background blur radius (`Size*0.25`). |
| `background_blur` | float | `0` | 0..32 px | Light Wrap Appearance | Extra blur radius (`Background Blur*0.5`) added inside the 5-tap cross radius. |
| `brightness` | float | `100` | 0..300 % | Light Wrap Appearance | Multiplies wrap RGB before blending. |
| `blend_mode` | enum | `"Screen"` | Soft Light, Overlay, Add, Multiply, Screen, Color | Light Wrap Appearance | Blend of wrap color over foreground straight RGB in Composite mode. |
| `mask_style` | enum | `"None"` | None, Gradient, Layer | Masking | Limits where wrap light appears. |
| `mask_channel` | enum | `"Luma"` | Luma, Alpha | Masking | Channel used by Layer mask style. |
| `gradient_center` | vec2 | `[0.5, 0.5]` | normalized | Masking | Gradient center point in normalized layer coordinates. |
| `gradient_width` | float | `50` | 1..200 % | Masking | Total gradient width as a percentage of max(width, height); white at center line, black at ±half width. |
| `gradient_angle` | float | `0` | -180..180 degrees | Masking | Gradient axis angle in image coordinates (y down). |

## Presets

| Preset | Description |
| --- | --- |
| `soft_screen` | Default Composite wrap from #ffffff: Size 12, BG Blur 0, Brightness 100, Screen, no mask. |
| `warm_window` | #ffd7a3 warm wrap, Size 20, BG Blur 4, Brightness 120, Screen, Gradient mask at [0.25,0.35], width 70%, angle 25. |
| `cool_rim_add` | #8ec5ff cool additive rim, Size 8, Brightness 115, Add. |
| `subtle_overlay` | #ffffff Overlay wrap, Size 16, BG Blur 2, Gradient width 80%, angle 0. |
| `color_bleed` | #ff9a5a Color blend, Size 18, BG Blur 2, Brightness 110, Gradient at [0.7,0.5], width 60%, angle 180. |
| `wrap_only_black` | Render Wrap over black, Size 14, BG Blur 2, Brightness 100. |

## Inputs and output

Implicit `source` (foreground, RGBA8 premultiplied) plus optional `background` (`role: background`, nearest sampled, supplies wrap color) and optional `mask` (`role: matte`, nearest sampled, Layer mask when Mask Style = Layer). Output is `rgba8`, dimensions `same`, premultiplied RGBA. Example: `--effect-input background=bg.png --effect-input mask=matte.png`.

## Approximations, caps and fuel

- **Edge and blur kernels**: the manual does not publish how the wrap outline or blur is computed. This plugin uses a 4-tap axis alpha ring at `size` for edge detection and a 5-tap nearest cross (weights 0.4/0.15×4) for the background gather; it is not a full Gaussian and uses nearest sampling only. `size` is capped at 0..48 px and `background_blur` at 0..32 px.
- **Background color vs layer**: there is no layer picker; the background layer is the optional `background` input. With Background Layer absent, Background Color is used. Background samples are unpremultiplied from the gathered alpha. Scale Background is applied by normalized nearest coordinate mapping.
- **Masking**: Gradient Mask Style uses the clean-room symmetric projection `1 - smoothstep(0, span, |p|)` with `span = gradient_width/100 * max(width,height) * 0.5`; Center Point, Width and Angle semantics are approximations. Layer mask supports Luma or Alpha on the optional `mask` input. Path masks are After Effects-only and are intentionally omitted (None/Gradient/Layer only). With Layer style and no mask input the mask is neutral.
- **Render modes**: Composite outputs the keyed foreground only (source alpha preserved), not the background layer. Wrap outputs an opaque layer: black backdrop by default (wrap color × weight) or Background Color backdrop crossfaded by weight. The manual notes "black background (or a chosen color)" without enumerating a backdrop control, so `wrap_backdrop` is a clean-room collapsible control.
- **Blend modes**: the six documented modes are implemented with standard formulas; the Color mode uses `SetLum(w, Lum(f))` with `ClipColor` as a clean-room approximation. All defaults, ranges and presets are clean-room.
- **Fuel**: per pixel, edge kernel ≤4 alpha taps; background kernel ≤5 RGBA tap sets (or 1 when `rad < 0.5`); Layer mask ≤1 RGBA tap set; center source pixel is already loaded. Early-outs: `size < 0.5` or zero mask factor (0 edge/background taps), zero edge weight (0 background taps), no background input (0 background taps), neutral Composite/Mask. No loops. Low bounded cost at any frame size within host limits.
- **SDK**: built with NinoCut plugin SDK 1.8.0.
