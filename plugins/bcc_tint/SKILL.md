---
name: mainfx-bcc-tint
description: mainfx-bcc-tint usage notes for the NinoCut MainFX suite.
---

# BCC+ Tint

Use `com.themikudev.mainfx.bcc_tint` (BCC+ Tint) to colorize the whole image or a grad-limited region. Controls: `view` (Output/Grad), Black and White group (`bw_enable`, `bw_filter` Normal/Red/Green/Blue/Yellow/Orange, `bw_brightness`, `bw_contrast`, `bw_gamma`), Tint group (`tint_color`, `opacity` 0..100, `mode` Normal/Tint/Hue/Lighten/Darken), Grad group (`grad_nd_brightness`, `grad_type`, `grad_size` 100 = full tint, 0 = full ramp, `grad_angle`, corner pins `grad_upper_left`/`grad_upper_right`/`grad_lower_right`/`grad_lower_left`), `mix_with_original` (0 = effect, 100 = original) and metadata-only `gpu_rendering`. Alpha is preserved and RGB stays premultiplied. No extra inputs. Presets: sepia, cool_wash, hue_swap, red_filter_warm, grad_fade_down, sky_lighten, nightfall.
