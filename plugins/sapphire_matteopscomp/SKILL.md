---
name: mainfx-sapphire-matteopscomp
description: mainfx-sapphire-matteopscomp usage notes for the NinoCut MainFX suite.
---

# MatteOpsComp

Use `com.themikudev.mainfx.sapphire_matteopscomp` to grow, shrink, soften or roughen a matte (optional `matte` input, else the Foreground itself) and immediately composite the Foreground over an optional `background` clip (clean-room Sapphire MatteOpsComp remake).

- **Inputs:** source = Foreground (premultiplied RGBA8). Optional `matte` = matte clip to process (if omitted, the Foreground is used). Optional `background` = clip to composite over (if omitted, reads as transparent black, so output = Foreground with processed matte). Pass `--effect-input background=bg.png` and/or `matte=matte.png`.
- **Matte extraction:** `matte_use` = Alpha (default) or Luma (Rec.709 luma of straight/unpremultiplied RGB, from `matte` if supplied else Foreground). `invert_matte` flips it; `soft_borders` on = outside-frame taps count as matte 0 (not inverted), off = clamp edge pixels.
- **Shrink/Grow + Softness:** `shrink_grow` (0 px, positive grows / negative shrinks, -64..64), `edge_softness` (1 px, 0.01..64), `filter` = Box / Triangle (default) / Gauss. Effective sigma `s = max(0.35, |shrink_grow| + 0.75*edge_softness)`; 5-tap filter per axis then remap `M1 = clamp((B - t)/w + 0.5, 0, 1)` with `t = clamp(0.5 - shrink_grow/(2.5066*s), 0.02, 0.98)`, `w = edge_softness/(2.5066*s)`. `post_blur` (0, 0..64 px) applies a 5-tap Gaussian per axis to the remapped matte.
- **Edge noise:** `noise_amplitude` (0), `noise_width` (0.0224 * short side), `frequency` (100), `frequency_rel_x` (1), `octaves` (1, max 10; fbm2 evaluates max 8), `seed` (0.23), `noise_shift` [x,y] px, `jitter_frames` (1 = new noise every frame, 0 = static, n = every n frames). Final matte `M = clamp(M + amplitude * band * (2*fbm2-1), 0, 1)`, band = `4*Bw*(1-Bw)` from a Gaussian blur of the final matte.
- **Composite:** Foreground straight RGB (stored RGB / source alpha) * processed matte + Background stored RGB * (1 - processed matte); alpha = matte + Background alpha * (1 - matte). Premultiplied RGBA8 result, same dimensions.
- **Presets:** `clean_key_comp`, `expand_edges`, `contract_edges`, `soft_post_blur`, `hairy_key_comp`, `luma_matte_grow`. Example: `--effect-plugin com.themikudev.mainfx.sapphire_matteopscomp --effect-preset contract_edges --effect-input background=bg.png`.
- **Limits / clean-room notes:** 6 passes (3-6 early-out when Post Blur / noise are 0; noise passes also zero-out when Noise Amplitude or Noise Width is 0) + shader = 7 passes. Caps: shrink_grow/post_blur -64..64, edge_softness 0.01..64, noise_amplitude 0..4, noise_width 0..4 short side, frequency 0.1..1000, frequency_rel_x 0.01..16, octaves 1..10, seed 0..1000, jitter_frames 0..100. Sapphire internals are undocumented: threshold-shift growth on a 5-tap filter, edge-band noise formula, separate-Matte handling and Foreground re-premultiplication are clean-room approximations. Mocha/host preset UI not included.
