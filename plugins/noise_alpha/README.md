# Noise Alpha

NinoCut MainFX effect `com.themikudev.mainfx.noise_alpha` (After Effects 27.0.1 Noise & Grain, catalog `fx-native-noise-alpha`).

Noise Alpha adds noise to the alpha channel, producing grainy or shifting transparency. Static types produce fixed noise per Random Seed; Animation types animate with Noise Phase (and elapsed time) and can loop seamlessly with Cycle Noise.

## Formula (explicit NinoCut definition)

Adobe describes the noise types, alpha modes and remapping qualitatively and gives the 0..255 overflow examples, but not the noise generator, numeric defaults or ranges. NinoCut uses this deterministic model:

- **Pixel coordinates**: `px = x * 0.731 + 3.1`, `py = y * 0.613 + 7.7`; `time = frame / fps` in seconds; `duration` in seconds.
- **Noise sample `n` in [0,1)**:
  - **Unique Random / Squared Random** (static): `n = hash3(px, py, random_seed + 1)`. Independent of frame and Noise Phase.
  - **Uniform Animation / Squared Animation** (animated, Cycle Noise off): `n = noise3(px, py, noise_phase + time, random_seed * 0.37 + 5)`. Noise morphs smoothly as Noise Phase and time advance (one phase unit per second); keyframing Noise Phase changes speed/direction.
  - **Animated with Cycle Noise on**: `p = fract((time / max(duration, 1e-4)) * cycle_revolutions + noise_phase)`; `n = noise3(px + 1.7 * sin(2*pi*p), py + 1.7 * cos(2*pi*p), random_seed * 0.37 + 11, 5)`. The sample path is exactly periodic in `p`, so the animation loops seamlessly once every layer duration (`cycle_revolutions` loops per duration).
- **Signed noise**: `v = 2 * n - 1` in [-1,1]. For Squared types `v = sign(v) * sqrt(|v|)`, pushing magnitudes toward +/-1 for higher contrast. Noise delta `d = v * amount / 100`.
- **Original Alpha mask** `M` (`alpha` = original premultiplied alpha 0..1):
  - **Add**: `M = 1` (equal noise in transparent and opaque areas).
  - **Clamp**: `M = 1` when `alpha >= 0.999`, else `0` (noise only in fully opaque areas; partially transparent pixels keep their original alpha).
  - **Scale**: `M = alpha` (noise grows with opacity; none in fully transparent areas).
  - **Edges**: `M = 4 * alpha * (1 - alpha)` (noise only in partially transparent edge areas, peaking at alpha 0.5 and zero at fully transparent/opaque).
  Raw alpha `raw = alpha + d * M`.
- **Overflow** (normalized equivalent of Adobe's 0..255 examples):
  - **Clip**: `clamp(raw, 0, 1)`.
  - **Wrap Back**: `1 - |mod(raw, 2) - 1|` (reflects into range: 258 becomes 252, -3 becomes 3 in 0..255 code values).
  - **Wrap**: `clamp(mod(raw * 255, 256) / 255, 0, 1)` (258 becomes 2, 256 becomes 0, -3 becomes 253, 255 stays 255).
- **Color**: straight RGB is preserved (transparent pixels contribute straight RGB 0) and re-premultiplied by the new alpha: `rgb_out = straight_rgb * alpha_out`, `a_out = alpha_out`.
- **Limits**: Amount 0..100%, random_seed 0..1000 (integer steps give uncorrelated patterns), noise_phase -100..100 revolutions, cycle_revolutions 0.1..20. Cost: one hash3/noise3 per pixel.

NinoCut defaults are choices (Adobe does not document numeric defaults): Noise Unique Random, Amount 50, Original Alpha Add, Overflow Clip, Random Seed 0, Noise Phase 0, Cycle Noise off, Cycle (in Revolutions) 1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| noise | enum | "Unique Random" | Unique Random, Squared Random, Uniform Animation, Squared Animation | Noise type: Unique Random and Squared Random are static per Random Seed; Uniform Animation and Squared Animation animate smoothly with Noise Phase and time; Squared types have higher contrast. |
| amount | float | 50 | 0..100 (percent) | Magnitude of the noise added to alpha, as a percentage of the full 0..1 alpha range. |
| original_alpha | enum | "Add" | Add, Clamp, Scale, Edges | How noise is applied relative to the original alpha: Add adds noise equally in transparent and opaque areas; Clamp adds noise only in fully opaque areas; Scale scales noise by opacity; Edges adds noise only in partially transparent edge areas. |
| overflow | enum | "Clip" | Clip, Wrap Back, Wrap | Remaps alpha values outside 0..255: Clip clamps to 0..255; Wrap Back reflects into range (258 -> 252, -3 -> 3); Wrap wraps modulo 256 (258 -> 2, 256 -> 0, -3 -> 253). |
| random_seed | float | 0 | 0..1000 | Seed selecting the random noise pattern. Animate it to switch/flash patterns between frames. |
| noise_phase | float | 0 | -100..100 (revolutions) | Phase driving noise animation for the Animation types (smooth morphing; keyframe it to animate). With Cycle Noise on it offsets the loop phase. |
| cycle_noise | bool | false | bool | On: animation types play a seamless noise loop that repeats once per layer duration. Off: Noise Phase plus elapsed time advance continuously. |
| cycle_revolutions | float | 1 | 0.1..20 (revolutions) | Number of noise revolutions completed per loop when Cycle Noise is on; higher values repeat faster. |

## Presets

| Preset | Description |
| --- | --- |
| `unique_random` | Static uniform random alpha noise (Unique Random, Amount 50, Add, Clip). |
| `squared_random` | Static high-contrast alpha noise with reflective overflow. |
| `uniform_animation` | Smoothly animated alpha noise scaled by opacity. |
| `squared_animation` | Animated high-contrast noise restricted to alpha edges with wrap overflow. |
| `looping_edges` | Seamless looping animated edge noise, two revolutions per layer duration. |
| `clamp_opaque` | Noise only in fully opaque areas, clipped. |

## Notes and limitations

- Output is RGBA8, dimensions same as source; alpha is clamped to 0..1 at output as usual.
- Unique/Squared Random ignore Noise Phase and frame; animate Random Seed for flashing static noise or use Animation types for smooth motion.
- Cycle Noise only affects the Animation types; it uses the render sequence `duration` as the loop length.
- Clamp treats only fully opaque alpha (>= 0.999) as opaque; Edge mode uses a smooth 4*alpha*(1-alpha) window so 8-bit edge anti-aliasing gets the strongest noise.
- For renders shorter than the full composition, the cycle still completes in composition-duration time.

## Build

`Build.exe --dir plugins\noise_alpha --check --json` then `Build.exe --dir plugins\noise_alpha --json`. License MIT. Original NinoCut DSL v3 implementation.
