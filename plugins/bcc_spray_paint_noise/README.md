# BCC Spray Paint Noise

NinoCut MainFX effect `com.themikudev.mainfx.bcc_spray_paint_noise` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Spray Paint Noise** (BCC Art Looks), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented purpose of BCC Spray Paint Noise is to apply a flat spray-paint color to the image, affecting a percentage of pixels with random opacity, seeded noise, optional perturbation, an optional paint source layer and an Apply Mode.

### Clean-room model

1. **Input**: premultiplied RGBA is un-premultiplied to straight RGB. Early-out: if Percentage is 0 or Maximum Opacity is 0 the effect is an exact identity.
2. **Perturbation** (default 0 = early-out): jitters the noise lookup coordinates `px = x + (hash2(x*0.137 + ps*1.73 + 0.5, y*0.211 + ps*0.91 + 3.3) - 0.5) * amp` and `py = y + (hash2(x*0.193 + ps*2.39 + 7.1, y*0.157 + ps*1.31 + 5.7) - 0.5) * amp` with `amp = perturbation/100 * 16` pixels and `ps = perturbation_seed`.
3. **Coverage field** (with seed `s = noise_seed`):
   `n = 0.62 * (0.67 * noise2(px*0.42, py*0.42, s*1.37+0.5) + 0.33 * noise2(px*1.31+11.3, py*1.31+5.9, s*2.11+3.5)) + 0.38 * hash2(floor(px)+0.5+s*3.17, floor(py)+0.5+s*5.71)`;
   `mask = smoothstep(1 - percentage/100 - 0.045, 1 - percentage/100 + 0.045, n)`. The smooth noise gives spray blotches, the hash term gives fine speckle.
4. **Paint source**: flat **Paint Color** (sRGB hex clamped 0..1) by default. If the optional `paint_layer` input is supplied (`input_available("paint_layer")`), straight RGB is sampled nearest at `(x, y)` and its alpha multiplies the paint opacity.
5. **Opacity**: random per-pixel `op = mask * mix(min_opacity, max_opacity, hash3(x*0.713+s*1.37+1.3, y*0.517+s*0.73+9.1, s*3.71+0.5)) * layer_alpha` (min/max ordered if reversed).
6. **Apply Mode** (paint `t` blended over straight source `s`, result mixed by `op`): Normal = t, Add = clamp(s+t), Screen = 1-(1-s)(1-t), Multiply = s*t, Overlay, Soft Light (Pegtop-style), Lighten = max(s,t), Darken = min(s,t). `out_straight = mix(s, blend(s, t), op)`.
7. **Alpha**: `out_a = sa + op*(1 - sa)` (paint adds coverage in transparent regions; opaque sources stay opaque). Result is premultiplied, then **Mix with Original** `k`: premultiplied RGBA = `mix(result, source, k)`.

All numeric curves (coverage noise mix, threshold smoothstep, opacity hash, perturbation amplitude, Apply Mode formulas) are clean-room approximations. Shared Continuum controls (GPU Rendering, PixelChooser/Mocha, Compare Mode, Beat Reactor) are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| percentage | float | 25 | 0..100 % | Spray coverage percentage (threshold 1 - p/100, edge half-width 0.045). |
| paint_color | color | "#e6e6e6" | - | Flat paint color when no paint_layer input is connected. |
| min_opacity / max_opacity | float | 35 / 100 | 0..100 % | Random per-pixel paint opacity bounds. |
| apply_mode | enum | "Normal" | Normal, Add, Screen, Multiply, Overlay, Soft Light, Lighten, Darken | Paint/source blend mode. |
| noise_seed | int | 1 | 0..9999 | Coverage and opacity seed. |
| perturbation | float | 0 | 0..100 % | Noise coordinate jitter up to +/-8 px. |
| perturbation_seed | int | 1 | 0..9999 | Perturbation hash seed. |
| mix_with_original | float | 0 | 0..100 % | 0 = sprayed result, 100 = source. |

**Inputs**: `paint_layer` (role image, optional) - paint source layer sampled nearest at (x, y); straight RGB replaces Paint Color and its alpha scales opacity.

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| fine_speckle | Light white speckle spray. | percentage 18, #f2f2f2, opacity 40..95, seed 3 |
| red_splatter | Heavy red splatter with perturbation. | percentage 55, #ff3b30, opacity 55..100, seed 11, perturbation 25 |
| screen_mist | Cool blue mist screened over the image. | percentage 35, #8fd3ff, Screen, opacity 20..70, perturbation 10 |
| multiply_grit | Dark gritty multiply speckle. | percentage 45, #404040, Multiply, opacity 60..100 |
| overlay_gold | Golden overlay flecks. | percentage 30, #ffd166, Overlay, perturbation 15 |
| soft_light_haze | Pale haze via Soft Light. | percentage 40, #cfe8ff, Soft Light, opacity 25..80 |
| heavy_cyan_add | Dense additive cyan spray. | percentage 65, #00e5ff, Add, opacity 70..100, perturbation 80 |

## Fuel budget and verified limits

SDK 1.8.0 budget: `min(2,000,000,000, 200,000,000 + width*height*1024)`. The shader is single-pass with zero texture taps, zero loops and at most 5 noise/hash calls per pixel (perturbation adds 2 hashes, coverage 2 value-noise + 1 hash, opacity 1 hash; early-outs skip them at Percentage 0 / max opacity 0). When active, `paint_layer` adds 4 nearest scalar fetches per affected pixel. No buffers or extra passes. Build validation with SDK 1.8.0 `Build.exe --check` and build pass; render validation is done by the suite harness.
