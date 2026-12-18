# CC Light Burst 2.5

NinoCut MainFX effect `com.themikudev.mainfx.cc_light_burst_2_5` (After Effects 27.0.1 Cycore CC Light Burst 2.5, catalog `fx-native-cc-light-burst-2-5`).

CC Light Burst 2.5 makes the source layer appear to explode with light, radiating blurred light rays outward from a **Center** point. Adobe documents Center, Intensity, Ray Length, Burst (Straight, Fade, Center), Halo Alpha (off by default), Replace Colors (off by default) and Color (Supervised) but publishes no numeric defaults, tap counts or internal algorithm. NinoCut therefore implements a documented, fuel-bounded radial-tap model.

## Behavior

- **Coordinates:** `center` is a normalized vec2 converted to pixels `C = (center.x * width, center.y * height)`. Each pixel `P = (x, y)` samples along the radial line `Q(s) = C + (P - C) * s` with bilinear filtering and clamped addressing.
- **Taps (capped):** `N = clamp(round(2 + 14 * ray_length/100), 2, 16)`, so at most **16** bilinear taps per pixel. Ray Length 0 uses 2 taps that both sample the source itself (output is the source times Intensity).
- **Scale spans:** Let `L = clamp(ray_length, 0, 100) / 100` and `u = k / (N - 1)`, `k = 0..N-1`:
  - `Straight`: `s(u) = mix(1, max(0.02, 1 - L), u)`. Taps start at the pixel itself and walk inward toward the center with constant strength. Averaging them produces radial streaks that extend outward from bright sources.
  - `Fade`: the same scales as Straight, but sample weights are `w(u) = (1 - u)^1.5`. Inward samples (which represent light emitted farther away from the pixel) fade out, so rays weaken with distance from their source instead of streaking at constant strength.
  - `Center`: `s(u) = mix(max(0.02, 1 - L/2), 1 + L/2, u)` with equal weights. Samples lie symmetrically inside and outside the pixel's own radius, giving AE's "radiating in and out equally" zoom-burst look.
- **Accumulation:** The weighted average of the bilinear premultiplied RGBA samples is `(B_rgb, B_a)`. If `replace_colors` is off, the base premultiplied light is `(B_rgb, B_a)`. If on, the light color is the straight `color` RGB with its alpha component `color.a`, shaped by the burst alpha: `base_rgb = color.rgb * color.a * B_a`.
- **Intensity:** `I = clamp(intensity, 0, 10)`. Without Halo Alpha the output is `alpha = clamp(B_a * I, 0, 1)`, `rgb = clamp(base_rgb * I * src_a, 0, alpha)` where `src_a` is the source alpha at the pixel. With alpha acting as a light gel, partially transparent source areas tint the rays while opaque areas pass them at full strength.
- **Halo Alpha:** When enabled, rays cast through the silhouette of the alpha channel. The radial average alpha `B_a` differs from the pixel's own alpha only near alpha edges, so the gate `g = clamp(|src_a - B_a| * 2, 0, 1)` is zero on a completely opaque layer (`src_a = B_a = 1`) and on a completely transparent layer (`src_a = B_a = 0`), reproducing Adobe's documented "nothing shows" limitation. Output becomes `alpha = clamp(B_a * g * I, 0, 1)`, `rgb = clamp(base_rgb * I * g, 0, alpha)`.
- **Replace Colors:** Useful on material with alpha variance; the ray geometry and alpha coverage still come from the sampled burst, only the color is replaced.
- **Output:** RGBA8, source dimensions, premultiplied, clamped 0..1. Single shader, one loop of at most 16 taps (64 bilinear channel fetches per pixel), well inside the 200M fuel budget at 64x64.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center point of the light source in normalized layer coordinates (0..1 = layer width/height); rays radiate outward from here. |
| intensity | float | 1 | 0..10 (x) | Power (brightness multiplier) of the burst. Scales the accumulated premultiplied light and alpha; 0 gives a transparent frame, 1 is neutral radial light, values above 1 brighten. |
| ray_length | float | 50 | 0..100 (percent) | Length of the light rays (amount of radial blurring). 0 copies the source (times Intensity); 100 reaches all the way to a scale of 0.02 at the center. |
| burst | enum | "Straight" | Straight, Fade, Center | Straight: equal-weight radial samples from the pixel inward at constant strength. Fade: inward samples fade out with distance (weights (1-u)^1.5), so long rays fall off. Center: samples symmetrically in and out around the pixel (scales 1-L/2 .. 1+L/2), giving a zooming burst. |
| halo_alpha | bool | false | bool | Off: source alpha acts as a light gel tinting the burst. On: rays cast through the alpha silhouette using the radial alpha difference gate clamps(/src_a - burst_avg_a/*2, 0, 1); a completely opaque or completely transparent layer then shows nothing. |
| replace_colors | bool | false | bool | Off: rays keep colors sampled from the source layer. On: rays use the straight Color parameter (its alpha scales brightness) while the burst alpha shape stays. |
| color | color | "#ffffff" | color | Ray color used when Replace Colors is enabled. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| soft_burst | Balanced 16-tap straight radial burst at layer center. | center=[0.5,0.5], intensity=1.2, ray_length=40, burst="Straight", halo_alpha=false, replace_colors=false, color="#ffffff" |
| fade_streaks | Long off-center fading rays. | center=[0.35,0.4], intensity=1.6, ray_length=70, burst="Fade", halo_alpha=false, replace_colors=false, color="#ffffff" |
| center_zoom | Symmetric in-and-out zoom burst. | center=[0.5,0.5], intensity=1.3, ray_length=60, burst="Center", halo_alpha=false, replace_colors=false, color="#ffffff" |
| halo_gold | Gold recolored fading rays cast through the alpha silhouette. | center=[0.5,0.5], intensity=2, ray_length=65, burst="Fade", halo_alpha=true, replace_colors=true, color="#ffd98a" |
| neon_recolor | Cyan recolored straight rays from an off-center source. | center=[0.7,0.3], intensity=1.8, ray_length=55, burst="Straight", halo_alpha=false, replace_colors=true, color="#00e5ff" |

## Defaults and fidelity notes

Adobe does not publish numeric defaults for CC Light Burst 2.5. NinoCut defines: Center `[0.5, 0.5]`, Intensity `1` (0..10), Ray Length `50` (0..100 percent), Burst `Straight` (Straight, Fade, Center; the order used by the Cycore manual), Halo Alpha off, Replace Colors off, Color `#ffffff`. The tap count 2..16, the scale spans, the Fade weight `(1-u)^1.5` and the Halo Alpha difference gate are NinoCut's own closed-form design because Adobe's algorithm is undocumented. Adobe's manual lists "Color (Supervised)"; the parameter is named `color` here. AE's original supports 8/16-bpc (sources disagree on 32-bpc); NinoCut outputs RGBA8.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.cc_light_burst_2_5 `
  --effect-preset halo_gold --session-id <ID> --json
```

Animate Ray Length and Intensity for a flash that blooms and settles:

```json
{"ray_length":{"keyframes":[{"frame":0,"value":10},{"frame":12,"value":85},{"frame":40,"value":45}],"interpolation":"ease"},"intensity":{"keyframes":[{"frame":0,"value":0.5},{"frame":12,"value":2.2},{"frame":40,"value":1.1}],"interpolation":"ease"}}
```