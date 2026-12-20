---
name: mainfx-sapphire-matteops
description: mainfx-sapphire-matteops usage notes for the NinoCut MainFX suite.
---

# MatteOps

Use `com.themikudev.mainfx.sapphire_matteops` to expand, contract, soften or roughen the alpha matte of the source clip (clean-room Sapphire MatteOps remake). Single input (source), no extra inputs.

- **Matte extraction:** `matte_use` = Alpha (default, source alpha) or Luma (Rec.709 luma of straight/unpremultiplied source RGB). `invert_matte` flips it. `soft_borders` on = outside-frame samples count as transparent matte 0; off (default) = clamp to frame edge.
- **Shrink/Grow + Softness:** `shrink_grow` (0 px, positive grows / negative shrinks, -64..64) and `edge_softness` (1 px, 0.01..64). Effective sigma `s = max(0.35, |shrink_grow| + 0.75*edge_softness)`; the raw matte is filtered with 5 taps per axis using `filter` = Box / Triangle (default) / Gauss (all scaled to sigma s), then remapped `M1 = clamp((B - t)/w + 0.5, 0, 1)` with threshold `t = clamp(0.5 - shrink_grow/(2.5066*s), 0.02, 0.98)` and width `w = edge_softness/(2.5066*s)`.
- **Post Blur:** `post_blur` (0 px, 0..64) applies a 5-tap Gaussian of that sigma per axis to the remapped matte.
- **Noise (edges only):** `noise_amplitude` (0 disables), `noise_width` (0.0224 * short side px; edge band = `4*Bw*(1-Bw)` from a Gaussian blur of the final matte), `frequency` (100 cells per short side), `frequency_rel_x` (1), `octaves` (1), `seed` (0.23), `noise_shift` [x,y] px, `jitter_frames` (1 = new noise each frame, 0 = static, n = every n frames). Final matte = `clamp(M + noise_amplitude * band * (2*fbm2-1), 0, 1)`.
- **Output** (`output`): `RGBA` (default: source RGB unchanged, alpha = processed matte), `RGBA Premult` (source RGB * processed matte, alpha = matte), `Matte` (opaque grayscale: RGB = matte, alpha 1), `Matte Premult` (matte on all four channels).
- **Presets:** `default_cleanup`, `grow_3px`, `shrink_3px`, `soft_choke`, `hairy_edges`, `matte_only_grow`, `alpha_only_luma`. Example: `--effect-plugin com.themikudev.mainfx.sapphire_matteops --effect-preset hairy_edges`.
- **Limits / clean-room notes:** RGBA8 output, same dimensions. 6 passes (5 taps each; Post Blur and edge-band passes early-out to single reads or zeros) + shader = 7 passes. Caps: shrink_grow/post_blur -64..64, edge_softness 0.01..64, noise_amplitude 0..4, noise_width 0..4 short side, frequency 0.1..1000, frequency_rel_x 0.01..16, octaves 1..10 (fbm2 evaluates max 8), seed 0..1000, jitter_frames 0..100. Sapphire internals are undocumented: threshold-shift grow/shrink on a 5-tap filter, edge-band noise formula and "Matte" output meaning (opaque grayscale) are documented NinoCut approximations. Octaves 9-10 behave like 8. Mocha/host preset UI not included.
