---
name: mainfx-warp
description: mainfx-warp usage notes for the NinoCut MainFX suite.
---

# Warp

Use `com.themikudev.mainfx.warp` for classic layer warp shapes. `warp_style` selects Bend, Arc, Arch, Bulge, Shell Lower, Shell Upper, Wave, Flag, Fish, Rise, Fish Eye, Inflate or Twist; `bend` (-100..100) drives all except Wave/Flag; `horizontal_distortion`/`vertical_distortion` (-100..100) add keystone perspective after the style; Wave/Flag use `wave_height` 0..100 (% of H), `wave_width` 1..200 (% of W wavelength), `wave_direction` degrees (Wave only) and `wave_phase` degrees (animate linearly for motion); `corner` 0..100 pins the four layer corners for any style. Inverse closed-form maps, bilinear premultiplied RGBA sampling, transparent outside layer bounds. Presets: bend_arch, arc_up, arch, bulge, shell_upper, shell_lower, wave, flag, fish, rise, fish_eye, inflate, twist, keystone_pinned.
