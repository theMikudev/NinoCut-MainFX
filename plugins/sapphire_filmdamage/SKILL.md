---
name: mainfx-sapphire-filmdamage
description: mainfx-sapphire-filmdamage usage notes for the NinoCut MainFX suite.
---

# FilmDamage

Use `com.themikudev.mainfx.sapphire_filmdamage` (catalog `fx-sapphire-filmdamage`) to simulate damaged film (Sapphire 2027 FilmDamage clean-room remake).

- Defaults: Grain Amp 0.1 (Red 0.9, Green 1, Blue 1.6, Darks 0.2, Brights 0, Blur 0, Mono off, Hold Frame); Saturation 1, Scale Lights 1, Offset Darks 0, Tint Lights [1,1,1], Tint Darks [0,0,0]; Stains density 0.2 (print 1, negative 0, size 1, opacity 0.5, Color1 black, Color2 [0.25,0.125,0]); Dust density 30 (print 1, negative 0, size 1, opacity 0.8); Hairs 2 (persistence 3, wiggle 0.1/1, opacity 1, size 1, color black); Scratches 5 (black 1, white 0.1, lengths 10/2, width 0.15, taper 0.1, opacity 1, roughness 1/150, gaps 0.28/120, area 0/1, weave 1/0.1); Shake amplitude 0 (freq 1, jumpiness 1, random 0.1, always 0.5, border 0.1, offset 0, motion blur 0.1); Vignette darkness 0.1 (radius 1, softness 0.5, rel height 0.75); Flicker 0.2 (rand 1/10, wave 0/5); Defocus 0 (rand 1/10, wave 0/5); Seed 0.123, Opacity Normal, Flip Stamps Vertically off, use_mask off, Mask Use Luma, Blur Mask 0.05, Invert Mask off.
- Pipeline: 5-tap bilinear cross source sample with vertical shake shift + defocus sigma -> opacity interpretation -> Saturation/Tint Lights/Scale Lights/Tint Darks/Offset Darks -> Flicker -> Dust -> Stains -> Hairs -> Scratches -> Vignette -> interframe bars (with shake only) -> Grain -> mask blend -> premultiply.
- Dust/Stains: 3x3 bounded cell search (densities become per-cell probabilities); print/negative sub-layers; size/opacity/brightness/colour variation. Hairs: up to 4 persistent slots (bucket = floor(frame/Hair Persistence)), curved wiggling strokes. Scratches: 6 lanes (3 black, 3 white) with lengths, width variation, taper, roughness, gaps, area strip and weave.
- Grain: per-channel hash value noise, cell `max(0.5, Grain Size * (1 + Grain Blur * relative * 40))` px, tonal weight `Darks*(1-c) + (1-|2c-1|) + Brights*c`, delta * 0.1. Grain Hold Field/Frame/3:2 Pulldown at 0..4.
- Mask: add `--effect-input mask=<png>` and `use_mask: true`; white = damaged result, black = source. Luma/Alpha, Gaussian Blur Mask (5-tap separable approximation), Invert Mask.
- Presets: `documented_defaults`, `clean_print`, `heavy_damage`, `silent_era`, `projector_mishap`, `damaged_negative`, `masked_damage` (needs mask), `flipped_stamps`, `field_grain_pulldown`.
- Output: premultiplied RGBA8, same dimensions. Cost: 3 matte passes + 5 bilinear source taps/px + bounded stamp loops (3x3 dust/stains, 4 hair slots, 6 scratch lanes, 12 hash2 grain); loops do not scale with density. Not render-verified in the clean-room authoring pass; clean-room reductions: Hair slots cap 4, Scratches lanes 6, no Midtone Pos, grain blur via cell size, interframe bars only while shaking, Opacity All Opaque outputs alpha 1.
