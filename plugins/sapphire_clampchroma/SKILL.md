---
name: mainfx-sapphire-clampchroma
description: mainfx-sapphire-clampchroma usage notes for the NinoCut MainFX suite.
---

# ClampChroma

Use `com.themikudev.mainfx.sapphire_clampchroma` (clean-room Sapphire 2027 S_ClampChroma remake) to cap chrominance for broadcast-safe color: `clamp_chroma` (default 0.5, 0..1; 0 = monochrome, 1 = no cap), `scale_chroma` (default 1, 0..8), `clamp_luma` (default 1, 0..1), `scale_luma` (default 1, 0..8).

- Math on straight RGB: Y=Rec.709 luma; Ys=Y*scale_luma; T=Ys+(S-Y)*scale_chroma; chroma C=max(T)-min(T); if C>clamp_chroma scale (T-Ys) by clamp_chroma/C; if luma(T)>clamp_luma scale RGB by clamp_luma/luma(T). Defaults except clamp_chroma 0.5; exact identity when scales are 1 and both clamps are 1.
- Optional mask input: pass `--effect-input mask=<image>` AND set `use_mask` to true (default false = Sapphire Mask: None). White mask = effect result, black = source. `mask_use` Luma (default, Rec.709 of straight mask RGB) or Alpha; `invert_mask` flips; `blur_mask` is Gaussian sigma px (default 0.05, 5-tap separable approximation, capped 100).
- Alpha is copied unchanged; output is premultiplied RGBA8, same dimensions. No OCIO/Mocha/motion blur; see README for clean-room approximations.
- Presets: `broadcast_safe`, `soft_desat`, `vivid_limited`, `luma_only`, `dim_bright`, `masked_alpha_limit` (needs mask input), `masked_luma_inverted` (needs mask input).
