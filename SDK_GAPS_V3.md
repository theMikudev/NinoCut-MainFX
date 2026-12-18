# NinoCut MainFX — SDK 1.5.1 / Plugin v3 Gap and Skip Report

Date: 2026-12-18. Supersedes the v1.3 report in SDK_GAPS.md (kept as historical record).
Toolchain: NinoCut CLI 1.5.1, NinoCut plugin SDK 1.5.1 (Build.exe 1.5.1), manifest ninocut.plugin/v3, suite manifest ninocut.plugin-suite/v1.

## 1. Outcome

The repository uses the official suite layout: root marketplace.json (ninocut.plugin-suite/v1) plus one independently buildable project per effect under plugins/<slug>/ (marketplace.json v3, effect.ncut, plugin.wasm, README.md, SKILL.md).

Catalog totals (inventory/effects.json):

| Status | Count | Meaning |
| --- | --- | --- |
| implemented | 256 | Clean-room NinoCut plugin v3 projects ported from AE / third-party research docs, built with SDK 1.5.1, installed and rendered with NinoCut CLI 1.5.1. |
| skipped | 905 | Temporarily skipped ONLY where a real SDK/host gap blocks expression (native: 97; third-party: 808). Listed below with gap codes. |
| deferred | 0 | Clean-room 1:1 remake backlog still to port (native: 0; third-party: 0). Closed-source third-party effects are NOT skipped as proprietary. |
| pending | 0 | Catalog entries not yet audited. |
| total catalog | 1161 | 1,161 entries from AFTER_EFFECTS_EFFECT_CATALOG.md. |

Native After Effects 27.0.1 triage: **303 = 206 implemented + 97 skipped + 0 deferred**. Of the implementation set, 5 effects existed before (upgraded to v3) and 251 are new ports.
Third-party catalog: **858 = 50 implemented + 808 skipped + 0 deferred + 0 pending** (clean-room 1:1 remakes allowed; skipped only for true SDK/host gaps).

## 2. What SDK v3 unblocked

- Rich typed params: float, int, bool, enum, color, vec2/vec3/vec4, curve/gradient/lut/matrix/path (up to 256 params), keyframes and presets.
- Up to 16 extra inputs (image/matte/map/background/previous_frame/next_frame/data) and required second image inputs for transitions.
- Up to 8 passes, buffers, functions, loops/if, full math (trig, pow, exp, log, hypot, smoothstep, mod), deterministic hash/noise/fbm/worley.
- Bilinear/bicubic sampling with clamp/repeat/mirror addressing, previous/next frame sampling, and plugin SKILL.md files delivered via --get-skills.

## 3. Implemented effects (256)

### Adjust (8)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/sapphire_duotone | DuoTone | fx-sapphire-duotone | 10 | 6 | mask:matte |
| plugins/sapphire_gamma | Gamma | fx-sapphire-gamma | 20 | 8 | matte:matte |
| plugins/sapphire_huesatbright | HueSatBright | fx-sapphire-huesatbright | 10 | 9 | mask:matte |
| plugins/sapphire_invert | Invert | fx-sapphire-invert | 16 | 10 | mask:matte |
| plugins/sapphire_monochrome | Monochrome | fx-sapphire-monochrome | 9 | 8 | mask:matte |
| plugins/sapphire_threshold | Threshold | fx-sapphire-threshold | 11 | 6 | mask:matte |
| plugins/sapphire_tint | Tint | fx-sapphire-tint | 8 | 6 | matte:matte |
| plugins/sapphire_tritone | TriTone | fx-sapphire-tritone | 14 | 8 | mask:matte |

### BCC Blur (4)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/bcc_blur | BCC+ Blur | fx-bcc-bcc-blur-bcc-blur | 8 | 9 | — |
| plugins/bcc_channel_blur | BCC+ Channel Blur | fx-bcc-bcc-blur-bcc-channel-blur | 13 | 10 | matte:matte |
| plugins/bcc_directional_blur | BCC+ Directional Blur | fx-bcc-bcc-blur-bcc-directional-blur | 13 | 7 | — |
| plugins/bcc_radial_blur | BCC+ Radial Blur | fx-bcc-bcc-blur-bcc-radial-blur | 12 | 9 | — |

### BCC Color and Tone (8)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/bcc_brightness_contrast | BCC Brightness Contrast | fx-bcc-bcc-color-and-tone-bcc-brightness-contrast | 5 | 8 | matte:matte |
| plugins/bcc_color_balance | BCC Color Balance | fx-bcc-bcc-color-and-tone-bcc-color-balance | 5 | 6 | — |
| plugins/bcc_colorize | BCC Colorize | fx-bcc-bcc-color-and-tone-bcc-colorize | 6 | 8 | pixel_chooser:matte |
| plugins/bcc_hsl | BCC HSL | fx-bcc-bcc-color-and-tone-bcc-hsl | 6 | 8 | — |
| plugins/bcc_invert_solarize | BCC Invert Solarize | fx-bcc-bcc-color-and-tone-bcc-invert-solarize | 4 | 6 | — |
| plugins/bcc_levels_gamma | BCC Levels Gamma | fx-bcc-bcc-color-and-tone-bcc-levels-gamma | 7 | 10 | — |
| plugins/bcc_tritone | BCC Tritone | fx-bcc-bcc-color-and-tone-bcc-tritone | 10 | 7 | — |
| plugins/bcc_black_and_white | BCC+ Black and White | fx-bcc-bcc-color-and-tone-bcc-black-and-white | 6 | 8 | — |

### BCC Grads and Tints (4)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/bcc_color_gradient | BCC+ Color Gradient | fx-bcc-bcc-grads-and-tints-bcc-color-gradient | 15 | 7 | — |
| plugins/bcc_radial_tint | BCC+ Radial Tint | fx-bcc-bcc-grads-and-tints-bcc-radial-tint | 24 | 7 | — |
| plugins/bcc_sepia | BCC+ Sepia | fx-bcc-bcc-grads-and-tints-bcc-sepia | 15 | 11 | — |
| plugins/bcc_tint | BCC+ Tint | fx-bcc-bcc-grads-and-tints-bcc-tint | 19 | 7 | — |

### Blur & Sharpen (15)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/bilateral_blur | Bilateral Blur | fx-native-bilateral-blur | 3 | 9 | — |
| plugins/camera_lens_blur | Camera Lens Blur | fx-native-camera-lens-blur | 13 | 13 | depth:map |
| plugins/cc_cross_blur | CC Cross Blur | fx-native-cc-cross-blur | 4 | 7 | — |
| plugins/cc_radial_blur | CC Radial Blur | fx-native-cc-radial-blur | 4 | 8 | — |
| plugins/cc_radial_fast_blur | CC Radial Fast Blur | fx-native-cc-radial-fast-blur | 3 | 3 | — |
| plugins/cc_vector_blur | CC Vector Blur | fx-native-cc-vector-blur | 6 | 8 | map:map |
| plugins/channel_blur | Channel Blur | fx-native-channel-blur | 6 | 3 | — |
| plugins/compound_blur | Compound Blur | fx-native-compound-blur | 3 | 5 | map:map |
| plugins/directional_blur | Directional Blur | fx-native-directional-blur | 2 | 2 | — |
| plugins/fast_box_blur | Fast Box Blur | fx-native-fast-box-blur | 4 | 3 | — |
| plugins/gaussian_blur | Gaussian Blur | fx-native-gaussian-blur | 3 | 2 | — |
| plugins/radial_blur | Radial Blur | fx-native-radial-blur | 4 | 5 | — |
| plugins/sharpen | Sharpen | fx-native-sharpen | 1 | 2 | — |
| plugins/smart_blur | Smart Blur | fx-native-smart-blur | 3 | 6 | — |
| plugins/unsharp_mask | Unsharp Mask | fx-native-unsharp-mask | 3 | 3 | — |

