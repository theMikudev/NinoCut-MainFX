---
name: mainfx-cycore-csu-mapdots
description: CSU MapDots (cycore_csu_mapdots) usage notes for the NinoCut MainFX suite.
---

# CSU MapDots

Use `com.themikudev.mainfx.cycore_csu_mapdots` to generate evenly distributed dots on a spherical/equirectangular map (ideally 2:1, e.g. 2048x1024) for CC Sphere-style workflows or as a dotted 3D texture.

## Quick use

- Presets: `white_dots_on_source`, `dots_only_white`, `cyan_dense_field`, `amber_sparse`, `cream_transparent`, `mint_fine_lattice`.
- Params: `density` (int, default 12, 2..48 rings), `size` (float, default 35, 1..100%), `color` (#ffffff), `opacity` (default 100, 0..100%), `composite_with_original` (bool, default true).
- Inputs: implicit `source` only (base image when compositing; not sampled for the dot pattern); no extra inputs. Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- Mapping: `lon = ((x+0.5)/width*2 - 1)*pi`, `lat = (0.5 - (y+0.5)/height)*pi`, sphere vector `p = (cos(lat)cos(lon), sin(lat), cos(lat)sin(lon))`.
- Rings: `R = clamp(round(density), 2, 48)`; ring `i` has `sin(lat_i) = 1 - (2i+1)/R` and `n_i = max(1, round(pi*R*cos(lat_i)))` stops with spacing `dlon = 2*pi/n_i`; odd rings are staggered by `dlon/2`. Equator holds `round(pi*R)` dots and total dots ≈ `2.467*R^2` (≈355 at R=12, ≈5686 at R=48).
- Per pixel, only rings `i0-1, i0, i0+1` around `i0 = floor(((1 - sin(lat))*R - 1)*0.5 + 0.5)` are tested (3 constant candidates). For each ring take nearest staggered stop `k = round((lon - offset)/dlon)`, central angle `theta = 2*asin(clamp(|p-q|/2, 0, 1))`, coverage `1 - smoothstep(max(rad-aa, 0.0001), rad+aa, theta)` if `theta < rad+aa`; pixel coverage = max over candidates.
- Dot radius `rad = (size/100)*0.95/R` radians; `aa = max(0.75*max((2*pi/width)*cos(lat), pi/height), 0.0005)`. Size 100% nearly touches adjacent dots (diameter 1.9/R vs 2/R cell spacing) without overlap. Dots are angular circles on the sphere and therefore appear horizontally stretched toward the poles; the exact poles have no dots.
- Compositing: `dot_a = coverage * opacity/100 * color_alpha`, dot RGB = `color_rgb * dot_a`. With `composite_with_original = true`: `out = dot_rgb + src_premul*(1 - dot_a)`, `alpha = dot_a + src_alpha*(1 - dot_a)`. With it off: output only the premultiplied dots over transparent black. Zero opacity/color alpha early-outs with no trig.
- Clean-room approximation: the manual only names Density, Size, Color, Opacity, Composite with Original and "evenly distributed dots on a spherical map"; it publishes no algorithm, defaults, units or ranges. This port's equal-area sin(lat) rings, `round(pi*R*cos)` staggered stops, angular-radius circular dots, density 2..48, size 1..100%, opacity 0..100%, transparent output when not compositing and all presets are original. Not a Fibonacci/Poisson distribution; RGBA8 only, no 32 bpc.
- Fuel: per pixel 1 lon/lat mapping + 3 constant ring candidates + optional center source pixel; zero pattern input taps, zero loops over dots, no state. Opacity/color alpha 0 early-outs before trig; zero coverage leaves source/transparent default. Deterministic RGBA8, SDK 1.8.0.
