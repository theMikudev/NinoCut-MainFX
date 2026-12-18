# Mosaic

NinoCut MainFX effect `com.themikudev.mainfx.mosaic` (After Effects 27.0.1 Stylize, catalog `fx-native-mosaic`).

Splits the frame into `horizontal_blocks` x `vertical_blocks` rectangles (defaults 12 x 12; range 2..256).
- **Sharp Colors off**: block color is the average of 4 representative bilinear samples of premultiplied RGBA at the quarter points (25%/75%) of the block in x and y. This 2x2 stratified average is fuel-bounded regardless of block size.
- **Sharp Colors on**: block color is the nearest (non-interpolated) color at the block center, matching AE's sharp tile behavior at Draft/Best approximation.

Alpha is averaged/sampled together with RGB (premultiplied-correct). Adobe does not publish numeric defaults or maximum block counts; NinoCut uses 2..256 blocks.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| horizontal_blocks | int | 12 | 2..256 | Horizontal Blocks |
| vertical_blocks | int | 12 | 2..256 | Vertical Blocks |
| sharp_colors | bool | false | bool | On: each block uses the nearest center pixel color. Off: average of the block. |
