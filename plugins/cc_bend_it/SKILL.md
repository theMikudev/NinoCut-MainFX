---
name: mainfx-cc-bend-it
description: mainfx-cc-bend-it usage notes for the NinoCut MainFX suite.
---

# CC Bend It

Use `com.themikudev.mainfx.cc_bend_it` to bend a layer on a circular arc between normalized Start/End points. `bend` is the signed arc angle in degrees (-180..180; 0 identity, positive curves toward the left normal n=(-t.y,t.x)). `start` and `end` are normalized vec2 (defaults [0,0.5], [1,0.5]); the Start-to-End axis and perpendicular offset define local coordinates (a,b). Forward arc: phi=theta*a/L, F=S+t*(R-b)*sin(phi)+n*(R-(R-b)*cos(phi)) with R=L/theta; inverse uses rho=hypot(X,R-Y), phi from atan2(X,R-Y), b=R-sign(R)*rho, a=phi*L/theta. `render_prestart` (None/Static/Bend/Mirror) controls a<0: hide, unbent straight, continue arc, or mirror the bent Start..End segment across Start. `distort` (Legal/Extended) controls a>L: hide or continue the arc. Bilinear clamped sampling, transparent outside source bounds; single branch fails only for folded thick layers. Presets: identity, arch_up, arch_down, strong_arc, prestart_none, prestart_bend, prestart_mirror, extended.
