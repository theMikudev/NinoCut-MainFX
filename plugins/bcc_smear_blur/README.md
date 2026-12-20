# BCC+ Smear Blur

NinoCut MainFX clean-room remake of Boris FX Continuum 2027 **BCC+ Smear Blur** (catalog BCC Blur), built only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source, presets or internal formulas were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

The documented filter is a distinctive blur that smears pixels from the filtered source forward and backward along Z, following straight and/or spiral directions. This plugin expresses that as a compact 5-9 tap nearest-neighbour smudge along an interpolated transformation path from Start to End.

## Behavior and formulas (clean-room)

- **Path endpoints.** Normalized Start/End centers are mapped to pixels `c * (width-1, height-1)` (0.5,0.5 is the exact frame center). Global Transform `g = global_transform/100` (0..2) scales every non-identity delta:
  - Centers: `c_g = frame_center + g * (c_raw - frame_center)`. With Lock Center Start/End on, Center End = Center Start.
  - Scale: `s0x = max(0.05, 1 + g*(scale_start*scale_start_x - 1))`, likewise `s0y`, `s1x = max(0.05, 1 + g*(scale_end*scale_end_x - 1))`, `s1y`. At `g = 0` all scales become 1.
  - Angles: `a0 = radians(angle_start)*g`, `a1 = radians(angle_end)*g`.
  - Depth offsets: `z0 = offset_start*g`, `z1 = offset_end*g`. Positive Offset means farther along +Z and reduces scale by perspective magnification `1 / max(1 + z, 0.1)`; negative Offset moves closer and magnifies.
- **Tap path (up to 9 nearest taps).** Automatic Smooth Mode uses `nt = 9` taps; Manual uses `nt = clamp(round(5 + 4*smoothness/100), 5, 9)`. For `k = 0..nt-1`, `t = k/(nt-1)` runs from Start (t=0, backward end) through the middle to End (t=1, forward end):
  - `C(t) = mix(C0, C1, t)`; `Sx(t) = mix(s0x, s1x, t) / max(1 + mix(z0,z1,t), 0.1)`; `Sy(t)` likewise; `A(t) = a0 + t*(a1 - a0)`.
  - Offset from moving center: `d = p - C(t)`; rotate by `A(t)`, scale per axis, add center: `q = C(t) + R(A(t))*d * (Sx(t), Sy(t))`.
  - Samples are read with nearest filtering (`filter = 0`). Rotation uses a sin/cos recurrence (two trig pairs total) and the falloff weights use an exponential recurrence.
  - Symmetric Start/End values around identity (for example Scale 1.18 -> 0.84 and Angle -18 -> +18) smear both forward and backward; if Start and End are both identity all taps collapse to the current pixel.
- **Falloff.** `beta = 3 * falloff/100`; tap weight `w(t) = exp(beta*(t - 0.5))`. Positive values weight End taps more, negative values weight Start taps more; 0 is uniform. Falloff only changes weights, not the path geometry.
- **Edge Mode.** **Repeat** (default) clamps sample coordinates, extending edge pixels outward. **Reflect** mirrors samples back into the frame. **Transparent** skips out-of-frame taps but keeps their weight in the denominator, so smeared RGB and alpha fade toward transparent at the frame border.
- **Alpha and premultiplication.** Taps are premultiplied RGBA averaged with the same weights. Alpha follows the smear and Mix with Original; output RGB is clamped to `[0, output_alpha]`.
- **Blend Mode / Blend Mix.** Filtered RGB (top) is composited with source RGB (base) using one of 12 clean-room modes (Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Difference, Soft Light, Hard Light, Color Dodge, Color Burn). `result = mix(filtered, blend(source, filtered, mode), blend_mix/100)`. Alpha is not changed by Blend Mode. Blend Mode Normal or Blend Mix 0 leaves the filtered RGB untouched.
- **Mix with Original.** `out = mix(result, source, mix_with_original/100)` on RGBA; 100% returns the source.
- **Early-outs.** `mix_with_original >= 99.999%` returns the source immediately. If the path is geometrically identical to identity (all deltas ~0, including Global Transform 0) the tap loop is skipped; if Blend Mode is also Normal or Blend Mix 0, the source passes through with zero samples.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| allow_resizing | bool | false | host-only no-op | Effect controls |
| smooth_mode | enum | Automatic | Automatic, Manual | Effect controls |
| smoothness | float | 60 | 0..100 (Manual tap count 5..9) | Effect controls |
| global_transform | float | 100 | 0..200 | Transformation Group |
| lock_center_start_end | bool | true | bool | Transformation Group |
| center_start | vec2 | [0.5, 0.5] | normalized frame coordinates | Transformation Group |
| center_end | vec2 | [0.5, 0.5] | normalized frame coordinates | Transformation Group |
| scale_start / scale_end | float | 1.12 / 0.88 | 0.05..4 | Transformation Group |
| scale_start_x / scale_start_y | float | 1 / 1 | 0.05..4 | Transformation Group |
| scale_end_x / scale_end_y | float | 1 / 1 | 0.05..4 | Transformation Group |
| angle_start / angle_end | float | -12 / 12 deg | -720..720 | Transformation Group |
| offset_start / offset_end | float | 0 / 0 | -0.9..2 | Transformation Group |
| falloff | float | 0 | -100..100 | Transformation Group |
| edge_mode | enum | Repeat | Transparent, Repeat, Reflect | Transformation Group |
| blend_mode | enum | Normal | Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Difference, Soft Light, Hard Light, Color Dodge, Color Burn | Transformation Group |
| blend_mix | float | 0 | 0..100 | Transformation Group |
| mix_with_original | float | 0 | 0..100 | Transformation Group |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Transformation Group |

## Presets

`radial_spin`, `straight_zoom`, `spiral_twist`, `bias_to_end`, `bias_to_start`, `transparent_edges`, `offset_center`, `screen_mix`, `z_push`.

## Defaults, approximations and limits

- The official page documents 23 controls across 2 groups but no numeric defaults, ranges or internal math. Every numeric default/range and formula above is a clean-room choice. Clean-room defaults choose a bidirectional spiral-smear look (Scale 1.12 -> 0.88, Angle -12 -> +12, locked center 0.5/0.5, Automatic 9 taps).
- **Compact smear approximation:** the vendor's smooth forward/backward Z smear is reduced to 5-9 nearest-neighbour samples along the Start-to-End transform path; there is no true depth buffer, no multi-pass accumulation and no bilinear filtering. Use Smooth Mode Manual with Smoothness near 100 and moderately small Scale/Angle deltas for smooth results; large angles or scales show tap ghosting by design. Automatic always uses 9 taps.
- **Smoothness** changes tap count only in Manual mode (5..9); Automatic ignores it. **Offset Start/End** has no published unit/scale; here it is a Z-depth parameter affecting perspective scale. **Falloff** is an exponential weight tilt rather than a coordinate remap.
- **Blend Mode** is a clean-room 12-mode subset of the vendor's 24 modes (the vendor option list is not published). Alpha is carried from the filtered result, not blended by the mode. **Allow Resizing / GPU Rendering** are host-only no-ops. Lock Center Start/End is implemented (Center End is ignored when true). Mocha/PixelChooser/Compare host controls are not declared.
- **Fuel:** active loop = 5..9 nearest taps x 4 channels (20-36 reads) with no per-tap trig (rotation and falloff recurrences, 4 trig calls and 2 exp calls per pixel total). Early-outs: Mix 100% (zero taps), identity path with no blend effect (zero taps), identity path with Blend Mode (zero taps, source reused). No bilinear/bicubic taps.
