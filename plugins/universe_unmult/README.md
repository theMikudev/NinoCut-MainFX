# Unmult

NinoCut MainFX effect `com.themikudev.mainfx.universe_unmult` — clean-room remake of Maxon / Red Giant **Universe — Unmult** (Universe | Utilities, catalog `fx-rg-universe-unmult`). Output: source-sized premultiplied `rgba8`.

Written only from the public research notes (`research/parts/redgiant_u03.md`); no Red Giant code, binaries or presets were used. The notes document only three controls and their qualitative effects; every formula, default and range below is an explicit clean-room choice.

## Behavior

Input is premultiplied RGBA8. Stored straight color is recovered as `c = clamp(rgb / a, 0, 1)` (when `a > 1e-5`); the original layer alpha `a` multiplies the newly derived key alpha.

- **Unmult (black background, `invert = false`).**
  - Drive `d = max(R, G, B)` (the brightest channel).
  - Key alpha `key = clamp(d * gain, 0, 1)` with `gain = 1 + tolerance/100` (0 → 1x, 30 → 1.3x, 100 → 2x).
  - Straight foreground `fg = clamp(c / max(d, 1e-6), 0, 1)`; new alpha `A = a * key`; output premultiplied `RGB = fg * A`.
  - At Tolerance 0, `fg * A = c * a`, so premultiplied RGB is unchanged and the layer simply gains a black-derived alpha channel.
- **Invert (white background, `invert = true`).**
  - Inverted drive color `ci = 1 - c`; drive `d = max(ci)` (equivalently `1 - min(c)`).
  - Key `key = clamp(d * gain, 0, 1)`, foreground recovered from a white composite `fg = clamp(1 - ci / max(d, 1e-6), 0, 1)`, new alpha `A = a * key`, output `RGB = fg * A`.
- **Unmult off.** The source pixel passes through unchanged (identity early-out).
- **Transparent source.** Pixels with `a <= 1e-5` output transparent black; all pixels with `key = 0` output zero alpha and RGB.

## Parameters

| Name | Type | Default | Range | Group | Description |
| --- | --- | --- | --- | --- | --- |
| enabled | bool | true | bool | Main | Checkbox labeled Unmult; off returns the original layer. |
| invert | bool | false | bool | Main | White pixels become transparent instead of black (Unmult White). |
| tolerance | float | 0 | 0..100 (%) | Main | Gains the derived alpha key to include more near-black/near-white edge pixels in the alpha channel (examples 0, 30, 25, 100). |

## Presets

| Preset | Description |
| --- | --- |
| `unmult_black` | Classic black-background Unmult, Tolerance 0. |
| `unmult_white` | White-background Unmult (Invert on), Tolerance 0. |
| `soft_edges_black` | Black-background key with Tolerance 30 (documented example). |
| `soft_edges_white` | White-background key with Invert and Tolerance 25 (documented example value). |
| `strong_edges` | Aggressive Tolerance 60 black-background key. |
| `bypass` | Unmult disabled. |

## Approximations and limits

- Documented by Maxon/Red Giant: the Unmult checkbox, Invert (black vs. white background, equivalent to the Unmult White preset), Tolerance edge behavior, and two presets (black and white backgrounds). No algorithm, channel weighting, range, default or bit depth is published.
- Clean-room: max-channel keying, the `1 + tolerance/100` alpha gain, foreground recovery formulas `c/d` and `1 - (1-c)/d`, defaults (`enabled = true`, `invert = false`, `tolerance = 0`) and range 0..100. Tolerance 0 reproduces classic brightness-to-alpha Unmult behavior without changing premultiplied RGB.
- Alpha: source alpha is multiplied by the derived key. Bit depth/color-space handling is not documented; processing uses encoded RGBA8 values.
- Performance: single direct per-pixel shader, no loops, taps, passes or extra inputs; disabled pixels take an identity early-out. Fuel cost is constant and tiny at any resolution.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_unmult' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_unmult' --out 'D:\fx\ninocut-fx-test\wave2\universe_unmult\plugin.wasm' --json
```

License MIT. Original NinoCut DSL v3 implementation.
