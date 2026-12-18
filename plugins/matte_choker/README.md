# Matte Choker

NinoCut MainFX effect `com.themikudev.mainfx.matte_choker` (After Effects 27.0.1 Matte, catalog `fx-native-matte-choker`).

Matte Choker cleans up a matte by repeatedly spreading it to close unwanted transparent holes and then choking its outer edges back, so the overall matte shape is preserved. Two stages each provide **Geometric Softness** (largest spread/choke radius, pixels), **Choke** (positive chokes/shrinks, negative spreads/expands) and **Gray Level Softness** (0% = hard black/white edges, 100% = full gray range / alpha-channel blur). **Iterations** repeats the stage 1 + stage 2 cycle. **View** selects Final Output (image with adjusted matte) or Matte (opaque black-and-white matte).

## After Effects reference
After Effects 27.0.1 -> Matte -> Matte Choker (catalog `fx-native-matte-choker`). Adobe documents: a two-stage choke-and-spread process, each stage with identical controls - Geometric Softness (the largest spread or choke, pixels), Choke (negative values spread, positive values choke) and Gray Level Softness (0% leaves only fully opaque and fully transparent values; 100% gives a full range of gray values and can make the effect act as an alpha-channel blur); stage two normally applies the opposite adjustment of stage one; Iterations repeats the spread-and-choke sequence automatically. Adobe does not publish defaults, ranges or the internal algorithm. Adobe's effect list marks 8-bpc and 16-bpc and multi-frame rendering yes, with no 32-bit or GPU flag. An archived Adobe CS6-era Roto Brush reference mentions a historical -127..127 range for Matte Choker's Choke. Matte Choker is commonly applied after Color Key / keying to remove holes and clean edges.

## NinoCut implementation and formulas
- **Input/output**: premultiplied RGBA8 in/out, same dimensions. The working matte starts as source alpha. No extra inputs. Seven `rgba32f` passes plus the final shader (8 slots total); the matte is stored in all channels of each pass.
- **Stage transform** (one 5-tap blur + soft threshold; parameters `geo = geometric_softness`, `chk = choke`, `gry = gray_level_softness`):
  - **5-tap cross blur**: `blur = 0.36*center + 0.16*(left + right + up + down)` with taps at radius `geo` pixels (bilinear sampling, clamp wrapping; out-of-range pixels clamp to the edge). When `geo < 0.5` only the center sample is used.
  - **Choke / spread level**: `lev = clamp(0.5 + chk / (4 * max(geo, 1)), 0, 1)`. Positive Choke raises the threshold (erodes/chokes), negative Choke lowers it (dilates/spreads).
  - **Gray Level Softness**: half-width `hw = 0.5 * clamp(gry, 0, 100) / 100`; ramp endpoints `lo = clamp(lev - hw, 0, 1)`, `hi = clamp(lev + hw, 0, 1)`; output = `hi > lo + 0.0001 ? clamp((blur - lo) / (hi - lo), 0, 1) : (blur > lev ? 1 : 0)`. Because the ramp is clamped inside 0..1, uniform black (blur 0) always stays 0 and uniform white (blur 1) always stays 1 for every Choke/Softness value. At 0% this is a hard step at `lev`; at 100% with Choke 0 (`lo = 0`, `hi = 1`) it reduces to `clamp(blur, 0, 1)`, so the stage acts as an alpha-channel blur.
- **Iterations pipeline (cap 1..5)**: one iteration = stage 1 then stage 2.
  - Iterations 1, 2, 3, 4: passes 1..2N-1 run the first 2N-1 stages (5 bilinear taps each); the shader computes stage 2N directly and outputs. Unused passes copy the previous matte with a single center tap.
  - Iterations 5: 10 stages in 8 slots. Passes 1..6 run cycles 1..3 as normal 5-tap passes (stage 1, stage 2, stage 1, stage 2, stage 1, stage 2); pass 7 and the shader each fuse one complete cycle (stage 1 evaluated at each of the 5 outer taps of stage 2 = 25 nearest-neighbor taps, radius `max(1, round(geo))` per stage) for cycles 4 and 5. This keeps the pipeline at 7 passes + shader and within the 200M fuel budget at 64x64 (30 bilinear + 50 nearest taps per pixel for Iterations 5). Fuel scales with pixel count: at 64x64 all presets pass; at 128x128 Iterations 1..2 pass while Iterations 3..5 exceed the 200M fuel budget (4x pixels), so keep high Iterations to smaller frames or lower them for larger renders.
