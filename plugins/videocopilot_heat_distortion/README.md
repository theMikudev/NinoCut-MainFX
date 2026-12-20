# VC Heat Distortion

NinoCut MainFX effect `com.themikudev.mainfx.videocopilot_heat_distortion` - clean-room v3 implementation of the **Video Copilot Heat Distortion** look (AE plug-in, also included with Flight Kit).

Video Copilot documents only the feature list: realistic heat noise, image distortion, heat haze, advanced noise control and wind. No parameter names, defaults, ranges or formulas are published, so every control, range, preset and equation below is a clean-room approximation. No vendor code or binaries were used.

## Documentation mapping (feature -> clean-room control)

| Documented feature | Clean-room implementation |
| --- | --- |
| Realistic heat noise | Two decorrelated animated `fbm2` fields (plus a third for haze) sampled in noise space; `noise_scale` sets pixel feature size. |
| Advanced noise control | `detail` (1..6 fbm octaves), `speed` (vertical evolution in noise units per second), `seed` (deterministic pattern), `noise_scale`. |
| Image distortion | `distortion` (strength in pixels at 1080p, scaled by `height/1080`), `rise` (upward displacement bias), one bilinear refraction tap. |
| Heat haze | `heat_haze` blends a warm veil (1.0, 0.95, 0.88) over the refracted image, weighted by a slow shimmer field. |
| Wind | `wind` (force) and `wind_direction` scroll the noise-space coordinates along the wind vector. |
| Matte shaping (clean-room extra) | Optional `mask` input (role matte): white = full distortion/haze, black = untouched source. |

## Formulas (clean-room)

For pixel `(x, y)` with `u = x / S`, `v = y / S` (`S = noise_scale`), time `t`:

1. **Scroll.** `sx = cos(wd) * w * 3 * t`, `sy = (sin(wd) * w * 3 + speed) * t`, with `w = wind/100`, `wd = radians(wind_direction)`.
2. **Refraction vector.** `n1 = fbm2(u + sx, v + sy, seed, detail)`, `n2 = fbm2(u + sx + 31.7, v + sy + 17.3, seed + 19, detail)`; `fx = (n1 - 0.5) * 2`, `fy = (n2 - 0.5) * 2`.
3. **Displacement.** `amp = distortion * height / 1080 * mask`; sample the source bilinearly (clamped) at `(x + fx*amp, y + (fy - 0.6*rise/100)*amp)`. The `-0.6*rise` term biases heat upward.
4. **Haze.** `hz = clamp(fbm2(0.6u + 0.7sx + 7.1, 0.6v + 0.7sy + 3.9, seed + 41, detail) * 1.5 - 0.25, 0, 1)`; `hm = heat_haze/100 * mask * hz`; premultiplied RGB is mixed toward `(1.0, 0.95, 0.88) * alpha` by `hm`. Alpha is unchanged.

## Alpha and colour handling

Input and output are premultiplied RGBA8. Refraction samples premultiplied RGBA bilinearly with clamped edges; the haze mix moves premultiplied RGB toward haze colour times alpha, so output remains valid premultiplied RGBA and alpha is unchanged.

## Caps, approximations and performance

- Single `shader` pass. Zero displacement/haze early-outs and zero-tap copy occur when `distortion` is 0 and `heat_haze` is 0 (or the mask is black). Fully masked-out pixels still evaluate the mask tap only.
- Cost per pixel: 3 `fbm2` evaluations (each up to 6 octaves, 1/2/3 octaves typical) + 1 bilinear source tap (+1 mask tap when `mask` is bound). This is a bounded constant; fuel scales with `min(2,000,000,000, 200,000,000 + width*height*1024)` instructions, which comfortably covers it at 1080p. Prefer `detail` <= 4 for fast previews.
- The fbm-based refraction, wind scaling (x3), rise bias (0.6), haze threshold (1.5x - 0.25), warm veil colour and all presets are clean-room choices; they approximate the documented feature list rather than vendor output.
- Output is `rgba8`, dimensions `same`.

## Parameters

| Name | Type | Default | Range / options | Description |
| --- | --- | --- | --- | --- |
| distortion | float | 45 | 0..200 (pixels at 1080p) | Refraction strength, scaled by image height. |
| rise | float | 35 | 0..100 (%) | Upward bias of the vertical refraction field. |
| noise_scale | float | 90 | 4..600 (pixels) | Feature size of the heat noise. |
| detail | int | 3 | 1..6 (octaves) | fbm octave count (advanced noise control). |
| speed | float | 1 | -5..5 | Noise evolution speed per second. |
| wind | float | 25 | -100..100 (%) | Wind force scrolling the noise. |
| wind_direction | float | 0 | -180..180 (degrees) | Direction of the wind push. |
| heat_haze | float | 15 | 0..100 (%) | Strength of the warm haze veil. |
| seed | int | 1 | 0..9999 | Deterministic noise seed (not animatable). |

### Inputs

| Name | Role | Required | Use |
| --- | --- | --- | --- |
| mask | matte | no | Optional RGBA matte; its straight luma (0..1) scales distortion and haze. Absent = full effect. |

## Presets

| Preset | Description |
| --- | --- |
| desert_road | Warm road-mirage shimmer with rising heat and light haze. |
| campfire | Tight, fast, strong heat turbulence rising above a fire. |
| hot_hood | Broad gentle heat waves over a sun-heated surface. |
| wind_swept | Fast sideways shimmer pushed by strong wind with a hazy veil. |
| subtle_shimmer | Very light heat ripple and faint haze for background plates. |
| hazy_mirage | Large rolling refraction with heavy atmospheric haze. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/videocopilot_heat_distortion' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/videocopilot_heat_distortion' --out 'D:/fx/ninocut-fx-test/wave20/videocopilot_heat_distortion/plugin.wasm' --no-package --json
```

## Sources (public documentation)

- https://www.videocopilot.net/products/heatdistortion
- https://www.videocopilot.net/products/heatdistortion/product_tour
- Research summary: `research/parts/vendor_videocopilot.md` (Video Copilot - Heat Distortion)

License: MIT. Video Copilot and Heat Distortion are trademarks of Video Copilot / Final Image Inc.; this is an independent clean-room implementation.
