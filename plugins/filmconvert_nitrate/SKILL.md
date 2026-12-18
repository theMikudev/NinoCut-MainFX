---
name: mainfx-filmconvert-nitrate
description: mainfx-filmconvert-nitrate usage notes for the NinoCut MainFX suite.
---

# Nitrate

Clean-room NinoCut remake of FilmConvert Nitrate (`com.themikudev.mainfx.filmconvert_nitrate`). Inputs: none (source only). Output: premultiplied rgba8, same dimensions, alpha preserved. Pipeline: `camera_profile` decode (Rec.709, Log (Flat), HLG, PQ) -> `exposure` stops -> `stock` (KD P400 Ptra warm color negative, FJ 8553 ET cooler higher-contrast negative, KD TMx 100 black-and-white) channel balance/gamma -> custom curves `shadow_rolloff` and `highlight_rolloff` -> `saturation` -> Rec.709 encode -> halation (`halation_amount`, `halation_radius` px, `halation_threshold`, `halation_tint`) -> modeled grain (`grain_amount`, `grain_size` px, `grain_softness`, `grain_saturation`, `grain_shadows`, `grain_midtones`, `grain_highlights`, `grain_seed`, frame-animated) -> `blend_with_original` (0..100). `channel_red/green/blue` trim individual channels. Presets: KD P400 Ptra, FJ 8553 ET, KD TMx 100, Log Flat, Lamp Halation, Clean Scan. Vendor formulas/defaults are unpublished; all math here is a documented clean-room approximation. LUT export is not included.
