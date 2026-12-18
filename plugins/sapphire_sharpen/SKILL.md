---
name: mainfx-sapphire-sharpen
description: mainfx-sapphire-sharpen usage notes for the NinoCut MainFX suite.
---

# Sharpen

Use `com.themikudev.mainfx.sapphire_sharpen` (Sharpen, clean-room remake of Boris FX Sapphire 2027 S_Sharpen) to amplify edges and fine detail in footage.

- `quality`: `Best` (default) multi-band luminance sharpening with a 5-tap diagonal-cross Gaussian pyramid and chroma detail; `Fast` classic 3x3 cross Laplacian.
- `sharpen_amp` (default 1): amount of sharpening. Negative values invert detail (soften).
- `edge_threshold` (default 0.15): luma-detail magnitude above which sharpening rolls off to zero (soft knee at ±15%). Raise (0.3-1.0) to sharpen stronger edges, lower to protect them; 0 disables sharpening.
- `small_detail_size` (default 0.01) and `sharpen_width` (default 0.112) set kernel sizes as fractions of frame width; effective base S = small_detail_size * (sharpen_width / 0.112) * width px. Bands are tiny 0.5S, small S, medium 2S, large 4S.
- `scale_tiny_details` (3), `scale_small_details` (1.5), `scale_medium_details` (1), `scale_large_details` (2): band weights (weighted sum divided by 7.5, the default sum, giving unity full-band gain at defaults).
- `sharpen_luma` (1) and `sharpen_chroma` (1): relative luma/chroma sharpening; use chroma 0 for luma-only sharpening to avoid color fringes.
- `sharpen_red` / `sharpen_green` / `sharpen_blue` (1): per-channel multipliers on the sharpening delta.
- `opacity`: `Normal` (straight processing, alpha preserved), `All Opaque` (alpha 1), `As Premult` (process premultiplied RGB directly).
- Matte: pass `--effect-input matte=<path>` and set `use_matte` true (white = result, black = source); `mask_use` Luma/Alpha, `blur_mask` (0.05 width fraction), `invert_mask`. Without a supplied matte keep `use_matte` off.

Presets: `subtle_definition`, `detail_boost`, `portrait_soft`, `luma_only`, `wide_edge`, `channel_sculpt`, `classic_fast`, `matte_region` (supply matte), `heavy_crunch`. Output is RGBA8, same dimensions; fuel use is about 24 bilinear taps/pixel in Best and 4 in Fast.
