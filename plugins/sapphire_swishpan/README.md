# SwishPan

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_swishpan` (clean-room remake of Boris FX Sapphire 2027 **SwishPan**, `S_SwishPan`, category Other Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/outgoing clip; the required image input **`to`** is the background/incoming clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1** (the documented Swish Percent range, not 0..100). **Wipe Off to Bg** (default) pans from source to `to`; **Wipe On from Bg** reverses. **Auto Trans** uses `frame / (duration*fps - 1)`; a single-frame render stays at 0. **Slow In / Slow Out** (defaults 0.5/0.5, range 0..1) shape the effective ratio with a monotone cubic Hermite curve (endpoint slopes `1 - slow_in` and `1 - slow_out`).
- **Exact early-outs** on effective progress: `p <= 0.000001` returns source RGBA unchanged; `p >= 0.999999` returns `to` RGBA unchanged (nearest sample at the same pixel).
- **Direction** names the motion of the clips: **Left** moves right-to-left (source exits left, `to` enters from the right), **Right** moves left-to-right, **Up** moves upward, **Down** moves downward. Without overlap the two clips meet exactly at a moving seam and cover the frame at every intermediate ratio.
- **Overlap** (default 0, clean-room range -4..8 frame widths/heights along the pan axis): a sinusoidal mid-pan shift moves both clips toward each other by `0.5 * overlap * axis_extent * sin(pi*p)`, giving an overlap width of `overlap * axis_extent` at the midpoint and zero shift at either endpoint. Where both clips cover a pixel they are **screened** together. Negative values open a gap (transparent in Normal/As Premult, black in All Opaque).
- **Blur Amount** (default 2, 0..64): 0 or very small values use one nearest tap; otherwise a 3-tap nearest directional blur (weights 0.25/0.5/0.25) is taken along the pan axis with length `blur_amount * 0.012 * axis_extent * (0.25 + 0.75*sin(pi*p))` in pixels. Horizontal directions blur horizontally; vertical directions blur vertically.
- **Opacity**: **Normal** unpremultiplies both clips to straight RGBA, screens straight RGB, combines coverage as `a + b - a*b` and outputs premultiplied RGBA. **All Opaque** ignores input alpha, screens straight RGB and outputs alpha 1 (uncovered gaps are black). **As Premult** screens stored premultiplied RGB directly and clamps RGB to output alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition ratio 0..1. Wipe Off to Bg: 0 = source, 1 = to; Wipe On from Bg reverses. Ignored when Auto Trans is on. |
| transition_dir | enum | "Wipe Off to Bg" | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg pans from source to to; Wipe On from Bg pans from to back to source. |
| auto_trans | bool | false | bool | Off: use Progress. On: compute progress automatically from frame/(duration*fps-1) across the rendered sequence. |
| slow_in | float | 0.5 | 0..1 | Gradually eases the start of the pan with a monotone Hermite curve (0 = linear start, 1 = zero-slope soft start). |
| slow_out | float | 0.5 | 0..1 | Gradually eases the end of the pan with a monotone Hermite curve (0 = linear end, 1 = zero-slope soft end). |
| direction | enum | "Left" | Left, Right, Up, Down | Direction the clips move: Left = right-to-left, Right = left-to-right, Up = upward, Down = downward. |
| blur_amount | float | 2 | 0..64 | Amount of motion blur along the pan axis: 0 disables it; larger values spread a 3-tap nearest blur further. Horizontal directions blur horizontally, vertical directions vertically. |
| overlap | float | 0 | -4..8 | Amount to overlap the two clips during the pan (in frame widths/heights along the pan axis). Overlapping regions are screened together; negative values open a gap. Clean-room range -4..8. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | All Opaque ignores input alpha and outputs alpha 1 (uncovered gaps black); Normal unpremultiplies straight RGBA, screens overlap and outputs premultiplied RGBA; As Premult screens stored premultiplied RGBA and clamps RGB to alpha. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/incoming clip that enters as the source pans out. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_left | 25% pan left with default easing and 2 px blur scaling. |
| half_left | 50% right-to-left pan with default easing. |
| half_right | 50% left-to-right pan. |
| half_up | 50% upward pan. |
| half_down | 50% downward pan. |
| half_overlap | 50% pan with 0.3 frame overlap screened together. |
| heavy_blur_half | 50% pan with a much longer 8x blur. |
| linear_half | 50% pan with Slow In/Out 0 (linear). |
| reverse_half | Reverse direction at 25%: 75% to showing. |
| full | 100%: exact to output. |

## Clean-room approximations and fuel

- Sapphire documents controls and defaults but not internal formulas. The Hermite Slow In/Out ratio, sinusoidal overlap envelope, mapping of Blur Amount to pixel length and the 3-tap blur kernel are clean-room NinoCut choices rather than Boris FX internals.
- The documented Overlap range is "any"; NinoCut exposes a bounded -4..8 range in pan-axis frame units for predictable rendering.
- Sapphire's shared Mocha mask/tracking, OCIO color management, Load/Save Preset, host motion-blur and effect-camera controls are not exposed.
- **Fuel / limits:** single pass, no buffers/state, nearest input sampling only, no per-pixel loops beyond the bounded 1-or-3-tap blur loop. At most 8 nearest image-input reads per tap (source RGBA + `to` RGBA) and at most 24 per pixel when blur is active. Under SDK 1.8.0 the host grants `min(max_fuel, 200,000,000 + width*height*1024)` fuel per invocation (default cap 2,000,000,000), and there is no manifest fuel override.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
