---
name: mainfx-sapphire-zebrafy
description: mainfx-sapphire-zebrafy usage notes for the NinoCut MainFX suite.
---

# Zebrafy

Use `com.themikudev.mainfx.sapphire_zebrafy` (Zebrafy, clean-room remake of Sapphire 2027 Other Stylize) to turn source luminance into black-and-white solarized zebra bands.

- Core: `s = 0.5 + 0.5*sin(2*pi*(frequency*L + phase_start + phase_speed*time))`, where `L` is Rec.709 luma of the (optionally Source Blur-softened) source.
- `frequency` (0.01..64, default 4): sinusoid cycles per unit luminance; higher = finer bands.
- `phase_start` (cycles, default 0) shifts bands; `phase_speed` (cycles/second, default 0) animates them flowing over time.
- `source_blur` (px, default 0.088): 4-tap bilinear box softening of the source before luminance is read; raise (1..3) for calmer band edges.
- `brightness` (default 1), `color` (default #ffffff, channel multiplier), `offset` (-8..2, default 0, flat gray add) trim the result: `s * factor * brightness * color + offset`.
- `scale_by_source` (0..1, default 0) blends in scaling by source brightness using `factor = clamp(L * scale_by_src_amp, 0, 1)`; `scale_by_src_amp` (default 1) >1 lets mid-grays keep full brightness.
- `mix_with_source` (0..1, default 0): 0 = full effect, 1 = original source.
- `opacity`: Normal (default, straight processing, alpha copied), All Opaque (ignores alpha, output alpha 1), As Premult (processes stored premultiplied RGB).
- Optional mask: declare input `mask` via `--effect-input mask=mask.png`, set `use_mask` true (default false), choose `mask_use` Luma or Alpha, `blur_mask` (default 0.05), `invert_mask`. White mask = effect result, black = source.

Presets: `classic_zebra`, `fine_solarize`, `bold_bands`, `cyan_zebra`, `magenta_flow`, `amber_solarize`, `soft_overlay`, `masked_zebra` (needs a mask input for visible effect). Mocha controls are not implemented; source_blur/blur_mask cap 100 px, amplitude cap 16. Output RGBA8 premultiplied, same dimensions.
