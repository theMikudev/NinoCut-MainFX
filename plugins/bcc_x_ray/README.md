# BCC X-Ray

NinoCut MainFX effect `com.themikudev.mainfx.bcc_x_ray` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ X-Ray** (BCC Art Looks), implemented from the public control descriptions in `research/docs/bcc/bcc-x-ray.md` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Single-input art-look effect that turns the layer into a blue-tinted radiograph. Output is premultiplied RGBA8 at source dimensions; source alpha is preserved.

1. **Exact source early-out.** `mix_with_original >= 100` returns the original source unchanged before any math.
2. **Black and White Group.** The unpremultiplied RGB is reduced to one monochrome value with white-preserving photographic filter weights: Normal (0.30, 0.59, 0.11), Red (0.60, 0.30, 0.10), Green (0.20, 0.65, 0.15), Blue (0.15, 0.25, 0.60), Yellow (0.45, 0.45, 0.10), Orange (0.55, 0.38, 0.07). An internal radiographic negative transfer (`L = 1 - L`) then produces the x-ray inversion. Brightness adds `0.5 x value/100`, Contrast scales around 0.5 by `1 + value/100`, and Gamma applies exponent `2^(-value/100)` (positive lightens midtones, black/white points stay fixed).
3. **Color Group.** `opacity` mixes between neutral gray (0) and the tinted radiograph (100); per-channel tint gain is `0.15 + 1.75 x color`, with `color` defaulting to blue `#3399ff` (dark areas stay dark, highlights shift toward the tint color).
4. **Mix with Original.** Linear blend between the filtered x-ray (0) and the original source (100).

### Clean-room approximations and limitations

- Official documentation lists the controls but publishes no defaults, ranges or formulas. All defaults, bounds, filter weights, the internal negative transfer, the brightness/contrast/gamma mappings and the tint-gain formula are clean-room choices.
- The documented control list has no Invert toggle; the X-ray inversion is an internal transfer between the filter and tone stages.
- No glow/halation or grain is added: the effect is closed-form per pixel with zero extra image taps.
- Continuum shared host controls (Mocha, Pixel Chooser, Compare Mode, Beat Reactor, GPU Rendering) are omitted or accepted as no-op enum values.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `filter` | enum | Normal | Normal, Red, Green, Blue, Yellow, Orange | Black and White Group | Photographic B&W filter weights. |
| `brightness` | float | 0 | -100..100 percent | Black and White Group | Additive brightness. |
| `contrast` | float | 0 | -100..100 percent | Black and White Group | Contrast around mid-gray. |
| `gamma` | float | 0 | -100..100 percent | Black and White Group | Midtone gamma, endpoints fixed. |
| `opacity` | float | 70 | 0..100 percent | Color Group | Opacity/intensity of the color tint. |
| `color` | color | #3399ff | color | Color Group | Tint color (defaults to blue). |
| `mix_with_original` | float | 0 | 0..100 percent | Color Group | Blend back to original source. |
| `gpu_rendering` | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Color Group | No-op rendering preference. |

## Inputs and output

- Implicit `source` RGBA8 premultiplied only; no extra inputs.
- Output `rgba8`, dimensions `same` as source.

## Presets

Six presets: `classic_blue`, `cyan_ghost`, `amber_print`, `monochrome_xray`, `red_filter_bone`, `subtle_mix`.

## Fuel and performance

Single pass, no buffers, no loops and zero extra image taps: one implicit source pixel plus a closed-form transfer (a few multiplies, one optional pow). Deterministic and far inside the host fuel budget (200M base + 1024 per source pixel).

## Build

```pwsh
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_x_ray' --check --json
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_x_ray' --out 'D:\fx\ninocut-fx-test\wave22\bcc_x_ray\plugin.wasm' --no-package --json
```

MIT License.
