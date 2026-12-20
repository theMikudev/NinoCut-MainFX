---
name: mainfx-bcc-drop-shadow
description: mainfx-bcc-drop-shadow usage notes for the NinoCut MainFX suite.
---

# BCC Drop Shadow

Use `com.themikudev.mainfx.bcc_drop_shadow` to add an animatable drop shadow behind titles, graphics or clips with alpha.

- Controls (Effect Controls group): `source_opacity` (0..1, default 1), `avoid_clipping` (bool, default true), `shadow_distance` (px, default 12), `shadow_intensity` (%, default 50), `shadow_angle` (deg, default 135 = down-right; 0 = right, 90 = down), `shadow_color` (default #000000), `shadow_softness` (px, default 8; 0 = hard shadow), `blur_quality` (Box, Pyramid, Pyramid Smoother, Gaussian default), `gamma` (default 1).
- Presets: `classic_drop`, `soft_title`, `hard_offset`, `blue_halo`, `long_afternoon`, `inset_clipped`, `fade_source`, `no_shadow`.
- The shadow is built from the source alpha shifted by `(cos(angle), sin(angle)) * distance` and softened by a single-shader 5-point nearest cross (center + 4 axial taps at radius softness*0.5 px; Box/Pyramid/Pyramid Smoother/Gaussian weight sets); softness <= 0.5 px uses one tap.
- With `avoid_clipping` on (default) the shadow renders over transparent pixels inside the frame; with it off the shadow is confined to the source alpha footprint (same-size output cannot grow layer bounds).
- `source_opacity` fades the source without fading the shadow; `gamma` shapes the shadow matte alpha (`pow(matte, gamma)`).
- Fuel: single shader, nearest taps only: 5 alpha fetches per pixel (1 when softness <= 0.5 px, +1 when avoid_clipping is off). Verified OK at 64x64 and 512x288; fails the 2B fuel cap at 1920x1080 (~3,000-4,100 fuel/px). See README for details.
- Output: premultiplied RGBA8 at source dimensions; source composited over the shadow. Clean-room approximation, not pixel-identical to Continuum.
