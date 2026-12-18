---
name: mainfx-cc-bender
description: mainfx-cc-bender usage notes for the NinoCut MainFX suite.
---

# CC Bender

Use `com.themikudev.mainfx.cc_bender` to bend a layer sideways between normalized handles `base` (Point A, default [0.5,1]) and `top` (Point B, default [0.5,0]) with `amount` (-1000..1000) and `style` (Bend, Marilyn, Sharp, Boxer). Let t=normalize(Top-Base), n=(-t.y,t.x), a=(p-Base)·t, c=(p-Base)·n, s=clamp(a/L,0,1). Shift D=amount px, or amount/100*L when `adjust_to_distance` is true. Profiles: Bend s^2; Marilyn s+0.08*sin(2pi*s); Sharp 2.4s (s<=0.5) then 1.4-0.4s (peaks 1.2 at mid, 1 at top); Boxer smoothstep 3s^2-2s^3. Inverse is closed form c_src=c-D*P(s), q=Base+t*a+n*c_src; bilinear clamped inside source, transparent outside. Outside Base..Top the profile clamps (Base side fixed, Top side moves fully). No shading/lighting controls are documented or added. Presets: identity, bend_right, bend_left, marilyn_curve, sharp_peak, boxer_weave, relative_arch, horizontal_bend.