### Blur+Sharpen (4)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/sapphire_blur | Blur | fx-sapphire-blur | 14 | 9 | matte:matte |
| plugins/sapphire_blurchannels | BlurChannels | fx-sapphire-blurchannels | 25 | 8 | matte:matte |
| plugins/sapphire_blurdirectional | BlurDirectional | fx-sapphire-blurdirectional | 20 | 8 | matte:matte |
| plugins/sapphire_sharpen | Sharpen | fx-sapphire-sharpen | 19 | 9 | matte:matte |

### Blurs and Glows (3)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/universe_blur | Blur | fx-rg-universe-blur | 5 | 5 | — |
| plugins/universe_bokeh | Bokeh | fx-rg-universe-bokeh | 13 | 8 | blur_map:map |
| plugins/universe_glow | Glow | fx-rg-universe-glow | 36 | 6 | — |

### Channel (12)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/arithmetic | Arithmetic | fx-native-arithmetic | 5 | 8 | — |
| plugins/blend | Blend | fx-native-blend | 3 | 7 | blend_with:image |
| plugins/calculations | Calculations | fx-native-calculations | 8 | 28 | second_layer:image |
| plugins/channel_combiner | Channel Combiner | fx-native-channel-combiner | 5 | 20 | second_layer:image |
| plugins/compound_arithmetic | Compound Arithmetic | fx-native-compound-arithmetic | 5 | 17 | second_source:image |
| plugins/invert | Invert | fx-native-invert | 2 | 2 | — |
| plugins/minimax | Minimax | fx-native-minimax | 3 | 6 | — |
| plugins/remove_color_matte | Remove Color Matting | fx-native-remove-color-matting | 2 | 4 | — |
| plugins/set_channels | Set Channels | fx-native-set-channels | 8 | 4 | red_source:image, green_source:image, blue_source:image, alpha_source:image |
| plugins/set_matte | Set Matte | fx-native-set-matte | 5 | 7 | matte:matte |
| plugins/shift_channels | Shift Channels | fx-native-shift-channels | 4 | 3 | — |
| plugins/solid_composite | Solid Composite | fx-native-solid-composite | 4 | 7 | — |

### Color Correction (26)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/black_white | Black & White | fx-native-black-white | 8 | 5 | — |
| plugins/brightness_contrast | Brightness & Contrast | fx-native-brightness-contrast | 2 | 2 | — |
| plugins/broadcast_colors | Broadcast Colors | fx-native-broadcast-colors | 3 | 7 | — |
| plugins/cc_color_neutralizer | CC Color Neutralizer | fx-native-cc-color-neutralizer | 17 | 7 | — |
| plugins/cc_color_offset | CC Color Offset | fx-native-cc-color-offset | 4 | 4 | — |
| plugins/cc_kernel | CC Kernel | fx-native-cc-kernel | 12 | 8 | — |
| plugins/cc_toner | CC Toner | fx-native-cc-toner | 7 | 2 | — |
| plugins/change_color | Change Color | fx-native-change-color | 9 | 5 | — |
| plugins/change_to_color | Change to Color | fx-native-change-to-color | 10 | 7 | — |
| plugins/channel_mixer | Channel Mixer | fx-native-channel-mixer | 13 | 2 | — |
| plugins/color_balance | Color Balance | fx-native-color-balance | 10 | 5 | — |
| plugins/color_balance_hls | Color Balance (HLS) | fx-native-color-balance-hls | 3 | 0 | — |
| plugins/colorama | Colorama | fx-native-colorama | 17 | 10 | add_phase:image, mask_layer:matte |
| plugins/curves | Curves | fx-native-curves | 4 | 6 | — |
| plugins/exposure | Exposure | fx-native-exposure | 13 | 0 | — |
| plugins/gamma_pedestal_gain | Gamma/Pedestal/Gain | fx-native-gamma-pedestal-gain | 13 | 0 | — |
| plugins/hue_saturation | Hue/Saturation | fx-native-hue-saturation | 25 | 3 | — |
| plugins/leave_color | Leave Color | fx-native-leave-color | 5 | 4 | — |
| plugins/levels | Levels | fx-native-levels | 8 | 7 | — |
| plugins/levels_individual_controls | Levels (Individual Controls) | fx-native-levels-individual-controls | 27 | 0 | — |
| plugins/photo_filter | Photo Filter | fx-native-photo-filter | 4 | 2 | — |
| plugins/selective_color | Selective Color | fx-native-selective-color | 6 | 8 | — |
| plugins/tint | Tint | fx-native-tint | 4 | 2 | — |
| plugins/tritone | Tritone | fx-native-tritone | 4 | 1 | — |
| plugins/vibrance | Vibrance | fx-native-vibrance | 2 | 2 | — |
| plugins/video_limiter | Video Limiter | fx-native-video-limiter | 6 | 5 | — |

### Distort (28)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/bezier_warp | Bezier Warp | fx-native-bezier-warp | 12 | 5 | — |
| plugins/bulge | Bulge | fx-native-bulge | 6 | 5 | — |
| plugins/cc_bend_it | CC Bend It | fx-native-cc-bend-it | 5 | 8 | — |
| plugins/cc_bender | CC Bender | fx-native-cc-bender | 5 | 8 | — |
| plugins/cc_blobbylize | CC Blobbylize | fx-native-cc-blobbylize | 15 | 11 | blob_layer:map |
| plugins/cc_flo_motion | CC Flo Motion | fx-native-cc-flo-motion | 8 | 7 | — |
| plugins/cc_griddler | CC Griddler | fx-native-cc-griddler | 5 | 8 | — |
| plugins/cc_lens | CC Lens | fx-native-cc-lens | 3 | 5 | — |
| plugins/cc_page_turn | CC Page Turn | fx-native-cc-page-turn | 9 | 8 | back:image |
| plugins/cc_power_pin | CC Power Pin | fx-native-cc-power-pin | 10 | 8 | — |
| plugins/cc_slant | CC Slant | fx-native-cc-slant | 6 | 6 | — |
| plugins/cc_smear | CC Smear | fx-native-cc-smear | 4 | 7 | — |
| plugins/cc_split | CC Split | fx-native-cc-split | 3 | 7 | — |
| plugins/cc_split_2 | CC Split 2 | fx-native-cc-split-2 | 6 | 8 | — |
| plugins/cc_tiler | CC Tiler | fx-native-cc-tiler | 3 | 7 | — |
| plugins/corner_pin | Corner Pin | fx-native-corner-pin | 4 | 4 | — |
| plugins/displacement_map | Displacement Map | fx-native-displacement-map | 5 | 6 | map:map |
| plugins/magnify | Magnify | fx-native-magnify | 10 | 6 | — |
| plugins/mirror | Mirror | fx-native-mirror | 2 | 2 | — |
| plugins/offset | Offset | fx-native-offset | 2 | 2 | — |
| plugins/optics_compensation | Optics Compensation | fx-native-optics-compensation | 6 | 5 | — |
| plugins/polar_coordinates | Polar Coordinates | fx-native-polar-coordinates | 2 | 3 | — |
| plugins/ripple | Ripple | fx-native-ripple | 7 | 5 | — |
| plugins/spherize | Spherize | fx-native-spherize | 3 | 5 | — |
| plugins/turbulent_displace | Turbulent Displace | fx-native-turbulent-displace | 11 | 8 | — |
| plugins/twirl | Twirl | fx-native-twirl | 3 | 2 | — |
| plugins/warp | Warp | fx-native-warp | 9 | 14 | — |
| plugins/wave_warp | Wave Warp | fx-native-wave-warp | 8 | 5 | — |

