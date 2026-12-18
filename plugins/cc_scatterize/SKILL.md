---
name: mainfx-cc-scatterize
description: mainfx-cc-scatterize usage notes for the NinoCut MainFX suite.
---

Clean-room remake of CC Scatterize (`com.themikudev.mainfx.cc_scatterize`): deterministic 5-tap bilinear "dust scatter" gather on premultiplied RGBA.

- Controls: `amount` (-200..200 px, default 25; positive scatters away in all directions, negative negates every displacement for the opposite direction/collect look, 0 = identity in Composite), `right_twist` and `left_twist` (-3600..3600 degrees, default 0; net clockwise twist = right_twist - left_twist, periodic per revolution), `transfer_mode` (Composite, Screen, Add, Alpha Add; default Composite).
- Per output pixel, 5 candidates `k=0..4`: `rr = sqrt(h1)`, `theta = 2*pi*h2 + radians(right_twist - left_twist)`, offset `A * rr * (cos theta, sin theta)`, bilinear clamped source sample, weight `1 - thin * rr` with `thin = clamp(|A|/80, 0, 0.75)`; scattered layer `S = sum(w_k * sample)/5`. Larger |Amount| yields more transparent dusty gaps; negative Amount mirrors the displacement field.
- Compositing: Composite = `S + O*(1 - S_a)`; Screen = `S + O - S*O`; Add = channel-wise `S + O` clamped; Alpha Add = additive alpha-clamped `min(S + O, S_a + O_a)`. Output premultiplied RGBA8, RGB clamped to alpha.
- No extra inputs. Deterministic and static per pixel unless parameters are animated with keyframes (e.g. animate `amount` from 0 to 40 for a disintegrate look, or from -25 to 0 for dust collecting into the layer).
- Presets: `light_dust`, `explode`, `right_vortex`, `left_vortex`, `reverse_collect`, `screen_dust`, `glow_add`, `alpha_add_cloud`.
- Caps/approximations: 1 shader, 5 bilinear taps + 1 nearest read per pixel; twist rotates each pixel's scatter direction (neutral at Amount 0); no motion blur, no seed control, no rgba32f output.
