# Soft Gradient Background

NinoCut MainFX effect `com.themikudev.mainfx.universe_soft_gradient_background` — a clean-room remake of Maxon/Red Giant **Universe — Soft Gradient Background** (catalog `fx-rg-universe-soft-gradient-background`, category Generators), implemented only from public documentation notes in `research/parts/redgiant_u02.md`. No Red Giant source code, binaries or presets were used.

## Behavior

A looping gradient background generator. The base map comes from animated fractal noise or from the source footage; a four-color gradient map, six procedural texture looks with an edge mask, an elliptical vignette and a post-contrast stage are layered on top. Output is opaque source-sized RGBA8 (a = 1).

### Clean-room model

1. **Fractal Noise base** (Source Image = Fractal Noise, default): normalized centered coordinates are rotated by Rotate, scaled by `Scale/8` (with frame-aspect correction), stretched horizontally by `Noise Aspect/100` (lower stretches laterally, per docs), and sampled with `fbm2(x + 0.35 cos(phase), y + 0.35 sin(phase), seed=7, Complexity)`, where `phase = 2π * frame * AnimationSpeed / max(LoopDuration,1)`. Because the lookup moves on a closed circle, frame = LoopDuration/AnimationSpeed matches frame 0 (seamless loop). Complexity clamps to 1..8 octaves (SDK fbm2; docs examples 2, 6, 10). Invert gives `1 - n`; Contrast gives `(n-0.5)*(contrast+0.5)+0.5`; Brightness adds `brightness/100*0.4`. The result is the grayscale base map.
2. **Source base** (Source Image = Source): premultiplied source RGB is optionally blurred with a 5-tap cross (center weight 1, 4 axial taps at Source Blur px weight 0.5) in premultiplied space then unpremultiplied, adjusted by Saturation (Rec.709 luma mix with `1 + saturation/100`) and Exposure (`gain = 2^exposure`, clamped). Its Rec.709 luma is the source map value; the source gradient coordinate is shifted by `(map - 0.5)*0.6`.
3. **Color Map gradient**: four colors Highlight (default #ffd9a0), Mid High (#e08a5b), Mid Low (#6b3f6e), Shadow (#141028). Stops at 0=Shadow, MidLowAdjust/100=Mid Low, MidHighAdjust/100=Mid High, 1=Highlight. If Mid Low Adjust > Mid High Adjust, a hard edge appears at Mid Low Adjust (as documented).
   - **Linear**: `t = clamp((centerY - y/H)*GradientScale + 0.5)` (highlight at top; moving center lower increases highlight/mid-high).
   - **Radial**: `r = hypot((x/W-centerX)*aspect, y/H-centerY) / max(GradientScale*0.5, 0.0001)`, `t = clamp(1 - r)`. At GradientScale 0, Shadow fills the frame except a center Highlight dot.
4. **Composite**: Blend Mode (Normal, Multiply, Screen, Overlay, Soft Light, Add, Darken, Lighten) blends gradient over base map; Color Mix (0..100%) sets opacity. Default Soft Light at 100% lets fractal noise modulate the gradient; Normal at 100% yields a clean opaque gradient.
5. **Texture stage** (optional, opacity 0 skips): six clean-room procedural looks — Texture 1 clouds, 2 fine grain, 3 brushed streaks, 4 cellular mosaic, 5 painted strokes, 6 linen weave — generated from Texture Center/Scale, then Texture Contrast, Texture Blur (mixes amplitude toward 0.5) and Texture Colorize (gray texture toward Mid Low). If Enable Mask is on: `md = hypot(u-MaskCenter.x, (v-MaskCenter.y)*Aspect)`, `rClear = 0.18*MaskScale/100`, `mask = smoothstep(rClear, rClear + max(Falloff,0.01)*0.35, md)` — texture at the edges, clear at the center. Texture is composited over the color map using Texture Blend Mode and `TextureOpacity*Mask`.
6. **Vignette**: `d = hypot(u-Center.x, (v-Center.y)*max(Aspect,0)/0.8)`; `vm = smoothstep(Radius, Radius + max(Falloff,0.002)*0.5 + 0.02, d) * Strength/100`; color is mixed over RGB by vm.
7. **Post Contrast**: `factor = post >= 0 ? 1 + post : 1/(1 - post)`; `out = clamp((rgb - 0.5)*factor + 0.5, 0, 1)`. Alpha is 1.0.

## Parameters

44 parameters across Main/Source Adjust/Fractal Noise/Color Map/Texture/Texture Mask/Vignette/Effect: `source_image`, `source_blur`, `saturation`, `exposure`, `loop_duration`, `scale`, `rotate`, `brightness`, `contrast`, `noise_aspect`, `animation_speed`, `complexity`, `invert`, `gradient_type`, `gradient_center`, `gradient_scale`, `highlight`, `mid_high`, `mid_low`, `shadow`, `mid_high_adjust`, `mid_low_adjust`, `blend_mode`, `color_mix`, `texture`, `texture_scale`, `texture_center`, `texture_opacity`, `texture_contrast`, `texture_blur`, `texture_colorize`, `enable_mask`, `mask_scale`, `mask_center`, `texture_aspect`, `texture_falloff`, `texture_blend_mode`, `vignette_center`, `vignette_radius`, `vignette_aspect`, `vignette_falloff`, `vignette_strength`, `vignette_color`, `post_contrast`. See `marketplace.json` for types, defaults, ranges, groups and descriptions.

## Presets

`pastel_default`, `sunset_backdrop`, `ocean_mist`, `clean_linear_pastel`, `textured_linen`, `edge_grunge`, `source_footage_grade`, `vogue_vignette`, `invert_hard_edge`, `blue_gold_linear`.

## Clean-room approximations and limitations

- Docs list controls and some examples (Loop Duration, Scale, Contrast 0.5, Noise Aspect 100, stop examples 50/35, Mask Scale 0–2000%, Aspect 0–10, Vignette Aspect 0.8, Radius examples 0.1–0.5, Post Contrast -4/0/4) but do not publish palette defaults, blend-mode lists, texture names, noise algorithm, exact mask/vignette formulas or defaults. Palette colors, all numeric ranges/defaults not stated, procedural noise/texture formulas, blend list and mask math are clean-room choices.
- Texture types are named Texture 1–6 because the official names are not listed (the guide only references "Texture 5"). The six procedural patterns are original approximations.
- Color mapping is spatial (Linear/Radial) plus a source-luma shift in Source mode; exact Universe color-map internals are undocumented.
- Texture Blur softens amplitude toward a neutral gray rather than running a spatial blur.
- Fractal noise uses 2D fbm with a circular lookup path for the seamless loop; Complexity values 9–10 clamp to 8 octaves.
- There is no optional image input; Source mode reads the plugin source.

## Performance and fuel

Single pass, no extra inputs/buffers/passes. Fractal noise mode uses one `fbm2` call (up to 8 octaves); texture stage is skipped at None/opacity 0 and otherwise adds at most a few noise calls; source blur adds 5 bilinear taps only in Source mode with Source Blur > 0. Opaque RGBA8 output, source dimensions.
