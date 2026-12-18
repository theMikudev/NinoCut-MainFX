# CC Rainfall

NinoCut MainFX effect `com.themikudev.mainfx.cc_rainfall`. Clean-room 1:1 remake of the documented Adobe After Effects 27.0.1 / CycoreFX HD **CC Rainfall** simulation effect, based only on the public research notes in `research/parts/native_cc-03.md`; no vendor source code was used. Where the documentation lacks formulas, defaults and numeric ranges, this implementation uses the explicit clean-room model below.

CC Rainfall generates a volume of falling raindrops that can reflect or refract the source footage, composite with the original layer, disappear at a virtual ground, and embed at a chosen depth.

## Behavior and formulas (explicit NinoCut definition)

- **Drop grid:** Drops sets the density. cell = sqrt(width*height / Drops); cols = ceil(width/cell), rows = ceil(height/cell); every cell holds one drop at a hashed jittered base position (0.2..0.8 of the cell).
- **Per-drop hashes (Random Seed):** six independent hash3 values per cell drive base position, depth, size/speed parallax, wind variation, spread direction and vertical speed.
- **Depth (Scene Depth px):** dscale = clamp(Scene Depth/1000, 0, 1); nearness = 1 - hashDepth*dscale*0.75. Apparent radius = 0.5*Size*mix(0.55, 1.55, nearness); fall speed = Speed*60*mix(0.45, 1.4, nearness) px/s; wind drift = Wind*30*(1 + (hash-0.5)*2*Variation/100)*mix(0.45, 1.4, nearness) px/s.
- **Motion:** t = (frame + 1) / fps. Vertical velocity = fallSpeed*(0.85 + 0.3*hash6) + (hash4-0.5)*2*Spread*fallSpeed*0.25; horizontal velocity = wind drift + (hash5-0.5)*2*Spread*fallSpeed*0.7. Drop position = mod(base + velocity*t + Offset*size, frame size) on a torus; Offset is in normalized layer units.
- **Shape:** elliptical streak with radius rx = apparent radius and ry = rx*mix(1.6, 2.8, clamp(Speed/200,0,1)); normalized q = (dx/rx)^2 + (dy/ry)^2. Soft Solid: coverage = smoothstep(0, 0.35, 1-q). Refracting: coverage = smoothstep(0, 0.22, 1-q) * (1 - 0.78*smoothstep(0.25, 0.95, 1-q)), giving a transparent centre and a brighter refractive rim.
- **Lookup (capped):** 3 fixed-point inverse iterations locate the source cell on the torus, then a 3x3 neighbourhood of cells is checked; the covering drop with the largest coverage wins. Only that drop triggers the single bilinear background sample (1 tap/pixel typical).
- **Background reflection:** the source is sampled at (x - nx*Spread Width*amp, y - ny*Spread Height*amp), where (nx, ny) is the drop-local normal and amp = 0.4 + 0.6*Influence for Refracting or 0.25 + 0.45*Influence for Soft Solid. The sampled premultiplied colour is unpremultiplied and blended with Color: tint = mix(Color, reflected, Influence). Influence 0 uses pure Color.
- **Opacity / alpha:** drop alpha = coverage * Opacity/100 * Color alpha, premultiplied RGB = tint * drop alpha.
- **Composite With Original:** when on, drops composite over the source; Embed Depth % scales drop visibility by (1 - EmbedDepth/100 * sourceAlpha), so 0% renders drops in front of the camera and 100% hides them behind opaque footage. Transfer Mode Composite does normal alpha-over; Lighten uses max(source straight colour, tint) for the drop contribution. When Composite With Original is off, only the drops render over transparency and Embed Depth is ignored (as documented).
- **Ground Level %:** groundY = height*(1 - GroundLevel/100); with Ground Level > 0 drops fade out over max(height*0.02, 1) px approaching groundY, so 0% = bottom/no cutoff and 100% = horizon/top.
- **Random Seed:** static seed for all random properties (not designed to be animated, as documented).
- **Alpha:** output is premultiplied RGBA8. With Composite With Original on, source transparency is preserved and drops composite correctly over transparent regions (rain can be embedded with footage containing transparency).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| drops | int | 350 | 1..2000 | Approximate number of drops (grid density). |
| size | float | 4 | 0.5..50 (px) | Base drop radius. |
| scene_depth | float | 300 | 0..2000 (px) | Depth of the filled scene; drives size/speed parallax. |
| speed | float | 100 | 0..500 (percent) | Fall speed (100% = 60 px/s neutral) and streak elongation. |
| wind | float | 10 | -100..100 | Sideways wind drift. |
| variation | float | 30 | 0..100 (percent) | Per-drop Wind variation. |
| spread | float | 10 | 0..100 (percent) | Per-drop random fall direction. |
| color | color | #dcecff | color | Drop colour, blended with reflection by Influence. |
| opacity | float | 100 | 0..100 (percent) | Drop opacity. |
| influence | float | 60 | 0..100 (percent) | Background reflection/refraction amount. |
| spread_width | float | 12 | 0..200 (px) | Max horizontal background sampling offset. |
| spread_height | float | 18 | 0..200 (px) | Max vertical background sampling offset. |
| transfer_mode | enum | Composite | Composite, Lighten | Composite method between drops and source. |
| composite_with_original | bool | true | bool | Composite drops with the source; required for Embed Depth. |
| appearance | enum | Refracting | Refracting, Soft Solid | Transparent-centre refracted rim or soft solid drop. |
| offset | vec2 | [0, 0] | normalized vec2 | Pans the drop volume. |
| ground_level | float | 0 | 0..100 (percent) | Virtual ground cutoff level (0 = none, 100 = horizon). |
| embed_depth | float | 0 | 0..100 (percent) | 0% in front of camera .. 100% behind opaque footage; only with Composite With Original. |
| random_seed | int | 0 | 0..9999 | Random seed; non-animatable. |

## Presets

| Name | Summary |
| --- | --- |
| gentle_rain | Default light refractive rain with gentle wind. |
| refracting_storm | Dense, fast refractive rain with strong gusting wind. |
| soft_solid_closeup | Large Soft Solid drops with strong background influence. |
| lighten_blend | Rain composited with Lighten transfer mode. |
| isolated_drops | Drops only over transparency; Embed Depth ignored. |
| embedded_behind_ground | Drops embedded behind footage above a 35% virtual ground. |

## Limits and approximations

- Defaults, numeric ranges and keyframability are not documented publicly; defaults (Drops 350, Size 4 px, Scene Depth 300 px, Speed 100%, Wind 10, Variation 30%, Spread 10%, Color #dcecff, Opacity 100%, Influence 60%, Spread Width 12 px, Spread Height 18 px, Composite, Composite With Original on, Refracting, Offset 0/0, Ground Level 0%, Embed Depth 0%, Random Seed 0) and ranges are clean-room choices.
- Drops use a toroidal wrap and a 3x3 spatial candidate search with one winning drop per pixel; drops do not collide or merge, and very large drops (> grid cell) may overlap without multi-drop accumulation.
- Cost is bounded per pixel: 3 inverse iterations + 9 candidate cells + 1 bilinear background tap (only when covered), well inside the 200M/frame fuel budget.
- Tested at 64x64 for the default and every preset. Output is RGBA8, same dimensions.

## Build
`Build.exe --dir plugins\cc_rainfall --check --json` then `Build.exe --dir plugins\cc_rainfall --json`. License MIT. Original NinoCut DSL v3 implementation, no third-party assets.
