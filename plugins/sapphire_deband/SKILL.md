---
name: mainfx-sapphire-deband
description: mainfx-sapphire-deband usage notes for the NinoCut MainFX suite.
---

# Deband

Use `com.themikudev.mainfx.sapphire_deband` (Deband) to remove banding from gradients by diffusing pixels across banded areas while keeping real edges.

- Edges: `edge_threshold` (default 2, 8-bit levels 0..255; 4-neighbour max channel difference), `grow_edges` (default 0, approximate px, 9-tap max dilation), `show` = Result | Edges (Edges previews detected edges white-on-black).
- Diffusion: `diffuse_radius` (default 12, approximate px, capped 0..64; 8 neighbour taps at that radius; 0 disables), `diffuse_threshold` (default 1, 0..8; limit = diffuse_threshold * max(edge_threshold,1) / 255). Pixels that are edges (or whose neighbours are edges / differ more than the limit) are not diffused.
- Blur: `pre_blur` (default 0 px, 5-tap cross), `post_blur` (default 0.5 px, 5-tap Gaussian per axis).
- Optional mask: pass `--effect-input mask=<image>` (auto-detected). `mask_use` Luma|Alpha, `invert_mask`, `blur_mask` (default 0.05 px, 5-tap cross). Interpolates source (black) to result (white).
- `opacity`: Normal (default), All Opaque, As Premult.
- Presets: gentle_cleanup, strong_sky_bands, edges_preview, grow_edges_guard, noisy_footage, no_post_blur, premult_fast.
- Limits: 6 passes + shader; fixed 8-neighbour diffusion + 5-tap blurs, sparse at large radii (clean-room approximation, not Sapphire's exact algorithm).
