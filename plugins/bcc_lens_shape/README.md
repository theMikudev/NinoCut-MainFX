# BCC Lens Shape

NinoCut MainFX clean-room remake of Boris FX Continuum 2027 **BCC Lens Shape** (catalog BCC Blur), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source, presets or internal formulas were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

The effect reproduces lens-blur bokeh where the out-of-focus highlight shape is supplied by an image input rather than a procedural aperture polygon. This compact NinoCut version treats the supplied `iris_shape` image as a 9-point kernel basis (center + 8 compass directions) around each source pixel, with optional depth-of-field from `z_map` and post apply modes.

## Behavior and formulas (clean-room)

- **Kernel basis.** Nine taps: center (k=0) and 8 perimeter directions at 45-degree steps `(cos(k-1)*45deg, sin(k-1)*45deg)`. Source taps use nearest sampling (`filter = 0`, clamped wrap). Source offset for perimeter tap k is `(cos * radius * scale_x, sin * radius * scale_y)`; the center tap is the pixel itself. `radius = iris_scale * defocus_scale`.
- **Iris Shape weights.** With the optional `iris_shape` input supplied, each tap's weight is read from the map at normalized coordinates `(0.5 + 0.5*dir_x + shift_x, 0.5 + 0.5*dir_y + shift_y)` for perimeter directions and `(0.5 + shift_x, 0.5 + shift_y)` for the center. The map value is selected by Channel:
  - **Luma:** `0.2126 R + 0.7152 G + 0.0722 B`.
  - **Alpha:** A.
  - **RGB Independent:** `(R + G + B) / 3` (ignores alpha).
  - **Red / Green / Blue:** that channel.
  The weight is `smoothstep(T, T + edge, value)` with `T = iris_threshold/100` and quality edge width `edge = 0.35` (Normal), `0.16` (Sharp) or `0.05` (Sharper). Without an `iris_shape` input every tap gets weight 1, giving a uniform circular 9-tap iris. If the map produces zero total weight (for example a black map or threshold 100), the source passes through unchanged.
