# BCC Artists Poster

NinoCut MainFX effect `com.themikudev.mainfx.bcc_artists_poster` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Artists Poster** (BCC Art Looks), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented purpose of BCC Artists Poster is to reduce the image to eight "pure" colors — red, green, blue, cyan, magenta, yellow, black and white — by processing each color separately, outputting at defaults the NTSC-safe color nearest to each pure color. Controls cover per-channel thresholds, Color Soften, Pre/Post Blur, Blur Transparency, Black mode/color/mix and Mix with Original.

### Clean-room model

1. **Input**: premultiplied RGBA is un-premultiplied to straight RGB; output is premultiplied by the output alpha.
2. **Pre Blur** (default 0 = early-out): compact 2-tap horizontal average of straight RGB with the right neighbour `(x+1, y)`, blended by `pre_blur/100`.
3. **Threshold bits**: `br = R >= red_threshold`, `bg = G >= green_threshold`, `bb = B >= blue_threshold` (thresholds 0..1). The 8 combinations are exactly the 8 corners black/red/green/blue/cyan/magenta/yellow/white. Reducing Red Threshold turns black→red, blue→magenta, etc., matching the documented threshold behavior. With **Color Soften** `s > 0` each bit becomes `smoothstep(t - w, t + w, c)` with `w = color_soften/100 * 0.5`, blending smoothly between palette colors.
4. **Palette**: with **NTSC-Safe Colors** on, the bits are mapped linearly as `gray = 0.0627 + 0.8589*Y` and `out = gray + 0.80*(bit - Y)` per channel with Rec.601 luma `Y = 0.299r + 0.587g + 0.114b` — i.e. luma compressed into studio swing 16..235 and chroma scaled to 80%. The 8 corners become black (0.063), white (0.922), red (0.880, 0.080, 0.080), green (0.097, 0.897, 0.097), blue (0.069, 0.069, 0.869), cyan (0.104, 0.904, 0.904), magenta (0.887, 0.087, 0.887), yellow (0.915, 0.915, 0.115). With NTSC-Safe off the bits are output directly as pure RGB corners.
5. **Black handling**: black weight `bw = (1-br)*(1-bg)*(1-bb)` (1 for hard black pixels, smooth when Color Soften is active) and `colw = bw * (1 - black_mix/100)`:
   - **Color**: black pixels move toward Black Color;
   - **Transparent**: black pixels move toward RGB 0 with alpha `a*(1-colw)`;
   - **Mix Layer**: when the optional `mix_layer` input is supplied, its nearest pixel (un-premultiplied) replaces Color; otherwise Black Color is used.
   - **Black Mix** 100 restores the original pixel (colw = 0), 0 applies the selected Black mode fully.
6. **Post Blur** (default 0 = early-out): uses **Post Blur** to average the output RGB with the right neighbour's hard-threshold palette color (the clean-room 2-tap approximation; neighbour Black mode and soften are not re-applied).
7. **Blur Transparency** (default 0 = early-out): 2-tap horizontal blur of the output alpha.
8. **Mix with Original**: `out = mix(result, source, mix_with_original/100)` (RGB and alpha), then premultiplied by output alpha.

Undocumented internals (NTSC-safe constants, soften curve, blur kernel, neighbor post-blur rule) are clean-room approximations. Shared Continuum controls (GPU Rendering, Mocha/PixelChooser, Compare Mode, Beat Reactor) are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| black_mode | enum | "Color" | Color, Transparent, Mix Layer | Output for black pixels. |
| black_color | color | "#000000" | - | Replacement color for black pixels. |
| black_mix | float | 0 | 0..100 % | 100 = keep original black pixels, 0 = new black pixels. |
| ntsc_safe | bool | true | - | Map palette into NTSC-safe studio-swing colors. |
| red_threshold / green_threshold / blue_threshold | float | 0.5 | 0..1 | Per-channel threshold for the RGB poster bits. |
| color_soften | float | 0 | 0..100 % | Smoothstep half-width 0..0.5 around each threshold. |
| pre_blur | float | 0 | 0..100 % | 2-tap horizontal blur before posterization. |
| post_blur | float | 0 | 0..100 % | 2-tap horizontal blur with the right neighbour's palette color. |
| blur_transparency | float | 0 | 0..100 % | 2-tap horizontal blur of output alpha. |
| mix_with_original | float | 0 | 0..100 % | 0 = posterized result, 100 = source. |

### Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| mix_layer | background | no | Optional layer sampled nearest at (x, y) for black pixels in Mix Layer mode. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| classic_ntsc | Default eight-color NTSC-safe poster. | thresholds 0.5, ntsc_safe true |
| pure_rgb | Pure RGB corners. | ntsc_safe false |
| transparent_black | Black pixels transparent. | black_mode Transparent |
| soft_pastel | Soft transitions, offset thresholds. | color_soften 60, thresholds 0.45/0.5/0.55 |
| warm_black | Warm dark brown replacement. | black_color #3a2418, black_mix 25 |
| soft_blur_poster | Pre/post-blurred poster. | pre_blur 35, post_blur 25, color_soften 20 |
| deep_contrast | Hard graphic offsets in pure RGB. | thresholds 0.38/0.5/0.6, ntsc_safe false |

## Fuel budget and verified limits

The SDK 1.8.0 per-call fuel budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. The default configuration is closed-form per-pixel math with **zero texture taps**, zero loops, no passes and no extra inputs, so fuel use is small and independent of resolution. Pre Blur, Post Blur, Blur Transparency and Mix Layer are early-outed when inactive; each active blur adds one nearest RGB neighbour fetch (4 scalar fetches) and Mix Layer adds 4 scalar fetches only on black pixels. Build validation with SDK 1.8.0 `Build.exe --check` / build passes; render validation is performed by the suite harness.
