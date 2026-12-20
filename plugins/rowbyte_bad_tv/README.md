# Rowbyte Bad TV

NinoCut MainFX effect `com.themikudev.mainfx.rowbyte_bad_tv`. Clean-room remake of the documented **Rowbyte Bad TV** (TV Distortion Bundle) controls from `research/parts/vendor_rowbyte_b.md`; no vendor source code or binaries were used. Official defaults, ranges and internal formulas are not published, so every range, default and formula below is an explicit clean-room definition.

## Function

Recreates analog television with poor reception: signal-based row distortion, wavy scan distortion, horizontal and vertical sync offset, moving contrasting ghost bars, noise, moving scanline overlay and Stretch/Tile edge handling.

## Behavior and formulas

- **Time:** `t = time` in Automatic; `t = Manual Time` (clamped -100..100 s) in Manual. All animation phases and noise use `t`; `tick = floor(t * 12)` drives stepped hashes.
- **Edges (Distortion Mode):** every displaced tap uses nearest sampling; **Stretch** clamps out-of-range coordinates to the edge pixel, **Tile** repeats the image.
- **Signal Distortion:** per-row (`floor(y)`) smooth `noise2` plus stepped hash, horizontal shift `(0.55*n1 + 0.45*n2) * Signal * 70 px`; vertical jitter `(hash - 0.5) * Signal * 6 px`.
- **Scan Distortion:** vertical sine waves, displacement X `(0.65 sin(v*wf + 2.1t + ...) + 0.35 sin(0.47 v*wf - 1.37t + 1.7)) * Scan * 36 px`, Y `cos(0.31 v*wf + 1.1t) * Scan * 4 px`, with `wf = 2π (10 + 26*Scan)`.
- **Horizontal Sync:** tear bands of height `10 + 46(1 - H)` px; a band shifts by `(hash - 0.5) * 2 * H * width * 0.32` when its hash exceeds `1 - (0.20 + 0.45H)`; plus a global rolling horizontal phase `(fract(t(0.04 + 0.18H) + 0.15*hash(tick)) - 0.5) * H * width * 0.5`.
- **Vertical Sync:** `(0.45 sin(2.3t) + 0.75 * jump(4 Hz hash in [-1,1])) * V * height * 0.32 px` vertical roll.
- **Bars Overlay:** moving sinusoidal bars `b = 0.5 + 0.5 sin(2π(u(2.5 + 2.5*Bars) + 0.55v + 0.17t))`; smoothstepped contrast `bsh = 2*smoothstep(0.2, 0.8, b) - 1` adds `bsh * Bars * 0.38` to R, 0.9x to G and 0.8x to B (brightens/darkens contrasting bands, ghosting overlay).
- **Noise:** block grain, cell size `1 + floor(3*Noise)` px, three independent `hash3` channels re-seeded at 24 steps/s, centered to [-0.5, 0.5), added at `0.55 * Noise`.
- **Scanline Overlay:** period `max(2*Thickness, 4)` px; phase `mod(y + 6*t*Speed, period)` (negative Speed reverses motion); distance `d` to the nearest line center; coverage `1 - smoothstep(0.55*ht, ht + 1.25, d)` with `ht = Thickness/2`; RGB multiplied by `1 - coverage * Overlay * 0.72`.
- **Blend w/Original:** premultiplied output `mix(damaged, source, Blend/100)`; RGB of the damaged result is clamped to its alpha. Alpha follows the displaced tap.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `time_control` | enum | Automatic | Automatic, Manual | Time & Mode | Timeline-driven vs manually animated time. |
| `manual_time` | float | 0 s | -100..100 s | Time & Mode | Time value used in Manual. |
| `distortion_mode` | enum | Stretch | Stretch, Tile | Time & Mode | Clamp vs repeat at frame edges. |
| `signal_distortion` | float | 35 % | 0..100 | Distortion | Signal-based row noise. |
| `scan_distortion` | float | 30 % | 0..100 | Distortion | Wavy scan displacement. |
| `horizontal_sync` | float | 20 % | 0..100 | Sync | Tear bands and horizontal roll. |
| `vertical_sync` | float | 10 % | 0..100 | Sync | Vertical roll and jumps. |
| `bars_overlay` | float | 15 % | 0..100 | Overlay | Moving contrasting ghost bars. |
| `noise` | float | 20 % | 0..100 | Overlay | Animated block grain. |
| `scanline_overlay` | float | 25 % | 0..100 | Scanlines | Scanline darkening. |
| `scanline_speed` | float | 20 px/s | -100..100 | Scanlines | Motion speed (6 px/s per unit); negative reverses. |
| `scanline_thickness` | float | 3 px | 1..16 | Scanlines | Scanline thickness. |
| `blend_original` | float | 0 % | 0..100 | Mix | 0 = damaged, 100 = original. |

## Presets

| Preset | Description |
| --- | --- |
| `classic_bad_reception` | Balanced analog reception with mild sync loss, bars, grain and scanlines. |
| `wavy_vhs` | Strong wavy scan, rolling drift, thick dark scanlines moving in reverse. |
| `sync_loss` | Heavy tearing, vertical jumps, tiled edges, bars and dense grain. |
| `heavy_static` | Low-signal chaos with strong signal distortion, bars, grain and thick scanlines. |
| `ghost_bars` | Moving contrasting ghost bars dominate. |
| `clean_vcr` | Almost clean tape: faint grain and subtle fine scanlines. |
| `manual_scan_tuning` | Manual-time snapshot with wavy scan; keyframe `manual_time`. |

## Clean-room definition, limits and approximations

- **Defaults/ranges:** undocumented officially; chosen above. `manual_time` and the explicit Manual static parameter are clean-room additions enabling manual animation; `scanline_speed` is unitless officially and mapped here to 6 px/s per unit.
- **Approximations:** Signal Distortion is a per-row noise field, Scan Distortion is a sum of two vertical sine waves, Horizontal Sync is hashed tear bands + roll, Vertical Sync is sine + stepped hash roll, Bars Overlay is a moving sinusoidal contrast overlay, scanlines are an analytic soft dark line kernel, noise is blocky per-channel hash grain. Edge behavior is direct nearest clamp/repeat (no displacement maps). Alpha follows displaced taps; RGB is clamped to alpha.
- **Not implemented:** vendor displacement-map machinery, registration watermark, AE/Premiere-specific rendering, undocumented factory presets. **Fidelity:** clean-room approximation, not pixel-identical to Rowbyte.
- **Performance / fuel:** single shader, no passes/loops/kernels. Exactly 4 nearest source taps (R, G, B, alpha at one displaced coordinate). Hashes: signal 2, sync 2-3, noise 3 hash3, bars 1 sine, scanlines 1 mod/smoothstep; each overlay early-outs at zero amount. Host budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`; no CLI renders were run in this wave.
- **Determinism:** stateless and deterministic pure function of pixel, time/manual_time, parameters and seed constants. Output RGBA8 at source dimensions, 32-bit float math.