- **Iris offsets and auto center.** `iris_offset_x/y` (-100..100) shift the map lookup by `offset/200` in normalized map units. With `iris_auto_center` enabled, a 5-point probe of the map at (0.5,0.5), (0.25,0.5), (0.75,0.5), (0.5,0.25), (0.5,0.75) (plus offsets) computes the selected-channel weighted centroid; lookup shift = `0.5 - centroid`, clamped to +/-0.5. The probe is skipped when no map is supplied or auto center is off. Centroid re-centering is approximate and is not applied to the View Iris preview.
- **Highlight boost (applied per tap before weighting).** Tap luma `L = 0.2126 R + 0.7152 G + 0.0722 B` (premultiplied). `o = smoothstep(T_h - f, T_h + f, L)`, `T_h = highlight_threshold/100`, `f = max(0.25 * boost_soften/100, 0.0001)`, `k = (highlight_boost/100) * o^gamma`. Modes: **RGB Max** `c*(1+k)`; **RGB Glow** `c + k*(1.15*c + 0.35*(c-L))`; **Luma Boost to White** `mix(c, 1, clamp(k,0,0.98))`; **Luma** `c*(1 + k*L)`. Suppress Threshold `S > 0` first multiplies taps by `1 - 0.35*(1 - smoothstep(0, S, L))`.
- **Z Map.** The optional `z_map` input (nearest-resampled to the source grid) or, if absent, the source supplies the selected Z Channel: Luminance, Alpha, Red, Green, or Blue. Smoothness > 0 averages a 5-tap cross (center + 4 cardinal neighbors at `1 + 6*smoothness/100` px); Smoothness = 0 reads once. `z = z^z_gamma`. Let `F = focal_point`, `D = depth_of_field`, `maxd = max(F, 1-F)`, `band = D*maxd`, `w = smoothstep(0, 1, clamp((|z-F| - band)/max(maxd - band, 0.001), 0, 1))`. Side scale is Near Scale for `z < F` else Far Scale. `defocus_scale = w * (1 + side_scale)`. In-focus pixels (radius < 0.25 px) take a zero-tap passthrough.
- **Diagnostics.** View Iris renders the `iris_shape` selected channel (or a white circular disc when no map is supplied) centered at frame center with radius `max(iris_scale, 4)` px, scaled by Scale X/Y and Iris Offset. Auto-center shift is not applied in the preview. Z Map modes: **View Focus Map** outputs `1 - w` (white = in focus), **View Z Map** outputs processed depth on opaque gray, **Mask Defocused Pixels** overlays ruby red `(1, 0.1, 0.2)` at `0.65*w` on the source. Diagnostic views ignore Apply Mode/Mix and Mix with Original.
- **Post.** Filtered RGBA is the weighted average `sum(w_i * tap_i) / sum(w_i)`. Apply Mode composites filtered RGB (top) with source RGB (base) using one of 12 modes: Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Difference, Soft Light, Hard Light, Color Dodge, Color Burn. Apply Mix blends that result toward Normal; Mix with Original then blends with the source. Filtered alpha is averaged with the same weights; alpha is not altered by Apply Mode; RGB is clamped to `[0, output_alpha]`, and output is clamped 0..1 RGBA8.
- **Early-outs.** `mix_with_original >= 99.999%` or `radius < 0.25` returns the source with 4 reads. If all kernel weights vanish, source is returned. Center/out-of-focus Z paths skip the 9-tap loop.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| quality | enum | Normal | Normal, Sharp, Sharper | Effect controls |
| iris_scale | float | 12 px | 0..100 | Effect controls |
| scale_x / scale_y | float | 1 / 1 | 0.1..4 | Effect controls |
| gamma | float | 1 | 0.1..4 | Effect controls |
| show_iris_widget | bool | false | host-only UI no-op | Effect controls |
| view_iris | bool | false | bool | Effect controls |
| channel | enum | Luma | Luma, Alpha, RGB Independent, Red, Green, Blue | Iris Shape |
| iris_auto_center | bool | false | bool | Iris Shape |
| iris_offset_x / iris_offset_y | float | 0 / 0 | -100..100 | Iris Shape |
| iris_threshold | float | 50 | 0..100 | Iris Shape |
| z_mode | enum | Off | Off, On, View Focus Map, View Z Map, Mask Defocused Pixels | Z Map |
| z_channel | enum | Luminance | Luminance, Alpha, Red, Green, Blue | Z Map |
| z_smoothness | float | 0 | 0..100 | Z Map |
| focal_point | float | 0.5 | 0..1 | Z Map |
| depth_of_field | float | 0.25 | 0..1 | Z Map |
| z_gamma | float | 1 | 0.1..4 | Z Map |
| near_scale / far_scale | float | 0.5 / 1 | 0..2 | Z Map |
| boost_mode | enum | RGB Max | RGB Max, RGB Glow, Luma Boost to White, Luma | Highlights |
| highlight_boost | float | 0 | 0..400 | Highlights |
| highlight_threshold | float | 70 | 0..100 | Highlights |
| suppress_threshold | float | 0 | 0..100 | Highlights |
| boost_soften | float | 20 | 0..100 | Highlights |
| apply_mode | enum | Normal | Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Difference, Soft Light, Hard Light, Color Dodge, Color Burn | Post |
| apply_mix | float | 0 | 0..100 | Post |
| mix_with_original | float | 0 | 0..100 | Post |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Post |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| iris_shape | map | no | Highlight-shape / iris image sampled nearest as the kernel-weight basis via Channel and Iris Threshold. Without it a white-disc/9-tap circular kernel is used. Supply with `--effect-input iris_shape=<image>`. |
| z_map | map | no | Optional depth map sampled nearest (resampled to the source grid) when z_mode is not Off. Without it, the Z Channel is read from the source. |

## Presets

`circle_fallback`, `star_shape`, `oval_anamorphic`, `auto_center_glow`, `screen_bloom`, `soft_focus_mix`, `z_focus_circle`, `iris_preview`.

## Defaults, approximations and limits

- The vendor documents 30 controls across 5 groups but no numeric defaults, ranges or internal kernel math. All numeric defaults, ranges and formulas above are clean-room choices.
- **Kernel approximation:** The vendor's arbitrary-shape lens convolution is approximated by a sparse 9-point kernel (center + 8 compass directions) sampled from the `iris_shape` image at matching directional coordinates. Fine shape features between those 9 directions, and map corners outside the inscribed direction circle, are not sampled. For best results use a centered, high-contrast shape image on black and tune `iris_threshold`. The fallback without a map is a uniform 9-tap circular blur, not a true disc convolution.
- **Auto center** uses only a 5-point probe of the shape map, not a full-image scan.
- **Omitted/simplified controls:** Z layer selection maps to the optional `z_map` input (source fallback); the vendor's Apply Mode list (27 modes) is reduced to 12 common modes; Prism/Host Mocha/PixelChooser/Compare controls are not part of this filter's documented list and are not declared. `show_iris_widget` and `gpu_rendering` are accepted host-only controls with no shader effect. Iris Offset X/Y and Apply Mix have no published units, so they use clean-room percent semantics.
- **Fuel / taps:** core loop is 9 nearest source taps (36 channel reads) plus, only when `iris_shape` is supplied, 9 nearest map probes (1-3 channel reads each depending on Channel). Auto Center adds 5 map probes. Z Map adds 4 reads (Smoothness 0) or 20 reads (5-tap cross). No bilinear or bicubic sampling. Early-outs avoid the kernel when radius < 0.25, Z weight is zero, Mix = 100%, or the map yields zero weight.
