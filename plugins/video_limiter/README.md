# Video Limiter

NinoCut MainFX effect `com.themikudev.mainfx.video_limiter` (After Effects 27.0.1 -> Color Correction -> Video Limiter, catalog `fx-native-video-limiter`).

## After Effects reference

- **Function:** Video Limiter clips video signals to legal ranges in the project working space, limiting the chrominance and luminance values of video signals so they meet broadcast specifications.
- Ranges are measured in **IRE units**, where **100 IRE corresponds to a channel value of 1.0** in a 32-bpc project (or 255 in an 8-bpc project).
- It can be applied to individual layers or adjustment layers and replaces the older 8-bpc-only Broadcast Colors effect.
- The consulted Adobe documentation does not enumerate individual parameters, ranges or defaults, and does not describe the internal limiting math or alpha handling.

## NinoCut formula

All math is on straight (unpremultiplied) RGB `s` in 0..1; alpha is preserved and RGB is re-premultiplied.

### 1. Rec.709 Y'CbCr conversion

```text
Y  =  0.2126*R + 0.7152*G + 0.0722*B
Cb = (B - Y) / 1.8556
Cr = (R - Y) / 1.5748
```

Because 100 IRE = 1.0 channel value, every signal value is converted to IRE by multiplying by 100 (parameter values are divided by 100). In full-range RGB, `Cb` and `Cr` each lie in -0.5..0.5 (-50..+50 IRE).

### 2. Chrominance limiting

If `limit_chrominance` is on (default):

```text
Cb' = clamp(Cb, chroma_min/100, chroma_max/100)
Cr' = clamp(Cr, chroma_min/100, chroma_max/100)
```

Defaults `chroma_min = -100 IRE`, `chroma_max = 100 IRE` pass all in-range RGB unchanged. Reconstruct RGB with the inverse Rec.709 matrix:

```text
R1 = Y + 1.5748*Cr'
B1 = Y + 1.8556*Cb'
G1 = Y - 0.468124*Cr' - 0.187324*Cb'
```

### 3. Luminance limiting

Recompute `Y1 = 0.2126*R1 + 0.7152*G1 + 0.0722*B1`. If `limit_luminance` is on (default):

```text
Y2 = clamp(Y1, luminance_min/100, luminance_max/100)
```

Apply the difference equally to R, G and B (`+ (Y2 - Y1)`). An equal RGB offset changes luminance by exactly that amount and leaves Cb/Cr unchanged, so luminance is clipped without shifting hue.

### 4. Output

Channels are clamped to the RGB cube 0..1 and re-premultiplied by alpha. Defaults (luma 0..100 IRE, chroma -100..100 IRE, both limits on) are identity for 8-bit RGB images. Even with out-of-range luma/chroma limits, the RGBA8 output clamps to 0..1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| luminance_min | float | 0 | 0..100 (IRE) | Minimum legal luminance. |
| luminance_max | float | 100 | 0..100 (IRE) | Maximum legal luminance. |
| limit_luminance | bool | true | bool | Enables luminance limiting. |
| chroma_min | float | -100 | -200..0 (IRE) | Minimum legal Cb and Cr value. |
| chroma_max | float | 100 | 0..200 (IRE) | Maximum legal Cb and Cr value. |
| limit_chrominance | bool | true | bool | Enables chrominance limiting. |

If `luminance_max < luminance_min` or `chroma_max < chroma_min`, the two bounds are sorted internally.

## Presets

| Preset | Description | Values |
| --- | --- | --- |
| broadcast_legal_8bit | 8-bit video-range limits (16..235 code luma, +/-112 code chroma) | luma 6.3..92.2 IRE, chroma -44..44 IRE |
| studio_setup_7_5 | 7.5 IRE black setup, 100 IRE white, +/-50 IRE chroma | luma 7.5..100 IRE, chroma -50..50 IRE |
| chroma_only | Limits chroma only | chroma -30..30 IRE, limit_luminance false |
| luma_only | Limits luma only | luma 10..90 IRE, limit_chrominance false |
| soft_web | Gentle chroma limit with full luma | luma 0..100 IRE, chroma -60..60 IRE |

## Defaults and differences from After Effects

- Adobe does not document the controls of Video Limiter. NinoCut exposes them as Rec.709 `luminance_min/max` and `chroma_min/max` in IRE (100 IRE = 1.0) plus `limit_luminance` / `limit_chrominance` toggles. The chroma range is applied per signed Cb/Cr component, not as a chroma magnitude.
- NinoCut uses the full-range Rec.709 RGB<->Y'CbCr matrix and treats IRE as `value * 100` on all three signals, consistent with the documented 100 IRE = 1.0 channel value convention.
- Order of operations is fixed: chrominance limit -> inverse matrix -> luminance limit via equal RGB offset -> RGB cube clamp. This order lets luma limiting preserve the already-limited chrominance.
- Luminance values are computed from straight RGB in the 0..1 working space; After Effects works in the project working space. 8-bit code values are not directly processed.
- Alpha handling is undocumented in After Effects; NinoCut preserves alpha and operates on straight RGB.

## Build and test

```powershell
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\video_limiter' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\video_limiter' --json
```

Built for NinoCut plugin SDK 1.5.1 (manifest `ninocut.plugin/v3`, DSL v3, ABI `ninocut.effect/v2`).

## License

MIT.
