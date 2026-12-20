# ChannelSwitcher

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_channelswitcher` (catalog `fx-sapphire-channelswitcher`). Clean-room remake of the publicly documented Boris FX Sapphire 2027 **ChannelSwitcher** effect (Adjust category, plug-in identifier S_ChannelSwitcher). No vendor code was copied; formulas that Boris FX does not publish are documented clean-room choices.

## Documented Sapphire behavior

- Reorders the RGBA channels of the source clip: any source channel can be mapped to any output channel, and each output channel has its own scaling and offset.
- **Red <- / Green <- / Blue <- / Alpha <-**: pick Red, Green, Blue, Alpha, Luma, constant 1 or constant 0. (Alpha "If the input has no alpha, uses 1"; NinoCut always has an alpha channel and uses it.)
- **Scale Lights Red/Green/Blue/Alpha** (default 1, range any): scales the brightness of that output channel.
- **Offset Darks Red/Green/Blue/Alpha** (default 0, range any): adds a gray value to darker regions of that channel; negative increases contrast.
- **Output Premult** (default off): if enabled the output RGB is scaled by output alpha; zero alpha forces RGB zero.
- **Mix With Source** (default 0, 0..1): 0 = result, 1 = original source.
- **Mask Use / Blur Mask (0.05) / Invert Mask**: standard Sapphire optional mask (white = result, black = source).

## NinoCut clean-room math

Input is premultiplied RGBA8. Source channels for the picker are: straight RGB `R/G/B` (unpremultiplied by source alpha, 0 if alpha <= 0.00001), source alpha `A`, and Rec.709 luma `L = 0.2126*R + 0.7152*G + 0.0722*B` (clamped 0..1). Constants 1 and 0 are exact.

For each output channel `c` (red, green, blue, alpha) independently:

1. `v = pick(channel_from, R, G, B, A, L)` (Red=0, Green=1, Blue=2, Alpha=3, Luma=4, 1=5, 0=6).
2. `v = clamp(v * ScaleLights_c, 0, 1)`.
3. `v = clamp(v + OffsetDarks_c * max(1 - v, 0), 0, 1)` — adds to darker regions, leaves white unchanged (clean-room interpretation of "adds to darker regions"; same formula as the suite's sapphire_blur).

Then:

- **Output Premult**: when on, mapped RGB `*= output_alpha`. NinoCut stores premultiplied RGBA8, so the stored RGB is `mapped_RGB * alpha * (OutputPremult ? alpha : 1)`; with Output Premult on, zero alpha yields zero RGB as documented. Default off gives the normal NinoCut premultiplied result `mapped_RGB * alpha` (the default parameter set is an exact identity for any input alpha).
- **Mix With Source**: `out = mix(result_premult, source_premult, MixWithSource)` on all four premultiplied channels (1 = original source).
- **Optional mask**: extra input `mask` (role matte). `use_mask` (default off) enables it; `mask_prep` turns the input into a monochrome matte (Luma = Rec.709 of straight mask RGB, Alpha = mask alpha); `mask_blur_h`/`mask_blur_v` apply a normalized 5-tap separable Gaussian at offsets `k*sigma` (weights `exp(-0.5*k^2)`, sigma = Blur Mask in pixels, capped 100) when Blur Mask >= 0.0001; Invert Mask applies `M = 1 - M`; final blend `out = mix(source_premult, result, M)` (white = effect, black = source).
- Output is clamped to the premultiplied invariant `0 <= RGB <= A <= 1`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| red_from / green_from / blue_from / alpha_from | enum | Red / Green / Blue / Alpha | Red, Green, Blue, Alpha, Luma, 1, 0 | Source channel for each output channel. |
| scale_lights_red / green / blue / alpha | float | 1 | 0..8 (clean-room cap; docs any) | Per-channel brightness scale. |
| offset_darks_red / green / blue / alpha | float | 0 | -8..2 (clean-room cap; docs any) | Dark-region offset `c + off*(1-c)`. |
| output_premult | bool | false | bool | Extra RGB *= output alpha. |
| mix_with_source | float | 0 | 0..1 | Blend result (0) with original source (1). |
| use_mask | bool | false | bool | NinoCut switch for the optional mask input. |
| mask_use | enum | "Luma" | Luma, Alpha | Matte extraction. |
| blur_mask | float | 0.05 | 0..100 (px sigma) | Gaussian blur of the matte. |
| invert_mask | bool | false | bool | Invert matte after blur. |

## Presets

| Preset | Description |
| --- | --- |
| swap_red_blue | Red and blue swapped (BGR swap). |
| luma_mono | All RGB channels take Rec.709 luma; alpha unchanged. |
| matte_to_red | RGB = [A, 0, 0], alpha = 1: source alpha shown as red matte. |
| warm_cool_shift | Red <- Green, Green <- Red, Blue <- Luma, red 1.15x, blue dark offset -0.15. |
| premult_darken | Output Premult on, red 1.1x, green dark offset +0.08. |
| masked_channel_swap | Red/blue swap with green from luma, gated by mask alpha and 2 px mask blur (supply `--effect-input mask=...`). |
| constant_white | All channels pick constant 1: solid white. |
| alpha_to_blue | RGB = [0, 0, A], alpha = 1. |

`masked_channel_swap` sets `use_mask=true` and requires `--effect-input mask=<image>`.

## Caps, approximations and omitted shared controls

- **Scale Lights** and **Offset Darks** are documented with range "any"; NinoCut caps Scale Lights to 0..8 and Offset Darks to -8..2 for finite sliders. Offset Darks uses the per-channel dark-weighted formula `c + off*(1-c)` (clean-room; Boris FX does not publish the formula).
- **Luma** is Rec.709 luminance of straight (unpremultiplied) source RGB. **Output Premult** follows the documented extra `RGB *= alpha` scaling; because NinoCut output is always premultiplied RGBA8, enabled frames are effectively scaled by alpha twice (documented behavior for the toggle in a premultiplied-storage pipeline).
- **Blur Mask** is capped at 100 px and approximated with a fixed 5-tap separable Gaussian (sigma = Blur Mask pixels).
- **Sapphire shared controls** not implemented: Load/Save Preset, Mocha mask/tracking suite, host OCIO, motion blur, pixel-aspect and GPU controls. `use_mask` is a NinoCut integration control (Sapphire Mask defaults to None; DSL v3 cannot detect a missing optional input).
- Deterministic f32 per pixel; mask passes are rgba32f, final output RGBA8.

## Fuel and performance

- Without `use_mask`: the three mask passes perform no sampling (zeros) and the shader is pure arithmetic with no extra samples beyond the source pixel. Verified: default passes at 64x64, 512x512 and 1024x1024; 1024x1024 exhausts the 1.27B budget (about 1215 fuel/pixel available at that size), so heavy frames should be rendered at moderate resolutions.
- With `use_mask`: mask extraction (4 reads Luma / 1 read Alpha) plus two 5-tap bilinear matte blur passes (1 channel). Verified: all presets pass at 64x64; the masked blur preset exhausts the budget at 256x256 (267M) and above. Keep matte blur presets for small frames.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_channelswitcher' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_channelswitcher' --out 'D:\fx\ninocut-fx-test\wave180\sapphire_channelswitcher\plugin.wasm' --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/sapphire/ae/channelswitcher/
- https://borisfx.com/documentation/sapphire/ae/general-info/
- https://borisfx.com/documentation/sapphire/ae/summary-index/

License MIT. Clean-room NinoCut DSL v3 implementation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
