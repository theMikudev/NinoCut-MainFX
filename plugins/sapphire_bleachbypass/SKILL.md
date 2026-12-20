---
name: mainfx-sapphire-bleachbypass
description: mainfx-sapphire-bleachbypass usage notes for the NinoCut MainFX suite.
---

# BleachBypass

Use `com.themikudev.mainfx.sapphire_bleachbypass` (clean-room Sapphire 2027 S_BleachBypass remake) for a silver-retention bleach-bypass film look (higher contrast, reduced saturation).

- Core: straight/working RGB W -> luma Y=Rec.709; overlay bleach `B_c = W_c<0.5 ? 2*W_c*Y : 1-2*(1-W_c)*(1-Y)`; `base = mix(W, B, amount)` (`amount` default 1, 0..4).
- Post order: `soft_focus` (default 0, 0..8; 5-tap Gaussian sigma=min(sf*0.05*min(w,h),32) px, blended by clamp(sf,0,1)) -> `saturation` (default 1, 0..10) -> `sharpen` (default 0, -4..4; 4-neighbour unsharp of base) -> `scale_lights` (default 1, 0..8) -> `offset_darks` (default 0, -8..2; c+off*(1-c)) -> `scale_colors` (color [1,1,1]).
- Grain (off when `grain_amp`=0, default 0): `grain_amp` 0..4, per-channel `grain_amp_red/green/blue` (0.9/1/1.6), `grain_amp_darks` (0.2) / `grain_amp_brights` (0) tonal weights per channel, `grain_blur` (0, smooth value-noise feature size) x `grain_blur_red/green/blue` (1/0.9/1.2), `grain_mono`, `grain_seed` (0..1e6). Grain is deterministic and varies per frame index.
- `opacity`: Normal (default, straight RGB premultiplied by source alpha), All Opaque (ignore alpha, output alpha 1), As Premult (process stored premult RGB, output clamped to alpha).
- Optional mask input: pass `--effect-input mask=<image>` AND set `use_mask` true (default false = Mask None). White = result, black = source; `mask_use` Luma (default) / Alpha, `invert_mask`, `blur_mask` Gaussian sigma px (default 0.05, 5-tap, cap 100).
- Presets: `classic_silver`, `clean_bypass`, `heavy_silver`, `soft_dream`, `gritty_war_film`, `grainy_mono`, `allop_bright`, `masked_alpha_silver` (needs mask input).
- Fuel: default Soft Focus 0 + Grain Amp 0 is cheap; Soft Focus blur passes and grain add cost. Same dimensions, rgba8 premultiplied output. See README for clean-room approximations.
