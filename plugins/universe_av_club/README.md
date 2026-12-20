# AV Club

NinoCut MainFX effect `com.themikudev.mainfx.universe_av_club` - clean-room remake of Maxon / Red Giant **Universe - AV Club** (Universe | Stylize, catalog `fx-rg-universe-av-club`). Output: source-sized premultiplied `rgba8`.

Written only from the public documentation notes in `research/parts/redgiant_u04.md` and the Maxon help page `Stylize_av-club.md`. No Red Giant code, binaries or presets were used. The documentation describes the controls qualitatively without formulas, numeric ranges or defaults; every formula, default, range and threshold below is an explicit clean-room choice.

## Behavior

1. **Capture original.** Premultiplied RGBA8 input is kept as the "original" layer for Blend Original; channels are clamped.
2. **Jitter.** With `jitter > 0`, source sampling coordinates are displaced by a deterministic per-24px-cell, per-frame hash offset (up to +/-22.5 px at 100). Nearest sampling only.
3. **Separation, Source Block, Source Fuzzy.** The source sample is taken at `(x - separation, y)` plus jitter (positive Separation moves the source right relative to edge detection). Source Block snaps the sample point to block centres of size `1 + floor(source_block*0.3)` px. Source Fuzzy then blends the sample with a 4-tap nearest box feather of radius `1 + source_fuzzy*0.12` px (weight up to 50%) in premultiplied space, then converts to straight color.
4. **Unmult.** When enabled, brightness becomes alpha: `m = max(R,G,B)`, RGB divides by `m`, alpha multiplies by `m` (black background becomes transparent).
5. **Edge mask.** Computed from the original source at `(x,y)`: premultiplied RGB sum gradients plus alpha gradients against the 4 axial neighbours at 1 px, clamped and combined (`0.6 * luma + 0.9 * alpha`).
6. **Edge Color + noise.** Edge Color is perturbed by per-pixel, per-frame hash noise: Edge Hue Noise shifts R, G and B independently (up to +/-60%), Edge Luma Noise adds a common luminance offset (up to +/-45%).
7. **Tint.** Tint overlays the source as a per-channel multiply blend plus a small additive term (`18%` of the tint), scaled by Tint Strength and a blink flicker wave `0.25 + 0.75 * blink`.
8. **Quantize Color.** Documented direction: 0 = full reduction, 100 = no reduction. Levels = `round(value/100 * 15)` (minimum 1); each channel snaps to `floor(c*levels + 0.5)/levels`. Values >= 99.5 bypass quantization exactly.
9. **Sharpen.** Luma unsharp mask: difference between the original pixel luma and the 4-neighbour original luma average, scaled by 0.6*Sharpen/100 and added equally to RGB.
10. **Edge mix + halo.** Detected edges are mixed toward Edge Color by `edge * (0.25 + 0.9*freakout)`; an Edge Freakout alpha halo `edge * (0.35 + 1.1*freakout) * (0.45 + 0.55*blink)` is added behind the source (increases coverage around alpha edges).
11. **Post Noise.** Deterministic per-pixel, per-frame RGB hash noise (+/-27.5% at 100).
12. **Blink.** Blink Speed > 0 makes a square wave with phase `time*speed*0.5` and 38% on-time (on/off). With Color Blink off, the wave gates the whole effect's alpha; with Color Blink on, alpha stays intact and the effect color is desaturated toward gray when off.
13. **Shadow.** Optional shadow locked at 45 degrees: the source alpha is sampled at `(x - (offset*0.7071 + wiggle), y - offset*0.7071)`, tinted Shadow Color, wiggle = sporadic horizontal sine along x. The shadow is composited behind the effect.
14. **Blend Original.** Final premultiplied mix of original source and effect stack by `blend_original/100`; 100 leaves only the original, approximating "effect entirely behind the source".

## Parameters

21 parameters across Source/Tint/Edge/Color/Distortion/Shadow/Blink & Blend: `source_fuzzy`, `source_block`, `unmult`, `tint`, `tint_strength`, `edge_freakout`, `edge_color`, `edge_hue_noise`, `edge_luma_noise`, `quantize_color`, `sharpen`, `separation`, `post_noise`, `jitter`, `shadow_enable`, `shadow_wiggle`, `shadow_offset`, `shadow_color`, `blink_speed`, `color_blink`, `blend_original`. See `marketplace.json` for types, defaults, ranges and descriptions.

## Presets

`vhs_commercial`, `bad_chroma_key`, `late_night_infomercial`, `ghost_broadcast`, `color_blink_arcade`, `subtle_fringe`.

## Clean-room approximations and limits

- Documented: the control names and qualitative behavior (Source Fuzzy, Source Block, Tint/Tint Strength, Edge Freakout, Edge Color, Edge Hue/Luma Noise, Quantize Color 0 = full reduction / 100 = no reduction, Sharpen, Separation, Post Noise, Jitter, Shadow Enable/Wiggle/Offset/Color at 45 degrees, Blink Speed, Color Blink, Blend Original, Unmult). No numeric defaults, ranges, formulas or preset names are published; all are clean-room choices here.
- Edge detection is a 1px axial gradient on the *original* source, so Separation moves the source layer while the edge mask stays anchored to the original silhouette.
- Edge Freakout is modeled as stronger Edge Color mixing plus an alpha halo with hue/luma noise, not as a true spatial blur of edges.
- Sharpen is a luma unsharp mask only (no per-channel sharpening).
- Blockiness is nearest pixel-block sampling of the source (block size 1..31 px), not macroblock compression artifacts.
- Shadow samples the source alpha directly rather than the warped effect alpha; alpha-halo-only pixels do not cast shadows.
- Color Blink desaturates the effect color when the blink wave is off rather than removing the overlay entirely.
- All sampling is nearest (filter 0); no bilinear taps. The source is read up to 16 extra nearest times only when fuzzy > 0.

## Performance and fuel

Single pass, no extra inputs/buffers/passes. Base cost is 4 source samples (plus 16 more when Source Fuzzy > 0) and 4 edge-neighbour axial samples (8 reads) per pixel, with constant extra hash math. All optional stages (fuzzy, noise, shadow, quantize, sharpen) early-out when disabled. Fuel use is bounded and well within the NinoCut 1.8.0 per-pixel budget at any supported resolution.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_av_club' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_av_club' --out 'D:\fx\ninocut-fx-test\wave7\universe_av_club\plugin.wasm' --no-package --json
```

License MIT. Original NinoCut DSL v3 implementation.
