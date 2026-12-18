# Cineon Converter

NinoCut MainFX effect `com.themikudev.mainfx.cineon_converter` (After Effects 27.0.1 Utility, catalog `fx-native-cineon-converter`).

Cineon Converter gives control over Cineon log/linear conversions: black points, white points, gamma and highlight rolloff.

## Formula (explicit NinoCut definition)

Adobe documents the control roles and conversion types but not the transfer equations, numeric defaults or ranges. NinoCut uses this deterministic closed-form model per straight RGB channel (all channels share the same transfer; alpha is preserved):

- **Input normalization**: `v = clamp(straight_channel, 0, 1)`; 10-bit code `c = v * 1023`; `B10` = 10 Bit Black Point (default 95), `W10` = 10 Bit White Point (default 685), `IB` = Internal Black Point (default 0), `IW` = Internal White Point (default 1).
- **Cineon density curve**: `E(c) = 10^((c - W10) / 300)`. The slope 1/300 is the standard Cineon density constant (0.002 density per code divided by the 0.6 print gamma); `eB = E(B10)` is the density at the 10-bit black point and `E(W10) = 1`.
- **Log To Linear** (10-bit Cineon log -> linear):
  `x = max((E(c) - eB) / max(1 - eB, 1e-4), 0)`; `y = IB + (IW - IB) * x`.
  The 10-bit black point maps to `IB`, the 10-bit white point maps to `IW`, and values above white continue up the exponential for highlights.
- **Linear To Log** (linear -> 10-bit Cineon log):
  `x = max((v - IB) / max(IW - IB, 1e-4), 0)`; `E = eB + x * max(1 - eB, 1e-4)`; `y = (W10 + 300 * log10(max(E, 1e-9))) / 1023`.
  This is the inverse of Log To Linear (`IB` maps to `B10`, `IW` maps to `W10`).
- **Log To Log** (log -> log remap):
  `y = IB + (IW - IB) * ((c - B10) / max(W10 - B10, 1))` (linear remap of the 10-bit log code range into the internal range).
- **Gamma**: `y = pow(max(y, 0), 1 / gamma)` (gamma 0.1..4, default 1). Increasing Gamma lightens midtones; decreasing it darkens them, for all conversion types.
- **Highlight Rolloff** `R` (0..10, default 0 = off): soft shoulder with knee `K = R / (1 + R)`. If `R > 0` and `y > K`: `y = K + (1 - K) * (1 - exp(-(y - K) / (1 - K)))`; values below K are untouched. The shoulder is continuous at K, asymptotically approaches 1 for very bright values, and higher R raises K so only the brightest highlights are compressed more gently while midtones keep their contrast. This matches Adobe's guidance to increase rolloff when highlights clip as white blotches.
- **Output**: `clamp(y, 0, 1)` per channel, re-premultiplied by source alpha (straight RGB in, straight RGB processed, premultiplied RGBA out).
- **Limits**: 10-bit points 0..1023 code values (if white <= black, denominators clamp to 1e-4/1 and the result stays finite); internal black -1..1, internal white 0.01..4 (output clamps at 1 in RGBA8); gamma 0.1..4; rolloff 0..10. Log To Linear and Linear To Log invert each other when Gamma = 1 and Rolloff = 0.

NinoCut defaults are choices (Adobe does not document numeric defaults): Conversion Type Log To Linear, 10 Bit Black Point 95, Internal Black Point 0, 10 Bit White Point 685, Internal White Point 1, Gamma 1, Highlight Rolloff 0.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| conversion_type | enum | "Log To Linear" | Log To Linear, Linear To Log, Log To Log | Conversion direction: Log To Linear decodes 10-bit Cineon log values with the exponential density curve; Linear To Log encodes linear values back to 10-bit log; Log To Log remaps log codes between 10-bit and internal points. |
| ten_bit_black_point | float | 95 | 0..1023 (10-bit code) | Black point (minimum density) of the 10-bit logarithmic Cineon data, in 10-bit code values 0..1023. |
| internal_black_point | float | 0 | -1..1 | Internal black point of the layer (output value that the 10-bit black point maps to). |
| ten_bit_white_point | float | 685 | 0..1023 (10-bit code) | White point (maximum density) of the 10-bit logarithmic Cineon data, in 10-bit code values 0..1023. |
| internal_white_point | float | 1 | 0.01..4 | Internal white point of the layer (output value that the 10-bit white point maps to). |
| gamma | float | 1 | 0.1..4 | Midtone gamma: increasing Gamma lightens midtones, decreasing it darkens them. |
| highlight_rolloff | float | 0 | 0..10 | Soft highlight shoulder: 0 disables. Higher values raise the rolloff knee and smoothly compress only the brightest highlights toward 1 so highlight detail is preserved. |

## Presets

| Preset | Description |
| --- | --- |
| `log_to_linear` | Decode 10-bit Cineon log (black 95, white 685) to internal 0..1 linear with gamma 1 and no rolloff. |
| `linear_to_log` | Encode internal 0..1 linear values back into 10-bit Cineon log codes. |
| `log_to_log` | Remap 10-bit Cineon log codes directly into the internal 0..1 range. |
| `soft_rolloff` | Log To Linear with a soft highlight shoulder (Highlight Rolloff 2). |
| `lifted_midtones` | Log To Linear with lifted midtones and mild highlight rolloff (Gamma 1.5, Rolloff 1.5). |
| `custom_points` | Log To Linear with adjusted black/white points (10-bit 80..700, internal 0.02..0.98, Gamma 1.1). |

## Notes and limitations

- Output is RGBA8, dimensions same as source; alpha is untouched and premultiplication is respected.
- The density constant 1/300 (0.002 density/code over 0.6 gamma) is baked in; the 10-bit black/white points control the log range, internal black/white control the layer range.
- Obsolete conversion-type variants from older AE projects are not exposed; only Log To Linear, Linear To Log and Log To Log.
- Gamma and Highlight Rolloff are applied after the selected conversion in the effect's output domain; Highlight Rolloff = 0 leaves values unchanged.
- Use this effect for Cineon log workflows; for ordinary footage prefer color-management or grading effects.

## Build

`Build.exe --dir plugins\cineon_converter --check --json` then `Build.exe --dir plugins\cineon_converter --json`. License MIT. Original NinoCut DSL v3 implementation.
