# WipeLine

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipeline` (clean-room remake of Boris FX Sapphire 2027 **WipeLine**, `S_WipeLine`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Wipe math

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`.
- **Angle** (degrees, default 45) gives direction vector `dir = (cos(angle), sin(angle))` on the image grid (y increases downward): 0 = left-to-right, 90 = top-to-bottom vertical, -90 = bottom-to-top vertical, 180 = right-to-left.
- Pixel projection `proj = x*dx + y*dy` is normalized across the frame corners: `pmin = min(0,(w-1)*dx) + min(0,(h-1)*dy)`, `pmax = max(0,(w-1)*dx) + max(0,(h-1)*dy)`, `span = max(pmax-pmin, 1e-4)`, `t = clamp((proj-pmin)/span, 0, 1)`.
- Signed edge distance in frame-width fractions: `s = (t - pe) * span / width`. Negative `s` is behind the edge (wiped, shows `to`); positive `s` is ahead of the edge (not yet wiped, shows source). The wipe front moves along +dir as progress rises.
- **Edge Softness** `e` (0..1, default 0): half-width `h = 0.5*e`. For `e = 0`, `m_to = (s <= 0) ? 1 : 0`; otherwise `m_to = 1 - smoothstep(-h, h, s)`, giving a smooth band of width `e` frame-width fractions centered on the edge.

## Border, glow and noise

- **Border Width** `bw` (frame-width fraction, 0..1, default 0), **Border Shift** `sh` (-1..1): border band is `q = |s - sh| <= bhalf` with `bhalf = 0.5*bw`. Positive shift moves the border ahead of the wipe edge (toward +s / the source side); negative moves it behind.
- **Border Color** default #bf0000 (Sapphire rgb [0.75,0,0]), **Border Opacity** 0..1 (default 1), **Border Softness** `bs` 0..1 (default 0): with `bw > 0`, hard band when `bs = 0`, otherwise `border_mask = 1 - smoothstep(bhalf - 0.5*bs, bhalf + 0.5*bs, q)`; effective alpha `ba = border_mask * border_opacity`. Composite: `rgb = rgb_base*(1-ba) + border_color*ba`, `alpha = alpha_base*(1-ba) + ba` (straight RGB in All Opaque).
- **Border Glow** (0..4, default 0) adds light along the band. `g = max(q - bhalf, 0)`, per-channel width `w_c = Glow Width * Width_c` (defaults: Glow Width 0.1, Width Red 1, Green 1.2, Blue 1.4), falloff `exp(-3*(g/w_c)^2)` (1 at `g = 0` if `w_c = 0`, else 0). **Glow Color** default #ffffff.
- **Noise** (sampled only when Border Glow > 0 and Noise Amp > 0): `n = noise3((x/width)*Noise Freq, (y/width)*Noise Freq, time*Noise Speed + 17.3, 4.2)`, modulation `clamp(1 + Noise Amp*(n - 0.5), 0, 2)` (default Noise Amp 1 gives about 0.5..1.5). Added emission per channel: `Border Glow * falloff_c * modulation * Glow Color_c`.
- Emission is added to RGB; Normal/As Premult raise alpha to `max(alpha, max(R,G,B))` so premultiplied RGB stays <= alpha; All Opaque clamps RGB and keeps alpha 1.
- **Early-outs**: effective ratio 0 returns source unchanged, 1 returns `to` unchanged (raw, bypassing border/glow). Border and glow render only during `0 < pe < 1`.
- **Opacity**: All Opaque unpremultiplies both inputs, ignores alpha and outputs alpha 1; Normal and As Premult composite in premultiplied RGBA and keep RGB <= alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Wipe ratio (Sapphire Wipe Percent 0..1). |
| transition_dir | enum | "Wipe Off to Bg" | Wipe Off to Bg, Wipe On from Bg | Transition direction. |
| auto_trans | bool | false | bool | Ramp by frame position instead of Progress. |
| edge_softness | float | 0 | 0..1 | Soft edge band width (frame-width fraction). |
| angle | float | 45 | -360..360 (degrees) | Wipe direction angle (0 left-to-right, 90 downward, 180 right-to-left). |
| border_width | float | 0 | 0..1 | Border band width (frame-width fraction). |
| border_color | color | "#bf0000" | color | Border color (docs rgb [0.75,0,0]). |
| border_opacity | float | 1 | 0..1 | Border opacity. |
| border_softness | float | 0 | 0..1 | Border edge softness. |
| border_shift | float | 0 | -1..1 | Shift border along the edge direction. |
| border_glow | float | 0 | 0..4 | Glow brightness along border. |
| glow_width | float | 0.1 | 0..1 | Glow falloff width (frame-width fraction). |
| width_red | float | 1 | 0..4 | Red glow width scale. |
| width_green | float | 1.2 | 0..4 | Green glow width scale. |
| width_blue | float | 1.4 | 0..4 | Blue glow width scale. |
| glow_color | color | "#ffffff" | color | Glow color (docs rgb [1,1,1]). |
| noise_amp | float | 1 | 0..4 | Glow noise amount. |
| noise_freq | float | 16 | 0.1..20 | Glow noise spatial frequency. |
| noise_speed | float | 2 | -20..20 | Glow noise time speed. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity/alpha handling. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip revealed by the line wipe. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| diagonal_quarter | 45-degree diagonal wipe at 25%. |
| diagonal_half | 45-degree diagonal wipe at 50%. |
| soft_diagonal | 45-degree wipe at 50% with wide softness 0.1. |
| horizontal_border | Left-to-right wipe at 50% with soft-edged red border. |
| vertical_glow | Top-to-bottom wipe at 60% with border and RGB-fringed noisy glow. |
| reverse_glow | Reverse direction at 30% progress (effective 70%), right-to-left with glow. |
| minus_diagonal_half | -45-degree diagonal wipe at 50%. |
| full | 100%: `to` only. |

## Documented approximations and limits

- Sapphire documents controls/defaults but not internal formulas or units. NinoCut normalizes projection across frame corners, measures edge distance and border/glow widths in frame-width fractions, and uses the border/glow/noise formulas above.
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, angle -360..360, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. Noise Freq keeps the documented 0.1..20.
- The AE-only on-screen widget toggles "Show Wipe" (default on) and "Show Glow Width" (default off) are host UI features and are not exposed as parameters. Shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are also not exposed.
- Single direct shader pass, no spatial sampling loops; at most 8 nearest input reads/pixel plus one noise3 call when glow+noise are active.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
