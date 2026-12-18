# Key Cleaner

NinoCut MainFX effect `com.themikudev.mainfx.key_cleaner` (After Effects 27.0.1 Keying, catalog `fx-native-key-cleaner`).

Key Cleaner recovers alpha-channel detail from a scene that has already been keyed by a keying effect, including edge detail degraded by compression artifacts. In Adobe's documented workflow it is the middle effect of the three-effect chain **Keylight -> Key Cleaner -> Advanced Spill Suppressor**: the keyer is run with full RGB output (the equivalent of Keylight's Indeterminate Result), Key Cleaner restores/cleans alpha detail, and the spill suppressor removes foreground spill. When another keyer is used it must likewise output full RGB without its own spill suppression.

## After Effects reference and clean-room scope
After Effects 27.0.1 -> Keying -> Key Cleaner (catalog `fx-native-key-cleaner`). The consulted official sources document the effect's purpose, its place after the keyer and before Advanced Spill Suppressor, the recommendation to restrict it with a feathered effect mask when unwanted semi-transparency appears along edges that should be sharp, and the effect-list flags (8/16/32-bpc and multi-frame rendering yes, no GPU flag).

Adobe does **not** individually document Key Cleaner's controls, defaults or internal algorithm in the consulted sources. All parameters below are therefore **clean-room NinoCut controls** with deterministic, documented math chosen to implement the documented behavior (recording alpha detail, suppressing compression noise, cleaning/feathering the matte, decontaminating edge color). Values, ranges and defaults are NinoCut choices and do not claim to match unpublished After Effects internals.

## NinoCut implementation and formulas
- **Input/output:** premultiplied RGBA8 source (the output of a keyer) in/out, same dimensions. Two stages: pass `kc_core` (rgba32f) and the final shader. No extra inputs.
- **Straight color:** for alpha `a` and premultiplied `P`, `F = P / a` when `a > 0`, clamped 0..1; 0 when `a = 0`.
- **Bilateral analysis grid:** 9 bilinear samples on a 3x3 grid at radius `R = detail_radius` (clamped 0.5..8 px): `S_j = sample(x + gx*R, y + gy*R)`, gx,gy in {-1,0,1}. Spatial weight `s_j` is 1 for the center, 0.7 for the four cross neighbors and 0.5 for the four corners. Bilateral weight `w_j = s_j * exp(-(a_j - a)^2 / (2 * 0.12^2))`, with `2 * 0.12^2 = 0.0288`. The bilateral weighting preserves strong alpha edges while averaging compression noise.
- **Local mean and cleanup:** `mu = sum(w_j * a_j) / sum(w_j)`. `cleaned = mix(a, mu, compression_cleanup / 100)`.
- **Detail recovery:** high-pass residual `h = cleaned - mu`; `recovered = clamp(cleaned + (detail_recovery / 100) * h, 0, 1)`. With 100% detail recovery edge contrast around the local mean is doubled (factor 1 + detail/100); with 0% only cleanup remains. At 100% cleanup the cleaned alpha equals mu and the detail term is zero by construction.
- **Neighbor foreground color:** `F_nb = sum(w_j * a_j * P_j) / sum(w_j * a_j^2)` (opacity-squared weighting toward opaque edge neighbors), clamped 0..1; if the denominator is <= 0.00001 it falls back to the pixel's own straight color `F`. This is the local foreground color used for edge decontamination.
- **Core storage:** `kc_core` stores `(F_nb.r, F_nb.g, F_nb.b, recovered)`.
- **Edge feather:** when `edge_feather > 0`, the recovered alpha is sampled from `kc_core` at the center and four cross offsets (bilinear, clamped) at radius `edge_feather`: `a_f = 0.4*a_c + 0.15*(a_left + a_right + a_up + a_down)`. When 0, `a_f = a_c`.
- **Edge threshold (soft cutoff):** for threshold `t = edge_threshold` (0..0.5): if `t = 0` the step is disabled; otherwise `a_f <= t -> 0`, `a_f >= min(t + 0.1, 1) -> a_f`, and in between `a_f * smoothstep(t, min(t+0.1, 1), a_f)`. This removes low-opacity residue without hard-boosting larger alpha.
- **Alpha gamma:** `a_g = clamp(a_thresholded ^ (1 / max(alpha_gamma, 0.05)), 0, 1)`. Values above 1 lift semi-transparent detail; values below 1 deepen it.
- **Edge color recovery:** `k = (edge_color_recovery / 100) * (1 - a_g)`; straight foreground `F_out = mix(F, F_nb, k)`. Opaque pixels keep their own color; semi-transparent edges move toward the local opaque foreground color.
- **Premultiplied output and blend:** premultiplied cleaned result is `(F_out * a_g, a_g)`. `blend_with_original` mixes each premultiplied channel and alpha back toward the original source: `out = mix(cleaned_result, source_premult, blend/100)`.
- **View:** `Final Output` writes cleaned premultiplied RGBA; `Matte` writes the final cleaned alpha (after blend) as opaque grayscale `(A, A, A, 1)`.

