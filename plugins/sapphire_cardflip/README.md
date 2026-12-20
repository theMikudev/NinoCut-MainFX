# CardFlip

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_cardflip` (clean-room remake of Boris FX Sapphire 2027 **CardFlip**, `S_CardFlip`, category Other Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/outgoing card; the required image input **`to`** is the unwarped incoming background clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1** (Card Percent range, not 0..100). **Wipe Off to Bg** (default) maps 0 = source, 1 = `to`; **Wipe On from Bg** reverses. **Auto Trans** uses `frame/(duration*fps - 1)`. **Slow In / Slow Out** (defaults 0.5/0.5, 0..1) shape the effective progress with a monotone cubic Hermite curve (endpoint slopes `1-slow_in`, `1-slow_out`).
- **Exact early-outs** on effective progress: `p <= 0.000001` returns source RGBA unchanged; `p >= 0.999999` returns `to` RGBA unchanged.
- **Revolutions & Spin Direction:** 0 performs a **slide/shuffle** in Spin Direction (source exits left/right/up/down over the transition). 1 or more performs a card spin around the vertical axis for Left/Right or the horizontal axis for Up/Down. The clean-room angle is `theta = pi*p + 2*pi*(revolutions-1)*sin(pi*p)^2`: it always starts at 0 and ends at `pi`, while revolutions >= 2 add extra full spins concentrated around the midpoint. Left/Up spin with negative z sign, Right/Down with positive.
- **Projection:** the card is a normalized plane rotated in 3D and viewed with camera distance `depth = 2 / Perspective Amount` (0.25..4). Inverse mapping for horizontal spins is `u = xn / (c - xn*sn/depth)`, `v = yn*(1 + u*sn/depth)`, and symmetrically for vertical spins. The card is visible for `|u|<=1, |v|<=1`, `|c| > 0.012` and `|den| > 0.05`; near edge-on it disappears. Front faces (`cos(theta) >= 0`) sample source; back faces sample `to`. The background `to` stays unwarped except for Shift.
- **Shift:** shifts the outgoing and incoming clips apart by `0.5 * shift * axis_extent * sin(pi*p)` each, so Shift 1 separates them edge-to-edge at the midpoint and both return to their original positions at the endpoints. Shift Direction Left/Right/Up/Down controls which way the outgoing clip moves; the incoming clip moves opposite.
- **Shadow:** analytic drop shadow cast by the card silhouette onto the background after primary projection with a `shadow_shift` offset in frame widths/heights. Softness is `shadow_blur * 0.5` in normalized card half-extents for spins (a pixel penumbra based on the smaller frame half-extent for slide mode); opacity clamps `shadow_opacity * coverage` to 0..1.
- **Opacity:** **Normal** unpremultiplies both clips, composites the card over the shadowed background and outputs premultiplied RGBA. **All Opaque** ignores input alpha, uses straight RGB and outputs alpha 1 (uncovered areas black). **As Premult** uses stored premultiplied RGB clamped to alpha, applies shadow in premultiplied space and composites premultiplied over, clamping RGB to output alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition ratio 0..1. Wipe Off to Bg: 0 = source, 1 = to; Wipe On from Bg reverses. Ignored when Auto Trans is on. |
| transition_dir | enum | "Wipe Off to Bg" | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg transitions from source to to; Wipe On from Bg transitions from to back to source. |
| auto_trans | bool | false | bool | Off: use Progress. On: compute progress automatically from frame/(duration*fps-1) across the rendered sequence. |
| slow_in | float | 0.5 | 0..1 | Gradually eases the start of the transition with a monotone cubic Hermite ratio curve (0 = linear start, 1 = zero-slope soft start). |
| slow_out | float | 0.5 | 0..1 | Gradually eases the end of the transition with a monotone cubic Hermite ratio curve (0 = linear end, 1 = zero-slope soft end). |
| revolutions | int | 1 | 0..12 | Number of flip revolutions. 0 = pure slide/shuffle in Spin Direction; 1 = simple half-turn flip; 2 or more adds extra full spins around the midpoint while always ending on the back/incoming side. Clean-room bounded 0..12. |
| spin_dir | enum | "Left" | Left, Right, Up, Down | Direction the card spins (Left/Right = horizontal spin around the vertical axis; Up/Down = vertical spin around the horizontal axis). With Revolutions 0 it sets the slide-off direction. |
| shift | float | 0 | 0..8 | Slides the outgoing and incoming clips away from each other during the first half and back toward each other in the second half. Shift 1 separates them edge-to-edge at the midpoint; 0 keeps them aligned. |
| shift_dir | enum | "Left" | Left, Right, Up, Down | Left: outgoing shifts left, incoming right. Right: outgoing right, incoming left. Up: outgoing up, incoming down. Down: outgoing down, incoming up. |
| perspective | float | 1 | 0.25..4 | Lens telescoping strength during flips: 0.25 gives a flatter card, higher values increase 3D perspective foreshortening (bounded 0.25..4). |
| shadow_color | color | "#000000" | color | Color of the drop shadow cast by the card onto the background clip. |
| shadow_opacity | float | 2 | 0..4 | Shadow strength; 0 disables the shadow. Values around 1 give a full dark silhouette (clamped at 1 per pixel). |
| shadow_blur | float | 0.088 | 0..4 | Softness of the shadow edge in normalized card half-extents (0 = hard edge, default 0.088 gives a soft penumbra; bounded 0..4). |
| shadow_shift | vec2 | [0,0] | vec2 | Horizontal and vertical shadow offset in frame widths/heights (default [0,0]). |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | All Opaque ignores input alpha and outputs alpha 1; Normal unpremultiplies straight RGBA, composites and outputs premultiplied RGBA; As Premult composites stored premultiplied RGB and clamps RGB to alpha. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming background clip; also mapped onto the card back during spin. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_left | 25% flip to the left with default 1 revolution and perspective. |
| half_slide | 50% pure slide-shuffle to the left (Revolutions 0), outgoing card half off frame. |
| half_shifted | 50% slide-shuffle plus Shift 1 so outgoing and incoming separate edge-to-edge. |
| half_spin2 | 35% spin-right with 2 revolutions for extra mid-transition spinning. |
| soft_shadow_tilt | 35% flip with shift 0.4 and a strong soft offset drop shadow. |
| vertical_up | 30% upward vertical spin around the horizontal axis, shifted upward by 0.3. |
| shuffle_right | 50% pure rightward slide-shuffle with Shift 0.5. |
| linear_half | 50% half flip with Slow In/Out 0 (linear). |
| reverse_quarter | Reverse direction at 25% (effective 75%, mostly to). |
| full | 100%: exact to output. |

## Clean-room approximations and fuel

- Sapphire documents controls/defaults but not the internal projection, shadow kernel or extra-revolution timing. The 3D inverse mapping, angle mapping that guarantees the back/incoming side at p=1 for every revolution count, analytic shadow (no extra texture taps), Hermite Slow In/Out and slide behavior at Revolutions 0 are clean-room NinoCut choices.
- Documented **Revolutions** range is "0 or greater"; bounded 0..12. **Shift** bounded 0..8 frame widths, **Shadow Opacity/Blur** bounded 0..4, **Perspective Amount** 0.25..4 as documented. The documented Shadow Shift "X & Y, Range: any" is bounded only by parameter validation (vec2 components finite); no explicit clamp is applied in the shader.
- During a spin the card back displays the incoming `to` clip warped on the card, while the same incoming clip is the unwarped shifted background behind it; this is a clean-room interpretation of the documented "reveal the incoming clip behind it" plus back-side coverage.
- Sapphire's shared Mocha masks/tracking, OCIO color management, Load/Save Preset, host motion-blur and on-screen widgets are not exposed.
- **Fuel / limits:** single pass, no buffers/state, no loops, nearest input sampling only. At most 8 image-input reads per pixel (source card RGBA + `to` background RGBA; early-outs need 0 or 4). Shadow coverage is fully analytic. Under SDK 1.8.0 the host grants `min(max_fuel, 200,000,000 + width*height*1024)` fuel per invocation (default cap 2,000,000,000); no manifest fuel override exists.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
