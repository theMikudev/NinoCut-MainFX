# Channel Mixer

NinoCut MainFX effect com.themikudev.mainfx.channel_mixer.

Each output channel is computed on straight (unpremultiplied) RGB as a percentage-weighted sum of R, G, B inputs plus a constant percentage, then clamped to 0..1. Defaults are identity (100% own channel, 0% others/constants). Monochrome copies the red output channel value to green and blue. Alpha is preserved.

## After Effects reference
After Effects 27.0.1 -> Color Correction -> Channel Mixer (catalog fx-native-channel-mixer). Adobe documents [output]-[input] percentages, [output]-Const percentages and Monochrome. Range -200..200% and defaults above are NinoCut choices (Adobe does not publish numeric defaults/bounds).

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| red_red, red_green, red_blue | float | 100, 0, 0 | -200..200 (%) | Input percentages for output red. |
| red_const | float | 0 | -200..200 (%) | Constant added to output red (100 = +1.0). |
| green_red, green_green, green_blue | float | 0, 100, 0 | -200..200 (%) | Input percentages for output green. |
| green_const | float | 0 | -200..200 (%) | Constant added to output green. |
| blue_red, blue_green, blue_blue | float | 0, 0, 100 | -200..200 (%) | Input percentages for output blue. |
| blue_const | float | 0 | -200..200 (%) | Constant added to output blue. |
| monochrome | bool | false | bool | Copy red output to green and blue. |

Presets: swap_rb, mono_luma.