### Edge Effects (1)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/sapphire_edgedetect | EdgeDetect | fx-sapphire-edgedetect | 14 | 7 | mask:matte |

### Embossing (1)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/sapphire_emboss | Emboss | fx-sapphire-emboss | 17 | 12 | bumps:map, matte:matte |

### Generate (16)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/4_color_gradient | 4-Color Gradient | fx-native-4-color-gradient | 12 | 5 | — |
| plugins/advanced_lightning | Advanced Lightning | fx-native-advanced-lightning | 26 | 7 | — |
| plugins/beam | Beam | fx-native-beam | 10 | 5 | — |
| plugins/cc_light_burst_2_5 | CC Light Burst 2.5 | fx-native-cc-light-burst-2-5 | 7 | 5 | — |
| plugins/cc_light_rays | CC Light Rays | fx-native-cc-light-rays | 10 | 5 | — |
| plugins/cc_light_sweep | CC Light Sweep | fx-native-cc-light-sweep | 9 | 6 | — |
| plugins/cc_threads | CC Threads | fx-native-cc-threads | 8 | 6 | — |
| plugins/cell_pattern | Cell Pattern | fx-native-cell-pattern | 16 | 10 | — |
| plugins/checkerboard | Checkerboard | fx-native-checkerboard | 9 | 6 | — |
| plugins/circle | Circle | fx-native-circle | 8 | 6 | — |
| plugins/ellipse | Ellipse | fx-native-ellipse | 9 | 6 | — |
| plugins/eyedropper_fill | Eyedropper Fill | fx-native-eyedropper-fill | 5 | 7 | — |
| plugins/fractal | Fractal | fx-native-fractal | 18 | 9 | — |
| plugins/gradient_ramp | Gradient Ramp | fx-native-gradient-ramp | 7 | 2 | — |
| plugins/grid | Grid | fx-native-grid | 11 | 6 | — |
| plugins/lens_flare | Lens Flare | fx-native-lens-flare | 19 | 6 | — |

### Generators (1)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/universe_gradient_ramp | Gradient Ramp | fx-rg-universe-gradient-ramp | 17 | 9 | — |

### Glow Effects (4)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/sapphire_glow | Glow | fx-sapphire-glow | 28 | 9 | background:background, matte:matte |
| plugins/sapphire_glowaura | GlowAura | fx-sapphire-glowaura | 28 | 8 | background:background, matte:matte |
| plugins/sapphire_glowedges | GlowEdges | fx-sapphire-glowedges | 24 | 9 | background:image, matte:matte |
| plugins/sapphire_ultraglow | UltraGlow | fx-sapphire-ultraglow | 46 | 6 | background:background, matte:matte |

### Gradients, Grid & Shape (4)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/sapphire_gradient | Gradient | fx-sapphire-gradient | 30 | 8 | mask:matte |
| plugins/sapphire_gradientradial | GradientRadial | fx-sapphire-gradientradial | 32 | 12 | matte:matte |
| plugins/sapphire_grid | Grid | fx-sapphire-grid | 26 | 8 | mask:matte |
| plugins/sapphire_shape | Shape | fx-sapphire-shape | 22 | 6 | matte:matte |

### Immersive Video (10)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/vr_blur | VR Blur | fx-native-vr-blur | 4 | 6 | — |
| plugins/vr_chromatic_aberrations | VR Chromatic Aberrations | fx-native-vr-chromatic-aberrations | 9 | 6 | — |
| plugins/vr_color_gradients | VR Color Gradients | fx-native-vr-color-gradients | 16 | 7 | — |
| plugins/vr_de_noise | VR De-Noise | fx-native-vr-de-noise | 5 | 7 | — |
| plugins/vr_digital_glitch | VR Digital Glitch | fx-native-vr-digital-glitch | 30 | 8 | — |
| plugins/vr_fractal_noise | VR Fractal Noise | fx-native-vr-fractal-noise | 21 | 6 | — |
| plugins/vr_glow | VR Glow | fx-native-vr-glow | 9 | 6 | — |
| plugins/vr_plane_to_sphere | VR Plane to Sphere | fx-native-vr-plane-to-sphere | 12 | 8 | — |
| plugins/vr_rotate_sphere | VR Rotate Sphere | fx-native-vr-rotate-sphere | 7 | 8 | — |
| plugins/vr_sharpen | VR Sharpen | fx-native-vr-sharpen | 4 | 6 | — |

### Keying (10)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/advanced_spill_suppressor | Advanced Spill Suppressor | fx-native-advanced-spill-suppressor | 3 | 6 | — |
| plugins/cc_simple_wire_removal | CC Simple Wire Removal | fx-native-cc-simple-wire-removal | 7 | 9 | previous:previous_frame, next:next_frame |
| plugins/color_difference_key | Color Difference Key | fx-native-color-difference-key | 11 | 8 | — |
| plugins/color_range | Color Range | fx-native-color-range | 11 | 8 | — |
| plugins/difference_matte | Difference Matte | fx-native-difference-matte | 5 | 5 | difference:image |
| plugins/extract | Extract | fx-native-extract | 5 | 3 | — |
| plugins/key_cleaner | Key Cleaner | fx-native-key-cleaner | 9 | 8 | — |
| plugins/keylight_1_2 | Keylight (1.2) | fx-native-keylight-1-2 | 14 | 8 | — |
| plugins/linear_color_key | Linear Color Key | fx-native-linear-color-key | 6 | 7 | — |
| plugins/unmult | Unmult | fx-native-unmult | 6 | 6 | — |

### Matte (4)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/matte_choker | Matte Choker | fx-native-matte-choker | 8 | 8 | — |
| plugins/refine_hard_matte | Refine Hard Matte | fx-native-refine-hard-matte | 12 | 7 | previous:previous_frame, next:next_frame |
| plugins/refine_soft_matte | Refine Soft Matte | fx-native-refine-soft-matte | 17 | 7 | previous:previous_frame, next:next_frame |
| plugins/simple_choker | Simple Choker | fx-native-simple-choker | 2 | 5 | — |

### Noise & Grain (13)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/add_grain | Add Grain | fx-native-add-grain | 34 | 13 | matte:matte |
| plugins/curl_noise | Curl Noise | fx-native-curl-noise | 29 | 11 | other_layer:image |
| plugins/dust_and_scratches | Dust & Scratches | fx-native-dust-scratches | 2 | 9 | — |
| plugins/fractal_noise | Fractal Noise | fx-native-fractal-noise | 25 | 12 | — |
| plugins/match_grain | Match Grain | fx-native-match-grain | 36 | 13 | noise_source:image, matte:matte |
| plugins/median | Median | fx-native-median | 1 | 5 | — |
| plugins/median_legacy | Median (Legacy) | fx-native-median-legacy | 2 | 6 | — |
| plugins/noise | Noise | fx-native-noise | 3 | 2 | — |
| plugins/noise_alpha | Noise Alpha | fx-native-noise-alpha | 8 | 6 | — |
| plugins/noise_hls | Noise HLS | fx-native-noise-hls | 6 | 6 | — |
| plugins/noise_hls_auto | Noise HLS Auto | fx-native-noise-hls-auto | 6 | 8 | — |
| plugins/remove_grain | Remove Grain | fx-native-remove-grain | 38 | 8 | mask:matte, previous_frame:previous_frame, next_frame:next_frame |
| plugins/turbulent_noise | Turbulent Noise | fx-native-turbulent-noise | 21 | 10 | — |

