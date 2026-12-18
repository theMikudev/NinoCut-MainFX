---
name: mainfx-cc-kernel
description: mainfx-cc-kernel usage notes for the NinoCut MainFX suite.
---

# CC Kernel

Use `com.themikudev.mainfx.cc_kernel` (AE CC Kernel) for 3x3 convolution: blur, sharpen, emboss, find edges or custom kernels. Params: nine weights `l1_c1`..`l3_c3` (row-major; center `l2_c2`=1 default), `divider` (0.001..1000, default 1), `absolute_values` (bool, default false), `blend_with_original` (0..100%, default 0; 100 = source only). Formula: exactly 9 nearest-clamped neighbor taps; each tap unpremultiplies its RGB by its own sampled alpha, weighted sum / divider, optional abs(), clamp, re-premultiply by unchanged source alpha, then mix with original premultiplied RGB. Alpha is preserved (RGB-only convolution). Presets: identity, box_blur, gaussian_blur, sharpen, emboss, find_edges, edge_relief, sharpen_half. Use Divider = sum of weights for blur kernels to keep brightness.
