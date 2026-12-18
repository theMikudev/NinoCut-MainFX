---
name: mainfx-cc-split
description: mainfx-cc-split usage notes for the NinoCut MainFX suite.
---

# CC Split

Use `com.themikudev.mainfx.cc_split` to open a split/crack between normalized `point_a` (default [0.3,0.5]) and `point_b` (default [0.7,0.5]) with `split` in pixels (-500..500). Pixels A=point_a*(W-1,H-1), B=point_b*(W-1,H-1), t=normalize(B-A), n=(-t.y,t.x), L=|B-A|; output local a=(p-A)·t, b=(p-A)·n, s=clamp(a/L,0,1), profile g=sin(pi*s) (0 at/outside endpoints, 1 at midpoint). Half displacement h=0.5*split*g. Inverse: b_src=b-h for b>=0, b_src=b+h for b<0; q=A+t*a+n*b_src. If split>0 and |b|<h, output transparent (mouth/zipper gap widest at midpoint, total gap = split*g). Negative split moves halves inward (overlap/crop, no gap). Bilinear premultiplied RGBA inside source, transparent outside; split=0 or Point A=Point B is identity. No percent control is documented for CC Split, only Split. Presets: identity, mouth_open, crack_diagonal, vertical_crack, large_split, overlap_negative, small_mouth.
