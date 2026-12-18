# Card Wipe

NinoCut MainFX effect `com.themikudev.mainfx.card_wipe` (After Effects 27.0.1 Transition -> Card Wipe). Two-input transition: **source** is the outgoing image shown on the card fronts, **`to`** (`--effect-input to=<path>`) is the Back Layer image revealed on the card backs and in the gaps. Premultiplied RGBA8 in/out.

## Behavior and formulas

- Progress `c = clamp(transition_completion, 0, 100) / 100`; `w = clamp(transition_width, 0, 100) / 100`. At `c <= 1e-6` no card has flipped (source, scaled); at `c >= 1 - 1e-6` every card is fully flipped (`to`).
- **Grid**: pixel center `u = (x+0.5)/width`, `v = (y+0.5)/height`. `R = rows`, `K = columns` (if **Columns Follows Rows**, `K = R`). Card index `(ci, cj) = (floor(u*K), floor(v*R))`; local card coordinates `lx = fract(u*K) - 0.5`, `ly = fract(v*R) - 0.5` in cell units.
- **Flip Order threshold** `thr` in 0..1 (card start time): Left to Right `(ci+0.5)/K`, Right to Left `1-(ci+0.5)/K`, Top to Bottom `(cj+0.5)/R`, Bottom to Top `1-(cj+0.5)/R`, Random `hash3(ci+0.31, cj+0.77, 19.19)`. **Timing Randomness** `r` mixes `thr = mix(thr, hash3(ci+0.13, cj+0.57, 71.3), r/100)`.
- **Flip progress** per card: with transition width `w`:
  - `w = 0`: hard `p = (c >= thr) ? 1 : 0`.
  - `w > 0`: `p = clamp((c*(1+w) - thr) / w, 0, 1)`. A card starts at `c = thr/(1+w)` and completes at `c = (thr+w)/(1+w)`, so every card is done at `c = 1`.
- **Pseudo-3D flip**: `theta = p * pi`, `ct = cos(theta)`. `ct >= 0` shows the card front (source), `ct < 0` shows the back (`to`). Cards rotate around their centered axis orthographically: screen cross-axis offset `cross`, texture local coordinate `q = cross / (|ct| * card_scale)` (front and back both map unmirrored inside their card cell, so a completed transition displays `to` in its original orientation). The card is visible where `|cross| <= min(0.5, 0.5*card_scale*|ct|)` and `|along| <= min(0.5, 0.5*card_scale)` (hard binary test, no anti-aliasing fringe, so an unscaled grid covers every pixel seamlessly); outside (gaps, edge-on cards, shrunk cards) the underlying `to` pixel shows. **Flip Direction** adds a parallax lean `cross -= dir * 0.18 * card_scale * sin(theta)` (dir = -1 for Left/Up, +1 for Right/Down); it is zero at `p = 0` and `p = 1`.
- **Texture mapping**: card center in pixels `(cx, cy) = ((ci+0.5)*cellW - 0.5, (cj+0.5)*cellH - 0.5)`, `cellW = width/K`, `cellH = height/R`. Y Axis: `tx = cx + q*cellW`, `ty = cy + (along/card_scale)*cellH`; X Axis swaps the roles. Front samples `source`, back samples `to` bilinearly (clamp). Gaps and the outside background sample `to` at `(x, y)`.
- **Shading**: fixed soft edge-on darkening `shade = 1 - 0.45*(1 - |ct|)` multiplies the card RGB (0.55 when edge-on, 1.0 face-on).
- **Jitter** (before, during and after the transition): per-card deterministic noise `t = frame/fps*speed`: `jx = (noise1(seedx, t) - 0.5) * 0.6 * x_jitter/100` (similarly `jy`), in-plane rotation `rot = radians((noise1(seedx+5.3, frame/fps*rotation_jitter_speed) - 0.5) * 2 * rotation_jitter)`. Pixels are inverse-rotated and shifted by `(-jx, -jy)` before the grid lookup; at 0 jitter defaults this is the identity.
- **Composition**: `out = card_rgb * mask + to(x,y) * (1 - mask)` per premultiplied channel, where `card_rgb` is shaded front/back times coverage `mask`. At default Card Scale 1, zero jitter and `c = 0` the mapping is the identity (source); at `c = 1` back faces sample `to` at the same pixel positions so the frame is exactly `to` unless Card Scale/jitter move the cards.

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Outgoing image on the card fronts. |
| to | image | yes | Back Layer image on the card backs and in the gaps (`--effect-input to=<path>`). |

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| transition_completion | float | 0 | 0..100 (percent) | Progress of the card flip transition; 0 shows the source cards, 100 reveals the full to image. |
| transition_width | float | 20 | 0..100 (percent) | Width of the flip band as a fraction of card-order progress. 0 = cards flip strictly one at a time; higher values flip overlapping groups. |
| rows_columns | enum | "Independent" | Independent, Columns Follows Rows | Independent uses Rows and Columns separately; Columns Follows Rows forces columns = rows. |
| rows | int | 4 | 1..1000 | Number of card rows (1..1000). |
| columns | int | 6 | 1..1000 | Number of card columns (1..1000); ignored when Columns Follows Rows is selected. |
| card_scale | float | 1 | 0.05..4 (x) | Card size relative to its grid cell. Below 1 shrinks cards and shows to in the gaps; above 1 enlarges card content into a blocky mosaic. |
| flip_axis | enum | "Y Axis" | Y Axis, X Axis | Rotation axis of each card: Y Axis flips left/right around the vertical axis; X Axis flips up/down around the horizontal axis. |
| flip_direction | enum | "Right" | Right, Left, Down, Up | Direction each card leans and flips: Right/Left for Y Axis, Down/Up for X Axis (Left/Up give a negative lean, Right/Down a positive lean). |
| flip_order | enum | "Left to Right" | Left to Right, Right to Left, Top to Bottom, Bottom to Top, Random | Order in which cards start flipping. Random uses a deterministic per-card hash. |
| timing_randomness | float | 0 | 0..100 (percent) | Mixes each card start threshold toward a deterministic random hash; 0 = strict order, 100 = fully random timing. |
| x_jitter | float | 0 | 0..100 (percent) | Horizontal card position jitter; 100 moves cards up to +/-0.3 card widths around their cell center. |
| y_jitter | float | 0 | 0..100 (percent) | Vertical card position jitter; 100 moves cards up to +/-0.3 card heights around their cell center. |
| jitter_speed | float | 1 | 0..10 (x) | Animation speed of positional jitter (noise rate in cycles per second, scaled by frame/fps). |
| rotation_jitter | float | 0 | 0..90 (degrees) | In-plane rotation jitter range per card (+/- degrees). |
| rotation_jitter_speed | float | 1 | 0..10 (x) | Animation speed of rotation jitter. |

