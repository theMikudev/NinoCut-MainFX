---
name: mainfx-bcc-twirl
description: mainfx-bcc-twirl usage notes for the NinoCut MainFX suite.
---

# BCC Twirl

Use `com.themikudev.mainfx.bcc_twirl` (clean-room BCC Twirl) to swirl the image around a center point with one cheap nearest-neighbour lookup per pixel.

- `twirl_angle` (-720..720 deg, default 90): rotation at peak displacement; positive clockwise, negative counter-clockwise.
- `center` (vec2, default [0.5, 0.5]): normalized layer coordinates.
- `radius` (0..4096 px, default 150): twirl region; pixels outside stay untouched (zero lookups).
- `outside_soften` (0..1, default 0.5): 0 = linear outer falloff (sharper edge at radius), 1 = smoothstep falloff.
- `inset` (-1..1, default 0): positive moves the peak to q = inset and leaves an undistorted center; negative scales the angle by (1 + inset).
- `aspect` (-1..1, default 0): positive stretches the twirl horizontally (reach 1 + aspect), negative vertically.
- `process_alpha_only` (default false): warps only alpha, keeping straight RGB colour unchanged (no visible change on opaque footage).
- `mix_with_original` (0..100 %, default 0): clean-room extension; 0 = twirled, 100 = source.
- Sampling: nearest neighbour (filter 0, clamp wrap) for HD fuel; expect stair-stepping at strong angles/small radii. Cost: 1 nearest RGBA lookup inside the radius, 0 outside; full-frame HD stays within budget.
- Presets: gentle, vortex, ring_twirl, anamorphic, alpha_only, reverse, negative_inset, vertical_stretch.
- Example: `--effect-preset vortex` or `--effect-params '{"twirl_angle":180,"radius":320,"inset":0.5,"outside_soften":0.8}'`.