### Obsolete (8)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/basic_3d | Basic 3D | fx-native-basic-3d | 5 | 10 | — |
| plugins/color_key | Color Key | fx-native-color-key | 4 | 3 | — |
| plugins/fast_blur | Fast Blur | fx-native-fast-blur | 3 | 4 | — |
| plugins/gaussian_blur_legacy | Gaussian Blur (Legacy) | fx-native-gaussian-blur-legacy | 3 | 5 | — |
| plugins/lightning | Lightning | fx-native-lightning | 26 | 6 | — |
| plugins/luma_key | Luma Key | fx-native-luma-key | 5 | 3 | — |
| plugins/reduce_interlace_flicker | Reduce Interlace Flicker | fx-native-reduce-interlace-flicker | 1 | 4 | — |
| plugins/spill_suppressor | Spill Suppressor | fx-native-spill-suppressor | 4 | 6 | — |

### Other Stylize (5)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/sapphire_bandpass | BandPass | fx-sapphire-bandpass | 13 | 8 | mask:matte |
| plugins/sapphire_mosaic | Mosaic | fx-sapphire-mosaic | 16 | 7 | matte:matte |
| plugins/sapphire_scanlines | ScanLines | fx-sapphire-scanlines | 20 | 7 | mask:matte |
| plugins/sapphire_solarize | Solarize | fx-sapphire-solarize | 9 | 6 | mask:matte |
| plugins/sapphire_zebrafy | Zebrafy | fx-sapphire-zebrafy | 15 | 8 | mask:matte |

### Perspective (8)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/3d_glasses | 3D Glasses | fx-native-3d-glasses | 6 | 10 | right:image |
| plugins/bevel_alpha | Bevel Alpha | fx-native-bevel-alpha | 7 | 6 | — |
| plugins/bevel_edges | Bevel Edges | fx-native-bevel-edges | 7 | 6 | — |
| plugins/cc_cylinder | CC Cylinder | fx-native-cc-cylinder | 17 | 9 | — |
| plugins/cc_sphere | CC Sphere | fx-native-cc-sphere | 18 | 10 | reflection:map |
| plugins/cc_spotlight | CC Spotlight | fx-native-cc-spotlight | 9 | 10 | gel:map |
| plugins/drop_shadow | Drop Shadow | fx-native-drop-shadow | 6 | 3 | — |
| plugins/radial_shadow | Radial Shadow | fx-native-radial-shadow | 9 | 7 | — |

### Simulation (12)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/card_dance | Card Dance | fx-native-card-dance | 53 | 6 | gradient1:map, gradient2:map, back:image |
| plugins/caustics | Caustics | fx-native-caustics | 26 | 6 | bottom:image, water_surface:map, sky:image |
| plugins/cc_ball_action | CC Ball Action | fx-native-cc-ball-action | 12 | 8 | — |
| plugins/cc_bubbles | CC Bubbles | fx-native-cc-bubbles | 7 | 8 | — |
| plugins/cc_drizzle | CC Drizzle | fx-native-cc-drizzle | 18 | 7 | — |
| plugins/cc_hair | CC Hair | fx-native-cc-hair | 18 | 7 | hairfall_map:map |
| plugins/cc_pixel_polly | CC Pixel Polly | fx-native-cc-pixel-polly | 9 | 6 | — |
| plugins/cc_rainfall | CC Rainfall | fx-native-cc-rainfall | 19 | 6 | — |
| plugins/cc_scatterize | CC Scatterize | fx-native-cc-scatterize | 4 | 8 | — |
| plugins/cc_snowfall | CC Snowfall | fx-native-cc-snowfall | 26 | 6 | — |
| plugins/cc_star_burst | CC Star Burst | fx-native-cc-star-burst | 7 | 6 | — |
| plugins/shatter | Shatter | fx-native-shatter | 59 | 7 | custom_map:map, gradient_layer:map, front_layer:image, side_layer:image, back_layer:image |

### Stylize (26)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/brush_strokes | Brush Strokes | fx-native-brush-strokes | 7 | 7 | — |
| plugins/cartoon | Cartoon | fx-native-cartoon | 12 | 6 | — |
| plugins/cc_block_load | CC Block Load | fx-native-cc-block-load | 4 | 8 | — |
| plugins/cc_burn_film | CC Burn Film | fx-native-cc-burn-film | 9 | 7 | — |
| plugins/cc_glass | CC Glass | fx-native-cc-glass | 16 | 10 | bump:map |
| plugins/cc_hextile | CC HexTile | fx-native-cc-hextile | 6 | 9 | — |
| plugins/cc_kaleida | CC Kaleida | fx-native-cc-kaleida | 5 | 11 | — |
| plugins/cc_mr_smoothie | CC Mr. Smoothie | fx-native-cc-mr-smoothie | 6 | 10 | layer:map |
| plugins/cc_plastic | CC Plastic | fx-native-cc-plastic | 19 | 11 | bump:map |
| plugins/cc_repetile | CC RepeTile | fx-native-cc-repetile | 6 | 19 | — |
| plugins/cc_threshold | CC Threshold | fx-native-cc-threshold | 4 | 0 | — |
| plugins/cc_threshold_rgb | CC Threshold RGB | fx-native-cc-threshold-rgb | 7 | 0 | — |
| plugins/cc_vignette | CC Vignette | fx-native-cc-vignette | 4 | 5 | — |
| plugins/color_emboss | Color Emboss | fx-native-color-emboss | 4 | 2 | — |
| plugins/contour_paint | Contour Paint | fx-native-contour-paint | 23 | 9 | edge_map:map |
| plugins/emboss | Emboss | fx-native-emboss | 4 | 2 | — |
| plugins/find_edges | Find Edges | fx-native-find-edges | 2 | 2 | — |
| plugins/glow | Glow | fx-native-glow | 14 | 3 | — |
| plugins/mosaic | Mosaic | fx-native-mosaic | 3 | 2 | — |
| plugins/motion_tile | Motion Tile | fx-native-motion-tile | 8 | 5 | — |
| plugins/posterize | Posterize | fx-native-posterize | 1 | 2 | — |
| plugins/roughen_edges | Roughen Edges | fx-native-roughen-edges | 15 | 5 | — |
| plugins/scatter | Scatter | fx-native-scatter | 4 | 10 | — |
| plugins/strobe_light | Strobe Light | fx-native-strobe-light | 8 | 5 | — |
| plugins/texturize | Texturize | fx-native-texturize | 4 | 10 | texture:image |
| plugins/threshold | Threshold | fx-native-threshold | 1 | 3 | — |

### third-party (3)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/filmconvert_halation | Halation | fx-filmconvert-halation | 8 | 5 | — |
| plugins/filmconvert_hazy | Hazy | fx-filmconvert-hazy | 5 | 5 | — |
| plugins/filmconvert_nitrate | Nitrate | fx-filmconvert-nitrate | 22 | 6 | — |

