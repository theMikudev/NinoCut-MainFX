# CC Color Offset

NinoCut MainFX effect `com.themikudev.mainfx.cc_color_offset` (After Effects 27.0.1 -> Color Correction / Cycore -> CC Color Offset, catalog `fx-native-cc-color-offset`).

## After Effects reference

- **Function:** CC Color Offset rotates the value of each color channel, with the rotation starting point being that channel's original value. Red Phase, Green Phase and Blue Phase set the rotation for each channel in degrees; two revolutions in either direction return the original source values.
- **Overflow:** remaps values that leave the legal 0..1 (0-255 / 0-32768) range:
  - **Wrap** forces overflow values back into the valid range.
  - **Solarize** reflects color overflow back to lower values (triangular wave).
  - **Polarize** produces a smoother reflection than Solarize by using polar coordinates instead of a triangular wave.
- Adobe's Cycore manual does **not** document the numeric rotation formula, phase range or defaults, and does not mark CC Color Offset as 32-bpc or describe alpha handling.

## NinoCut formula

Work is done on straight (unpremultiplied) RGB `s_c` in 0..1, clamped from the RGBA8 input. Alpha is preserved and RGB is re-premultiplied on output.

For each channel c in {R, G, B} with phase `phi_c` (degrees, default 0):

```text
raw_c   = s_c + 0.5 * sin(radians(phi_c))
scale_c = clamp(remap(raw_c), 0, 1)
out_c   = scale_c * alpha
```

The channel value makes a sinusoidal excursion of +/-0.5 channel units that starts at the channel's original value (`phi = 0` is identity) and is periodic over 360 degrees, so 360 degrees and two revolutions (+/-720 degrees) return the source. The parameter range is -720..720 degrees for multi-turn keyframing.

Overflow remapping of `raw`:

| Overflow | Formula | Behavior |
| --- | --- | --- |
| Wrap | `fract(raw) = raw - floor(raw)` | Folds any overflow modulo 1 back into 0..1. |
| Solarize | `1 - abs(mod(raw, 2) - 1)` | Triangular reflection: 0 -> 0, 0.5 -> 0.5, 1 -> 1, 1.5 -> 0.5, 2 -> 0. |
| Polarize | `0.5 + 0.5 * sin(pi * (raw - 0.5))` | Smooth sinusoidal (polar) reflection with the same 0 / 0.5 / 1 anchor points as Solarize but zero derivative at the peaks, so reflected highlights/shadows roll off smoothly. |

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| red_phase | float | 0 | -720..720 (degrees) | Phase rotation of the red channel in degrees; periodic over 360 degrees. |
| green_phase | float | 0 | -720..720 (degrees) | Phase rotation of the green channel in degrees; periodic over 360 degrees. |
| blue_phase | float | 0 | -720..720 (degrees) | Phase rotation of the blue channel in degrees; periodic over 360 degrees. |
| overflow | enum | "Wrap" | Wrap, Solarize, Polarize | How values outside 0..1 are remapped: Wrap (modulo), Solarize (triangular reflection) or Polarize (smooth sinusoidal reflection). |

## Presets

| Preset | Description | Values |
| --- | --- | --- |
| warm_bias | Subtle warming: red+0.354. | red_phase 45, green_phase 0, blue_phase 0, Wrap |
| cool_bias | Cooler tone: red-0.25, blue+0.354. | red_phase -30, green_phase 0, blue_phase 45, Wrap |
| solarize_shift | Red +0.5 and green +0.354 reflected with Solarize. | red_phase 90, green_phase 45, blue_phase 0, Solarize |
| polarize_cycle | Smooth sinusoidal reflections in all channels. | red_phase 135, green_phase 45, blue_phase -45, Polarize |

## Defaults and differences from After Effects

- Defaults are neutral: all phases 0, **Overflow = Wrap**. Adobe does not publish defaults or slider ranges.
- The sinusoidal rotation formula with +/-0.5 excursion is a NinoCut reconstruction of the documented rotation; it is not claimed to be bit-identical to Cycore's implementation. In particular, the exact meaning of "rotate the value of each channel" beyond periodicity, degree units and identity at 0 is not published by Adobe.
- Polarize vs Solarize is implemented as smooth sinusoidal reflection vs triangular reflection, matching the documented qualitative difference (smooth vs triangular, polar vs linear wave).
- After Effects lists CC Color Offset for 8-bpc and 16-bpc; NinoCut computes in normalized floats and writes RGBA8. Alpha handling is undocumented in After Effects; NinoCut leaves alpha untouched and rotates straight RGB.

## Build and test

```powershell
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\cc_color_offset' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\cc_color_offset' --json
```

Built for NinoCut plugin SDK 1.5.1 (manifest `ninocut.plugin/v3`, DSL v3, ABI `ninocut.effect/v2`).

## License

MIT.
