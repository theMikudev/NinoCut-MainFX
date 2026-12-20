# BCC+ Lens Flare Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_lens_flare_dissolve_2` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Lens Flare Dissolve** (BCC Transitions). It was implemented only from public control descriptions and research notes. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

The transition combines an underlying cross-dissolve from the implicit `source` clip into the required `to` clip with an automatically animated lens flare that conceals the dissolve. Output is premultiplied RGBA8 at source dimensions. `completion` 0 returns source unchanged and 100 returns `to` unchanged through nearest-sampling early-outs; every intermediate value runs the flare.

### Clean-room model

- **Timing**: `t = completion/100`. Ease In/Out blend `u` toward quadratic curves; `env = (4u(1-u))^(1+EaseMid/100)` peaks mid-transition. The underlying dissolve weight `d = clamp(0.5 + (t-0.5)/max(DissolveDuration/100, 0.0001), 0, 1)` uses raw progress.
- **Flare coordinates**: Position and Pivot are normalized picture coordinates mapped to `n*(size-1)`. The pixel offset from Position is rotated by `-Angle` and divided by `Scale*min(width,height)`; local X is additionally divided by Aspect.
- **Elements**: analytic core plus tight hotspot, halo ring at radius 0.62, anamorphic streak along local X, six angular rays (`cos(3*angle)^16` with slow shimmer), five bounded ghosts spaced along the Position-to-Pivot axis (positions -0.35, 0.15, 0.65, 1.15, 1.65 with cycling prismatic tints), and a soft border edge flare sized by Edge Size.
- **Occlusion**: the selected channel (Luma/Red/Green/Blue, optionally inverted) is sampled nearest at the flare position from the dissolving image. Values above Threshold within Softness attenuate the flare; Threshold 100 effectively removes occlusion, 0 suppresses the flare in dark areas only.
- **Flicker / Noise**: smooth two-sine flicker scales the flare. Direct `fbm2` noise in local flare coordinates (1..8 octaves, domain warp from Noise Texture, Softness blends toward a single octave) modulates all flare elements.
- **Blend**: Add or Screen over the dissolving premultiplied image. Emitted flare light also lifts alpha for transparent sources; RGB is clamped to alpha.

### Clean-room approximations

- No vendor sprites, 3D flare scene, or host animation modes exist; the flare is a deterministic procedural model driven by `completion`, `time` and params.
- The Color Correct group and OSC/GPU rendering selectors from the vendor control list are not modelled; use the separate MainFX color effects for grading.
- Motion is analytic rather than a true optical point-spread simulation; rays, ghosts and streaks can look stylised at extreme Scale/Aspect.
- Ranges and defaults are MainFX choices, not published vendor values.

## Parameters

| Group | Parameters |
| --- | --- |
| Main | `completion` 0..100% (default 0) |
| Flare | `blend` Add/Screen; `flare_color`; `flare_brightness` 0..400%; `flare_pos`, `flare_pivot` vec2; `flare_scale` 0.1..4; `flare_aspect` 0.25..4; `flare_angle` -180..180 deg; `flare_softness` 0..100% |
| Occlusion | `occlusion_channel` Luma/Red/Green/Blue; `occlusion_invert`; `occlusion_threshold` 0..100%; `occlusion_softness` 0..100% |
| Flicker | `flicker_amount` 0..100%; `flicker_speed` 0..20 |
| Edge Flare | `edge_flare_amount` 0..100%; `edge_flare_size` 0..100% |
| Noise | `noise_amount` 0..100%; `noise_scale` 1..100; `noise_x_offset`, `noise_y_offset` -100..100%; `noise_detail` int 1..8; `noise_texture` 0..100%; `noise_softness` 0..100% |
| Animation Tuning | `ease_in`, `ease_mid`, `ease_out`, `dissolve_duration` 0..100% |

## Inputs and output

- Implicit `source`: outgoing image (premultiplied RGBA8).
- `to` (role `image`, required): incoming/reveal image.
- Output: `rgba8`, `same` dimensions.

## Presets

`warm_classic`, `cool_anamorphic`, `soft_screen`, `aggressive_ghosts`, `late_ease_mid`.

## Build and fuel

Build with NinoCut SDK 1.8.0: `Build.exe --dir . --out <path>\plugin.wasm --no-package --json`. Single pass, nearest input sampling only; the active path takes 3 occlusion channel samples per clip, 5 ghost distance evaluations, 2 direct-noise fBm calls (1 + 1..8 octaves) and 2 analytic sine flicker terms per pixel. No loops depend on radius or image size. Host fuel is deterministic: `min(2,000,000,000, 200,000,000 + width*height*1024)`; exact 0/100 completion skips the active path.

## License

MIT. Clean-room implementation for NinoCut MainFX.