### Transition (17)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/block_dissolve | Block Dissolve | fx-native-block-dissolve | 3 | 3 | to:image |
| plugins/card_wipe | Card Wipe | fx-native-card-wipe | 15 | 6 | to:image |
| plugins/cc_glass_wipe | CC Glass Wipe | fx-native-cc-glass-wipe | 3 | 5 | to:image, gradient:map |
| plugins/cc_grid_wipe | CC Grid Wipe | fx-native-cc-grid-wipe | 7 | 5 | to:image |
| plugins/cc_image_wipe | CC Image Wipe | fx-native-cc-image-wipe | 6 | 6 | to:image, layer:map |
| plugins/cc_jaws | CC Jaws | fx-native-cc-jaws | 7 | 7 | to:image |
| plugins/cc_light_wipe | CC Light Wipe | fx-native-cc-light-wipe | 8 | 5 | to:image |
| plugins/cc_line_sweep | CC Line Sweep | fx-native-cc-line-sweep | 5 | 5 | to:image |
| plugins/cc_radial_scalewipe | CC Radial ScaleWipe | fx-native-cc-radial-scalewipe | 3 | 5 | to:image |
| plugins/cc_scale_wipe | CC Scale Wipe | fx-native-cc-scale-wipe | 3 | 5 | to:image |
| plugins/cc_twister | CC Twister | fx-native-cc-twister | 8 | 5 | to:image |
| plugins/cc_warpomatic | CC WarpoMatic | fx-native-cc-warpomatic | 6 | 6 | to:image |
| plugins/gradient_wipe | Gradient Wipe | fx-native-gradient-wipe | 6 | 5 | to:image, gradient:map |
| plugins/iris_wipe | Iris Wipe | fx-native-iris-wipe | 5 | 3 | to:image |
| plugins/linear_wipe | Linear Wipe | fx-native-linear-wipe | 3 | 3 | to:image |
| plugins/radial_wipe | Radial Wipe | fx-native-radial-wipe | 5 | 2 | to:image |
| plugins/venetian_blinds | Venetian Blinds | fx-native-venetian-blinds | 3 | 3 | to:image |

### Utility (1)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/cineon_converter | Cineon Converter | fx-native-cineon-converter | 7 | 6 | — |

## 4. Skipped — native After Effects (97)

Gap codes may co-occur on one effect. Definitions:

| Gap code | Effects | What is missing |
| --- | --- | --- |
| AUDIO-ABI | 16 | Audio sample/DSP processing; v3 has no audio buffers or audio ABI. |
| HOST-MASK-PATH | 12 | Needs host layer masks / animated mask paths (or mask-mode combinations) selected inside the effect; v3 path params are static, <=64 points and not host masks. |
| 3D-CHANNEL-EXR | 8 | Reads auxiliary 3D/EXR channels (Z-depth, Object/Material ID, normals, Cryptomatte and ProEXR metadata) unavailable to v3, whose inputs are RGBA8 only. |
| HOST-EXPRESSION | 8 | Non-image Expression Controls controller consumed by host expressions on other properties; v3 effects only transform pixels and cannot expose linked controls. |
| MULTI-FRAME-HISTORY | 7 | Needs arbitrary neighbouring/reference frames beyond the declared nearest +/-1 previous_frame/next_frame inputs (temporal smoothing, pivot frames, multi-frame windows). |
| SIMULATION-STATEFUL | 7 | Needs persistent simulation state across frames. |
| GLOBAL-STATS | 6 | Needs frame-wide or cross-pixel reduction/statistics (histogram, percentile, mean, clustering) that independent per-pixel passes cannot compute. |
| FONT-TEXT | 5 | Requires font glyph rasterization/text layout (AE fonts/styles); v3 has no fonts or text rasterizer. |
| OCIO-ENGINE | 5 | Needs OpenColorIO config-driven transforms/looks and/or external .ccc/.cube files. |
| TEMPORAL-FRAME-FETCH | 5 | Needs arbitrary past/future frame sampling or another layer time-offset frame beyond nearest +/-1 prev/next inputs. |
| HOST-TRACKING | 4 | Host-level motion/planar tracking, camera solve, stabilization or external roto/tracking data. |
| OPTICAL-FLOW | 4 | Needs dense optical-flow/motion-vector estimation across frames. |
| OUTPUT-DIMENSIONS | 4 | Needs output/layer-bounds growth or changed output dimensions/layout; host ABI renders same-size layers and does not grow bounds. |
| PARAM-HISTORY | 4 | Needs past animated parameter/brush keyframe history over a trailing time window (pulse waveform, painted brush path), unavailable in the per-frame ABI. |
| EXTERNAL-DATA | 3 | Needs user-selected external files/formats (3D LUT .cube/.3dl, Photoshop .acv arbitrary map, Lumetri Looks) not representable by v3 params/inputs. |
| HDR-INPUT | 3 | Needs >1.0 float/HDR source values; v3 implicit source and image inputs are RGBA8 premultiplied (rgba32f applies only to passes/output). |
| HOST-MOTION-BLUR | 3 | Needs host subframe/intermediate motion-blur sampling or synthesized motion-vector subframes. |
| CONTOUR-TRACE | 1 | Needs ordered connected contour/edge-chain tracing along pixel topology. |
| EXTERNAL-RENDER-ENGINE | 1 | Depends on an external proprietary render engine/scene format (Cinema 4D / CineRender, Live Link). |
| FLOOD-FILL | 1 | Needs seed-based connected-region flood fill / region growing across pixels. |
| HOST-3D-CAMERA | 1 | Needs active host composition 3D camera transform/lighting linkage (e.g. CC Environment viewed through an AE comp camera). |
| HOST-BRUSH-MESH | 1 | Needs interactive brush-painted distortion mesh/freeze data stored in host effect UI state. |
| HOST-STACK-INPUT | 1 | Needs access to the layer original source before preceding stacked effects (effect-stack linkage). |
| HOST-TIME-REMAPPING | 1 | Host-level frame-rate/time sampling control of the layer and upstream stack. |
| ICC-PROFILE | 1 | Needs ICC profile parsing/color-management transform engine (embedded profiles, rendering intents, black-point compensation). |
| LEGACY-HOST-DATA | 1 | Requires legacy host/plugin data whose generating pipeline no longer exists (legacy Mocha shape paste data). |
| MESH-GRID-DATA | 1 | Needs host interactive mesh-editor data (up to 31x31 Bezier patch grid with animatable vertices/tangents) exceeding v3 param limits. |
| ML-UPSCALE | 1 | Relies on a proprietary/ML detail-preserving upscale model. |
| PARAM-COMPLEX | 1 | Documented gap. |

### 3D Channel (8)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| 3D Channel Extract | fx-native-3d-channel-extract | 3D-CHANNEL-EXR | Reads Z-depth/ID/normal/UV/coverage auxiliary channels from RLA/RPF/EXR footage; v3 only sees RGBA8 layers. |
| Cryptomatte | fx-native-cryptomatte | 3D-CHANNEL-EXR | Needs Cryptomatte ID-pass layers and EXR metadata strings plus comp-view object click-picking; no EXR metadata/channel access. |
| Depth Matte | fx-native-depth-matte | 3D-CHANNEL-EXR | Slices geometry using depth from the auxiliary Z channel of 3D image sequences; RGBA inputs carry no depth channel. |
| Depth of Field | fx-native-depth-of-field | 3D-CHANNEL-EXR | Defocus driven by the auxiliary depth channel of imported 3D renders; depth channel unavailable to v3. |
| EXtractoR | fx-native-extractor | 3D-CHANNEL-EXR | fnord ProEXR plugin copying arbitrary floating-point EXR layers/channels into RGBA directly from footage; needs EXR channel access. |
| Fog 3D | fx-native-fog-3d | 3D-CHANNEL-EXR | Depth-based fog using the auxiliary depth channel (optional gradient layer); no auxiliary channel access. |
| ID Matte | fx-native-id-matte | 3D-CHANNEL-EXR | Isolates via Object/Material ID and coverage auxiliary channels of RLA/RPF/EXR; unavailable. |
| IDentifier | fx-native-identifier | 3D-CHANNEL-EXR | fnord ProEXR plugin extracting non-image OpenEXR ID channels (Object/Material IDs) as colors/luma/alpha/raw; unavailable. |

