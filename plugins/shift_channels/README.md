# Shift Channels

NinoCut MainFX effect `com.themikudev.mainfx.shift_channels` (After Effects 27.0.1 Channel, catalog `fx-native-shift-channels`).

Each output channel (Take Red From, Take Green From, Take Blue From, Take Alpha From) can be sourced from the original stored channel values: Red, Green, Blue, Alpha, Luminance (Rec.709 weighted sum of stored premultiplied RGB) or Off (constant 0). All four outputs read the original channels before writing, so swaps like R<->B work. Defaults are identity. Output channels are clamped 0..1.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| take_red_from | enum | "Red" | Red, Green, Blue, Alpha, Luminance, Off | Take Red From |
| take_green_from | enum | "Green" | Red, Green, Blue, Alpha, Luminance, Off | Take Green From |
| take_blue_from | enum | "Blue" | Red, Green, Blue, Alpha, Luminance, Off | Take Blue From |
| take_alpha_from | enum | "Alpha" | Red, Green, Blue, Alpha, Luminance, Off | Take Alpha From |

## Notes
After Effects does not enumerate the source-channel menu in the consulted page; NinoCut implements the six listed choices.