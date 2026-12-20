---
name: mainfx-bcc-film-stocks
description: BCC+ Film Stocks (bcc_film_stocks) usage notes for the NinoCut MainFX suite.
---

# BCC+ Film Stocks

Use `com.themikudev.mainfx.bcc_film_stocks` — Simulates color and B&W photographic/motion-picture film stocks. A stock profile drives saturation, S-curve contrast, gamma, lift, RGB cast and halation; RGB and per-channel Response controls how much of the characteristic curve is applied. Adds B&W channel mixing, color correct, tonal bands, unsharp sharpen, 5-tap highlight diffusion, vignette, procedural grain with tonal response, matte gating and Mix with Original. Preserves alpha.

## Quick use

- Presets: `portra_400`, `kodachrome_64`, `cinestill_800t`, `tri_x_grit`, `velvia_50`, `polaroid_600`, `golden_gold_200`, `neutral_bypass`.
- Params: `view`, `stock`, `amount`, `black_and_white`, `bw_red`, `bw_green`, `bw_blue`, `response`, `response_red`, `response_green`, `response_blue`, `temperature`, `cyan_magenta`, `cc_red`, `cc_green`, `cc_blue`, `brightness`, `contrast`, `shadows`, `midtones`, `highlights`, `sharpen_amount`, `sharpen_radius`, `sharpen_threshold`, `diffusion_blend`, `diffusion_amount`, `diffusion_blur`, `diffusion_color`, `diffusion_position`, `diffusion_range`, `vignette_color`, `vignette_opacity`, `vignette_blur`, `vignette_roundness`, `vignette_size`, `vignette_aspect`, `vignette_rotation`, `grain_monochrome`, `grain_size`, `grain_red_amount`, `grain_green_amount`, `grain_blue_amount`, `grain_softness`, `grain_response_position`, `grain_response_range`, `grain_response_minimum`, `mix_with_original`, `gpu_rendering`.
- Input: `matte` (matte, optional).
- Output: `rgba8`, dimensions `same`, premultiplied RGBA; alpha is preserved.

## Notes

- Pick a preset first: `portra_400`, `kodachrome_64`, `cinestill_800t`, `tri_x_grit`, `velvia_50`, `polaroid_600`, `golden_gold_200`, `neutral_bypass`; or choose `stock` directly (12 clean-room families: Kodachrome 64, Portra 400, Ektar 100, Velvia 50, Cinestill 800T, Tri-X 400, HP5 Plus 400, Superia 400, Agfa Vista 200, Ilford Delta 100, Kodak Gold 200, Polaroid 600).
- `amount` (0..100) scales the profile blend and all manual stages; optional `matte` input (--effect-input matte=<image>) multiplies effective Amount for localized grading. `mix_with_original` blends back; alpha preserved; amount 0 is exact pass-through.
- Film Response: `response` (0..100) engages the stock gamma/S-curve/lift; `response_red`/`response_green`/`response_blue` (-100..100) skew per-channel gamma (positive = brighter midtones in that channel).
- Black and White: `black_and_white` Auto | Force Color | Force B&W; Auto converts Tri-X 400, HP5 Plus 400, Ilford Delta 100. Tune channel mix with `bw_red`, `bw_green`, `bw_blue` (normalized weights, defaults 30/59/11).
- Color/Tonal: `temperature` (positive cooler), `cyan_magenta` (positive magenta), `cc_red`/`cc_green`/`cc_blue`, `brightness`, `contrast`, `shadows`, `midtones`, `highlights`.
- Effects: `sharpen_amount`/`sharpen_radius` (1..8 px)/`sharpen_threshold`; diffusion `diffusion_blend` Add | Normal | Screen, `diffusion_amount`, `diffusion_blur`, `diffusion_color`, `diffusion_position`, `diffusion_range`; vignette `vignette_color`/`opacity`/`blur`/`roundness`/`size`/`aspect`/`rotation`; grain `grain_monochrome`, `grain_size`, `grain_red_amount`/`grain_green_amount`/`grain_blue_amount`, `grain_softness`, `grain_response_position`/`range`/`minimum`.
- Cinestill 800T automatically adds red-orange halation from the highlight blur buffer. `view` = Output | Diffusion Matte | Vignette Matte (views are premultiplied grayscale mattes, not masked/gated). Grain is deterministic per frame; mono grain uses grain_red_amount only.
- Clean-room approximation: 12 stock-family profiles out of 294 documented stocks; clean-room response, B&W mixer, color/tonal, 5-tap diffusion, vignette and hash/noise grain. Fuel: 3 passes + shader, optional sharpen taps, 1–3 noise fields when grain is on. `gpu_rendering` is compatibility-only.
