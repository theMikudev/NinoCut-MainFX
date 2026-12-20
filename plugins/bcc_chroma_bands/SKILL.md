---
name: mainfx-bcc-chroma-bands
description: mainfx-bcc-chroma-bands usage notes for the NinoCut MainFX suite.
---

# BCC Chroma Bands

Use `com.themikudev.mainfx.bcc_chroma_bands` for clean-room BCC Chroma Bands: rainbow prism diffraction patterns radiating from a chosen light source, for lens flares, light leaks, title sparkle and dreamy optics.

## Controls and defaults

- `view`: Output (composite) or Element (premultiplied rainbow only, transparent alpha).
- `center` [0.5, 0.5]: clean-room normalized light-source position. Animate it to move the flare.
- Pattern: `scale` 10..500% (default 100), `aspect` 0.25..4.0 (default 1), `angle` -180..180 deg, `cycles` 1..16 (default 4, concentric rainbow bands), `density` 1..48 (default 12, angular rays), `offset` 0..150% (default 10, inner radius hold-out).
- Edges and reach: `softness` 0..100% (default 40; broadens band edges and rays), `taper` 0..100% (default 55; higher = narrow razor rays), `spread` 0..100% (default 55; radial reach and twist).
- Color and finish: `chroma` 0..100% (0 = white bands, 100 = full spectrum), `color` (#ffffff, alpha scales opacity), `brightness` 0..500% (default 140), `noise` 0..100% (default 12, deterministic grain), `blend_mode` Add / Screen (default) / Lighten / Overlay / Soft Light / Normal, `mix_with_original` 0..100% (0 = full effect, 100 = original).
- `gpu_rendering` is a parity-only selector.

## Presets

`prism_bloom`, `solar_flare`, `tight_grating`, `pastel_optic`, `element_only`, `magenta_neon`, `soft_optic`.

## Tips

- Set `view=Element` to get the rainbow layer alone, then animate `cycles` or `spread` for blooming flares.
- `taper` controls ray sharpness while `softness` controls overall diffusion; combine high taper with high density for star-like gratings.
- To limit the rainbow to midtones/matte areas, render Element view and composite it in NinoCut, or combine with an alpha matte outside the plugin.
- Fuel: zero image taps; single `noise2` lookup only when Noise > 0; early skip inside Offset. Shape, spectrum, blend and noise laws are clean-room approximations, not pixel-identical to Continuum.
