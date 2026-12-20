# BCC+ Grain

NinoCut MainFX effect `com.themikudev.mainfx.bcc_grain` — a clean-room, single-file remake of the documented Boris FX Continuum 2027 effect **BCC+ Grain** (BCC Film Style), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs, presets or assets were used.

## Behavior

BCC+ Grain is the Continuum 2027 film-grain emulator that replaces the legacy BCC Film Grain filter. It generates hard or soft grain, either RGB (independent per-channel Size/Amount) or monochrome, with a luminance response curve, optional per-frame animation, random seed, Mix with Original and GPU Rendering.

### Clean-room implementation

Single shader pass, pure procedural noise (no extra inputs or passes): **(1)** unpremultiply the source to straight RGB and compute Rec.709 luma. **(2)** Evaluate the luminance response curve: a triangular window of half-width `response_range/200 + 0.002` centered at `response_position/100`, smoothstepped, then mixed toward 1 by `response_minimum/100` (`resp = mix(curve, 1, minimum)`). **(3)** For each active channel evaluate 4-tap value noise on a lattice of cell size `size * channel_size` pixels: hard grain is the nearest lattice hash; soft grain is a smoothstep bilinear blend of the four surrounding hashes; `noise = mix(hard, soft * 1.35, softness)` maps to [-1, 1]. In Monochrome mode only the Red Size/Red Amount/Softness controls are read and the single red-lattice value drives R, G and B. Animation advances the hash slot with the integer frame index when Animate is enabled. **(4)** Add `noise * amount/100 * resp * 0.36` to each straight channel (weighted by source alpha), clamp, mix with the original by Mix with Original, premultiply by the original alpha.

### Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| monochrome | bool | false | bool | When checked the grain is monochrome; only the Red Size, Red Amount and Softness controls are used (one shared noise value drives R, G and B). |
| size | float | 1.5 | 0.25..8 (pixels) | Master grain cell size in pixels; larger values give coarser grain. |
| red_size | float | 1 | 0.25..4 (x) | Per-channel grain size multiplier for red (also the grain size used in Monochrome mode). |
| green_size | float | 1 | 0.25..4 (x) | Per-channel grain size multiplier for green (ignored in Monochrome mode). |
| blue_size | float | 1 | 0.25..4 (x) | Per-channel grain size multiplier for blue (ignored in Monochrome mode). |
| red_amount | float | 50 | 0..200 (percent) | Intensity of the red grain (also the shared intensity in Monochrome mode). 0 disables red grain. |
| green_amount | float | 50 | 0..200 (percent) | Intensity of the green grain (ignored in Monochrome mode). |
| blue_amount | float | 50 | 0..200 (percent) | Intensity of the blue grain (ignored in Monochrome mode). |
| softness | float | 0.25 | 0..1 (ratio) | Grain edge softness: 0 = hard lattice cells (nearest), 1 = fully smooth interpolated clumps. |
| response_position | float | 0 | 0..100 (percent) | Luminance position where grain is strongest: 0 = darkest values, 100 = brightest values. |
| response_range | float | 80 | 0..100 (percent) | Width of the luminance response window around Response Position (larger = broader range of tones receives grain). |
| response_minimum | float | 10 | 0..100 (percent) | Minimum grain level that is always added regardless of the response curve. |
| animate | bool | true | bool | When enabled the grain is re-seeded every frame to animate as film noise; when disabled the grain pattern is static. |
| random_seed | float | 0 | 0..10000 | Offsets the hash seed of the procedural grain (animation and spatial pattern). |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the grained result with the original source: 0 = full grain, 100 = original. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented BCC rendering preference (Default = 16-bit half-float GPU, 16 Bit Float, 32 Bit Float, Disabled = CPU). NinoCut WASM renders one deterministic RGBA8 path for every option. |

### Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| classic_35mm | Balanced RGB film grain across the full tonal range with a slight highlight roll-off. | monochrome=false, size=1.5, red_size=1, green_size=1, blue_size=1, red_amount=50, green_amount=50, blue_amount=50, softness=0.25, response_position=0, response_range=80, response_minimum=10, animate=true, random_seed=0, mix_with_original=0 |
| fine_16mm | Tight, fine grain with a higher response minimum and reduced strength. | monochrome=false, size=1, red_amount=34, green_amount=34, blue_amount=34, softness=0.15, response_position=5, response_range=70, response_minimum=15 |
| heavy_8mm | Coarse, soft, punchy grain for vintage small-gauge footage. | monochrome=false, size=2.4, red_amount=85, green_amount=85, blue_amount=85, softness=0.4, response_position=0, response_range=90, response_minimum=6 |
| rgb_video_grain | Color-heavy video-style noise biased toward brighter midtones. | monochrome=false, size=1.2, red_amount=42, green_amount=30, blue_amount=55, softness=0.35, response_position=20, response_range=100, response_minimum=22 |
| mono_soft | Soft monochrome grain for a classic silver-halide look. | monochrome=true, size=2, red_size=1.1, red_amount=62, softness=0.6, response_position=5, response_range=85, response_minimum=12 |
| clean_highlights | Grain restricted mainly to shadows and midtones so highlights stay clean. | monochrome=false, size=1.4, red_amount=62, green_amount=55, blue_amount=48, softness=0.22, response_position=0, response_range=55, response_minimum=0 |

### Clean-room approximations and omissions

- The public control list does not state defaults or ranges; sizes, amounts, softness, response defaults and ranges are clean-room choices.
- Grain is an additive value-noise lattice (hard = nearest cell, soft = smoothstep-interpolated) rather than a physical silver-halide simulation; the 1.35 soft-grain gain compensates for bilinear variance loss and the 0.36 amplitude scale is arbitrary.
- The documented Red/Green/Blue Size sliders are exposed as per-channel size multipliers (0.25..4x) on the master Size.
- Response Range is interpreted as the full width of a triangular luminance window centered on Response Position.
- GPU Rendering is accepted for parity; every option runs the same deterministic RGBA8 WASM path.

### Fuel and performance

One shader pass per pixel: 4 hash taps per active grain channel (1 lattice in Monochrome, 3 in RGB), one sqrt-free profile evaluation and one optional branch for the neutral early-out (all amounts 0 or mix 100 returns the source untouched). No loops over frame pixels, no extra inputs; far below the default SDK 1.8.0 per-pixel fuel allowance.

## License

MIT — plugin metadata, shader source and documentation authored by theMikudev for NinoCut MainFX.
