# BCC Levels Gamma

NinoCut MainFX effect `com.themikudev.mainfx.bcc_levels_gamma`, a clean-room remake of Boris FX Continuum 2027 **BCC Levels Gamma** (catalog `fx-bcc-bcc-color-and-tone-bcc-levels-gamma`, category BCC Color and Tone).

## Documented behavior

Continuum documents BCC Levels Gamma as a contrast and noise-removal filter:
- **Input Black** sets the input channel value treated as pure black. Raising it crushes dark-area noise to black and increases contrast on washed-out or overexposed images.
- **Input White** sets the input channel value treated as pure white. Lowering it increases contrast.
- **Gamma** sets the slope/exponent of the curve converting input values to output values for pixels brighter than Input Black and darker than Input White.
- **Output Black** sets the output value of black source pixels (raise it to avoid NTSC-illegal black levels).
- **Output White** sets the output value of white source pixels (lower it to avoid illegal white levels).
- **Channels** selects which channels are affected: RGB, Red, Green, Blue, Red and Green, Red and Blue, Green and Blue, Difference, and Alpha. Difference uses the difference between each filtered channel and the corresponding source channel.
- **Mix with Original** blends the source and filtered images.

Official documentation does not publish formulas, ranges, defaults, or alpha/premultiplication details. All math, defaults and ranges below are this plugin's clean-room choices, implemented in original NinoCut DSL v3 code without third-party source.

## Formulas

For each affected straight channel value `v` (R, G, B in 0..1, or alpha in 0..1):

1. Input normalization: `t = (v - input_black) / (input_white - input_black)`. If `|input_white - input_black| <= 1e-6` the range is degenerate and `t = 1` when `v >= input_black`, else `0`.
2. Clip: `t = clamp(t, 0, 1)`. (Input Black greater than Input White therefore produces a linear inversion.)
3. Gamma: `g = t ^ (1 / max(gamma, 0.01))`. `gamma = 1` is linear; `gamma > 1` brightens midtones; `gamma < 1` darkens midtones.
4. Output range: `out = clamp(output_black + g * (output_white - output_black), 0, 1)`.

`Channels = Difference` outputs `|levels(v) - v|` for each of R, G, B and keeps alpha unchanged. `Channels = Alpha` runs the curve on alpha and keeps straight RGB unchanged, then re-premultiplies RGB with the new alpha.

## Alpha and color handling

The host supplies premultiplied RGBA8. The shader un-premultiplies to straight RGB (`sr = r / a`, or 0 when `a = 0`), applies the curve, clamps straight RGB and alpha to 0..1, and re-premultiplies (`premult_rgb = straight_rgb * alpha`). For the final `mix_with_original`, filtered premultiplied RGBA is mixed with the original premultiplied RGBA: `out = mix(filtered_premult, original_premult, mix_with_original / 100)`, so 0% is fully filtered and 100% is the untouched source. Alpha is preserved except when Channels is Alpha (or mixed toward the original). No extra inputs, maps or mattes are used; the only input is the implicit `source`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| input_black | float | 0 | 0..1 | Input channel level treated as pure black. Values below Input Black are crushed to Output Black. |
| input_white | float | 1 | 0..1 | Input channel level treated as pure white. Values above Input White are clipped to Output White. |
| gamma | float | 1 | 0.1..10 | Midtone exponent between Input Black and Input White: output is (t ^ (1 / gamma)); above 1 brightens midtones, below 1 darkens them. |
| output_black | float | 0 | 0..1 | Output level assigned to black (raise above 0 to avoid illegal broadcast blacks). |
| output_white | float | 1 | 0..1 | Output level assigned to white (lower below 1 to avoid illegal broadcast whites). |
| channels | enum | "RGB" | RGB, Red, Green, Blue, Red and Green, Red and Blue, Green and Blue, Difference, Alpha | Channels affected by the levels curve: RGB, single channels, channel pairs, Difference (absolute difference between each filtered RGB channel and its source) or Alpha. |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the filtered result with the original source in premultiplied space: 0 = fully filtered, 100 = original. |

## Presets

| Preset | Description |
| --- | --- |
| identity | Neutral levels: Input Black 0, Input White 1, Gamma 1, Output Black 0, Output White 1 on RGB. |
| crush_blacks | Removes dark-area noise by treating input values at or below 0.08 as black and stretching 0.08..0.96 to full range. |
| broadcast_legal | Constrains output to legal broadcast levels: Output Black 0.063 (16/255) and Output White 0.92 (235/255). |
| gamma_bright | Lifts midtones with Gamma 1.6 without moving black or white points. |
| gamma_dark | Deepens midtones with Gamma 0.6 without moving black or white points. |
| lifted_matte | Faded matte look: Output Black 0.08 and Output White 0.92 with slightly lifted midtones. |
| red_channel_gamma | Brightens only the red channel midtones (Channels = Red, Gamma 1.25). |
| difference_detail | Highlights tonal differences between the filtered and original RGB channels (Channels = Difference, contrast stretch 0.1..0.9). |
| alpha_cleanup | Levels on Alpha only: crushes low alpha below 0.1 and pushes alpha above 0.9 to opaque while keeping straight RGB. |
| half_mix_warm | Contrast boost with Gamma 1.2, a slight warm highlight lift on Red and Green, and 50% mix with the original. |

## Limits and approximations

- Closed-form per-pixel curve with zero sampling taps and zero loops; well inside the 200M fuel/frame budget at any supported dimension.
- RGBA8 output (clamped 0..1) with same dimensions; HDR values above 1 cannot be represented and are clipped.
- Mix with Original is defined here as 0% = effect, 100% = original; Continuum documents the control but not its percentage direction.
- Continuum's Mocha/Pixel Chooser masks, Compare Mode, Beat Reactor and GPU rendering options are host/UI features not modeled by this plugin.
- Defaults are neutral identity: Input Black 0, Input White 1, Gamma 1, Output Black 0, Output White 1, Channels RGB, Mix with Original 0%.

## Usage

```pwsh
ninocut render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.bcc_levels_gamma `
  --effect-preset crush_blacks --session-id <ID> --json
```

```json
{"input_black":0.06,"input_white":0.94,"gamma":1.25,"channels":"RGB","mix_with_original":0}
```

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_levels_gamma' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_levels_gamma' --json
```

License MIT. Original NinoCut DSL v3 implementation.