### Audio (14)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Backwards | fx-native-backwards | AUDIO-ABI | Reverses layer audio waveform with channel swap; audio-only, v3 has no audio buffers. |
| Bass & Treble | fx-native-bass-treble | AUDIO-ABI | Audio tone shaping (low/high frequency boost/cut); audio-only DSP, no audio ABI. |
| Compressor | fx-native-compressor | AUDIO-ABI | Dynamics compression with attack/release/makeup gain; audio-only DSP, no audio ABI. |
| De-esser | fx-native-de-esser | AUDIO-ABI | Sibilance-band attenuation on audio; audio-only DSP, no audio ABI. |
| Delay | fx-native-delay | AUDIO-ABI | Audio delay/echo effect; audio-only DSP, no audio ABI. |
| Distortion | fx-native-distortion | AUDIO-ABI | Audio waveshaping distortion; audio-only DSP, no audio ABI. |
| Flange & Chorus | fx-native-flange-chorus | AUDIO-ABI | Audio modulation/flanging/chorus; audio-only DSP, no audio ABI. |
| Gate | fx-native-gate | AUDIO-ABI | Audio noise gate; audio-only DSP, no audio ABI. |
| High-Low Pass | fx-native-high-low-pass | AUDIO-ABI | Audio high-pass/low-pass filtering; audio-only DSP, no audio ABI. |
| Modulator | fx-native-modulator | AUDIO-ABI | Audio modulation effect; audio-only DSP, no audio ABI. |
| Parametric EQ | fx-native-parametric-eq | AUDIO-ABI | Multi-band parametric equalizer; audio-only DSP, no audio ABI. |
| Reverb | fx-native-reverb | AUDIO-ABI | Audio reverberation; audio-only DSP, no audio ABI. |
| Stereo Mixer | fx-native-stereo-mixer | AUDIO-ABI | Stereo channel level/pan mixing; audio-only DSP, no audio ABI. |
| Tone | fx-native-tone | AUDIO-ABI | Audio tone generator/filter; audio-only DSP, no audio ABI. |

### Blur & Sharpen (1)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Camera-Shake Deblur | fx-native-camera-shake-deblur | MULTI-FRAME-HISTORY, OPTICAL-FLOW | Finds sharp frames around each blurry frame over Blur Duration and reconstructs via optical-flow warping. |

### Boris FX Mocha (1)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Mocha AE | fx-native-mocha-ae | HOST-TRACKING | Planar tracker/spline roto GUI exporting Corner Pin/Transform/Mask track data; host-level tracking tool. |

### Channel (1)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| CC Composite | fx-native-cc-composite | HOST-STACK-INPUT | Composites preceding stacked effects' result with the layer's original pre-effect source using AE transfer modes; v3 effect only receives current input, not original layer. |

### CINEMA 4D (1)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| CINEWARE | fx-native-cineware | EXTERNAL-RENDER-ENGINE | Renders .c4d/CineRender scenes via Maxon Cinema 4D engine with Live Link, cameras, takes and multi-pass; proprietary external renderer. |

### Color Correction (14)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Auto Color | fx-native-auto-color | GLOBAL-STATS, MULTI-FRAME-HISTORY | Auto black/white clipping, midtone snapping and temporal smoothing/scene detect need frame-wide histogram and adjacent-frame analysis. |
| Auto Contrast | fx-native-auto-contrast | GLOBAL-STATS, MULTI-FRAME-HISTORY | Frame-wide min/max mapping plus temporal smoothing/scene detect across adjacent frames. |
| Auto Levels | fx-native-auto-levels | GLOBAL-STATS, MULTI-FRAME-HISTORY | Per-channel frame-wide histogram mapping with temporal smoothing/scene detect across adjacent frames. |
| Color Link | fx-native-color-link | GLOBAL-STATS | Colorizes layer with average pixel value of a source layer; needs cross-pixel mean reduction over another layer. |
| Color Stabilizer | fx-native-color-stabilizer | MULTI-FRAME-HISTORY | Samples 1-3 points on a pivot frame and stabilizes later frames against it; needs pivot/reference frame and temporal window. |
| Equalize | fx-native-equalize | GLOBAL-STATS | Histogram equalization/redistribution across the whole frame (excluding alpha 0); needs global histogram. |
| Lumetri Color | fx-native-lumetri-color | EXTERNAL-DATA, PARAM-COMPLEX | Lumetri Color depends on host color-engine/external Lumetri Looks (.look/.cube) files and 2D curve/color-wheel editors not representable by v3 params/passes; temporarily skipped pending SDK external-data/color-management input. |
| OCIO CDL Transform | fx-native-ocio-cdl-transform | OCIO-ENGINE | Applies a CDL node from an external .ccc collection selected by ccc-id via OpenColorIO. |
| OCIO Color Space Transform | fx-native-ocio-color-space-transform | OCIO-ENGINE | Applies arbitrary config-driven OpenColorIO color-space transforms. |
| OCIO Display Transform | fx-native-ocio-display-transform | OCIO-ENGINE | Applies OCIO display device/view transforms populated from the project OCIO config. |
| OCIO File Transform | fx-native-ocio-file-transform | OCIO-ENGINE | Applies an external LUT/CDL via OpenColorIO engine; external file and OCIO config dependency. |
| OCIO Look Transform | fx-native-ocio-look-transform | OCIO-ENGINE | Applies a config-defined OpenColorIO Look between color spaces. |
| PS Arbitrary Map | fx-native-ps-arbitrary-map | EXTERNAL-DATA | Loads a Photoshop .acv arbitrary map file and cycles phase; external legacy map file/datatype unavailable. |
| Shadow/Highlight | fx-native-shadow-highlight | GLOBAL-STATS, MULTI-FRAME-HISTORY | Auto Amounts, Temporal Smoothing and Scene Detect need frame-wide analysis and adjacent-frame history; manual spatial mode alone would be expressible. |

