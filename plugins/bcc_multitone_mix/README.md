# BCC MultiTone Mix

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_multitone_mix`, a reimplementation of **BCC MultiTone Mix** in Boris FX Continuum 2027, category **BCC Color and Tone**.

Independent clean-room remake based only on public research documentation (`research/parts/third_continuum.md` and the public Boris FX BCC MultiTone Mix page `research/docs/bcc/bcc-multitone-mix.md`). No vendor source, binaries or assets were used; not affiliated with or endorsed by Boris FX.

## Documented behavior
BCC MultiTone Mix uses the source image's color, luma or alpha information to create a toned image with up to five independent colors. It creates a color map from a specific **Input Channel** and replaces each color range with a new color. Documented controls are **Black Source / Black Color**, **Source 1 / Midpoint Source / Source 3** (each Color, Layer 1, Layer 2 or Off for intermediate stops), **White Source / White Color**, **Color 1 / Midpoint Color / Color 3**, **Source 1 Level / Midpoint Level / Source 3 Level**, **Input Channel** (Luma, Red, Green, Blue and inverses), **Output Channels** (RGB combinations and Difference) and **Mix with Original**. The docs also mention Source Layer 1 / Source Layer 2 to choose source clips; in NinoCut those are the optional `layer1` and `layer2` image inputs.

## Clean-room model and approximations
Numeric defaults, level ranges and the exact compositing math are undocumented, so this plugin uses a clear piecewise-linear ramp model:

1. Unpremultiply/clamp source RGB. If `mix_with_original` is 100 or the pixel is transparent, the pixel is left untouched.
2. Sample optional `layer1` and `layer2` at the current pixel and unpremultiply to straight RGB. A missing layer input reads as transparent/black.
3. Compute `Input Channel` v in 0..1: Rec.709 Luma, Red, Green or Blue, then optionally `v = 1 - v` for the Inverse options.
4. Normalize the three levels from 0..255 to 0..1. To keep the ramp well-defined, runtime ordering clamps them non-decreasing: `l1 <= l2 <= l3`. (If you set Source 1 Level above Midpoint Level, Midpoint Level is raised to match.)
5. Each stop resolves its color: **Color** uses the matching color picker; **Layer 1/Layer 2** uses that layer's straight pixel RGB; intermediate **Off** stops are inactive. Black and White are always active endpoints at levels 0 and 1.
6. Find the nearest active stop at or below v (forward scan Black -> Source 1 -> Midpoint -> Source 3) and the nearest active stop above v (reverse scan White -> Source 3 -> Midpoint -> Source 1). Interpolate linearly: `t = clamp((v - lo)/(hi - lo), 0, 1)`, `mapped = mix(loColor, hiColor, t)`. Off stops are simply skipped and neighbors bridge across them; duplicate levels resolve to the latest lower active stop and earliest upper active stop.
7. **Output Channels**: RGB replaces all channels; single channels and pairs replace only the named channels and keep the others from source; **Difference** outputs `|mapped_c - source_c|` for R, G and B. (An alpha output option is not documented for MultiTone Mix and is not offered.)
8. Mix with Original: `out = mix(mapped, source, mix_with_original/100)`; clamp and re-premultiply by untouched alpha.

Source layers supply stop colors only; their alpha does not replace the main source alpha. Clean-room defaults produce a visible steel-blue-to-gold five-stop look; vendor defaults are undocumented.

## Parameters
| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| black_source / white_source | enum | Color | Color, Layer 1, Layer 2 | Color Map Sources |
| source1_source / midpoint_source / source3_source | enum | Color | Color, Layer 1, Layer 2, Off | Color Map Sources |
| black_color | color | #05070d | color | Color Map Colors |
| color1 | color | #1b3a5c | color | Color Map Colors |
| midpoint_color | color | #4f7f9e | color | Color Map Colors |
| color3 | color | #d7a86e | color | Color Map Colors |
| white_color | color | #fff4e0 | color | Color Map Colors |
| source1_level | float | 64 | 0..255 | Color Map Levels |
| midpoint_level | float | 128 | 0..255 | Color Map Levels |
| source3_level | float | 192 | 0..255 | Color Map Levels |
| input_channel | enum | Luma | Luma, Red, Green, Blue, Luma Inverse, Red Inverse, Green Inverse, Blue Inverse | Color Map |
| output_channels | enum | RGB | RGB, Red, Green, Blue, Red and Green, Red and Blue, Green and Blue, Difference | Output |
| mix_with_original | float | 0 | 0..100 (%) | Output |

Optional inputs: `layer1` (role image), `layer2` (role image), both optional. Pass via `--effect-input layer1=path --effect-input layer2=path`.

## Presets
| Preset | Description |
| --- | --- |
| `steel_gold_default` | Default steel-blue to warm-gold five-stop ramp. |
| `neutral_bw` | Black-to-white luma ramp with intermediate stops Off. |
| `teal_orange` | Teal-to-orange blockbuster palette, compressed dark levels. |
| `sepia_five` | Five-stop brown-to-cream archival sepia. |
| `neon_night` | Violet, magenta, cyan and white stylized night ramp. |
| `cyanotype` | Deep blue-black to pale cyan-white blueprint. |
| `layer_blend` | Uses optional Layer 1 and Layer 2 as stop colors. |
| `red_channel_difference` | Red-channel map with Difference output and a cool-to-gold palette. |

Preset names and values are NinoCut clean-room choices, not vendor factory presets.

## Alpha, color and fuel
- Source alpha is preserved and output RGB is premultiplied. Optional layers are unpremultiplied when sampled; their alpha only affects their own straight color and does not alter source alpha.
- No image taps unless layer1/layer2 are sampled: at most 8 single-pixel input taps per pixel (two layers x RGBA) and constant arithmetic. One single pass, no buffers, no loops. Fuel cost is negligible and independent of image size.
- Not implemented: Mocha/Pixel Chooser masks, host layer menus (NinoCut uses explicit optional inputs), Compare Mode split-screen UI, or arbitrary host source-layer selection beyond the two declared optional inputs.
