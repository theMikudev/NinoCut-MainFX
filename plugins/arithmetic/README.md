# Arithmetic

NinoCut MainFX effect `com.themikudev.mainfx.arithmetic` (After Effects 27.0.1 Channel, catalog `fx-native-arithmetic`). Primary source: Adobe "Channel effects" page (https://helpx.adobe.com/after-effects/desktop/apply-effects-and-animation-presets/list-of-effects/channel-effects.html).

Arithmetic applies a simple mathematical or logical operation between each stored premultiplied RGB channel of the source (`v`) and a per-channel specified value (`p` = Red Value, Green Value or Blue Value). It works per pixel on the R, G and B channels only; **alpha is passed through unchanged**. Values are the stored premultiplied RGBA8 channel values (no unpremultiplication), matching how Shift Channels reads stored channels.

## Inputs

None beyond the implicit `source` input.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| operator | enum | "Add" | And, Or, Xor, Add, Subtract, Multiply, Difference, Max, Min, Block Above, Block Below, Slice, Screen | Operation applied per RGB channel between the stored channel value v and that channel's specified value p. And/Or/Xor are 8-bit bitwise operations; Add, Subtract, Multiply, Difference, Max, Min, Screen are math; Block Above/Block Below zero the channel when v > p / v < p; Slice outputs 1.0 when v > p and 0.0 otherwise. |
| red_value | float | 0 | 0..1 (0-1) | Specified value p for the red channel (0..1). Quantized to an 8-bit integer for And/Or/Xor. |
| green_value | float | 0 | 0..1 (0-1) | Specified value p for the green channel (0..1). Quantized to an 8-bit integer for And/Or/Xor. |
| blue_value | float | 0 | 0..1 (0-1) | Specified value p for the blue channel (0..1). Quantized to an 8-bit integer for And/Or/Xor. |
| clip_result_values | bool | true | bool | On: clamp RGB results to 0..1. Off: results outside 0..1 wrap modulo 1 (x - floor(x)); in-range values are unchanged and RGBA8 output still quantizes to 0..1. |

## Operator formulas

Every formula is applied independently to R, G and B using that channel's own value `p`.

| Operator | Result for channel `v` and value `p` |
| --- | --- |
| And | 8-bit bitwise AND of `round(v*255)` and `round(p*255)`, divided by 255 |
| Or | 8-bit bitwise OR of `round(v*255)` and `round(p*255)`, divided by 255 |
| Xor | 8-bit bitwise XOR of `round(v*255)` and `round(p*255)`, divided by 255 |
| Add | `v + p` |
| Subtract | `v - p` |
| Multiply | `v * p` |
| Difference | `abs(v - p)` |
| Max | `max(v, p)` (result is never darker than either) |
| Min | `min(v, p)` |
| Block Above | `(v > p) ? 0 : v` (zero when the original is greater than the specified value, otherwise unchanged) |
| Block Below | `(v < p) ? 0 : v` (zero when the original is less than the specified value, otherwise unchanged) |
| Slice | `(v > p) ? 1 : 0` (1.0 when the original is above the specified value, 0.0 otherwise) |
| Screen | `1 - (1 - v) * (1 - p)` (complement of the product of the complements) |

**Clip Result Values** (default on): the final R/G/B result is clamped to 0..1. When off, results outside 0..1 wrap around modulo 1 (`x - floor(x)`: -0.1 becomes 0.9, 1.25 becomes 0.25), mirroring AE's documented wrap-around behavior; values already in 0..1 are unchanged and the final RGBA8 output still quantizes to 0..1.

## Defaults and AE compatibility notes

- AE's consulted documentation does not state numeric defaults, ranges, keyframability or the names of the per-channel operand controls. NinoCut declares **Red Value**, **Green Value** and **Blue Value** (0..1, default 0.0), **Operator** default **Add**, and **Clip Result Values** default on. With these defaults the effect is an exact identity.
- AE describes And/Or/Xor as bitwise logical operations and marks the effect 8-bpc; NinoCut quantizes the stored channel and the operand to 8-bit integers before applying And/Or/Xor.
- AE's Slice description says the channel becomes 1.0 above the specified value and 0 otherwise, and that the other color channels are set to 1.0 in both cases. Because NinoCut Arithmetic exposes an independent value for every channel, Slice thresholds each of R, G and B independently against its own value: a channel above its value yields 1.0, a channel at or below its value yields 0.0. To emulate AE's "other channels set to 1.0" for a single channel, set that channel's value to 0.0 so it always yields 1.0.
- Alpha handling is not documented by AE; NinoCut leaves alpha untouched (RGB edits do not change coverage).

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `add_quarter` | Add 0.25 to every RGB channel (clipped, alpha unchanged). | `{"operator":"Add","red_value":0.25,"green_value":0.25,"blue_value":0.25,"clip_result_values":true}` |
| `multiply_half` | Multiply every RGB channel by 0.5 (darken by half). | `{"operator":"Multiply","red_value":0.5,"green_value":0.5,"blue_value":0.5}` |
| `screen_boost` | Screen every RGB channel with 0.4 (brighten, never darker than either input). | `{"operator":"Screen","red_value":0.4,"green_value":0.4,"blue_value":0.4}` |
| `difference_05` | Absolute difference of every RGB channel from 0.5. | `{"operator":"Difference","red_value":0.5,"green_value":0.5,"blue_value":0.5}` |
| `max_values` | Per-channel maximum with 0.8 red, 0.5 green and 0.2 blue. | `{"operator":"Max","red_value":0.8,"green_value":0.5,"blue_value":0.2}` |
| `block_above_075` | Zero every RGB channel above 0.75, keep darker values. | `{"operator":"Block Above","red_value":0.75,"green_value":0.75,"blue_value":0.75}` |
| `slice_mid` | Slice every RGB channel at 0.5: 1.0 above, 0.0 at or below. | `{"operator":"Slice","red_value":0.5,"green_value":0.5,"blue_value":0.5}` |
| `and_half` | 8-bit bitwise AND of every RGB channel with 0.5 (0x80, keeps the top bit). | `{"operator":"And","red_value":0.5,"green_value":0.5,"blue_value":0.5}` |

## CLI examples

```pwsh
ninocut render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.arithmetic --effect-preset multiply_half --session-id <ID> --json

ninocut render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.arithmetic `
  --effect-params '{"operator":"Screen","red_value":0.5,"green_value":0.25,"blue_value":0.1}' --session-id <ID> --json
```
