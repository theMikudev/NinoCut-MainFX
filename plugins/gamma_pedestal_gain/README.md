# Gamma/Pedestal/Gain

NinoCut MainFX effect `com.themikudev.mainfx.gamma_pedestal_gain` (After Effects 27.0.1 Color Correction, catalog `fx-native-gamma-pedestal-gain`).

Per channel, straight RGB is first processed by **Black Stretch**: `v' = v ^ (1 / (1 + 4 * black_stretch))`, brightening low values. Then the Master response curve and the channel-specific (Red, Green, Blue) response curve are applied:

`out = pedestal + (gain - pedestal) * v' ^ gamma`

Pedestal is the lowest attainable output and Gain the highest (0..1 per Adobe prose). Defaults are identity: Black Stretch 0, Gamma 1, Pedestal 0, Gain 1. Alpha is unchanged; RGB output is clamped and re-premultiplied.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| black_stretch | float | 0 | 0..1 | Brightens low pixel values of all channels before the response curve. |
| master_gamma | float | 1 | 0.1..10 | Master Gamma |
| master_pedestal | float | 0 | 0..1 | Master Pedestal |
| master_gain | float | 1 | 0..1 | Master Gain |
| red_gamma | float | 1 | 0.1..10 | Red Gamma |
| red_pedestal | float | 0 | 0..1 | Red Pedestal |
| red_gain | float | 1 | 0..1 | Red Gain |
| green_gamma | float | 1 | 0.1..10 | Green Gamma |
| green_pedestal | float | 0 | 0..1 | Green Pedestal |
| green_gain | float | 1 | 0..1 | Green Gain |
| blue_gamma | float | 1 | 0.1..10 | Blue Gamma |
| blue_pedestal | float | 0 | 0..1 | Blue Pedestal |
| blue_gain | float | 1 | 0..1 | Blue Gain |

## Notes
Adobe does not document numeric defaults, ranges or per-channel labels; NinoCut defaults and the exact curve above are documented implementation choices. NinoCut also exposes a Master curve in addition to the per-channel curves.