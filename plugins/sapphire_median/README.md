# Median

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_median` (catalog `fx-sapphire-median`). Clean-room remake of the publicly documented Boris FX Sapphire 2027 **Median** effect (Blur+Sharpen category, plug-in identifier S_Median). No vendor code was copied; Boris FX does not publish internal formulas, so the window layout and sorting are documented clean-room choices.

## Documented Sapphire behavior

- Runs a median filter over the source image; median filters are effective at removing isolated spots and noise.
- **Mode** (default Median): Median applies the same median filter window to each channel; MedianChannels applies different per-channel sizes to the R, G, B (and alpha) channels.
- **Size** (default 1, 0.1..40): size of the median filter.
- **Subpixel** (default off): enables subpixel-width filtering for smoother animation of Size.
- **Size Rel X / Size Rel Y** (default 1, 0.1..5): relative horizontal/vertical filter size.
- **Red/Green/Blue/Alpha Rel Size X/Y** (default 1, 0..2): per-channel relative filter sizes (used in MedianChannels mode).
- Optional **Mask** input (Mask Use Luma/Alpha, Blur Mask default 0.05, Invert Mask): white uses the effect result, black uses the source clip.

## NinoCut clean-room math

### Channel handling

- RGB medians are computed on **straight RGB**: each sample is unpremultiplied by its own sampled alpha (0 when alpha <= 0.00001) and clamped 0..1. Alpha is median-filtered as its own channel.
- After the optional mask blend the output is re-premultiplied by the resulting alpha, so the output satisfies `0 <= RGB <= A <= 1` (premultiplied RGBA8). For opaque sources this is identical to per-channel RGBA filtering.
- Channel taps sample the source at continuous coordinates `(x + kx * stepx, y + ky * stepy)` using nearest filtering when Subpixel is off and bilinear filtering when Subpixel is on, with clamped edges (wrap 0).

### Window layout (bounded taps)

Let `R_x = Size * SizeRelX * channelRelX` and `R_y = Size * SizeRelY * channelRelY` (channel relative sizes are 1 in Median mode; clamped 0..80).

- **Subpixel off**: integer radius `r = floor(R + 0.5)`. `r < 1` collapses that axis to a single tap; `r = 1` gives 3 taps at offsets -1, 0, +1; `r = 2` gives 5 taps at -2, -1, 0, 1, 2; `r > 2` uses 5 taps at offsets `r * {-1, -0.5, 0, 0.5, 1}` (nearest sampling rounds them to pixels).
- **Subpixel on**: fractional radius `R > 0` gives 3 taps when `R <= 1` and 5 taps when `1 < R <= 2` at offsets `R/h * k` (`k = -h..h`, `h = ceil(R)`); radii above 2 use 5 taps spread evenly across the window at offsets `R * {-1, -0.5, 0, 0.5, 1}`.
- Bounded tapped grid: each channel evaluates at most **9 taps** (3x3): exact neighborhood for radius 1; larger radii (including radius 2 = 5x5 window, radius 3, radius 6) use a **sparse 3x3 grid spanning the window** at offsets -radius, 0, +radius per axis, which keeps all presets within the SDK 1.8.0 fuel budget at 64x64 (clean-room approximation of the full 25-tap 5x5 neighborhood).
- **Median mode** gathers all four channels once per tap position on a shared grid (4 channel reads/tap) into four 32-float buffers. **MedianChannels mode** evaluates each channel on its own grid and reuses one buffer (each RGB tap reads alpha + that channel; alpha taps read alpha only).
- Sorting is an exact in-place insertion sort over the gathered values in DSL `buffer` arrays; the median is the middle sorted element (index `floor(count/2)`). Insertion sort is fast on the nearly arbitrary tap data of a median window at small tap counts, but its fuel cost is data-dependent (a reversed/alternating window takes the most comparisons/shifts).

### Mask

Extra optional input `mask` (role matte). `use_mask` (default off, Sapphire Mask: None) enables it. `mask_prep` = straight RGB Rec.709 luma or mask alpha; `mask_blur_h`/`mask_blur_v` = normalized 5-tap separable Gaussian at offsets `k*sigma` (`k = -2..2`, `exp(-0.5*k^2)`, sigma = Blur Mask pixels capped 100) when Blur Mask >= 0.0001; Invert Mask applies `M = 1 - M`; result = `mix(source, median_result, M)`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| mode | enum | "Median" | Median, MedianChannels | Shared window for all channels vs per-channel relative sizes. |
| size | float | 1 | 0.1..40 (px half-width) | Median filter window radius before relative scaling. |
| subpixel | bool | false | bool | Bilinear fractional taps and fractional radii. |
| size_rel_x / size_rel_y | float | 1 | 0.1..5 | Relative X/Y filter size. |
| red/green/blue/alpha_rel_size_x | float | 1 | 0..2 | Per-channel relative horizontal size (MedianChannels). |
| red/green/blue/alpha_rel_size_y | float | 1 | 0..2 | Per-channel relative vertical size (MedianChannels). |
| use_mask | bool | false | bool | NinoCut switch for the optional mask input. |
| mask_use | enum | "Luma" | Luma, Alpha | Matte extraction. |
| blur_mask | float | 0.05 | 0..100 (px sigma) | Gaussian blur of the matte. |
| invert_mask | bool | false | bool | Invert matte after blur. |

## Presets

| Preset | Description |
| --- | --- |
| noise_3x3 | Default exact 3x3 per-channel median (Size 1). |
| noise_5x5 | Sparse 3x3 grid spanning the 5x5 window (Size 2, offsets -2,0,+2). |
| spot_removal_7 | Sparse 3x3 grid spanning radius 3 (offsets -3,0,+3). |
| subpixel_soft | Bilinear subpixel median with fractional radius 0.9 (3x3 taps at -0.9, 0, +0.9). |
| wide_painterly | Radius 6 subsampled on a sparse 3x3 grid per axis (offsets -6,0,+6). |
| aniso_rgb_stretch | MedianChannels: horizontal red smear and vertical blue smear around square green. |
| alpha_only_smooth | MedianChannels: filters only alpha (RGB rel sizes 0) at 2x1.5. |
| masked_luma_5x5 | Sparse 3x3 grid spanning the 5x5 window, gated by blurred mask luma (supply `--effect-input mask=...`). |

`masked_luma_5x5` sets `use_mask=true` and requires `--effect-input mask=<image>`.

## Caps, approximations and omitted shared controls

- **Bounded tap grid**: at most 25 taps per channel (5x5). Radius 1 = exact 3x3, radius 2 = exact 5x5; other radii subsample the window on a 3x3 or 5x5 grid (nearest-rounded when Subpixel is off, bilinear when on), so large Size values approximate the true median over the full neighborhood.
- **Median interpretation**: Sapphire's Mode description ("same median filter to each channel" vs "different median channels to the r, g, and b channels") is implemented as shared window vs per-channel relative sizes; every channel is a per-channel scalar median (not a vector median). Straight RGB + alpha is filtered and re-premultiplied to keep NinoCut RGBA8 premultiplied validity.
- **Subpixel off** rounds radii half-up (`floor(R + 0.5)`) and samples nearest; radii below 0.5 collapse to identity.
- **Blur Mask** is capped at 100 px and approximated by a fixed 5-tap separable Gaussian.
- **Sapphire shared controls** not implemented: Load/Save Preset, Mocha mask/tracking controls, host OCIO/color management, motion blur, pixel-aspect and GPU controls. `use_mask` is a NinoCut integration control.

## Fuel and performance

- Median mode, all sizes (Subpixel off): 9 taps x 4 nearest channel reads = 36 reads plus four 9-element insertion sorts per pixel (larger Size values keep 9 taps by widening the sample spacing). MedianChannels mode runs per active channel with the same 9-tap bound.
- MedianChannels mode repeats the gather per channel on each channel's own grid (each RGB tap reads alpha + that channel; alpha taps read alpha only).
- Mask passes do no sampling when `use_mask` is off. When enabled, mask extraction adds 1-4 reads and the two blur passes add 5 single-channel bilinear taps each.
- Verified on the solid-background test project at 64x64: all 9 cases (default + 8 presets) pass inside the SDK 1.8.0 budget (200M base + 1024/pixel) after the 9-tap cap; checked with CLI 1.8.0. HD/full-frame budgets remain insufficient for sampling medians; prefer small regions.
- Fuel limits: larger regions exhaust fuel quickly (budget/px is only 1024+200M/px); keep Median to small regions/layers.
- `subpixel_soft` uses fractional radius 0.9 with 3x3 bilinear taps.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_median' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_median' --out 'D:\fx\ninocut-fx-test\wave180\sapphire_median\plugin.wasm' --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/sapphire/ae/median/
- https://borisfx.com/documentation/sapphire/ae/general-info/
- https://borisfx.com/documentation/sapphire/ae/summary-index/

License MIT. Clean-room NinoCut DSL v3 implementation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
