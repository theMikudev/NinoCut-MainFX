# VC Twitch

NinoCut MainFX effect `com.themikudev.mainfx.videocopilot_twitch` - clean-room v3 implementation of the **Video Copilot Twitch** plug-in concept (AE plug-in, $45, download-only).

Video Copilot documents only that Twitch "synchronizes random operators to create stylistic video effects", bundling 6 built-in operators and 25 presets. The legacy feature subpages return 404 and no operator names, controls, defaults, ranges or formulas are published. The six operators, the shared trigger clock, all parameters and presets below are therefore clean-room choices. No vendor code or binaries were used.

## Documentation mapping (concept -> clean-room implementation)

| Documented point | Clean-room implementation |
| --- | --- |
| "Synchronizes random operators" | One seeded trigger clock: interval index `k = floor(time * rate)`, local phase `ph = fract(time * rate)`. A pulse is active while `ph < hold`; every operator gate and random value is hashed from the same `k` and `seed`, so operators switch together. |
| 6 built-in operators (names undocumented) | (1) RGB Split, (2) Slice Shift, (3) Zoom Punch, (4) Roll, (5) Invert Flash, (6) Static Noise - each with an enable bool and a strength control. |
| 25 presets (undocumented) | 6 clean-room presets covering broadcast, subtle, datamosh, VHS, flash and RGB-stutter looks. |

## Clean-room operators

All random values are `hash2` outputs in [0,1) keyed by `(k, seed)`; each enabled operator joins pulse `k` when `hash2(k + salt, seed + salt) < amount/100`.

1. **Roll** - wraps the sample coordinates by a random horizontal and vertical offset up to `roll/100` of frame width/height (repeat wrap).
2. **Slice Shift** - divides the output rows into `slices` horizontal bands; each band shifts horizontally by `(2*r - 1) * slice_shift/100 * width * 0.5`, with its own hash per band and pulse (repeat wrap).
3. **Zoom Punch** - zooms the sample coordinates around the frame centre by `1 + zoom_punch/100 * (0.35 + 0.65*r)`.
4. **RGB Split** - samples red at `+d` and blue at `-d` along a random per-pulse angle, `d = rgb_split * (0.35 + 0.65*r)` pixels; green stays at the base sample.
5. **Invert Flash** - mixes premultiplied RGB toward `alpha - rgb` (the exact premultiplied inversion of straight RGB) by `invert_flash/100 * (0.35 + 0.65*r)`.
6. **Static Noise** - mixes RGB toward a per-pixel monochrome `hash2(x + 17k, y + 29k + 0.01*seed) * alpha` grain by `static_noise/100 * (0.3 + 0.7*r)`.

Order of operations: Roll -> Slice Shift -> Zoom Punch coordinate remap, one bilinear base sample (repeat wrap), then RGB Split, Invert Flash and Static Noise on the colour.

## Determinism, alpha and colour handling

- `time` comes from the frame index and fps, so every frame is deterministic and identical whether rendered standalone or sequentially; no persistent state (`state_bytes` = 0) is required.
- Input and output are premultiplied RGBA8. Coordinate taps read premultiplied RGBA and alpha is carried through unchanged. Inversion uses `alpha - rgb`, and static grain is premultiplied by alpha, so rgba <= alpha stays valid for transparent regions.

## Caps, approximations and performance

- Single `shader` pass. Pixels outside an active pulse (or with `amount` = 0) early-out with zero extra taps. Active pixels use 1 bilinear base tap, +2 taps if RGB Split fires = at most 3 texture taps, plus hash arithmetic.
- The six operators are clean-room stand-ins for undocumented vendor operators; the 25 vendor presets are not reproduced. Sub-pixel/rounding behaviour at exact interval boundaries is deterministic in the wasm but not guaranteed to align with the vendor's clock.
- Fuel: NinoCut image calls get `min(2,000,000,000, 200,000,000 + width*height*1024)` wasm instructions. At most 3 bilinear taps + a few hashes per active pixel is far below this budget at 1080p.
- Output is `rgba8`, dimensions `same`.

## Parameters

| Name | Type | Default | Range / options | Description |
| --- | --- | --- | --- | --- |
| rate | float | 6 | 0.1..30 (Hz) | Trigger clock speed in pulses per second. |
| hold | float | 0.35 | 0.05..1 | Active fraction of each interval. |
| amount | float | 60 | 0..100 (%) | Probability that each enabled operator fires in a pulse. |
| seed | int | 1 | 0..9999 | Deterministic random seed (not animatable). |
| op_rgb_split | bool | true | bool | Enable RGB Split. |
| rgb_split | float | 32 | 0..200 (pixels) | Maximum red/blue separation. |
| op_slice_shift | bool | true | bool | Enable Slice Shift. |
| slice_shift | float | 35 | 0..100 (%) | Maximum slice shift (percent of half width). |
| slices | int | 7 | 2..24 | Number of horizontal bands. |
| op_zoom_punch | bool | true | bool | Enable Zoom Punch. |
| zoom_punch | float | 12 | 0..50 (%) | Maximum random zoom-in. |
| op_roll | bool | true | bool | Enable Roll. |
| roll | float | 25 | 0..100 (%) | Maximum wrap-around roll distance (percent of frame). |
| op_invert_flash | bool | true | bool | Enable Invert Flash. |
| invert_flash | float | 50 | 0..100 (%) | Maximum inversion mix. |
| op_static_noise | bool | true | bool | Enable Static Noise. |
| static_noise | float | 35 | 0..100 (%) | Maximum static grain opacity. |

No extra inputs are declared.

## Presets

| Preset | Description |
| --- | --- |
| broadcast_glitch | Balanced TV-broadcast glitch with moderate RGB split, slices, roll and static. |
| subtle_twitch | Light occasional twitch for motion graphics that should stay readable. |
| datamosh_slices | Wide, long slice tears with heavy roll and almost no colour flash. |
| vhs_tracking | Rolling VHS tracking error with heavy static, no zoom punch. |
| flash_frame | Staccato inversion flashes with zoom punches and RGB split. |
| rgb_stutter | Fast rhythmic RGB channel stutter with mild zoom and roll only. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/videocopilot_twitch' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/videocopilot_twitch' --out 'D:/fx/ninocut-fx-test/wave20/videocopilot_twitch/plugin.wasm' --no-package --json
```

## Sources (public documentation)

- https://www.videocopilot.net/products/twitch
- https://www.videocopilot.net/products/twitch/features (legacy, HTTP 404 when researched)
- https://www.videocopilot.net/products/twitch/advanced (legacy, HTTP 404 when researched)
- Research summary: `research/parts/vendor_videocopilot.md` (Video Copilot - Twitch)

License: MIT. Video Copilot and Twitch are trademarks of Video Copilot / Final Image Inc.; this is an independent clean-room implementation.
