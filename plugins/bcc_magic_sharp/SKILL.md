---
name: mainfx-bcc-magic-sharp
description: BCC+ Magic Sharp (bcc_magic_sharp) usage notes for the NinoCut MainFX suite.
---

# BCC+ Magic Sharp

Use `com.themikudev.mainfx.bcc_magic_sharp` — Enhances detail with up to four multi-scale unsharp stages (Fine, Small, Medium, Coarse). Sharpen Amount and Radius scale the master response, Sharpen Threshold suppresses halos on high-contrast edges, Edge Sensitivity cores minor/noisy details, Channel and Range Tuning weight Luma/Chroma/RGB and shadows/midtones/highlights, and Mix with Original blends back to the source. Alpha is preserved.

## Quick use

- Presets: `subtle_detail`, `crisp_texture`, `portrait_soft`, `dehalo_clean`, `wide_detail`, `chroma_clean`, `heavy_magic`, `range_preview_shadows`.
- Params: `sharpen_amount`, `sharpen_threshold`, `sharpen_radius`, `edge_sensitivity`, `fine_pass`, `fine_sharpen`, `small_pass`, `small_sharpen`, `medium_pass`, `medium_sharpen`, `coarse_pass`, `coarse_sharpen`, `luma`, `chroma`, `red`, `green`, `blue`, `high_mid_shad_sharpen_on`, `range_preview`, `highlight_threshold`, `midtone_high_threshold`, `midtone_low_threshold`, `shadow_threshold`, `highlight`, `midtone`, `shadow`, `mix_with_original`, `gpu_rendering`.
- Output: `rgba8`, dimensions `same`, premultiplied RGBA; source alpha is preserved (RGB re-premultiplied, clamped to [0, a]).

## Notes

- Effect controls: `sharpen_amount` (0..400 %, default 100), `sharpen_threshold` (0..100 %, halo guard; higher also sharpens sharper edges), `sharpen_radius` (10..400 %, master multiplier for the four stage radii), `edge_sensitivity` (0..100 %, soft coring against minor/noise details).
- Detail Tuning: `fine_pass`/`fine_sharpen` (0.65 px base), `small_pass`/`small_sharpen` (1.4 px), `medium_pass`/`medium_sharpen` (3.0 px), `coarse_pass`/`coarse_sharpen` (6.2 px, off by default). Disabled passes skip their blur taps.
- Channel Tuning: `luma`, `chroma`, `red`, `green`, `blue` (0..200 %, default 100 = identity). Range Tuning: `high_mid_shad_sharpen_on` enables `highlight`/`midtone`/`shadow` amounts (with `highlight_threshold`, `midtone_high_threshold`, `midtone_low_threshold`, `shadow_threshold`); `range_preview` = Off/Highlights/Midtones/Shadows (ruby mask diagnostic); `mix_with_original` blends back to source.
- Early-outs: transparent pixels, all passes disabled, Sharpen Amount = 0, or Mix with Original = 100 return the source unchanged.
- Presets: subtle_detail, crisp_texture, portrait_soft, dehalo_clean, wide_detail, chroma_clean, heavy_magic, range_preview_shadows.
- Clean-room approximation: 5-tap cross blurs at 4 scales, threshold knee and coring are clean-room formulas; `gpu_rendering` is compatibility-only.
