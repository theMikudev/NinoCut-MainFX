# BCC+ Spin Blur Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_spin_blur_dissolve` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC+ Spin Blur Dissolve** (BCC Transitions). Implemented only from public control descriptions and research notes. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

`completion` 0 returns `source` unchanged and 100 returns the required `to` image unchanged through nearest-sampling early-outs. Active frames dissolve from source to `to` while a spin distortion auto-animates in intensity:

1. **Timing** - `t=completion/100`; `u` eases `t` with quadratic Ease In/Out; `env=(4u(1-u))^(1+EaseMid/100)` peaks mid-transition. The underlying dissolve weight `d=clamp(0.5+(t-0.5)/max(Dissolve Duration/100,0.0001),0,1)` uses raw progress.
2. **Center** - normalized `center` for static Center, or eased travel from `center_start` to `center_end` using Center Ease (linear to smoothstep). Coordinates map as `n*(size-1)`.
3. **Spin / zoom** - `theta = sgn*radians(Angle Delta)*u` (scaled by `env` when Lock Start Rotation is on), with `sgn=-1` for Reverse Blur Direction. `zoom=max(1 + zd*Zoom Delta*env, 0.05)` where `zd=-1` for Reverse Zoom Spiral.
4. **7-tap spin blur** - blur arc `arc=(Blur Amount/100)*env*1.25` radians. Seven nearest taps at angles `theta + sgn*offset_k`, with trailing offsets `(k/6)*arc` or bi-directional offsets `(k/6-0.5)*arc`, triangular weights `4-|k-3|` (sum 16) and inverse mapping `q = c + rot((x,y)-c, -angle)/zoom`. Edge Mode selects Repeat, Mirror or Clamp sampling; each tap mixes source and `to` by `d`.
5. **Prism** - `pw=(Prism Weight/100)*env`. In the second pass, long/mid/short pass taps at radial scales `1+0.065pw`, `1` and `1-0.04875pw` are combined per channel with Long/Mid/Short Color chips and blended over the blurred result by `pw`; alpha is undisplaced.

### Clean-room approximations

- The spin blur is a fixed 7-tap triangular arc, not an arbitrary sample count or shutter-accurate motion blur; at large Blur Amount and Angle Delta taps may show discrete ghosting on high-contrast spokes.
- Lock Start Rotation multiplies rotation by the envelope, and Reverse Zoom Spiral simply inverts the sign of the zoom term (a clean-room reading of those vendor controls).
- Vendor Edge Mode Transparent is not offered; Repeat, Mirror and Clamp are available. Color Correct and OSC/GPU controls are not modelled. Defaults/ranges are MainFX choices.

## Parameters

| Group | Parameters |
| --- | --- |
| Main | `completion` 0..100% (default 0) |
| Center Point | `center_animation` Center/Start -> End; `center`, `center_start`, `center_end` vec2; `center_ease` 0..100% |
| Spin Blur | `angle_delta` -720..720 deg; `zoom_delta` 0..2; `blur_amount` 0..100%; `reverse_blur_direction`, `bi_directional_blur`, `lock_start_rotation`, `reverse_zoom_spiral` bool; `prism_weight` 0..100%; `edge_mode` Repeat/Mirror/Clamp |
| Prism Colors | `short_color` #0000ff, `mid_color` #00ff00, `long_color` #ff0000 |
| Animation Tuning | `ease_in`, `ease_mid`, `ease_out`, `dissolve_duration` 0..100% |

## Inputs and output

- Implicit `source` (outgoing, premultiplied RGBA8); required `to` input (role `image`, incoming).
- Output `rgba8`, `same` dimensions.

## Presets

`classic_clockwise`, `counter_ghost`, `bi_directional`, `spiral_out`, `prism_burst`.

## Build and fuel

Build with NinoCut SDK 1.8.0: `Build.exe --dir . --out <path>\plugin.wasm --no-package --json`. Two passes: `spin_blur` (rgba32f) and final shader. Nearest sampling only. Active cost is bounded at 7 rotational taps per pixel (each reading source and `to` with RGBA) plus 3 prism pass taps when `prism_weight*env > 0`. Host fuel: `min(2,000,000,000, 200,000,000 + width*height*1024)`; exact 0/100 completion returns source/to immediately.

## License

MIT. Clean-room implementation for NinoCut MainFX.