## Alpha, color and limits
- Alpha is handled as straight alpha for filtering and then re-premultiplied; RGB and alpha both stay in 0..1. Fully transparent pixels stay transparent unless blending toward original.
- **Caps / approximations:** fixed 9 bilinear source taps in the core pass, up to 5 bilinear pass-alpha taps and 3 pass-RGB reads in the final shader (about 14-17 taps/pixel worst case), 2 passes total, no loops > 9 iterations, no buffers. The 3x3 grid is a fixed-stencil approximation of a variable-radius local filter; feather is a 5-tap cross, not a full Gaussian. No effect masks are available in the plugin (use external masks/feather in the host); HDR/32-bpc precision is approximated by RGBA8 output plus float internal pass.
- Deterministic per-pixel math; no noise or temporal dependence. A single-frame render uses only the current frame.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| detail_recovery | float | 60 | 0..100 (percent) | Amount of edge alpha detail re-emphasized after bilateral cleanup: recovered = cleaned + (detail_recovery/100) * (cleaned - local_mean). Clean-room control (AE does not individually document Key Cleaner controls). |
| detail_radius | float | 2 | 0.5..8 (pixels) | Radius of the fixed 3x3 bilateral analysis grid (0.5..8 px, capped for fuel). NinoCut default 2 px. |
| compression_cleanup | float | 40 | 0..100 (percent) | Blends the alpha toward the edge-preserving bilateral local mean (sigma 0.12) to suppress compression/block noise while keeping strong edges. 0 keeps raw alpha, 100 fully uses the bilateral mean. |
| edge_feather | float | 0 | 0..8 (pixels) | Optional 5-tap cross feather of the recovered alpha (center weight 0.4, four bilinear neighbors 0.15 each at this radius). 0 disables the extra pass sampling. Capped 0..8 px. |
| edge_threshold | float | 0.02 | 0..0.5 (alpha) | Soft cutoff that removes low-opacity residue: alpha <= threshold becomes 0 and alpha ramps with smoothstep over the next 0.1 of alpha up to itself. 0 disables the cutoff. |
| alpha_gamma | float | 1 | 0.2..4 (gamma) | Gamma applied to the cleaned alpha as alpha^(1/alpha_gamma); values above 1 lift semi-transparent edge detail, below 1 deepen it. |
| edge_color_recovery | float | 50 | 0..100 (percent) | Decontaminates semi-transparent edge straight color toward F_nb, the opacity-weighted straight color of the 3x3 neighborhood: mix(F, F_nb, strength * (1 - alpha)). |
| blend_with_original | float | 0 | 0..100 (percent) | 0 = fully cleaned result, 100 = original premultiplied source (alpha and RGB). |
| view | enum | "Final Output" | Final Output, Matte | Final Output writes the cleaned premultiplied RGBA; Matte writes the final cleaned alpha as opaque grayscale. |

## Presets
| Preset | Description |
| --- | --- |
| gentle_recovery | Mild alpha detail lift with light compression cleanup. |\n| compression_cleanup | Strong edge-preserving cleanup for blocky or noisy keyed alpha. |\n| compressed_hair_detail | High detail recovery with medium cleanup and a subtle feather for fine hair edges. |\n| soft_edges_feather | Feathered matte with moderate recovery and edge color decontamination. |\n| strong_detail_boost | Maximum detail recovery with short radius, stronger alpha gamma and color recovery. |\n| alpha_gamma_boost | Lifts semi-transparent alpha midtones for thin or wispy detail. |\n| matte_view | Inspect the cleaned recovered alpha as opaque grayscale. |\n| half_blend | 50/50 mix of cleaned result and original keyed source for conservative use. |

## Build
```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\key_cleaner' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\key_cleaner' --json
```

License MIT. Original NinoCut DSL v3 clean-room implementation.