- **Stage 2 controls**: `geometric_softness_2`, `choke_2` and `gray_level_softness_2` are the AE-documented stage-two trio. NinoCut defaults are `choke = 1` and `choke_2 = -1` so the default pair chokes then spreads back.
- **View**: **Final Output** recovers straight source RGB, sets output alpha = adjusted matte, and premultiplies RGB by it; **Matte** outputs opaque grayscale `(matte, matte, matte, 1)` built in the shader (white = opaque, black = transparent).
- **Defaults (NinoCut choices; AE does not publish them)**: Geometric Softness 2, Choke 1, Gray Level Softness 50, Geometric Softness 2 = 2, Choke 2 = -1, Gray Level Softness 2 = 50, Iterations 2, View Final Output. Caps: Geometric Softness 0..10 px, Choke -10..10 px, Gray Level Softness 0..100%, Iterations 1..5.
- **Limits / simplifications**: the 5-tap cross blur with threshold is a NinoCut model of the undocumented AE algorithm (not a morphological min/max choker and not AE's exact edge processing). Fused cycles for Iterations 5 use nearest-neighbor sampling with integer tap radius and differ slightly from bilinear passes. Simple Choker terms "Choke Matte / Spread Matte" map to the signed Choke controls here (positive chokes, negative spreads). Because the source is premultiplied RGBA8, pixels with alpha 0 store RGB 0, so areas grown by a spread show the adjusted alpha with black RGB (straight RGB cannot be recovered under transparent source pixels).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| geometric_softness | float | 2 | 0..10 (pixels) | Largest spread or choke applied in stage 1: radius in pixels of the 5-tap cross blur (center weight 0.36, 4 axis neighbors 0.16 each, bilinear clamped). Values below 0.5 skip the blur (center tap only). NinoCut default 2, cap 0..10 px. |
| choke | float | 1 | -10..10 (pixels (negative spreads)) | Stage 1 choke amount: positive values choke (shrink/erode) the matte, negative values spread (expand/dilate) it. Shift level = 0.5 + choke / (4 * max(geometric_softness, 1)). NinoCut default 1, cap -10..10 px (Adobe does not document a range; archived CS6 docs mention a historical -127..127 scale). |
| gray_level_softness | float | 50 | 0..100 (percent) | Stage 1 edge softness: 0% gives a hard binary step at the threshold level (only fully opaque/transparent values), 100% gives a full linear gray ramp from lev-0.5 to lev+0.5 clamped to 0..1 (with choke 0 it acts as an alpha-channel blur). NinoCut default 50. |
| geometric_softness_2 | float | 2 | 0..10 (pixels) | Stage 2 Geometric Softness (same 5-tap cross blur model as stage 1). NinoCut default 2, cap 0..10 px. |
| choke_2 | float | -1 | -10..10 (pixels (negative spreads)) | Stage 2 choke amount (positive chokes, negative spreads). Stage 2 normally applies the opposite adjustment of stage 1: NinoCut default -1 counteracts the stage 1 default +1. Cap -10..10 px. |
| gray_level_softness_2 | float | 50 | 0..100 (percent) | Stage 2 Gray Level Softness (0 = hard threshold, 100 = full linear gray ramp / alpha blur). NinoCut default 50. |
| iterations | int | 2 | 1..5 (cycles) | Number of spread-and-choke cycles (stage 1 then stage 2 repeated). NinoCut caps Iterations to 1..5: 1..4 run one 5-tap stage per pass; 5 runs cycles 1..3 as normal passes and fuses cycles 4 and 5 into single 25-tap nearest-neighbor passes to stay within 8 passes and the 200M fuel budget. |
| view | enum | "Final Output" | Final Output, Matte | Final Output shows the image with the adjusted matte applied (straight RGB premultiplied by the adjusted matte); Matte shows the adjusted matte as opaque black-and-white (white = opaque, black = transparent). View is a NinoCut addition (AE documents only the matte adjustment). |

## Presets

| Preset | Description |
| --- | --- |
| light_cleanup | Light 2-iteration cleanup: choke 1 then -1 at 1.5 px softness, gray level 40%. |
| fill_holes | Spread by 2 px in stage 1, then choke 2 px in stage 2 to close holes while keeping the outer edge (2 iterations). |
| alpha_blur | Choke 0 with Gray Level Softness 100% turns both stages into a 5-tap alpha-channel blur. |
| matte_view_fill | Inspect the 3-iteration hole-fill matte as opaque black-and-white. |
| spread_only | Single iteration, stage 1 spreads 2 px and stage 2 is neutral (choke 0). |
| four_iterations | Four full spread/choke cycles (passes 1..7 + final stage in the shader), shown as Matte. |
| five_iterations_heavy | Maximum 5 iterations: cycles 1..3 as 5-tap passes, cycles 4 and 5 fused 25-tap nearest-neighbor passes. |
| choke_hard_matte | Hard-edged choke (Gray Level Softness 0%) at 1 px, 1 iteration, Matte view. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/matte_choker' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/matte_choker' --json
```

License MIT. Original NinoCut DSL v3 implementation.