### Distort (9)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| CC Ripple Pulse | fx-native-cc-ripple-pulse | PARAM-HISTORY | Ripples span past Time Span of animated Pulse Level keyframes; per-frame ABI lacks historical parameter waveform. |
| Detail-preserving Upscale | fx-native-detail-preserving-upscale | OUTPUT-DIMENSIONS, ML-UPSCALE | Requires upscaled output/layer-bounds growth plus a proprietary ML/detail-preserving upscale model; host ABI renders same-size layers and cannot grow bounds; skipped pending SDK output-dimension API. |
| Liquify | fx-native-liquify | HOST-BRUSH-MESH, HOST-MASK-PATH | Interactive brush-painted distortion mesh with reconstruction tools and freeze-area mask; host brush/mesh UI data not expressible as params. |
| Mesh Warp | fx-native-mesh-warp | MESH-GRID-DATA | Up to 31x31 Bezier patch mesh edited interactively with per-vertex tangents; exceeds v3 param limits. |
| Reshape | fx-native-reshape | HOST-MASK-PATH | Morphs between source/destination/boundary masks on the layer with correspondence pairs; needs host mask selection. |
| Rolling Shutter Repair | fx-native-rolling-shutter-repair | MULTI-FRAME-HISTORY, OPTICAL-FLOW | Unwarps rolling-shutter frames using optical-flow/pixel-motion retiming or sparse tracking across frames. |
| Smear | fx-native-smear | HOST-MASK-PATH | Drags a closed source mask to an offset with boundary mask protection; requires host layer masks. |
| Transform | fx-native-transform | HOST-MOTION-BLUR | Spatial controls are expressible, but the required independent Shutter Angle motion blur needs host subframe sampling across the shutter interval, which the per-frame v3 ABI does not provide; skipped pending SDK motion-blur subframe sampling. |
| Warp Stabilizer | fx-native-warp-stabilizer | HOST-TRACKING | Analyzes and stabilizes camera motion/rolling shutter and auto-scales/crops across the clip; host tracking solver. |

### Expression Controls (8)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| 3D Point Control | fx-native-3d-point-control | HOST-EXPRESSION | Supplies a 3D point value referenced by host expressions; not a pixel effect and cannot expose expression-linked controls. |
| Angle Control | fx-native-angle-control | HOST-EXPRESSION | Supplies an angle value to host expressions; no host expression linkage in v3. |
| Checkbox Control | fx-native-checkbox-control | HOST-EXPRESSION | Supplies a boolean switch to host expressions; no host expression linkage in v3. |
| Color Control | fx-native-color-control | HOST-EXPRESSION | Supplies a color value to host expressions; no host expression linkage in v3. |
| Dropdown Menu Control | fx-native-dropdown-menu-control | HOST-EXPRESSION | Supplies a menu index to host expressions; no host expression linkage in v3. |
| Layer Control | fx-native-layer-control | HOST-EXPRESSION | Supplies another layer reference to host expressions; no host layer/expression linkage in v3. |
| Point Control | fx-native-point-control | HOST-EXPRESSION | Supplies a 2D point value to host expressions; no host expression linkage in v3. |
| Slider Control | fx-native-slider-control | HOST-EXPRESSION | Supplies a numeric slider value to host expressions; no host expression linkage in v3. |

### Generate (10)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Audio Spectrum | fx-native-audio-spectrum | AUDIO-ABI, HOST-MASK-PATH | Displays audio frequency-band spectrum from layer audio, optionally along a mask path; needs audio buffers. |
| Audio Waveform | fx-native-audio-waveform | AUDIO-ABI, HOST-MASK-PATH | Displays audio waveform from layer audio, optionally along a mask path; needs audio buffers. |
| CC Glue Gun | fx-native-cc-glue-gun | PARAM-HISTORY | Deposits blobby paint along animated Brush Position keyframe path with Time Span lifespan; needs historical keyframed brush path. |
| Fill | fx-native-fill | HOST-MASK-PATH | Fills the layer's host masks with a color; v3 cannot read layer masks and static path params cannot replicate animated mask sets. |
| Paint Bucket | fx-native-paint-bucket | FLOOD-FILL | Seed-based flood fill grows across connected matching pixels; sequential region connectivity cannot be computed by independent per-pixel passes. |
| Radio Waves | fx-native-radio-waves | SIMULATION-STATEFUL, PARAM-HISTORY, HOST-MASK-PATH | Emits wave strokes born over time with birth-snapshotted parameters/lifespan and optional mask-based wave shapes. |
| Scribble | fx-native-scribble | HOST-MASK-PATH | Fills/strokes closed layer masks with zigzag hand-drawn scribble paths; needs host masks. |
| Stroke | fx-native-stroke | HOST-MASK-PATH | Strokes layer mask paths with brush hardness/spacing/paint style; needs host masks (static 64-point path params insufficient for mask stacks). |
| Vegas | fx-native-vegas | CONTOUR-TRACE, HOST-MASK-PATH | Places running-light strokes along ordered image contours or mask/path; needs connected contour tracing and host masks. |
| Write-on | fx-native-write-on | PARAM-HISTORY | Deposits brush marks along animated Brush Position with stroke/brush lifetime history tied to past keyframes. |

### Immersive Video (2)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| VR Converter | fx-native-vr-converter | OUTPUT-DIMENSIONS | Converts between 2D/equirectangular/cubic/spherical formats with different output layouts/canvas shapes; host cannot change output dimensions/layout. |
| VR Sphere to Plane | fx-native-vr-sphere-to-plane | OUTPUT-DIMENSIONS | Renders flat 2D view from 360 sphere with user-set Output Frame Width and Output Frame Ratio; requires custom output dimensions that host does not support. |

### Keying (1)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Inner/Outer Key | fx-native-inner-outer-key | HOST-MASK-PATH | Uses foreground/background/additional/cleanup layer masks to extract matte and decontaminate edges; needs host masks. |

### Matte (1)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Mocha shape | fx-native-mocha-shape | HOST-TRACKING, LEGACY-HOST-DATA | Obsolete plugin rendering Mocha roto/shape data into mattes; depends on external Mocha tracking/roto data. |

### Obsolete (2)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Basic Text | fx-native-basic-text | FONT-TEXT | Places styled AE text onto a layer; no font rasterizer or text layout in v3. |
| Path Text | fx-native-path-text | FONT-TEXT, HOST-MASK-PATH | Styled text on Bezier/circle/line/custom mask path with per-character reveal/jitter; needs fonts and host custom paths. |

### Perspective (2)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| 3D Camera Tracker | fx-native-3d-camera-tracker | HOST-TRACKING | Background analysis/solve of 3D camera and track points from footage; host-level tracking solver. |
| CC Environment | fx-native-cc-environment | HOST-3D-CAMERA | Maps spherical/light-probe/cross environment viewed through an active host After Effects composition camera; v3 has no host camera transform. |

### Simulation (6)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| CC Mr. Mercury | fx-native-cc-mr-mercury | SIMULATION-STATEFUL | Blob particles split/merge with attraction/influence maps and birth/longevity dynamics over time; needs persistent particle simulation. |
| CC Particle Systems II | fx-native-cc-particle-systems-ii | SIMULATION-STATEFUL | Particle system with birth rate/longevity, per-particle birth-time parameter capture and dynamic physics; stateless per-frame ABI cannot hold particle state. |
| CC Particle World | fx-native-cc-particle-world | SIMULATION-STATEFUL | 3D particle environment with birth/longevity physics, comp-camera linkage and particle history; needs stateful simulation. |
| Foam | fx-native-foam | SIMULATION-STATEFUL | Bubble/foam physics simulation with repulsion, stickiness, viscosity, popping and pre-roll recalc; stateful. |
| Particle Playground | fx-native-particle-playground | SIMULATION-STATEFUL, FONT-TEXT | Large particle simulation with birth/age, property mappers, gravity/repel/wall, layer exploders and text-character particles; stateful plus fonts. |
| Wave World | fx-native-wave-world | SIMULATION-STATEFUL | Finite-difference liquid wave simulation with pre-roll, damping, reflections and ground map; needs persistent grid/PDE state across frames. |

### Text (2)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Numbers | fx-native-numbers | FONT-TEXT | Generates styled numbered/date/timecode text using AE fonts; v3 has no font rasterizer or text layout. |
| Timecode | fx-native-timecode | FONT-TEXT | Draws styled timecode text overlay using AE fonts; no text/font rendering in v3. |

