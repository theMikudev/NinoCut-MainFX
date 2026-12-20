---
name: mainfx-magicbullet-renoiser
description: mainfx-magicbullet-renoiser usage notes for the NinoCut MainFX suite.
---

# Magic Bullet Renoiser

Clean-room cinematic sharpen + grain synthesis (`com.themikudev.mainfx.magicbullet_renoiser`): rgba8, same dimensions, single pass, no extra inputs, alpha preserved.

- Pipeline order: `sharpen` (0..100, 1.8x 4-neighbor unsharp at 1 px) with `sharpen_edges_only` (on = gate by luma gradient smoothstep(0.02,0.09)) -> `grain_amount` (0..100) -> grain synthesis.
- Grain presets: `grain_preset` `16mm Fine`, `35mm Classic`, `8mm Coarse`, `Clean Digital`, `Vintage Heavy` override Size/Texture/Log Grain/Monochrome/channel/tonal params; `Custom` uses the individual parameters directly. Manifest presets: `16mm_fine`, `35mm_classic`, `8mm_coarse`, `clean_digital`, `vintage_heavy`, `custom_mono_35mm`, `sharpened_grain`, `neutral_bypass`.
- Manual controls: `size` 0.5..8 px, `texture` 0..100 (local-detail amplitude/bias), `log_grain`, `monochrome_grain`, `red/green/blue_amount` 0..200%, `red/green/blue_size` 0.25..4x, `highlight/midtone/shadow` 0..200%.
- Grain animates per frame (`frame` seed). Early-out when `sharpen: 0` and (`grain_amount: 0` or all channel amounts 0).
- Caps: procedural 4-tap value noise (max 12 hashes/pixel in color mode), no vendor grain plates, no temporal filtering or motion-aware texture. Fuel: single pass, closed-form, well within 1024 fuel/pixel.
