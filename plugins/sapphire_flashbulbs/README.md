# Flashbulbs

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_flashbulbs` (vendor Boris FX Sapphire 2027, category Other Lighting, plug-in identifier `S_Flashbulbs`). Clean-room remake implemented only from public documentation and paraphrased research notes (`research/parts/third_sapphire.md`, Boris FX Sapphire AE documentation for Flashbulbs). No Boris FX source code, binaries, presets or assets were copied or used.

## Behavior

Simulates many flashbulbs firing at once. Numerous small flashes suggest a stadium scene, while a few large flashes suit a celebrity red-carpet clip. Documented controls: Flash Style, Brightness, Vary Brightness, Flashes, Flash Randomness, Flash Size, Flash Size Rel, Flash Gamma, Hold Frames, Flash Decay Rate, Bg Brightness, Combine (Screen, Add, Flashes Only), Seed, Affect Alpha, Opacity, Invert Matte, Matte Use, Flip Vertically and Show Flash Size. The current layer is the Background clip; the optional Matte restricts where flashes appear.

## Clean-room math and approximations

The documentation lists controls, defaults and modes but not the flash geometry, style menu contents or random generator. The following math is exact for this plugin and chosen clean-room:

1. **Flash count per frame**: for each frame `ff` (current frame minus age), `n = min(round(Flashes * mix(1, hash1(ff*1.37 + seed*9.13 + 0.5), Flash Randomness)), 8)`. Randomness 0 always fires `Flashes`; 1 varies uniformly from 0 to `Flashes`. Flashes > 0 and per-frame counts are capped at 8 for fuel safety (manifest max 8).
2. **Flash placement and size**: for flash index `j`, three `hash3` draws provide X position (`h1*width`), Y position (`h2*height`, mirrored as `(1-h2)*height` when Flip Vertically is on) and a size/brightness seed `h3`. Base radius = `max(1, Flash Size * 0.065 * min(width, height))`; per-flash radius = base * `mix(0.55, 1.45, fract(h3*7.13))`; X/Y radii = radius * Flash Size Rel X/Y (at least 0.25 px).
3. **Style profiles** (normalized offsets `dxn = (x+0.5-px)/rx`, `dyn = (y+0.5-py)/ry`, `d = hypot(dxn, dyn)`):
   - **Classic** (style 0): `exp(-3.2 d^2) + 0.30/(1+2.5 d^2)` plus two 0.34 cross-spike rationals `1/((1+64 dxn^2)(1+3 dyn^2))` and its transpose.
   - **Soft**: `exp(-2 d^2) + 0.16/(1+1.2 d^2)` plus weak 0.06 cross spikes.
   - **Star**: `0.75 exp(-6 d^2)` plus 0.55 horizontal/vertical spikes (`1/((1+90 dxn^2)(1+2.2 dyn^2))`) and 0.30 diagonal spikes on the `dxn±dyn` axes.
   - **Ring**: `0.85 exp(-((d-0.72)/0.18)^2) + 0.45 exp(-7 d^2)`.
   Profile is clamped to [0,1] and raised to Flash Gamma; pixels with `d >= 4.5` are skipped.
4. **Brightness and trail**: per-flash energy = `Brightness * matte * decay^age * mix(1 - Vary Brightness, 1 + Vary Brightness, fract(h3*13.7))`. Hold Frames (0..3) sums ages 0..Hold Frames for frames `ff >= 0`; `decay = Flash Decay Rate`. Flash radiance is white (equal RGB), clamped to 8.
5. **Matte**: when a `matte` input is connected, coverage = Luma (Rec.709 of straight RGB) or Alpha, flipped by Invert Matte; it multiplies flash energy. Without a matte input coverage is 1.
6. **Combine** (background = current layer premultiplied channels scaled by Bg Brightness, clamped): Add = bg + flash; Screen = bg + flash - bg*flash; Flashes Only = flash with base alpha 0. Output alpha = `bg_alpha + fa*(1-bg_alpha)`, `fa = clamp(flash * Affect Alpha, 0, 1)`, alpha 1 under All Opaque. RGB is clamped to [0, alpha].
7. **Parity notes**: Flash Style's original numeric menu and glare styles are undocumented; four original profiles are used. Show Flash Size is an inert widget toggle. Flash Gamma in Sapphire may apply per-flash energy differently; here it shapes the radial profile.

## Parameters

See `marketplace.json` for types, defaults, bounds, labels, groups and descriptions. Groups: Flashes, Size, Trail, Combine, Output, Matte, Widgets.

## Inputs and output

- Optional `matte` (role matte, `--effect-input matte=<png>`) restricting flashes; full coverage when absent.
- Source/current layer acts as the Background clip.
- Output: single `rgba8`, dimensions `same`, premultiplied RGBA.

## Presets

`documented_defaults`, `stadium_crowd`, `red_carpet`, `star_paparazzi`, `halo_ring_flashes`, `screen_wedding`, `flashes_only_overlay`, `long_trails`.

## Performance and fuel

Single pass, no buffers, no state. Work per pixel is bounded by (Hold Frames + 1) x active flashes <= 4 x 8 = 32 flash evaluations, each with 3 hash3 draws, one sqrt, one style profile (1-2 exp or pow calls plus rational terms) and early rejection at `d >= 4.5`. At documented defaults (Flashes 2, Hold Frames 1) at most 4 flash evaluations run per pixel; bright frames with all sampled flashes far from a pixel cost only the hash + distance test. Clean-room caps (Flashes <= 8, Hold Frames <= 3) keep the worst case bounded. Built with SDK 1.8.0; not render-verified in this authoring pass, so fuel at maximal settings was not measured on a render.
