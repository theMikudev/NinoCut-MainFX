# Venetian Blinds

NinoCut MainFX effect `com.themikudev.mainfx.venetian_blinds` (After Effects 27.0.1 Transition, catalog `fx-native-venetian-blinds`). Source = outgoing layer, **`to`** = revealed image (`--effect-input to=shot2.png`).

Strips of Width pixels (1..2000, default 10) are laid out along the selected Direction:
- **Horizontal**: strips vary along x (slat boundaries are vertical lines; openings expand left/right within each strip).
- **Vertical**: strips vary along y (openings expand up/down within each strip).

For each pixel, `local = mod(coord, width)`, `dist = |local - width/2|` (distance from strip center). At completion c, the revealed band near strip boundaries grows inward: `m = smoothstep(edge - 0.5, edge + 0.5, dist)` where `edge = width/2 - c*width/2`. c=0 shows only source, c=1 shows only `to`. Edge anti-aliasing spans 1 pixel.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Transition Completion |
| direction | enum | "Horizontal" | Horizontal, Vertical | Horizontal = strips vary along x (vertical slats opening horizontally); Vertical = strips vary along y. |
| width | int | 10 | 1..2000 (pixels) | Width |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| To | image | yes | Revealed image. |

## Notes
Adobe's page names Transition Completion, strip direction and strip width without enumerating direction options; NinoCut offers Horizontal/Vertical with the documented axis meaning.