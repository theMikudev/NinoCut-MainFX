# Block Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.block_dissolve` (After Effects 27.0.1 Transition, catalog `fx-native-block-dissolve`). Source = outgoing layer, **`to`** = revealed image (`--effect-input to=shot2.png`).

The frame is divided into Block Width x Block Height pixel blocks. Each block gets a deterministic random threshold `hash3(bx*1.371+11.3, by*0.913+7.7, 3.17)` in [0,1). At **Transition Completion** c (0..1), a block reveals `to` when its threshold is below c. At 0% only the source is visible; at 100% all blocks show `to`. Blocks have sharp edges (matching Draft-quality precision); Best-quality subpixel edges are not emulated because NinoCut has no layer quality setting.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Transition Completion |
| block_width | int | 10 | 1..2000 (pixels) | Block Width |
| block_height | int | 10 | 1..2000 (pixels) | Block Height |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| To | image | yes | Revealed image. |

## Notes
Defaults: completion 0, blocks 10x10 px. Ranges 1..2000 px per block dimension. Random ordering is deterministic across renders.