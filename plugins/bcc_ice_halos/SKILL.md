---
name: mainfx-bcc-ice-halos
description: mainfx-bcc-ice-halos usage notes for the NinoCut MainFX suite.
---

# BCC Ice Halos

Use `com.themikudev.mainfx.bcc_ice_halos` for clean-room BCC Ice Halos: atmospheric ice-crystal rings and arcs around the sun or moon, for winter skies, dream sequences and stylized outdoor footage.

## Placement and pattern

- `position` [0.5, 0.56] places the sun/moon in normalized image coordinates. `scale_x` / `scale_y` 10..400% (default 70) scale the pattern, with `gang_scale` (default on: vertical uses Scale X).
- `sun_altitude` 0..90 degrees (default 25) blends the halo components: low altitude emphasizes sun dogs, light pillar and parhelic circle; mid altitude emphasizes the chromatic 22/46 degree rings and upper tangent arc; high altitude emphasizes the circumzenithal arc. Use 0-10 for dogs, 35-50 for rings+arcs, 70-90 for the zenith smile.
- `halo_blur` 0..100 px (default 12) softens rings/arcs analytically; `brightness` 0..500% (default 110); `blend_mode` Add or Screen (default); `displacement` 0..100% bends the halo along source luminance gradients (0 skips the taps).

## Matte and views

- `view`: Output (composite), Matte (extracted matte), Halo (isolated premultiplied halo layer).
- `halo_blend`: Halo Only adds everywhere; Matte limits the halo to the extracted matte.
- Matte Group: `extract_on` = Luminance, Hue, Saturation, Average, Red, Green, Blue, Cyan, Magenta, Yellow; `matte_position` 0..100% (band centre, or target hue for Hue), `matte_range` 0..100% (band width), `matte_blur` 0..100 px (separable single-channel 3-tap Gaussian with nearest taps, sigma = value/2).
- `halo_under_source` 0..100% (100 puts the halo behind the source, visible through transparent/low-alpha areas), `mix_with_original` 0..100% (0 = full effect, 100 = original). `gpu_rendering` is parity-only.

## Presets

`arctic_sun`, `low_sun_dogs`, `zenith_smile`, `moon_ring`, `cyan_ice_crown`, `halo_only`, `frozen_mist`, `matte_luminance`.

## Tips

- To fit the 46 degree ring and circumzenithal arc in frame, lower `scale_x`/scale to 40-55% or move `position` upward; use `zenith_smile` as a starting point.
- Use `halo_blend=Matte` with `extract_on=Luminance`, `matte_position=70`, `matte_range=60` to make the halo bloom only over bright highlights; pick Cyan/Magenta/Yellow with `extract_on` for selective color mattes.
- Fuel: 3 rgba32f matte passes (3-tap nearest blur, zero-offset copy when sigma <= 0.25 px); shader uses the 4 centre source channels + 1 nearest matte sample, plus 12 luma-channel reads only when Displacement > 0.01. No loops or extra inputs. Geometry, pattern weights, matte laws and composite equations are clean-room approximations, not pixel-identical to Continuum.
