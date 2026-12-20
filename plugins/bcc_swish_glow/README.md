# BCC+ Swish Glow

NinoCut MainFX effect `com.themikudev.mainfx.bcc_swish_glow` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC+ Swish Glow** (BCC Transitions). Implemented only from public control descriptions and research notes. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

The effect pans from the implicit `source` clip to the required `to` clip like a fast camera swish with a soft film glow over the active transition. `completion` 0 returns source unchanged and 100 returns `to` unchanged; both are exact nearest-sampling early-outs that bypass pan, blur and glow.

### Clean-room model

1. **Timing / direction** - `t=completion/100`; `u` eases through quadratic Ease In/Out and a smoothstep Ease Mid blend. Envelope `env=(4u(1-u))^(1+0.5*EaseMid/100)`. Pan directions: Right to Left, Left to Right, Top to Bottom, Bottom to Top; Invert Wipe maps 0<->1 and 2<->3. In exit-to-entry normalized coordinate `q`, local outgoing coordinate is `q+camA` and incoming is `q+camB-(1+gap)`, where `gap=0.5*Separation/100`, `camB=u*(1+gap)` and `camA=clamp(u*(0.6+0.4*RollSpeed/100),0,1)*(1+gap)`. Values outside 0..1 are absent; a gap shows black or Background Color.
2. **Motion blur** - 7 nearest taps offset along the pan axis by `((k-3)/3)*0.085*(MotionBlur/100)*env`, triangular weights `4-|k-3|` (sum 16), averaged per channel.
3. **Highlight extraction** - primary and secondary thresholds map luminance (or `max(luma,alpha)` when Glow from Alpha is on) to a smoothstep excess `((lum-thr)/(1-thr))^2(3-2x)`; colour is optionally desaturated toward luminance. A zero glow is emitted at exact endpoints.
4. **Glow blur** - separable 9-tap triangular kernels (weights `5-|k-4|`, sum 25) at pixel step `max(1,minDim*(0.0015+0.0007*radius))`. Primary radius uses Glow Radius; secondary horizontal/vertical blur runs on the primary result with Secondary Radius (double-blur pyramid for a wider soft falloff).
5. **Compositing** - glow strength uses `floor=0.45+0.55*env`, so glow is present throughout every active frame and strongest mid-swish. Primary/secondary colours multiply their blurred highlights; Glow Under Source attenuates glow over opaque pixels; Screen or Add apply mode; alpha receives glow luminance and Glow Boost Alpha on non-opaque pixels, RGB clamped to alpha.

### Clean-room approximations

- The swish is two adjacent tiled clips with a configurable gap, not a 3D camera. The secondary glow reuses the primary blur output, giving a wider two-stage falloff rather than independent RGB-scaled blurs.
- Vendor RGB Independent Glows, threshold colour, Secondary Link, Glow Radius X/Y, Apply-Mode variants beyond Screen/Add and the color-correct group are not modelled. Edge Handling is not exposed (nearest sampling inside the valid clip rectangle; absent pixels show background).
- The 9-tap kernels are sparse at large radii (visible stepping possible on tiny hard highlights); defaults/ranges are MainFX choices.

## Parameters

| Group | Parameters |
| --- | --- |
| Main | `completion` 0..100%; `invert_wipe`; `pan_direction` Right to Left/Left to Right/Top to Bottom/Bottom to Top; `roll_speed` 0..200%; `separation` 0..200%; `motion_blur` 0..100%; `use_colored_background`; `background_color` |
| Film Glow | `glow_intensity` 0..200%; `glow_color`; `glow_radius` 0..100%; `glow_desaturation` 0..100%; `glow_threshold` 0..100%; `glow_from_alpha`; `glow_boost_alpha` 0..100%; `glow_under_source` 0..100% |
| Secondary Glow | `secondary_enable`; `secondary_intensity` 0..200%; `secondary_color`; `secondary_radius` 0..100%; `secondary_threshold` 0..100% |
| Extras | `glow_apply_mode` Screen/Add |
| Animation Tuning | `ease_in`, `ease_mid`, `ease_out` 0..100% |

## Inputs and output

- Implicit `source` (outgoing, premultiplied RGBA8); required `to` input (role `image`, incoming).
- Output `rgba8`, `same` dimensions.

## Presets

`classic_swish`, `fast_white_flash`, `vertical_gap`, `inverted_soft`, `flash_add_wide`.

## Build and fuel

Build with NinoCut SDK 1.8.0: `Build.exe --dir . --out <path>\plugin.wasm --no-package --json`. Seven stages (`pan`, `glow_src`, `blur1_h`, `blur1_v`, `blur2_h`, `blur2_v`, final shader), nearest sampling only. Active cost is bounded: `pan` takes up to 7 taps selecting source or `to` (at most 7 clip samples per channel); `glow_src` 1 pass read; four 9-tap pass-buffer blurs (36 pass reads); final 3 pass reads. No loop depends on radius, speed or resolution beyond tap spacing. Host fuel: `min(2,000,000,000, 200,000,000 + width*height*1024)`; exact 0/100 completion returns source/to and zeroes the glow.

## License

MIT. Clean-room implementation for NinoCut MainFX.
