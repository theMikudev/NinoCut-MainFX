---
name: mainfx-magicbullet-film
description: mainfx-magicbullet-film usage notes for the NinoCut MainFX suite.
---

# Magic Bullet Film

Clean-room photochemical film look (`com.themikudev.mainfx.magicbullet_film`): rgba8, same dimensions, single pass, no extra inputs, alpha preserved.

- Order: `footage` (Flat/Video/LOG) -> `negative_stock` (22 names; Kodak 5222 Double-X Push 3 and Kodak 5231 Plus-X Push 2 are B&W) -> `print_stock` (Kodak 2383/2395, Fujifilm 3510/3521XD) -> `color_temperature`, `tint`, `exposure` (+/-2 stops) -> `contrast`, `saturation` (50..150) -> `skin_tone` (+ magenta / - green) -> `vintage_modern` (+ orange-skin/blue-background modern, - lifted warm vintage) -> `grain` (0..100, default 50, frame-animated) -> `vignette` -> `strength` (0 = exact pass-through).
- Start from presets: `vision3_500t_2383` (default), `eterna_vivid_3510`, `double_x_bw`, `portrait_250d_reala`, `vintage_faded_plusx`, `log_clean_stock`, `modern_blockbuster`, `neutral_bypass`.
- Stock tables are clean-room synthetic profiles (not vendor-measured LUTs); grain is procedural 4-tap value noise with 1.6 px cells scaled by stock grain factor. Use `grain: 0` for clean digital masters.
- Fuel: single closed-form pass; grain adds 12 hash calls per pixel. No neighbor sampling besides noise lattice.