### Time (8)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| CC Force Motion Blur | fx-native-cc-force-motion-blur | HOST-MOTION-BLUR | Blends multiple intermediate subframe renders between previous/next frames; host subframe sampling unavailable. |
| CC Wide Time | fx-native-cc-wide-time | TEMPORAL-FRAME-FETCH | Blends arbitrary Forward/Backward Steps of frames beyond +/-1; v3 only supplies nearest prev/next. |
| Echo | fx-native-echo | TEMPORAL-FRAME-FETCH | Blends frames at Echo Time offset times Number of Echoes beyond nearest prev/next. |
| Pixel Motion Blur | fx-native-pixel-motion-blur | HOST-MOTION-BLUR, OPTICAL-FLOW | Derives motion vectors across frames and synthesizes subframe blur; needs subframe sampling and dense optical flow. |
| Posterize Time | fx-native-posterize-time | HOST-TIME-REMAPPING | Locks layer/upstream stack temporal sampling to a lower frame rate; host time-remapping control, not a pixel operation. |
| Time Difference | fx-native-time-difference | TEMPORAL-FRAME-FETCH | Compares source with a Target layer sampled at a relative Time Offset; needs another layer's frame at another time. |
| Time Displacement | fx-native-time-displacement | TEMPORAL-FRAME-FETCH | Per-pixel time displacement samples source frames up to +/-Max Displacement Time based on map luminance; arbitrary frame fetch needed. |
| Timewarp | fx-native-timewarp | TEMPORAL-FRAME-FETCH, OPTICAL-FLOW | Speed/pixel-motion retiming with optical flow, shutter samples and matte/warp layers across arbitrary frames. |

### Utility (6)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Apply Color LUT | fx-native-apply-color-lut | EXTERNAL-DATA | Browses user .3dl/.cube 3D LUT files (up to 64^3 points); v3 has only a 1D 64-entry lut param and no external LUT file datatype. |
| CC Overbrights | fx-native-cc-overbrights | HDR-INPUT | Detects/isolates overbright values above 1.0 in 32-bpc footage; v3 source inputs are RGBA8 and cannot carry HDR values. |
| Color Profile Converter | fx-native-color-profile-converter | ICC-PROFILE | Converts between embedded ICC input/output profiles with rendering intent and black-point compensation; needs ICC/color-management engine. |
| Grow Bounds | fx-native-grow-bounds | OUTPUT-DIMENSIONS | Grows layer buffer for the following effect in the stack; host stack/bounds manipulation and output-size ABI unavailable. |
| HDR Compander | fx-native-hdr-compander | HDR-INPUT | Compresses/expands >1.0 HDR values around LDR effects; requires float source input, v3 inputs are RGBA8. |
| HDR Highlight Compression | fx-native-hdr-highlight-compression | HDR-INPUT | Compresses HDR (>1.0) highlights into the 0-1 range; requires float/HDR input unavailable in v3. |

## 5. Deferred — clean-room 1:1 remake backlog (0 = 0 native + 0 third-party)

Closed-source third-party effects are NOT skipped as proprietary: clean-room 1:1 remakes from public research/docs are allowed. Deferred entries are still to be ported (or skipped only if a specific SDK/host gap is confirmed).

None. Every catalog effect is implemented or temporarily skipped for a documented SDK/host gap.

## 6. Third-party catalog status (858)

Third-party effects are eligible for clean-room 1:1 remake from public research docs; only true SDK/host limitations may temporarily skip them (and are reported in the SDK issue).

| Vendor / product context | Total | Implemented | Skipped | Deferred | Pending |
| --- | --- | --- | --- | --- | --- |
| Boris FX Continuum 2027 | 337 | 16 | 321 | 0 | 0 |
| Boris FX Sapphire 2027 | 298 | 27 | 271 | 0 | 0 |
| Universe | 103 | 4 | 99 | 0 | 0 |
| RE:Vision Effects | 21 | 0 | 21 | 0 | 0 |
| Plugin Everything | 16 | 0 | 16 | 0 | 0 |
| Rowbyte | 15 | 0 | 15 | 0 | 0 |
| VFX Suite | 13 | 0 | 13 | 0 | 0 |
| Trapcode Suite | 12 | 0 | 12 | 0 | 0 |
| Digital Anarchy | 8 | 0 | 8 | 0 | 0 |
| Magic Bullet Suite | 8 | 0 | 8 | 0 | 0 |
| Video Copilot | 8 | 0 | 8 | 0 | 0 |
| Cycore Systems | 6 | 0 | 6 | 0 | 0 |
| Mettle | 5 | 0 | 5 | 0 | 0 |
| FilmConvert | 4 | 3 | 1 | 0 | 0 |
| Boris FX | 2 | 0 | 2 | 0 | 0 |
| Motion Boutique | 1 | 0 | 1 | 0 | 0 |
| Superluminal | 1 | 0 | 1 | 0 | 0 |

### Temporarily skipped by the SDK suite-manifest cap (808)

These effects are eligible clean-room remakes, but the official suite root marketplace.json is capped at 256 entries by ninocut.plugin-suite/v1. Reported upstream in theMikudev/NinoCut issue #11. Full per-effect list with gap code SUITE-MANIFEST-256-CAP is in inventory/effects.json.

| Vendor / product context | Cap-limited |
| --- | --- |
| Boris FX Continuum 2027 | 321 |
| Boris FX Sapphire 2027 | 271 |
| Universe | 99 |
| RE:Vision Effects | 21 |
| Plugin Everything | 16 |
| Rowbyte | 15 |
| VFX Suite | 13 |
| Trapcode Suite | 12 |
| Digital Anarchy | 8 |
| Magic Bullet Suite | 8 |
| Video Copilot | 8 |
| Cycore Systems | 6 |
| Mettle | 5 |
| Boris FX | 2 |
| FilmConvert | 1 |
| Motion Boutique | 1 |
| Superluminal | 1 |

## 7. Host runtime constraints found during validation

- **HOST-FUEL-BUDGET (per-frame WASM fuel = 200M):** NinoCut 1.5.1 resets 200,000,000 fuel units per process_v2 call and consumption scales with width x height. Heavy shaders were rewritten with fuel-bounded kernels (5-tap Gaussian kernels, 2x2 Mosaic averaging, 16-direction key thinning, sample caps on directional/radial blur and noise loops) so that all presets pass at 64x64. Max-cost multi-tap/iterative effects can still exhaust fuel at 128x128 or HD; there is no fuel override in v1.5.1 manifest/render CLI. A host/SDK change (adaptive/tiled fuel budget) is needed for HD multi-tap effects.
- **Output dimensions:** host ABI renders layer-sized output; effects that grow bounds or change dimensions are skipped or implemented within the same frame.
- **HDR input:** source and declared image inputs are RGBA8 premultiplied; rgba32f only applies to passes/output.
- **External files/fonts/audio/3D/EXR/host tracking/masks/expression controllers/particle simulation/3D rendering:** outside the effect ABI; see gap codes above.

## 8. Rebuild and verification

~~~powershell
Build.exe --dir plugins\<slug> --check --json
Build.exe --dir plugins\<slug> --json
ninocut plugin install plugins\<slug> --version 1.5.1 --json
ninocut render start project.json --output out.png --frame 0 --effect-plugin com.themikudev.mainfx.<slug> --session-id <ID> --json
~~~

See SUITE_STATUS.md for the full validation record.