## Presets
- **quarter**: 25% flipped: 4x6 grid, Y-axis cards flipping left to right in a soft band.
- **half_down**: 50% flipped: 4x6 grid, X-axis cards flipping top to bottom.
- **random_spaced**: Random flip order with timing randomness, scaled-down cards, gaps showing to, and mixed rotation jitter.
- **square_bottom_up**: Columns Follows Rows 5x5 grid flipping bottom to top around the X axis.
- **jitter_show**: 5x8 mosaic with positional and rotation jitter over spaced cards.
- **full**: Transition complete: the to image is shown (default grid, scale 1, no jitter).

## Notes, defaults and approximations
Adobe documents the controls and behaviors (cards flip in 3D, rows/columns up to 1000, Back Layer, Card Scale below/above 1, flip order including gradient, timing randomness, camera/corner-pin views, lighting/material controls and jitter) but not numeric defaults or the internal 3D math. NinoCut defaults are NinoCut choices: Completion 0, Transition Width 20%, Independent Rows 4 / Columns 6, Card Scale 1, Flip Axis Y Axis, Flip Direction Right, Flip Order Left to Right, Timing Randomness 0, jitter 0, speeds 1. Rows and Columns are capped at 1..1000 (matching AE) and the shader is closed-form O(1) per pixel with no loops.

Approximations: a simplified orthographic centered-axis flip replaces the AE Camera Position, Corner Pins, 3D camera/light layers and shared Lighting/Material controls (edge-on darkening is fixed). There is no Gradient Layer input: Flip Order offers deterministic spatial orders and Random instead. Card Scale > 1 keeps each card inside its grid cell (nearest-cell ownership) and magnifies its content, rather than resolving true overlapping 3D depth. Z position jitter is omitted (invisible in orthographic projection). Flip Direction is expressed as a mid-flip parallax lean. Fuel: per pixel two value-noise calls, two hashes, one card bilinear tap (4 channels), one background tap and one back/front tap (4 channels each) - constant per pixel.