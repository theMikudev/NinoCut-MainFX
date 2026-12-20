# WipeCircle

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipecircle` (clean-room remake of Boris FX Sapphire 2027 **WipeCircle**, `S_WipeCircle`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Geometry and wipe math

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`.
- **Center** is a normalized offset from the frame center in frame-width units: center pixel `cx = (width-1)/2 + center.x*width`, `cy = (height-1)/2 + center.y*width` (default [0,0]).
- **Rel Width** `rw >= 0.1` and **Rotate** degrees form an oval radial distance normalized by frame width: for pixel offset `(dx,dy) = (x-cx, y-cy)`, `ux = (dx*cos - dy*sin)/rw`, `uy = dx*sin + dy*cos`, `d = hypot(ux, uy) / width`. With `rw=1` the shape is circular and Rotate has no effect.
- **Maximum radius** `Rmax` is the largest `d` among the four frame corners (clamped >= 0.0001), so the circle covers the frame exactly at its endpoint even for off-center or oval shapes.
- **Wipe Direction**:
  - **Circle In** (default): the circle contains the first/source image and shrinks inward. `radius = Rmax * (1 - pe)`. At 0% the circle covers the frame (source); at 100% it has shrunk to zero (all `to`).
  - **Circle Out**: the circle contains the second/`to` image and grows outward. `radius = Rmax * pe`. At 0% all source; at 100% the circle covers the frame (all `to`).
- **Edge Softness** `s` (0..1, default 0) is a frame-width-normalized boundary band half-width `h = 0.5*s`. Circle In: `m_to = smoothstep(radius-h, radius+h, d)` (outside circle = `to`). Circle Out: `m_to = 1 - smoothstep(radius-h, radius+h, d)` (inside circle = `to`). At `s = 0` the boundary is a hard cutoff.

## Border, glow and noise

- Signed radial edge coordinate `S = d - radius` (positive outside the circle). **Border Shift** `sh` shifts the border to `S - sh` (positive moves it outside the circle / ahead of the growing edge), `q = |S - sh|`. **Border Width** `bw` (frame-width fraction, 0..1) gives half-width `bhalf = 0.5*bw`.
- **Border Color** default #bf0000 (Sapphire rgb [0.75,0,0]), **Border Opacity** 0..1 (default 1), **Border Softness** `bs` 0..1: with `bw > 0`, hard band `q <= bhalf` when `bs = 0`, otherwise `border_mask = 1 - smoothstep(bhalf - 0.5*bs, bhalf + 0.5*bs, q)`; effective border alpha `ba = border_mask * border_opacity`. The border is composited over the wiped image: `rgb = rgb_base*(1-ba) + border_color*ba`, `alpha = alpha_base*(1-ba) + ba` (in straight RGB for All Opaque).
- **Border Glow** (0..4, default 0) adds light along the border band. Distance outside the band is `g = max(q - bhalf, 0)`. Per-channel width `w_R = Glow Width * Width Red`, `w_G = Glow Width * Width Green`, `w_B = Glow Width * Width Blue` (defaults 0.1, 1, 1.2, 1.4). Channel falloff is `exp(-3*(g/w_c)^2)` (1 when `w_c = 0` and `g = 0`, otherwise 0). **Glow Color** default #ffffff.
- **Noise** (only sampled when Border Glow > 0 and Noise Amp > 0): `n = noise3((x/width)*Noise Freq, (y/width)*Noise Freq, time*Noise Speed + 17.3, 4.2)`, modulation `clamp(1 + Noise Amp*(n - 0.5), 0, 2)` (Noise Amp default 1 gives roughly 0.5..1.5). Added emission per channel is `Border Glow * falloff_c * modulation * Glow Color_c`.
- Glow emission is added to RGB; in Normal/As Premult alpha is raised to `max(alpha, max(R,G,B))` so premultiplied RGB stays <= alpha. In All Opaque RGB is clamped and alpha stays 1.
- **Early-outs**: effective ratio 0 returns the source unchanged and 1 returns `to` unchanged (raw, bypassing border/glow). Border and glow are therefore visible only during the transition `0 < pe < 1`.
- **Opacity**: All Opaque unpremultiplies both inputs, ignores alpha and outputs alpha 1; Normal and As Premult composite in premultiplied RGBA and clamp RGB into alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Wipe ratio (Sapphire Wipe Percent 0..1). |
| transition_dir | enum | "Wipe Off to Bg" | Wipe Off to Bg, Wipe On from Bg | Transition direction. |
| auto_trans | bool | false | bool | Ramp by frame position instead of Progress. |
| wipe_direction | enum | "Circle In" | Circle In, Circle Out | Shrinking source circle or growing `to` circle. |
| edge_softness | float | 0 | 0..1 | Soft boundary band width (frame-width fraction). |
| rel_width | float | 1 | 0.1..10 | Oval width ratio (>1 wider, <1 taller). |
| rotate | float | 0 | -360..360 (degrees) | Oval rotation. |
| center | vec2 | [0, 0] | normalized offset, frame-width units | Circle center relative to frame center. |
| border_width | float | 0 | 0..1 | Border band width (frame-width fraction). |
| border_color | color | "#bf0000" | color | Border color (docs rgb [0.75,0,0]). |
| border_opacity | float | 1 | 0..1 | Border opacity. |
| border_softness | float | 0 | 0..1 | Border edge softness. |
| border_shift | float | 0 | -1..1 | Shift border along signed radial coordinate. |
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
| to | image | yes | Second/background clip revealed by the circle wipe. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| circle_in_quarter | Circle In at 25% with soft edge. |
| circle_in_half | Circle In at 50% with soft edge. |
| circle_out_quarter | Circle Out at 25%. |
| circle_out_half | Circle Out at 50%. |
| circle_out_border | Circle Out at 50% with soft red border. |
| circle_out_shifted_border | Circle Out at 50% with translucent gold border shifted ahead. |
| oval_glow | Rotated wide oval at offset center with border and RGB-fringed noisy glow. |
| circle_in_glow | Circle In at 40% with glowing border. |
| on_from_bg_quarter | Reverse direction at 25% progress (effective 75%). |
| full | 100%: `to` only. |

## Documented approximations and limits

- Sapphire documents controls/defaults but not internal formulas, units or radius-vs-percent mapping. NinoCut maps Wipe Percent linearly to radius from 0 to `Rmax` (not area-proportional), uses frame-width-normalized units for Center/Border/Glow widths, defines Border Shift along `S = d - radius`, and uses the falloff/noise formulas above.
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, rel_width 0.1..10, rotate -360..360, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. Noise Freq keeps the documented 0.1..20.
- The AE-only on-screen widget toggles "Show Center" (default on) and "Show Glow Width" (default off) are host UI features and are not exposed as parameters. Shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are also not exposed.
- Single direct shader pass, no spatial sampling loops; at most 8 nearest input reads/pixel plus one noise3 call when glow+noise are active.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
