# Edge Glow

NinoCut MainFX clean-room remake of **Universe - Edge Glow** (Maxon / Red Giant Universe, category Blurs and Glows, catalog fx-rg-universe-edge-glow, plugin id com.themikudev.mainfx.universe_edge_glow). Output: source-sized premultiplied rgba8.

Written only from public research notes (research/parts/redgiant_u01.md, research/docs/maxon/Blurs-and-Glows-edge-glow.md); no Red Giant code, binaries or presets were used. The notes document the controls and the 8-preset bundle count, but no algorithm, numeric defaults/ranges or preset names; every formula, default, range and preset look below is an explicit clean-room choice.

## Behavior

1. **Edge detect (eg_edge, rgba32f).** Luminance L = 0.2126 R + 0.7152 G + 0.0722 B of the premultiplied source. Central differences gx = (L(x+1,y) - L(x-1,y))/2 and gy = (L(x,y+1) - L(x,y-1))/2 from 4 nearest neighbours plus the centre sample (clamped edges). Threshold lo = mix(0.32, 0.006, Edge Detect/1000); edge weight e = smoothstep(lo, lo + 0.10, sqrt(gx^2 + gy^2)). Higher Edge Detect lowers the threshold, so weaker and finer edges glow. Pass output: source RGB x e, alpha = source alpha x e.
2. **Glow blur (eg_h, eg_v, rgba32f).** Separable 5-tap Gaussian (normalized weights 0.054488685, 0.244201342, 0.402619947, 0.244201342, 0.054488685 at offsets -2s, -s, 0, +s, +2s) with sigma s = Glow Radius x 0.5 px, nearest pass sampling with clamp addressing. s < 0.05 copies the pass through (sharp outlines at Glow Radius 0).
3. **Colour (shader).** Unpremultiply glow and source. When Colorize is on, glow RGB is multiplied by Tint Color. Saturation interpolates each glow channel around glow luminance L with factor saturation/100 (clamped >= 0). Brightness multiplies glow RGB by brightness/100; glow is clamped to 0..1.
4. **Composite.** Glow alpha ga = max(glow RGB), opacity op = opacity/100. Premult off: out_rgb = mix(src_rgb, blend(src, glow, Blend Mode), op), out_a = clamp(src_a + ga*op*(1 - src_a), 0, 1), premultiplied rgb = out_rgb * out_a. Premult on: output is the glow layer alone, rgb = glow * op, alpha = 0 (additive/transparent layer for compositing over footage). Blend modes: Normal (glow replaces source), Add, Screen, Multiply, Overlay, Soft Light, Hard Light, Difference, Exclusion, Lighten, Darken, Color Dodge, Color Burn, all on straight 0..1 colours.
Alpha: transparent source pixels emit no edges (edge weight scales with alpha), glow alpha grows with the glow itself; fully transparent inputs stay transparent.

## Parameters
| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| edge_detect | float | 100 | 0..1000 | Modify the Effect | Sensitivity of outline detection; higher values lower the gradient threshold so finer, more detailed edges glow (documented examples 50, 100, 500, 1000). |
| glow_radius | float | 25 | 0..100 (px x 0.5) | Modify the Effect | Glow blur radius; sigma = Glow Radius x 0.5 px (0 = sharp outlines, documented example 50). |
| brightness | float | 100 | 0..500 | Modify the Effect | Brightness multiplier of the glow layer in percent (500 = documented maximum example). |
| saturation | float | 100 | 0..300 (%) | Modify the Effect | Saturation of the glow around its luminance (0 = grayscale, 100 = neutral, 300 = triple). |
| colorize | bool | false | bool | Modify the Effect | Applies Tint Color to the glow. Without it the glow uses the edge colours of the source. |
| tint_color | color | #ffffff | color | Modify the Effect | Colour multiplied into the glow when Colorize is enabled (white = neutral). |
| opacity | float | 100 | 0..100 (%) | Modify the Effect | Overall strength/transparency of the effect on the layer; animate for pulsing glow (documented keyframable, default 100). |
| blend_mode | enum | Screen | Normal, Add, Screen, Multiply, Overlay, Soft Light, Hard Light, Difference, Exclusion, Lighten, Darken, Color Dodge, Color Burn | Modify the Effect | Blending mode used to composite the glow over the original image. |
| premult | bool | false | bool | Modify the Effect | Outputs only the glow with a transparent (0) alpha channel so the layer can be composited additively over background footage. |

## Presets
| Preset | Description |
| --- | --- |
| neon_purple | Bright purple colorized outline glow over the original. |
| electric_cyan | Wide electric cyan glow blended with Add. |
| hot_gold | Warm golden contour glow. |
| subtle_outline | Restrained natural edge accent blended with Soft Light. |
| dream_glow | Large soft pink halo around edges. |
| comic_ink | Tight monochrome dark outline via Multiply. |
| toxic_green | Strong green Add glow for logos and titles. |
| pulse_premult | Glow-only output with transparent alpha for compositing (pulse Opacity). |

## Clean-room approximations

- **Documented**: Edge Detect (toward 1000; examples 50, 100, 500, 1000), Glow Radius (example 50), Brightness (examples 50, 500; Edge Detect 100 + Brightness 500 visually close to Edge Detect 500 + Brightness 50), Saturation, Colorize, Tint Color, Opacity (default 100, keyframable, pulsing suggestion), Blend Mode, Premult (alpha transparent), 8 bundled presets (names/looks unpublished).
- **Clean-room choices**: every numeric default and range (Edge Detect 0..1000 default 100; Glow Radius 0..100 giving sigma 0..50 px; Brightness 0..500 default 100; Saturation 0..300% default 100; Opacity 0..100% default 100; Blend Mode list with default Screen); the 4-neighbour gradient, threshold curve, 5-tap Gaussian, Brightness as a pure multiplier, multiplicative tinting, the 13 blend formulas and the Premult interpretation (glow-only RGB with alpha 0 so it composites additively).
- **Premult** is a clean-room reading of the published note that it makes the layer alpha channel transparent: RGB carries the glow while alpha is 0 (NinoCut stores premultiplied RGBA, so this behaves as an additive light layer).
- No HDR overbright values: all math is straight/premultiplied 0..1 RGBA8.

## Fuel and limits

- Passes: 3 rgba32f passes + final shader (limit 8).
- Per pixel: eg_edge takes 5 nearest source samples x 3 channels (15 reads); eg_h and eg_v take 5 nearest pass reads x 3 channels each (30 reads); the shader reads 3 pass channels + 4 source channels. No loops, buffers, state or extra inputs; constant cost independent of parameters, nearest sampling only, early copy when sigma < 0.05.
- Designed for the SDK 1.8.0 fuel budget min(2B, 200M + px*1024); well within the ~1000 fuel/px range at HD. No CLI renders were run for this validation (build-only check).

## Build

    Build.exe --dir plugins\universe_edge_glow --check --json
    Build.exe --dir plugins\universe_edge_glow --out D:\fx\ninocut-fx-test\wave7\universe_edge_glow\plugin.wasm --no-package --json

License MIT. Original NinoCut DSL v3 clean-room implementation from public research notes.
