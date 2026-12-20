# BCC+ DeFringe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_defringe` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ DeFringe** (BCC Lens category), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The public documentation describes BCC+ DeFringe as separating out and eliminating several forms of colour fringing, noting that purple or blue fringing around overexposed areas commonly comes from sensor overload. The only documented control is **View** with **Output** plus **Red, Green, Blue, Cyan, Magenta, Yellow** matte views. No removal algorithm, ranges or defaults are published.

### Clean-room model

1. **Straight colour**: premultiplied RGBA8 input is un-premultiplied by source alpha (zero-alpha pixels stay untouched/zero).
2. **Fringe classification**: magenta/purple excess `pm = max(min(r,b) - g, 0)` and pure-blue excess `pb = max(b - max(r,g), 0)` combine to `ex = pm + 0.5*pb`. **Hue Tolerance** maps the normalization divisor from 0.30 (0%) down to 0.04 (100%) via `mix(0.30, 0.04, tol)`.
3. **Highlight proximity**: only candidate pixels (`ex > 0`) evaluate four orthogonal luma probes at distance **Sample Radius** (nearest source taps, clamped to frame). The maximum neighbor luma `nmax` passes through `smoothstep(hl - 0.15, hl + 0.15, nmax)` where `hl = Highlight Threshold/100`.
4. **Correction (Output)**: coverage `cov = clamp(ex/divisor, 0, 1) * highlight * Strength/100` blends each straight channel toward its Rec.709 luma `0.2126r + 0.7152g + 0.0722b`, removing the purple/blue cast while preserving brightness; the result is re-premultiplied by source alpha. Non-candidates and Strength 0 pass through untouched with zero probe taps.
5. **Matte views**: Red, Green, Blue, Cyan, Magenta and Yellow compute the matching hue-excess (`r - max(g,b)`, `g - max(r,b)`, `b - max(r,g)`, `min(g,b) - r`, `min(r,b) - g`, `min(r,g) - b`), normalized by the same divisor and multiplied by highlight proximity; output is grayscale with alpha 1. Pixels with no excess or no highlight neighbor output black with alpha 1 and skip probes.

**Neutral early-out**: in Output view, pixels without purple/blue excess or with Strength 0 leave the source channels untouched.

`gpu_rendering` is accepted for control parity only; all options run the same RGBA8 WASM path. Mocha/PixelChooser masks, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented. Preserve Alpha, Mix With Original and Edge Mode are not documented for this filter and are not exposed.

## Clean-room approximations and limits

- The documentation documents only View; Strength, Hue Tolerance, Highlight Threshold and Sample Radius (and their ranges/defaults) are clean-room additions needed to make removal controllable.
- Desaturation toward luma is a local heuristic, not a purple-fringe physics/sensor model: a genuinely purple object adjacent to an overexposed highlight can be partly neutralized; raise Highlight Threshold or lower Strength to reduce this.
- Highlight probes use straight-channel luma from four nearest orthogonal neighbors only (no 3x3/5x5 search, no diagonal taps, no overexposure clipping model). Neighbor luma is taken from premultiplied source sample values, so semi-transparent edges are less likely to trigger.
- Presets are clean-room starting points, not vendor values.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Red, Green, Blue, Cyan, Magenta, Yellow | Corrected output or grayscale hue-excess matte. |
| strength | float | 60 | 0..100 % | Removal amount (Output). |
| hue_tolerance | float | 50 | 0..100 % | Width of the detected fringe hue range. |
| highlight_threshold | float | 70 | 0..100 % | Neighbor luma threshold for highlight proximity. |
| sample_radius | float | 1 | 1..8 px | Distance of the four orthogonal luma probes. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented rendering preference; no output difference in NinoCut WASM. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| purple_fringe_cleanup | Balanced purple fringe removal. | strength 70, hue_tolerance 50, highlight_threshold 65 |
| strong_sensor_fringing | Aggressive cleanup. | strength 95, hue_tolerance 70, highlight_threshold 55 |
| subtle_defringe | Gentle cleanup. | strength 35, hue_tolerance 40, highlight_threshold 75 |
| highlight_safe | Only near-white highlights. | strength 80, highlight_threshold 82 |
| wide_radius_halo | Wider 3 px highlight search. | strength 60, sample_radius 3 |
| matte_magenta_check | Magenta fringe matte. | view Magenta |
| matte_blue_check | Blue fringe matte. | view Blue |

## Fuel and performance

SDK 1.8.0 budget per image call is `min(2,000,000,000, 200,000,000 + width*height*1024)` (about 1195 fuel/pixel at 1080x1080). Non-candidate pixels use the default centre tap only (no probes). Candidate pixels add four nearest luma probes (12 scalar fetches) for a total of 5 spatial taps; there are no loops, passes, buffers or extra inputs. Build validation uses SDK 1.8.0 `Build.exe --check` / build.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
