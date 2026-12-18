---
name: mainfx-cc-smear
description: mainfx-cc-smear usage notes for the NinoCut MainFX suite.
---

# CC Smear

Use `com.themikudev.mainfx.cc_smear` to pull/smear a circular area of a layer from normalized `from` toward `to` with `reach` and `radius`. Pixel points F=from*(W-1,H-1), T=to*(W-1,H-1), V=T-F; R=max(radius,1) px; k=clamp(reach,-400,400)/100. For each output pixel p: r=|p-F|, t=clamp(r/R,0,1), w=1-smoothstep(0,1,t) (1 at center, 0 at rim/outside), q=p-V*k*w; sample source bilinearly at clamped q. Positive reach drags content toward To, negative reverses, 0 or From=To is identity; reach=35 lets a far To produce a subtle smear. Falloff is evaluated at the output pixel (closed form, no iteration), out-of-layer q clamps to edge pixels, pixels outside radius unchanged. No Smear Amount/Percent/Tip Type controls are documented or exposed. Presets: identity, pull_right, pull_up, negative_reach, wide_diagonal, reach_override, small_radius.
