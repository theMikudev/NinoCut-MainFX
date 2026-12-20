# BCC+ Smoke and Fog Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_smoke_and_fog_dissolve` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC+ Smoke and Fog Dissolve** (BCC Transitions). Implemented only from public control descriptions and research notes. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

The effect overlays two evolving procedural atmosphere layers over a dissolve from the implicit `source` into the required `to` clip:

1. **Fog** - low-frequency fBm banks with one slow domain-warp, shaped by Scale, Contrast and Level, drifting at Fog Speed, coloured by Fog Color and composited with Normal, Add or Screen. Random adds a deterministic smoothly varying seed offset.
2. **Smoke** - rising domain-warped fBm shaped by Smoke Sprite (Billows, Wispy, Dense, Turbulent), Scale, Density octaves, Coherence, Contrast and Sprite Softness, then composited Normally in Smoke Color.
3. **Prism** (optional) - a 3-tap colour wave split driven by Amount and an eased mid-transition envelope. Weight blends between a stepped horizontal RGB split (0) and smooth continuous radial long/mid/short waves (100), tinted by Long/Mid/Short Color.
4. **Progress** - exact `completion` 0 returns source and 100 returns `to` unchanged through nearest-sampling early-outs (prism bypassed at both). Active transitions use eased timing: `env=(4u(1-u))^(1+EaseMid/100)`; `presence=0.65+0.35*env` keeps atmosphere across the active duration and strongest mid-transition. Underlying dissolve weight `d=clamp(0.5+(t-0.5)/max(Dissolve Duration/100,0.0001),0,1)` uses raw progress.

### Clean-room approximations

- Vendor image sprites are replaced by four procedural noise styles (sprite softness widens the density transition).
- Vendor Prism Weight describes stepped vs. smooth waves; here it blends a horizontal stepped RGB split with radial 3-wave dispersion, using colour chips as wave weights.
- Prism is evaluated after the fog/smoke composite in a second pass; its 3 pass taps add a small constant cost.
- OSC/GPU rendering controls and Color Correct group from the vendor list are not modelled; defaults and ranges are MainFX choices.

## Parameters

| Group | Parameters |
| --- | --- |
| Main | `completion` 0..100% (default 0) |
| Smoke | `smoke_sprite` enum; `smoke_speed` -4..4; `smoke_opacity` 0..100%; `smoke_contrast` 0..100%; `smoke_color`; `smoke_coherence` 0..100%; `smoke_scale` 0..100%; `smoke_density` int 1..8; `smoke_softness` 0..100% |
| Fog | `fog_opacity` 0..100%; `fog_scale` 0..100%; `fog_contrast` 0..100%; `fog_color`; `fog_level` int 1..8; `fog_speed` -4..4; `fog_blend` Normal/Add/Screen; `fog_random` bool |
| Prism | `prism_enable`; `prism_amount` 0..100%; `prism_weight` 0..100%; `short_color`, `mid_color`, `long_color` |
| Animation Tuning | `ease_in`, `ease_mid`, `ease_out`, `dissolve_duration` 0..100% |

## Inputs and output

- Implicit `source` (outgoing, premultiplied RGBA8); required `to` input (role `image`, incoming).
- Output `rgba8`, `same` dimensions.

## Presets

`morning_mist`, `dense_whiteout`, `wispy_ghost`, `turbulent_prism`, `random_embers`.

## Build and fuel

Build with NinoCut SDK 1.8.0: `Build.exe --dir . --out <path>\plugin.wasm --no-package --json`. Nearest input sampling only. Pass `atmo` uses 4 nearest samples per clip for the dissolve plus bounded direct noise (fog: 2-octave warp + Fog Level field; smoke: 2-octave warp + style-biased Density field, both capped at 8); the prism pass adds 3 pass taps when active. No radius-dependent loops. Host fuel: `min(2,000,000,000, 200,000,000 + width*height*1024)`; exact 0/100 completion returns source/to immediately.

## License

MIT. Clean-room implementation for NinoCut MainFX.
