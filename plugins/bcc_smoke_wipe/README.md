# BCC+ Smoke Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_smoke_wipe` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC+ Smoke Wipe** (BCC Transitions). Implemented only from public control descriptions and research notes. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

`completion` 0 returns the outgoing `source` unchanged and 100 returns the required `to` image unchanged (nearest-sampling early-outs). Between them the incoming clip is revealed across a smoky wipe front:

1. **Wipe field** - projection along `wipe_angle` normalized between the extreme frame corners (0..1).
2. **Gradient modulation** - when enabled, `gradient_intensity` blends the wipe field toward a Linear (along `gradient_angle`) or Radial (about `gradient_center`) gradient. `Sweep` crosses the frame, `From Center` expands outward, `To Center` runs inward; Radial treats Sweep like From Center.
3. **Matte** - coarse 2-octave fBm warps the eased front boundary; `matte_choke` shifts it, `matte_softness` controls edge width and `matte_blur` broadens both the matte transition and the holdback/smoke band.
4. **Smoke** - three direct-noise evaluations (2+2 octaves for warp and boundary, 1..8 octaves for the smoke itself) in four procedural styles: Billows, Wispy, Dense (extra octave), Turbulent (strong warp). Smoke blooms in a Gaussian band around the front, trails into the revealed side and subtracts a bounded smoke-holdback term from the reveal mask before the premultiplied dissolve.
5. **Compositing** - smoke colour is blended normally over the masked dissolve; alpha is preserved/expanded consistently and RGB clamped to alpha.

### Clean-room approximations

- Vendor image sprites are replaced by procedural noise styles; there is no separate fog layer or holdback matte view mode. `matte_blur` widens the analytic edge/band instead of running a kernel.
- `View Matte` and OSC/GPU rendering selectors are not exposed; the Color Correct group from the vendor list is not modelled. Defaults and ranges are MainFX choices.
- Smoke front distortion is a single 2-octave warp, so strong choke + high softness can reveal small smoke islands near the frame border.

## Parameters

| Group | Parameters |
| --- | --- |
| Main | `completion` 0..100% (default 0); `wipe_angle` -360..360 deg (default 0) |
| Gradient | `gradient_enable`; `gradient_type` Linear/Radial; `gradient_mode` Sweep/From Center/To Center; `gradient_intensity` 0..100%; `gradient_angle` -360..360; `gradient_center` vec2 |
| Matte | `matte_softness` 0..100%; `matte_choke` -100..100%; `matte_blur` 0..100% |
| Smoke | `smoke_sprite` enum; `smoke_speed` -4..4; `smoke_opacity`, `smoke_contrast`, `smoke_coherence`, `smoke_scale`, `sprite_softness` 0..100%; `smoke_density` int 1..8; `random_seed` 0..9999; `smoke_color` |
| Animation Tuning | `ease_in`, `ease_out` 0..100% |

## Inputs and output

- Implicit `source` (outgoing, premultiplied RGBA8); required `to` input (role `image`, incoming).
- Output `rgba8`, `same` dimensions.

## Presets

`classic_billows`, `diagonal_wisp`, `radial_dense`, `turbulent_iris`, `linear_sweep_eased`.

## Build and fuel

Build with NinoCut SDK 1.8.0: `Build.exe --dir . --out <path>\plugin.wasm --no-package --json`. Single pass, nearest sampling only: 4 source samples + 4 `to` samples, then direct noise (boundary warp 2 octaves, smoke warp 2 octaves, smoke 1..8 octaves) with no radius- or resolution-dependent loops. Host fuel: `min(2,000,000,000, 200,000,000 + width*height*1024)`; exact 0/100 completion returns source/to immediately.

## License

MIT. Clean-room implementation for NinoCut MainFX.
