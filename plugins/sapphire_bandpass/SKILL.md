---
name: mainfx-sapphire-bandpass
description: mainfx-sapphire-bandpass usage notes for the NinoCut MainFX suite.
---

# BandPass

Use `com.themikudev.mainfx.sapphire_bandpass` for an X-ray-like band-pass look: two Gaussian blurs of different widths are subtracted, then scaled by Brightness, adjusted by Saturation and offset by Offset Darks. Clean-room remake from public Sapphire 2027 docs; output rgba8, same size, premultiplied.

Key params: `blur_amount1` 0.112 and `blur_amount2` 0.224 (normalized Gaussian sigma as a fraction of max(W,H), multiplied by `blur_rel` [1,1]; X=0 vertical-only blur, Y=0 horizontal-only blur), `brightness` 3, `saturation` 1 (0 = monochrome), `offset_darks` 0.5 (flat gray base; negative increases contrast), `opacity` Normal / All Opaque / As Premult. Formula: `out = sat((Blur1 - Blur2) * Brightness) + Offset Darks`, clamped, premultiplied.

Presets: default, xray_soft, neon_edges, fine_detail, mono_xray, horizontal_scan, masked_luma, masked_alpha_inverted.

Mask input (optional): `--effect-input mask=<image>` plus `--effect-params '{"enable_mask":true}'` (Use Mask is off by default because absent inputs read 0). White mask = effect result, black = source clip; `mask_use` Luma (Rec.709 on stored RGB) or Alpha; `blur_mask` 0.05 normalized Gaussian sigma; `invert_mask` swaps black/white. If Use Mask is on without a mask, the output equals the source.

Tips: smaller blur amounts isolate fine edges/texture; larger values give soft X-ray halos. Raise brightness/saturation for neon edges, use opacity Normal for straight AE-style input (alpha preserved) or All Opaque for opaque frames. `show_blur_amount1`/`show_blur_amount2` are no-op host widget toggles. Fixed 5-tap separable blurs (7 passes, 80 bilinear taps/pixel plus 10-20 when mask is on); cost does not grow with blur amount.
