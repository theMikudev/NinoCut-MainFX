---
name: mainfx-sapphire-dissolvewaves
description: mainfx-sapphire-dissolvewaves usage notes for the NinoCut MainFX suite.
---

# DissolveWaves

Use `com.themikudev.mainfx.sapphire_dissolvewaves` for a wave-warp dissolve transition. Required input: `--effect-input to=<image>` (source = outgoing first clip, `to` = incoming second clip).

- `progress` 0..1; `transition_dir` "Dissolve Off to Bg" (default) or "Dissolve On from Bg"; `auto_trans=true` ramps by `frame/(duration_frames-1)`. `slow_in`/`slow_out` default 0.5. Exact effective progress 0/1 returns raw source/to.
- Waves: `frequency` default 3 (0.01..64 cycles per min frame dimension), `amplitude` default 0.3 (-4..4; displacement = amp*sin(pi*p)*wave*0.09*minwh), `rel_amp2` default -1 (-4..4; negative unwraps `to` from the opposite direction), `angle` default 45, `displace_angle` default 90 (0 = compression-expansion, 90 = side-to-side), `phase_start` default 0 (-64..64 cycles), `phase_speed` default 0 (-16..16 cycles/transition).
- Sampling: `wrap_x`/`wrap_y` No|Tile|Reflect (default Reflect), nearest only; `filter` is a parity no-op. `opacity` All Opaque|Normal|As Premult (default Normal).
- Presets: start, quarter_waves, half_defaults, half_strong, half_fine, half_compress, half_phase_travel, reverse_quarter, three_quarter, full.
- Limits/fuel: single shader, no loops/passes/buffers/state; two nearest lookups per channel per pixel (source and `to`, 8 channel reads/pixel) plus one sine wave evaluation, and single-sine clean-room wave approximation. No crop/mask/motion-blur/adaptive filter. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolvewaves --effect-preset half_defaults --effect-input to=shot2.png`.
