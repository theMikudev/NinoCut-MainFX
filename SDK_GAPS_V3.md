# NinoCut MainFX — SDK 1.5.1 / Plugin v3 Gap and Skip Report

Date: 2026-12-18. Supersedes the v1.3 report in SDK_GAPS.md (kept as historical record).
Toolchain: NinoCut CLI 1.5.1, NinoCut plugin SDK 1.5.1 (Build.exe 1.5.1), manifest ninocut.plugin/v3, suite manifest ninocut.plugin-suite/v1.

## 1. Outcome

The repository uses the official suite layout: root marketplace.json (ninocut.plugin-suite/v1) plus one independently buildable project per effect under plugins/<slug>/ (marketplace.json v3, effect.ncut, plugin.wasm, README.md, SKILL.md).

Catalog totals (inventory/effects.json):

| Status | Count | Meaning |
| --- | --- | --- |
| implemented | 186 | Native After Effects effects ported, built with SDK 1.5.1, installed and rendered with NinoCut CLI 1.5.1. |
| skipped | 975 | Native: 117 blocked by SDK/host/proprietary gaps; third-party: 858 commercial effects audited and skipped. All listed below with gap codes. |
| deferred | 0 | Native effects still in the v3-expressible backlog (0 means every non-implemented native effect is classified skipped). |
| pending | 0 | Catalog entries not yet audited (0 means the whole catalog is classified implemented or skipped). |
| total catalog | 1161 | 1,161 entries from AFTER_EFFECTS_EFFECT_CATALOG.md. |

Native After Effects 27.0.1 triage: **303 = 186 implemented + 117 skipped + 0 deferred**. Of the implementation set, 5 effects existed before (upgraded to v3) and 181 are new ports.
Third-party catalog: **858 = 858 skipped + 0 pending**.

## 2. What SDK v3 unblocked

- Rich typed params: float, int, bool, enum, color, vec2/vec3/vec4, curve/gradient/lut/matrix/path (up to 256 params), keyframes and presets.
- Up to 16 extra inputs (image/matte/map/background/previous_frame/next_frame/data) and required second image inputs for transitions.
- Up to 8 passes, buffers, functions, loops/if, full math (trig, pow, exp, log, hypot, smoothstep, mod), deterministic hash/noise/fbm/worley.
- Bilinear/bicubic sampling with clamp/repeat/mirror addressing, previous/next frame sampling, and plugin SKILL.md files delivered via --get-skills.

## 3. Implemented effects (186)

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

### Keying (8)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/advanced_spill_suppressor | Advanced Spill Suppressor | fx-native-advanced-spill-suppressor | 3 | 6 | — |
| plugins/cc_simple_wire_removal | CC Simple Wire Removal | fx-native-cc-simple-wire-removal | 7 | 9 | previous:previous_frame, next:next_frame |
| plugins/color_difference_key | Color Difference Key | fx-native-color-difference-key | 11 | 8 | — |
| plugins/color_range | Color Range | fx-native-color-range | 11 | 8 | — |
| plugins/difference_matte | Difference Matte | fx-native-difference-matte | 5 | 5 | difference:image |
| plugins/extract | Extract | fx-native-extract | 5 | 3 | — |
| plugins/linear_color_key | Linear Color Key | fx-native-linear-color-key | 6 | 7 | — |
| plugins/unmult | Unmult | fx-native-unmult | 6 | 6 | — |

### Matte (2)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/matte_choker | Matte Choker | fx-native-matte-choker | 8 | 8 | — |
| plugins/simple_choker | Simple Choker | fx-native-simple-choker | 2 | 5 | — |

### Noise & Grain (12)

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

### Stylize (23)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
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

## 4. Skipped — native After Effects (117)

Gap codes may co-occur on one effect. Definitions:

| Gap code | Effects | What is missing |
| --- | --- | --- |
| AUDIO-ABI | 16 | Audio sample/DSP processing; v3 has no audio buffers or audio ABI. |
| HOST-MASK-PATH | 13 | Needs host layer masks / animated mask paths (or mask-mode combinations) selected inside the effect; v3 path params are static, <=64 points and not host masks. |
| MULTI-FRAME-HISTORY | 12 | Needs arbitrary neighbouring/reference frames beyond the declared nearest +/-1 previous_frame/next_frame inputs (temporal smoothing, pivot frames, multi-frame windows). |
| PARTICLE-SIMULATION | 10 | Requires a persistent/multi-particle simulation emitter with lifetime/collision/ordering state. |
| PROPRIETARY-3D-RENDERER | 9 | Requires stateful 3D geometry/particle rasterization, lighting, occlusion and z-sorting unavailable to stateless per-pixel passes. |
| 3D-CHANNEL-EXR | 8 | Reads auxiliary 3D/EXR channels (Z-depth, Object/Material ID, normals, Cryptomatte and ProEXR metadata) unavailable to v3, whose inputs are RGBA8 only. |
| HOST-EXPRESSION | 8 | Non-image Expression Controls controller consumed by host expressions on other properties; v3 effects only transform pixels and cannot expose linked controls. |
| SIMULATION-STATEFUL | 8 | Needs persistent simulation state across frames. |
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
| ARTISTIC-BRUSH-SIMULATION | 2 | Proprietary brush/contour simulation with many overlapping strokes exceeds stateless per-pixel fuel and fidelity. |
| CONTOUR-TRACE | 2 | Needs ordered connected contour/edge-chain tracing along pixel topology. |
| HOST-3D-CAMERA | 2 | Needs active host composition 3D camera transform/lighting linkage (e.g. CC Environment viewed through an AE comp camera). |
| HOST-FUEL-BUDGET | 2 | Full-quality multi-tap/multi-pass algorithm exceeds the fixed 200M per-frame WASM fuel budget or requires host fuel changes. |
| PROPRIETARY-KEYER | 2 | Proprietary keyer/matte algorithm (e.g. Keylight/Key Cleaner) not publicly specified. |
| PROPRIETARY-MATTE | 2 | Proprietary matte refinement/decontamination algorithm not publicly specified. |
| EXTERNAL-RENDER-ENGINE | 1 | Depends on an external proprietary render engine/scene format (Cinema 4D / CineRender, Live Link). |
| FLOOD-FILL | 1 | Needs seed-based connected-region flood fill / region growing across pixels. |
| HOST-BRUSH-MESH | 1 | Needs interactive brush-painted distortion mesh/freeze data stored in host effect UI state. |
| HOST-STACK-INPUT | 1 | Needs access to the layer original source before preceding stacked effects (effect-stack linkage). |
| HOST-TIME-REMAPPING | 1 | Host-level frame-rate/time sampling control of the layer and upstream stack. |
| ICC-PROFILE | 1 | Needs ICC profile parsing/color-management transform engine (embedded profiles, rendering intents, black-point compensation). |
| LEGACY-HOST-DATA | 1 | Requires legacy host/plugin data whose generating pipeline no longer exists (legacy Mocha shape paste data). |
| MESH-GRID-DATA | 1 | Needs host interactive mesh-editor data (up to 31x31 Bezier patch grid with animatable vertices/tangents) exceeding v3 param limits. |
| ML-UPSCALE | 1 | Relies on a proprietary/ML detail-preserving upscale model. |
| PARAM-COMPLEX | 1 | Documented gap. |
| PROPRIETARY-GRAIN-MODEL | 1 | Proprietary statistical grain sampling/removal model not publicly specified. |
| PROPRIETARY-STYLIZATION | 1 | Proprietary multi-pass stylization pipeline not exactly specified and fuel-heavy. |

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
| Lumetri Color | fx-native-lumetri-color | EXTERNAL-DATA, PARAM-COMPLEX | Lumetri Color combines multi-group grading, 2D curve editors, color wheels and external Lumetri Looks (.look/.cube) files; it depends on host color-engine/external data not representable with v3 params/passes. |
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
| Detail-preserving Upscale | fx-native-detail-preserving-upscale | OUTPUT-DIMENSIONS, ML-UPSCALE | Requires upscaled output/layer-bounds growth plus a proprietary edge-directed/ML detail-preserving upscale; host ABI renders same-size layers and cannot grow bounds. |
| Liquify | fx-native-liquify | HOST-BRUSH-MESH, HOST-MASK-PATH | Interactive brush-painted distortion mesh with reconstruction tools and freeze-area mask; host brush/mesh UI data not expressible as params. |
| Mesh Warp | fx-native-mesh-warp | MESH-GRID-DATA | Up to 31x31 Bezier patch mesh edited interactively with per-vertex tangents; exceeds v3 param limits. |
| Reshape | fx-native-reshape | HOST-MASK-PATH | Morphs between source/destination/boundary masks on the layer with correspondence pairs; needs host mask selection. |
| Rolling Shutter Repair | fx-native-rolling-shutter-repair | MULTI-FRAME-HISTORY, OPTICAL-FLOW | Unwarps rolling-shutter frames using optical-flow/pixel-motion retiming or sparse tracking across frames. |
| Smear | fx-native-smear | HOST-MASK-PATH | Drags a closed source mask to an offset with boundary mask protection; requires host layer masks. |
| Transform | fx-native-transform | HOST-MOTION-BLUR | Spatial Anchor/Position/Scale/Rotation/Skew/Opacity controls are expressible, but the required independent Shutter Angle motion blur needs host subframe sampling across the shutter interval, which the per-frame v3 ABI does not provide; skipped to avoid a partial port. |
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

### Keying (3)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Inner/Outer Key | fx-native-inner-outer-key | HOST-MASK-PATH | Uses foreground/background/additional/cleanup layer masks to extract matte and decontaminate edges; needs host masks. |
| Key Cleaner | fx-native-key-cleaner | PROPRIETARY-KEYER | Proprietary keyer edge/matte detail-recovery algorithm is not publicly specified; faithful port is not expressible from documented controls. |
| Keylight (1.2) | fx-native-keylight-1-2 | PROPRIETARY-KEYER, HOST-MASK-PATH | Foundry Keylight (1.2) proprietary screen-colour keying, despill, inside/outside masks and edge-colour correction algorithm is not publicly specified; skipped. |

### Matte (3)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Mocha shape | fx-native-mocha-shape | HOST-TRACKING, LEGACY-HOST-DATA | Obsolete plugin rendering Mocha roto/shape data into mattes; depends on external Mocha tracking/roto data. |
| Refine Hard Matte | fx-native-refine-hard-matte | MULTI-FRAME-HISTORY, PROPRIETARY-MATTE | Refine Hard Matte combines spatial matte refinement with temporal Reduce Chatter / Motion Blur requiring multi-frame motion history beyond +/-1 previous/next frames plus proprietary edge-colour decontamination. |
| Refine Soft Matte | fx-native-refine-soft-matte | MULTI-FRAME-HISTORY, PROPRIETARY-MATTE | Refine Soft Matte temporal chatter/motion-blur refinement needs multi-frame history beyond +/-1 previous/next frames and proprietary soft-matte decontamination. |

### Noise & Grain (1)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Remove Grain | fx-native-remove-grain | MULTI-FRAME-HISTORY, PROPRIETARY-GRAIN-MODEL | Remove Grain statistical grain sampling, multi-pass spatial removal and temporal filtering require multi-frame history beyond +/-1 previous/next frames and proprietary noise analysis. |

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

### Simulation (18)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Card Dance | fx-native-card-dance | PARTICLE-SIMULATION, PROPRIETARY-3D-RENDERER | Grid-card 3D dance driven by gradient layers with per-card transforms, lighting/camera, rotation and z-sorting requires a stateful 3D card renderer; v3 only offers deterministic per-pixel passes. |
| Caustics | fx-native-caustics | PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA | Caustics refraction/lighting over a simulated water heightfield (Bottom/Sky layers, lighting controls) requires a proprietary 3D refractive renderer/light model not faithfully expressible per-pixel. |
| CC Ball Action | fx-native-cc-ball-action | PARTICLE-SIMULATION, PROPRIETARY-3D-RENDERER | CC Ball Action renders a grid of shaded 3D balls with scatter/twist/rotation/lighting; multi-ball z-sorted shading and occlusion is a proprietary 3D renderer beyond stateless v3 passes. |
| CC Bubbles | fx-native-cc-bubbles | PARTICLE-SIMULATION, MULTI-FRAME-HISTORY | CC Bubbles simulates animated rising/wobbling bubbles with per-particle lifetime/state and reflections; faithful stateful particle simulation is not expressible with stateless v3 hashing alone. |
| CC Drizzle | fx-native-cc-drizzle | PARTICLE-SIMULATION, MULTI-FRAME-HISTORY | CC Drizzle simulates expanding raindrop ripple rings over particle lifetimes with displacement and lighting; requires stateful particle simulation not available in v3. |
| CC Hair | fx-native-cc-hair | PROPRIETARY-3D-RENDERER, PARTICLE-SIMULATION | CC Hair generates and rasterizes thousands of shaded, z-sorted hair strands from a map layer with lighting; not faithfully expressible as a per-pixel deterministic shader. |
| CC Mr. Mercury | fx-native-cc-mr-mercury | SIMULATION-STATEFUL | Blob particles split/merge with attraction/influence maps and birth/longevity dynamics over time; needs persistent particle simulation. |
| CC Particle Systems II | fx-native-cc-particle-systems-ii | SIMULATION-STATEFUL | Particle system with birth rate/longevity, per-particle birth-time parameter capture and dynamic physics; stateless per-frame ABI cannot hold particle state. |
| CC Particle World | fx-native-cc-particle-world | SIMULATION-STATEFUL | 3D particle environment with birth/longevity physics, comp-camera linkage and particle history; needs stateful simulation. |
| CC Pixel Polly | fx-native-cc-pixel-polly | PROPRIETARY-3D-RENDERER, PARTICLE-SIMULATION | CC Pixel Polly fractures the layer into flying 3D shards with gravity, spin and z-sorting; deterministic per-pixel passes cannot faithfully reproduce 3D shard occlusion/rendering. |
| CC Rainfall | fx-native-cc-rainfall | PARTICLE-SIMULATION, PROPRIETARY-3D-RENDERER | CC Rainfall simulates 3D rain drops with speed/wind/spread and refracts/reflects the background; requires particle simulation and refractive shading not faithfully expressible in v3. |
| CC Scatterize | fx-native-cc-scatterize | PARTICLE-SIMULATION | CC Scatterize scatters pixels in 3D with twist and transfer modes; its proprietary scatter/z-order model is not faithfully reproducible with deterministic per-pixel hashing. |
| CC Snowfall | fx-native-cc-snowfall | PARTICLE-SIMULATION, PROPRIETARY-3D-RENDERER | CC Snowfall simulates falling flakes with wind/wiggle/flatness and background illumination; stateful particle and z-order illumination are not faithfully expressible. |
| CC Star Burst | fx-native-cc-star-burst | PARTICLE-SIMULATION, PROPRIETARY-3D-RENDERER | CC Star Burst renders grid stars flying toward the viewer with speed/phase/scatter/shading and z-ordering; proprietary 3D particle renderer is not available in v3. |
| Foam | fx-native-foam | SIMULATION-STATEFUL | Bubble/foam physics simulation with repulsion, stickiness, viscosity, popping and pre-roll recalc; stateful. |
| Particle Playground | fx-native-particle-playground | SIMULATION-STATEFUL, FONT-TEXT | Large particle simulation with birth/age, property mappers, gravity/repel/wall, layer exploders and text-character particles; stateful plus fonts. |
| Shatter | fx-native-shatter | PROPRIETARY-3D-RENDERER, SIMULATION-STATEFUL | Shatter generates extruded 3D shards with force spheres, gradient timing, textures, lighting and z-sorting; full 3D shard simulation/rendering is far beyond stateless v3 passes. |
| Wave World | fx-native-wave-world | SIMULATION-STATEFUL | Finite-difference liquid wave simulation with pre-roll, damping, reflections and ground map; needs persistent grid/PDE state across frames. |

### Stylize (3)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Brush Strokes | fx-native-brush-strokes | ARTISTIC-BRUSH-SIMULATION, HOST-FUEL-BUDGET | Brush Strokes simulates randomized directional brush scattering on RGB+alpha with many overlapping stroke/neighbour samples; faithful stroke rendering exceeds the 200M per-frame fuel budget and uses a proprietary stroke model. |
| Cartoon | fx-native-cartoon | PROPRIETARY-STYLIZATION, HOST-FUEL-BUDGET | Cartoon combines iterative bilateral smoothing, multi-pass edge detection and shading quantization; the full neighbourhood pipeline exceeds the v3 fuel budget at usable resolutions and its proprietary look is not exactly specified. |
| Contour Paint | fx-native-contour-paint | CONTOUR-TRACE, ARTISTIC-BRUSH-SIMULATION | Contour Paint traces edge-flow contours, smears paint along them and builds a frame-average palette; ordered contour tracing and frame-wide palette reduction are unavailable to stateless per-pixel v3 passes. |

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

## 5. Deferred native backlog (0)

None. Every native After Effects 27.0.1 catalog effect is either implemented or skipped.

## 6. Skipped — third-party catalog (858)

- **Boris FX Continuum 2027**: 337 total — 337 skipped
- **Boris FX Sapphire 2027**: 298 total — 298 skipped
- **Universe**: 103 total — 103 skipped
- **RE:Vision Effects**: 21 total — 21 skipped
- **Plugin Everything**: 16 total — 16 skipped
- **Rowbyte**: 15 total — 15 skipped
- **VFX Suite**: 13 total — 13 skipped
- **Trapcode Suite**: 12 total — 12 skipped
- **Digital Anarchy**: 8 total — 8 skipped
- **Magic Bullet Suite**: 8 total — 8 skipped
- **Video Copilot**: 8 total — 8 skipped
- **Cycore Systems**: 6 total — 6 skipped
- **Mettle**: 5 total — 5 skipped
- **FilmConvert**: 4 total — 4 skipped
- **Boris FX**: 2 total — 2 skipped
- **Motion Boutique**: 1 total — 1 skipped
- **Superluminal**: 1 total — 1 skipped

Third-party gap codes (all audited third-party effects are skipped as commercial closed-source effects; specific gaps are recorded per entry):

| Gap code | Effects | Meaning |
| --- | --- | --- |
| THIRD-PARTY-PROPRIETARY | 858 | Commercial third-party effect whose closed-source algorithm/control set is not fully documented or portable into a clean-room NinoCut v3 shader. |
| HOST-MASK-PATH | 60 | Needs host layer masks / animated mask paths (or mask-mode combinations) selected inside the effect; v3 path params are static, <=64 points and not host masks. |
| PROPRIETARY-3D-RENDERER | 56 | Requires stateful 3D geometry/particle rasterization, lighting, occlusion and z-sorting unavailable to stateless per-pixel passes. |
| HOST-MOTION-BLUR | 50 | Needs host subframe/intermediate motion-blur sampling or synthesized motion-vector subframes. |
| EXTERNAL-DATA | 47 | Needs user-selected external files/formats (3D LUT .cube/.3dl, Photoshop .acv arbitrary map, Lumetri Looks) not representable by v3 params/inputs. |
| TEMPORAL-FRAME-FETCH | 47 | Needs arbitrary past/future frame sampling or another layer time-offset frame beyond nearest +/-1 prev/next inputs. |
| MULTI-FRAME-HISTORY | 42 | Needs arbitrary neighbouring/reference frames beyond the declared nearest +/-1 previous_frame/next_frame inputs (temporal smoothing, pivot frames, multi-frame windows). |
| HOST-TRACKING | 38 | Host-level motion/planar tracking, camera solve, stabilization or external roto/tracking data. |
| HOST-3D-CAMERA | 36 | Needs active host composition 3D camera transform/lighting linkage (e.g. CC Environment viewed through an AE comp camera). |
| FONT-TEXT | 34 | Requires font glyph rasterization/text layout (AE fonts/styles); v3 has no fonts or text rasterizer. |
| OUTPUT-DIMENSIONS | 29 | Needs output/layer-bounds growth or changed output dimensions/layout; host ABI renders same-size layers and does not grow bounds. |
| PROPRIETARY-ML-MODEL | 23 | Third-party proprietary or host-specific gap. |
| GLOBAL-STATS | 21 | Needs frame-wide or cross-pixel reduction/statistics (histogram, percentile, mean, clustering) that independent per-pixel passes cannot compute. |
| PARTICLE-SIMULATION | 18 | Requires a persistent/multi-particle simulation emitter with lifetime/collision/ordering state. |
| OPTICAL-FLOW | 17 | Needs dense optical-flow/motion-vector estimation across frames. |
| VR-CAMERA-METADATA | 12 | Third-party proprietary or host-specific gap. |
| HOST-3D-LIGHTS | 11 | Third-party proprietary or host-specific gap. |
| HDR-INPUT | 9 | Needs >1.0 float/HDR source values; v3 implicit source and image inputs are RGBA8 premultiplied (rgba32f applies only to passes/output). |
| INTERACTIVE-UI | 9 | Third-party proprietary or host-specific gap. |
| SIMULATION-STATEFUL | 9 | Needs persistent simulation state across frames. |
| 3D-CHANNEL-EXR | 8 | Reads auxiliary 3D/EXR channels (Z-depth, Object/Material ID, normals, Cryptomatte and ProEXR metadata) unavailable to v3, whose inputs are RGBA8 only. |
| BUILT-IN-ASSET-LIBRARY | 8 | Third-party proprietary or host-specific gap. |
| HOST-TIME-REMAPPING | 8 | Host-level frame-rate/time sampling control of the layer and upstream stack. |
| HOST-UI-STATE | 8 | Third-party proprietary or host-specific gap. |
| INTERLACED-FIELDS | 8 | Third-party proprietary or host-specific gap. |
| AUDIO-ABI | 7 | Audio sample/DSP processing; v3 has no audio buffers or audio ABI. |
| COLOR-LUT-FILE | 7 | Depends on external LUT/profile/film-stock data files. |
| HOST-EXPRESSION | 7 | Non-image Expression Controls controller consumed by host expressions on other properties; v3 effects only transform pixels and cannot expose linked controls. |
| MACHINE-LEARNING-INFERENCE | 6 | Third-party proprietary or host-specific gap. |
| DEPTH-MAP-LAYER | 3 | Third-party proprietary or host-specific gap. |

Full list of third-party skipped effects (see inventory/effects.json for machine-readable data):

### Boris FX Continuum 2027 (337)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| BCC 2D Particles | fx-bcc-bcc-particles-bcc-2d-particles | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION | BCC 2D Particles (Particles) splits the source image into particles and scatters them across 2D space; skipped as closed-source proprietary code needing a particle simulation engine beyond SDK v3. |
| BCC 3 Way Color Grade | fx-bcc-bcc-color-and-tone-bcc-3-way-color-grade | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH, HOST-TRACKING | BCC 3 Way Color Grade (Color and Tone) performs color correction on an input image through industry-standard Lift-Gamma-Gain controls; skipped as closed-source proprietary code needing host or Mocha mask paths and Mocha/host-level tracking beyond SDK v3. |
| BCC 3D Extruded Image Shatter | fx-bcc-bcc-perspective-bcc-3d-extruded-image-shatter | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA | BCC 3D Extruded Image Shatter (Perspective) shatters an image in 3D space and disperses its fragments; skipped as closed-source proprietary code needing a particle simulation engine, a built-in 3D renderer and host 3D camera/light linkage beyond SDK v3. |
| BCC 3D Image Shatter | fx-bcc-bcc-perspective-bcc-3d-image-shatter | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, PROPRIETARY-3D-RENDERER | BCC 3D Image Shatter (Perspective) shatters an image in 3D space and disperses the fragments; skipped as closed-source proprietary code needing a particle simulation engine and a built-in 3D renderer beyond SDK v3. |
| BCC Alpha Process | fx-bcc-bcc-key-and-blend-bcc-alpha-process | THIRD-PARTY-PROPRIETARY | BCC Alpha Process (Key and Blend) blurs an image's alpha channel, applies levels and gamma correction; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Artists Poster | fx-bcc-bcc-art-looks-bcc-artists-poster | THIRD-PARTY-PROPRIETARY | BCC Artists Poster (Art Looks) posterizes to eight pure colors processed separately with NTSC-safe defaults; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Beat Reactor | fx-bcc-bcc-time-bcc-beat-reactor | THIRD-PARTY-PROPRIETARY, AUDIO-ABI, HOST-EXPRESSION | BCC Beat Reactor (Time) works inside Adobe After Effects to generate keyframes from an audio track in the composition; skipped as closed-source proprietary code needing audio sample/spectrum access and host expression/keyframe output beyond SDK v3. |
| BCC Blobs Wipe | fx-bcc-bcc-transitions-bcc-blobs-wipe | THIRD-PARTY-PROPRIETARY | BCC Blobs Wipe (Transitions) moves between two layers by animating an evolving random blobby pattern of transparency; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Brightness Contrast | fx-bcc-bcc-color-and-tone-bcc-brightness-contrast | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH, HOST-TRACKING | BCC Brightness Contrast (Color and Tone) gives precise control over image brightness and contrast; skipped as closed-source proprietary code needing host or Mocha mask paths and Mocha/host-level tracking beyond SDK v3. |
| BCC Broadcast Safe | fx-bcc-bcc-image-restoration-bcc-broadcast-safe | THIRD-PARTY-PROPRIETARY | BCC Broadcast Safe (Image Restoration) offers an easy, automated method to keep projects color and luma safe for delivery; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Bump Map | fx-bcc-bcc-art-looks-bcc-bump-map | THIRD-PARTY-PROPRIETARY | BCC Bump Map (Art Looks) creates three-dimensional detail on an image from its luminance information; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Burnt Film | fx-bcc-bcc-transitions-bcc-burnt-film | THIRD-PARTY-PROPRIETARY | BCC Burnt Film (Transitions) recreates the look of holes burning through a film layer to expose another image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Cartoon Look | fx-bcc-bcc-art-looks-bcc-cartoon-look | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY | BCC Cartoon Look (Art Looks) is intended to reproduce the appearance of rotoscoped animation; skipped as closed-source proprietary code needing multi-frame history beyond SDK v3. |
| BCC Cartooner | fx-bcc-bcc-art-looks-bcc-cartooner | THIRD-PARTY-PROPRIETARY | BCC Cartooner (Art Looks) draws outlines around selected color or alpha-channel edges with stroked-animation controls; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Cast Shadow | fx-bcc-bcc-stylize-bcc-cast-shadow | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER | BCC Cast Shadow (Stylize) projects a lifelike shadow onto a virtual plane; skipped as closed-source proprietary code needing a built-in 3D renderer beyond SDK v3. |
| BCC Caustics | fx-bcc-bcc-textures-bcc-caustics | THIRD-PARTY-PROPRIETARY | BCC Caustics (Textures) simulates light refracting through a water surface before it is projected onto another surface; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Charcoal Sketch | fx-bcc-bcc-art-looks-bcc-charcoal-sketch | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY | BCC Charcoal Sketch (Art Looks) accepts an image clip as input and produces a charcoal-sketch-style animation; skipped as closed-source proprietary code needing multi-frame history beyond SDK v3. |
| BCC Checker Wipe | fx-bcc-bcc-transitions-bcc-checker-wipe | THIRD-PARTY-PROPRIETARY | BCC Checker Wipe (Transitions) transitions between two layers by animating transparency in a checkerboard pattern; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Chroma Key | fx-bcc-bcc-key-and-blend-bcc-chroma-key | THIRD-PARTY-PROPRIETARY | BCC Chroma Key (Key and Blend) is designed for compositing camera footage shot against a blue, green, or red screen backdrop; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Chroma Key Studio | fx-bcc-bcc-key-and-blend-bcc-chroma-key-studio | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH | BCC Chroma Key Studio (Key and Blend) combines screen enhancement, auto-garbage masks, keying, matte cleanup, color correction; skipped as closed-source proprietary code needing host or Mocha mask paths beyond SDK v3. |
| BCC Color Balance | fx-bcc-bcc-color-and-tone-bcc-color-balance | THIRD-PARTY-PROPRIETARY | BCC Color Balance (Color and Tone) performs true photographic RGB color correction; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Color Choker | fx-bcc-bcc-stylize-bcc-color-choker | THIRD-PARTY-PROPRIETARY | BCC Color Choker (Stylize) posterizes and blurs colors in an image clip to produce creative, artistic results; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Color Correction | fx-bcc-bcc-color-and-tone-bcc-color-correction | THIRD-PARTY-PROPRIETARY | BCC Color Correction (Color and Tone) improves the color of images or creates dramatic color effects; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Color Match | fx-bcc-bcc-color-and-tone-bcc-color-match | THIRD-PARTY-PROPRIETARY | BCC Color Match (Color and Tone) simplifies matching the color or luma values of two clips in the timeline; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Colorize | fx-bcc-bcc-color-and-tone-bcc-colorize | THIRD-PARTY-PROPRIETARY | BCC Colorize (Color and Tone) tones an image using a gradient of up to six colors; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Colorize Glow | fx-bcc-bcc-stylize-bcc-colorize-glow | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | BCC Colorize Glow (Stylize) derives a glow from one channel and then colors that glow with a gradient; skipped as closed-source proprietary code needing layer-bounds/output resizing beyond SDK v3. |
| BCC Colorize Glow Dissolve | fx-bcc-bcc-transitions-bcc-colorize-glow-dissolve | THIRD-PARTY-PROPRIETARY | BCC Colorize Glow Dissolve (Transitions) produces a glow from one channel and applies a gradient to it; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Composite | fx-bcc-bcc-key-and-blend-bcc-composite-1 | THIRD-PARTY-PROPRIETARY | BCC Composite (Key and Blend) composites the source with a selected Mix Layer using transforms, apply modes, levels/gamma; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Composite Choker | fx-bcc-bcc-key-and-blend-bcc-composite-choker | THIRD-PARTY-PROPRIETARY | BCC Composite Choker (Key and Blend) contracts or expands matte edges to move them closer to or farther from the foreground; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Composite Dissolve | fx-bcc-bcc-transitions-bcc-composite-dissolve | THIRD-PARTY-PROPRIETARY | BCC Composite Dissolve (Transitions) varies ordinary dissolve transitions by combining apply modes with levels and gamma adjustments; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Corner Pin Studio | fx-bcc-bcc-match-move-bcc-corner-pin-studio | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, HOST-MOTION-BLUR | BCC Corner Pin Studio (Match Move) simplifies building corner-pin inserts; skipped as closed-source proprietary code needing Mocha/host-level tracking and subframe motion-blur sampling beyond SDK v3. |
| BCC Correct Selected Color | fx-bcc-bcc-color-and-tone-bcc-correct-selected-color | THIRD-PARTY-PROPRIETARY | BCC Correct Selected Color (Color and Tone) adjusts a specified color range while leaving colors outside that range unaffected; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Criss-Cross Wipe | fx-bcc-bcc-transitions-bcc-criss-cross-wipe | THIRD-PARTY-PROPRIETARY | BCC Criss-Cross Wipe (Transitions) joins two independent Multi-Stripe filters to produce wipes in assorted patterns; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Cross Melt | fx-bcc-bcc-transitions-bcc-cross-melt | THIRD-PARTY-PROPRIETARY | BCC Cross Melt (Transitions) post-processes an underlying dissolve with auto-animating displacement, blur, and lighting effects; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Cube | fx-bcc-bcc-perspective-bcc-cube | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER | BCC Cube (Perspective) maps the source image onto one or more faces of a 3D cube; skipped as closed-source proprietary code needing a built-in 3D renderer beyond SDK v3. |
| BCC Curl Dissolve | fx-bcc-bcc-transitions-bcc-curl-dissolve-1 | THIRD-PARTY-PROPRIETARY | BCC Curl Dissolve (Transitions) auto-animates a soft curling glow-region dissolve with peak brightness/contrast and ease controls; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Cylinder | fx-bcc-bcc-perspective-bcc-cylinder | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER | BCC Cylinder (Perspective) maps source media onto a 3D cylindrical surface; skipped as closed-source proprietary code needing a built-in 3D renderer beyond SDK v3. |
| BCC Damaged TV | fx-bcc-bcc-stylize-bcc-damaged-tv | THIRD-PARTY-PROPRIETARY | BCC Damaged TV (Stylize) emulates a damaged CRT television with gun offset, distortion, roll, noise and interference lines; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Damaged TV Dissolve | fx-bcc-bcc-transitions-bcc-damaged-tv-dissolve | THIRD-PARTY-PROPRIETARY | BCC Damaged TV Dissolve (Transitions) imitates a weak or distorted video signal on a CRT monitor; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Deinterlace | fx-bcc-bcc-film-style-bcc-deinterlace | THIRD-PARTY-PROPRIETARY, INTERLACED-FIELDS, MULTI-FRAME-HISTORY | BCC Deinterlace (Film Style) turns interlaced video into progressive frames with optional pulldown cadence patterns; skipped as closed-source proprietary code needing interlaced field handling and multi-frame history beyond SDK v3. |
| BCC Drop Shadow | fx-bcc-bcc-stylize-bcc-drop-shadow | THIRD-PARTY-PROPRIETARY | BCC Drop Shadow (Stylize) adds an animatable drop shadow to titles or clips on the timeline; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Dropout Fixer | fx-bcc-bcc-image-restoration-bcc-dropout-fixer | THIRD-PARTY-PROPRIETARY, INTERLACED-FIELDS, MULTI-FRAME-HISTORY | BCC Dropout Fixer (Image Restoration) was designed to repair field glitches or artifacts in a source clip; skipped as closed-source proprietary code needing interlaced field handling and multi-frame history beyond SDK v3. |
| BCC Dust and Scratches | fx-bcc-bcc-image-restoration-bcc-dust-and-scratches | THIRD-PARTY-PROPRIETARY | BCC Dust and Scratches (Image Restoration) removes unwanted dust and scratches from an image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Edge Grunge | fx-bcc-bcc-stylize-bcc-edge-grunge | THIRD-PARTY-PROPRIETARY | BCC Edge Grunge (Stylize) produces stylized titles that glow, burn, and vanish over time; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Edge Lighting | fx-bcc-bcc-lights-bcc-edge-lighting | THIRD-PARTY-PROPRIETARY | BCC Edge Lighting (Lights) applies light to edges from a chosen source or alternate edge-layer channel; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Emboss | fx-bcc-bcc-stylize-bcc-emboss | THIRD-PARTY-PROPRIETARY | BCC Emboss (Stylize) simulates the look of an embossed or raised image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Extruded EPS-SVG | fx-bcc-bcc-3d-objects-bcc-extruded-eps-svg | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-MOTION-BLUR, HOST-MASK-PATH, EXTERNAL-DATA | BCC Extruded EPS-SVG (3D Objects) imports, extrudes and animates .ai/.eps/.svg artwork in 3D; skipped as closed-source proprietary code needing 3D rendering, host camera/light linkage, motion-blur subframes, host mask-path bevels and external vector/texture files beyond SDK v3. |
| BCC Extruded Spline | fx-bcc-bcc-3d-objects-bcc-extruded-spline | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-MOTION-BLUR, HOST-MASK-PATH, EXTERNAL-DATA | BCC Extruded Spline (3D Objects) builds true 3D primitives with controls for all four extruded sides; skipped as closed-source proprietary code needing 3D rendering, host camera/light linkage, motion-blur subframes, host mask-path extrusion and external texture files beyond SDK v3. |
| BCC Extruded Text | fx-bcc-bcc-3d-objects-bcc-extruded-text | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-MOTION-BLUR, HOST-MASK-PATH, EXTERNAL-DATA, FONT-TEXT | BCC Extruded Text (3D Objects) creates extruded 3D text with per-side controls and deformers; skipped as closed-source proprietary code needing 3D rendering, host camera/light linkage, motion-blur subframes, host mask-path bevels, external textures and font text beyond SDK v3. |
| BCC Fast Flipper | fx-bcc-bcc-perspective-bcc-fast-flipper | THIRD-PARTY-PROPRIETARY | BCC Fast Flipper (Perspective) flips or mirrors an image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Fast Lens Blur | fx-bcc-bcc-blur-bcc-fast-lens-blur | THIRD-PARTY-PROPRIETARY | BCC Fast Lens Blur (Blur) emulates lens-diaphragm defocus/bokeh with optional Z-map, highlight boost and noise controls; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Flicker Fixer | fx-bcc-bcc-image-restoration-bcc-flicker-fixer | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, MULTI-FRAME-HISTORY, INTERLACED-FIELDS, PROPRIETARY-ML-MODEL, HOST-TRACKING, HOST-MASK-PATH | BCC Flicker Fixer (Image Restoration) removes flicker using frame-analysis or temporal-smoothing methods; skipped as closed-source proprietary code needing frame-wide analysis, multi-frame/field history, ML masks and Mocha tracking beyond SDK v3. |
| BCC Glow Alpha Edges | fx-bcc-bcc-stylize-bcc-glow-alpha-edges | THIRD-PARTY-PROPRIETARY | BCC Glow Alpha Edges (Stylize) applies a glow that follows the contours of an image clip's alpha channel or mask closely; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Grid Wipe | fx-bcc-bcc-transitions-bcc-grid-wipe | THIRD-PARTY-PROPRIETARY | BCC Grid Wipe (Transitions) employs a cross-hatched pattern that grows outward from a central point; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Grunge | fx-bcc-bcc-stylize-bcc-grunge | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA, HOST-MOTION-BLUR | BCC Grunge (Stylize) pairs algorithmic procedural techniques with real photographic textures; skipped as closed-source proprietary code needing external file data and subframe motion-blur sampling beyond SDK v3. |
| BCC Halftone | fx-bcc-bcc-art-looks-bcc-halftone | THIRD-PARTY-PROPRIETARY | BCC Halftone (Art Looks) emulates printed material by rendering an image as simulated halftone dots; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC HSL | fx-bcc-bcc-color-and-tone-bcc-hsl | THIRD-PARTY-PROPRIETARY | BCC HSL (Color and Tone) converts to Hue/Saturation/Lightness, applies corrections and converts back to RGB; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Invert Solarize | fx-bcc-bcc-color-and-tone-bcc-invert-solarize | THIRD-PARTY-PROPRIETARY | BCC Invert Solarize (Color and Tone) inverts one or more channels in the source image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Jitter | fx-bcc-bcc-time-bcc-jitter | THIRD-PARTY-PROPRIETARY, HOST-MOTION-BLUR | BCC Jitter (Time) randomly varies scale, position, rotation, opacity, brightness or contrast over time; skipped as closed-source proprietary code needing subframe motion-blur sampling beyond SDK v3. |
| BCC Jitter Basic | fx-bcc-bcc-time-bcc-jitter-basic | THIRD-PARTY-PROPRIETARY, HOST-MOTION-BLUR | BCC Jitter Basic (Time) creates variability over time in one or more source-layer attributes, such as size, position; skipped as closed-source proprietary code needing subframe motion-blur sampling beyond SDK v3. |
| BCC Kaleida Dissolve | fx-bcc-bcc-transitions-bcc-kaleida-dissolve | THIRD-PARTY-PROPRIETARY | BCC Kaleida Dissolve (Transitions) generates a kaleidoscopic effect whose intensity animates automatically as the transition advances; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Laser Beam | fx-bcc-bcc-lights-bcc-laser-beam | THIRD-PARTY-PROPRIETARY | BCC Laser Beam (Lights) introduces multiple strobing lights into a scene and includes a built-in fog generator; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Layer Deformer | fx-bcc-bcc-3d-objects-bcc-layer-deformer | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-MOTION-BLUR, EXTERNAL-DATA | BCC Layer Deformer (3D Objects) transforms image clips into animated 3D primitive shapes; skipped as closed-source proprietary code needing 3D rendering, host camera/light linkage, motion-blur subframes and external texture files beyond SDK v3. |
| BCC Lens Blur Dissolve | fx-bcc-bcc-transitions-bcc-lens-blur-dissolve | THIRD-PARTY-PROPRIETARY | BCC Lens Blur Dissolve (Transitions) applies a defocus or rack-focus lens-blur effect; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Lens Correction | fx-bcc-bcc-image-restoration-bcc-lens-correction | THIRD-PARTY-PROPRIETARY | BCC Lens Correction (Image Restoration) corrects wide-angle or fisheye distortion and simple perspective; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Lens Distortion Wipe | fx-bcc-bcc-transitions-bcc-lens-distortion-wipe | THIRD-PARTY-PROPRIETARY | BCC Lens Distortion Wipe (Transitions) transitions between two layers while distorting one as if viewed through a lens of changing size; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Lens Flare 3D | fx-bcc-bcc-lights-bcc-lens-flare-3d | THIRD-PARTY-PROPRIETARY, HOST-3D-CAMERA, HOST-MASK-PATH, PROPRIETARY-3D-RENDERER | BCC Lens Flare 3D (Lights) is a generator of lens-flare visual effects with many styles and looks; skipped as closed-source proprietary code needing host 3D camera/light linkage, host or Mocha mask paths and a built-in 3D renderer beyond SDK v3. |
| BCC Lens Flare Dissolve | fx-bcc-bcc-transitions-bcc-lens-flare-dissolve-1 | THIRD-PARTY-PROPRIETARY | BCC Lens Flare Dissolve (Transitions) auto-animates a lens flare that hides the dissolve between clips; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Lens Flare Round | fx-bcc-bcc-transitions-bcc-lens-flare-round | THIRD-PARTY-PROPRIETARY | BCC Lens Flare Round (Transitions) is a dissolve-style transition with a lens-flare animation; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Lens Flare Spiked | fx-bcc-bcc-transitions-bcc-lens-flare-spiked | THIRD-PARTY-PROPRIETARY | BCC Lens Flare Spiked (Transitions) is a dissolve-style transition that adds an auto-animating lens flare; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Lens Flash | fx-bcc-bcc-transitions-bcc-lens-flash | THIRD-PARTY-PROPRIETARY | BCC Lens Flash (Transitions) auto-animates a large bright lens flash to obscure the dissolve between clips; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Lens Shape | fx-bcc-bcc-blur-bcc-lens-shape | THIRD-PARTY-PROPRIETARY | BCC Lens Shape (Blur) creates lens-diaphragm bokeh using a source image to define the highlight shape; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Levels Gamma | fx-bcc-bcc-color-and-tone-bcc-levels-gamma | THIRD-PARTY-PROPRIETARY | BCC Levels Gamma (Color and Tone) offers options for adjusting contrast and removing noise from an image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Light Sweep | fx-bcc-bcc-lights-bcc-light-sweep | THIRD-PARTY-PROPRIETARY | BCC Light Sweep (Lights) produces a linear beam of light that moves across the image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Light Wipe | fx-bcc-bcc-transitions-bcc-light-wipe | THIRD-PARTY-PROPRIETARY | BCC Light Wipe (Transitions) wipes away a layer using a light source that shines from the edges of an expanding geometric shape; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Lightning | fx-bcc-bcc-lights-bcc-lightning | THIRD-PARTY-PROPRIETARY | BCC Lightning (Lights) generates photorealistic lightning bolts and plasma streams; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Looper | fx-bcc-bcc-time-bcc-looper | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH, MULTI-FRAME-HISTORY | BCC Looper (Time) creates looped effects; the number and duration of loops can be animated and offset; skipped as closed-source proprietary code needing arbitrary frame fetching and multi-frame history beyond SDK v3. |
| BCC Make Alpha Key | fx-bcc-bcc-key-and-blend-bcc-make-alpha-key | THIRD-PARTY-PROPRIETARY | BCC Make Alpha Key (Key and Blend) creates a new alpha channel from one of the image's existing channels; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Match Grain | fx-bcc-bcc-film-style-bcc-match-grain | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, TEMPORAL-FRAME-FETCH | BCC Match Grain (Film Style) extracts the grain signature of a source clip and transfers it to a destination clip; skipped as closed-source proprietary code needing frame-wide statistics and arbitrary frame fetching beyond SDK v3. |
| BCC Match Move | fx-bcc-bcc-match-move-bcc-match-move | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, HOST-MOTION-BLUR | BCC Match Move (Match Move) uses Mocha's planar tracking engine to track footage and match it directly into a scene; skipped as closed-source proprietary code needing Mocha/host-level tracking and subframe motion-blur sampling beyond SDK v3. |
| BCC Matte Choker | fx-bcc-bcc-key-and-blend-bcc-matte-choker | THIRD-PARTY-PROPRIETARY | BCC Matte Choker (Key and Blend) processes the source alpha channel with an iterative technique; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Matte Cleanup | fx-bcc-bcc-key-and-blend-bcc-matte-cleanup | THIRD-PARTY-PROPRIETARY | BCC Matte Cleanup (Key and Blend) is used to repair imperfect mattes; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Median | fx-bcc-bcc-art-looks-bcc-median | THIRD-PARTY-PROPRIETARY | BCC Median (Art Looks) makes each pixel resemble the majority of its neighbors; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Misalignment | fx-bcc-bcc-stylize-bcc-misalignment | THIRD-PARTY-PROPRIETARY | BCC Misalignment (Stylize) mimics the look of misaligned RGB color channels; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Mixed Colors | fx-bcc-bcc-textures-bcc-mixed-colors | THIRD-PARTY-PROPRIETARY | BCC Mixed Colors (Textures) produces a color noise map; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Morph | fx-bcc-bcc-warp-bcc-morph | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH | BCC Morph (Warp) combines a warp with a cross-dissolve between two still images to create an animated morph clip; skipped as closed-source proprietary code needing host or Mocha mask paths beyond SDK v3. |
| BCC Multi-Shadow | fx-bcc-bcc-stylize-bcc-multi-shadow | THIRD-PARTY-PROPRIETARY | BCC Multi-Shadow (Stylize) composites three or more independent drop shadows on top of a source image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Multi-Stretch Wipe | fx-bcc-bcc-transitions-bcc-multi-stretch-wipe | THIRD-PARTY-PROPRIETARY | BCC Multi-Stretch Wipe (Transitions) is a radial wipe that adds three stretch controls called Taffy Stretch; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Multi-Stripe Wipe | fx-bcc-bcc-transitions-bcc-multi-stripe-wipe | THIRD-PARTY-PROPRIETARY | BCC Multi-Stripe Wipe (Transitions) resembles a Horizontal or Vertical Blind wipe; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Multitone Mix | fx-bcc-bcc-color-and-tone-bcc-multitone-mix | THIRD-PARTY-PROPRIETARY | BCC Multitone Mix (Color and Tone) creates a toned image with up to five independent colors from source color, luma or alpha; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Optical Stabilizer | fx-bcc-bcc-image-restoration-bcc-optical-stabilizer | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, OPTICAL-FLOW, MULTI-FRAME-HISTORY | BCC Optical Stabilizer (Image Restoration) enables quick and easy stabilization of shaky footage such as hand-held clips; skipped as closed-source proprietary code needing Mocha/host-level tracking, dense optical flow and multi-frame history beyond SDK v3. |
| BCC Organic Strands | fx-bcc-bcc-particles-bcc-organic-strands | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-MOTION-BLUR, HOST-MASK-PATH | BCC Organic Strands (Particles) is a particle-based effect that generates 3D strands; skipped as closed-source proprietary code needing particle/3D rendering, host camera/lights, subframe motion blur and host mask-path following beyond SDK v3. |
| BCC Page Turn | fx-bcc-bcc-perspective-bcc-page-turn | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER | BCC Page Turn (Perspective) creates a 3D model of a page turning in a book or magazine and lets you place media on both sides; skipped as closed-source proprietary code needing a built-in 3D renderer beyond SDK v3. |
| BCC Pan and Zoom | fx-bcc-bcc-perspective-bcc-pan-and-zoom | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA, HOST-MOTION-BLUR | BCC Pan and Zoom (Perspective) automates documentary-style pan-and-zoom effects; skipped as closed-source proprietary code needing external file data and subframe motion-blur sampling beyond SDK v3. |
| BCC Particle Array 3D | fx-bcc-bcc-particles-bcc-particle-array-3d | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-MOTION-BLUR | BCC Particle Array 3D (Particles) generates a 3D particle array from graphs, layers and fractal noise; skipped as closed-source proprietary code needing particle simulation, 3D rendering, host camera/lights and subframe motion blur beyond SDK v3. |
| BCC Particle Emitter 3D | fx-bcc-bcc-particles-bcc-particle-emitter-3d | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, SIMULATION-STATEFUL, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-MOTION-BLUR, MULTI-FRAME-HISTORY | BCC Particle Emitter 3D (Particles) emits stateful 3D particle streams with lifespan, pre-run and layer-map history; skipped as closed-source proprietary code needing stateful particle simulation, 3D rendering, host camera/lights, subframe motion blur and map history beyond SDK v3. |
| BCC Particle Illusion | fx-bcc-bcc-particles-bcc-particle-illusion | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, SIMULATION-STATEFUL, PROPRIETARY-3D-RENDERER, EXTERNAL-DATA, AUDIO-ABI, HOST-MASK-PATH, HOST-TRACKING, HOST-3D-CAMERA, FONT-TEXT | BCC Particle Illusion (Particles) runs a stateful 2.5D particle engine with emitters, forces and fluid dynamics; skipped as closed-source proprietary code needing stateful particle simulation, 3D rendering, external data, audio and host camera/tracking/mask hooks beyond SDK v3. |
| BCC Particle Illusion Dissolve | fx-bcc-bcc-transitions-bcc-particle-illusion-dissolve | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, SIMULATION-STATEFUL, PROPRIETARY-3D-RENDERER, EXTERNAL-DATA | BCC Particle Illusion Dissolve (Transitions) is a dissolve-style transition containing the complete Particle Illusion engine; skipped as closed-source proprietary code needing stateful particle simulation, 3D rendering and external emitter libraries beyond SDK v3. |
| BCC Pencil Sketch | fx-bcc-bcc-art-looks-bcc-pencil-sketch | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY | BCC Pencil Sketch (Art Looks) accepts an image clip as input and produces a hand-drawn pencil-sketch-style animation; skipped as closed-source proprietary code needing multi-frame history beyond SDK v3. |
| BCC Pin Art 3D | fx-bcc-bcc-particles-bcc-pin-art-3d | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-MOTION-BLUR | BCC Pin Art 3D (Particles) emulates a 3D pin-art toy using a source-displaced particle grid; skipped as closed-source proprietary code needing particle simulation, 3D rendering, host camera/lights and subframe motion blur beyond SDK v3. |
| BCC Pixel Fixer | fx-bcc-bcc-image-restoration-bcc-pixel-fixer | THIRD-PARTY-PROPRIETARY | BCC Pixel Fixer (Image Restoration) fixes bad pixels in images caused by sensors in digital video and still cameras; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC PixelChooser | fx-bcc-bcc-key-and-blend-bcc-pixelchooser | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH, HOST-TRACKING, PROPRIETARY-ML-MODEL | BCC PixelChooser (Key and Blend) generates image, gradient, vector and depth masks with Mocha and ML object-matte tools; skipped as closed-source proprietary code needing Mocha mask paths/tracking and ML inference beyond SDK v3. |
| BCC Posterize | fx-bcc-bcc-art-looks-bcc-posterize | THIRD-PARTY-PROPRIETARY | BCC Posterize (Art Looks) reduces discrete color levels per channel with scrambling, blur and soften controls; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Posterize Time | fx-bcc-bcc-time-bcc-posterize-time | THIRD-PARTY-PROPRIETARY, HOST-TIME-REMAPPING | BCC Posterize Time (Time) creates strobe effects by altering the frame rate and hold duration of source frames; skipped as closed-source proprietary code needing host time remapping beyond SDK v3. |
| BCC Premult | fx-bcc-bcc-key-and-blend-bcc-premult | THIRD-PARTY-PROPRIETARY | BCC Premult (Key and Blend) sets the color channels of all transparent pixels; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Rain | fx-bcc-bcc-particles-bcc-rain | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, HOST-MASK-PATH | BCC Rain (Particles) is auto-animated and produces realistic-looking rain; skipped as closed-source proprietary code needing a particle simulation engine and host or Mocha mask paths beyond SDK v3. |
| BCC Rays Puffy | fx-bcc-bcc-lights-bcc-rays-puffy | THIRD-PARTY-PROPRIETARY | BCC Rays Puffy (Lights) generates light spreading from a source point for a soft, puffy look; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Rays Radiant Edges | fx-bcc-bcc-lights-bcc-rays-radiant-edges | THIRD-PARTY-PROPRIETARY | BCC Rays Radiant Edges (Lights) generates light from the edges of the image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Reflection | fx-bcc-bcc-stylize-bcc-reflection | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER | BCC Reflection (Stylize) creates a reflection across a virtual plane; skipped as closed-source proprietary code needing a built-in 3D renderer beyond SDK v3. |
| BCC Reframer | fx-bcc-bcc-image-restoration-bcc-reframer | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | BCC Reframer (Image Restoration) reframes, pads and upscales portrait, SD or HD footage into target landscape/HD/UHD frames; skipped as closed-source proprietary code needing layer-bounds/output resizing beyond SDK v3. |
| BCC Remover | fx-bcc-bcc-image-restoration-bcc-remover | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH, TEMPORAL-FRAME-FETCH | BCC Remover (Image Restoration) provides semi-automatic removal of small unwanted elements in an image or video clip; skipped as closed-source proprietary code needing host or Mocha mask paths and arbitrary frame fetching beyond SDK v3. |
| BCC Reverse Spotlight | fx-bcc-bcc-lights-bcc-reverse-spotlight | THIRD-PARTY-PROPRIETARY | BCC Reverse Spotlight (Lights) creates a spotlight over a specified region; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC RGB Blend | fx-bcc-bcc-key-and-blend-bcc-rgb-blend | THIRD-PARTY-PROPRIETARY | BCC RGB Blend (Key and Blend) composites the source image's RGB channels independently with the Mix Layer's RGB channels; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC RGB Displacement Dissolve | fx-bcc-bcc-transitions-bcc-rgb-displacement-dissolve | THIRD-PARTY-PROPRIETARY | BCC RGB Displacement Dissolve (Transitions) transitions between layers by animating RGB-channel displacement and misalignment; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC RGB Edges | fx-bcc-bcc-stylize-bcc-rgb-edges | THIRD-PARTY-PROPRIETARY | BCC RGB Edges (Stylize) detects edges separately in each RGB channel, builds a new RGB image from those edges; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC RGB PixelNoise | fx-bcc-bcc-stylize-bcc-rgb-pixelnoise | THIRD-PARTY-PROPRIETARY | BCC RGB PixelNoise (Stylize) adds noise independently to each RGB color channel; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Ribbon Wipe | fx-bcc-bcc-transitions-bcc-ribbon-wipe | THIRD-PARTY-PROPRIETARY | BCC Ribbon Wipe (Transitions) moves between two layers by animating parallel transparent stripes or ribbons; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Rings Wipe | fx-bcc-bcc-transitions-bcc-rings-wipe | THIRD-PARTY-PROPRIETARY | BCC Rings Wipe (Transitions) produces a radial transition composed of separate ring bands; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Ripple Dissolve | fx-bcc-bcc-transitions-bcc-ripple-dissolve-1 | THIRD-PARTY-PROPRIETARY | BCC Ripple Dissolve (Transitions) applies a distortion resembling the ripples made by a raindrop or pebble hitting still water; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Scatterize | fx-bcc-bcc-stylize-bcc-scatterize | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS, HOST-MASK-PATH, HOST-TRACKING | BCC Scatterize (Stylize) shuffles the source image's pixels to produce a scattered look; skipped as closed-source proprietary code needing layer-bounds/output resizing, host or Mocha mask paths and Mocha/host-level tracking beyond SDK v3. |
| BCC Snow | fx-bcc-bcc-particles-bcc-snow | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, HOST-MASK-PATH | BCC Snow (Particles) is an auto-animated generator; skipped as closed-source proprietary code needing a particle simulation engine and host or Mocha mask paths beyond SDK v3. |
| BCC Sphere | fx-bcc-bcc-perspective-bcc-sphere | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-MOTION-BLUR | BCC Sphere (Perspective) maps a source image onto a 3D-modeled sphere; skipped as closed-source proprietary code needing a built-in 3D renderer and subframe motion-blur sampling beyond SDK v3. |
| BCC Sphere Transition | fx-bcc-bcc-perspective-bcc-sphere-transition | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER | BCC Sphere Transition (Perspective) maps the source image onto a sphere; skipped as closed-source proprietary code needing a built-in 3D renderer beyond SDK v3. |
| BCC Spotlight | fx-bcc-bcc-lights-bcc-spotlight | THIRD-PARTY-PROPRIETARY | BCC Spotlight (Lights) produces a realistic spotlight; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Spray Paint Noise | fx-bcc-bcc-art-looks-bcc-spray-paint-noise | THIRD-PARTY-PROPRIETARY | BCC Spray Paint Noise (Art Looks) applies a flat spray-paint color to the image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Stage Light | fx-bcc-bcc-lights-bcc-stage-light | THIRD-PARTY-PROPRIETARY, HOST-3D-CAMERA, PROPRIETARY-3D-RENDERER | BCC Stage Light (Lights) produces realistic volumetric lighting effects that emulate stage lighting; skipped as closed-source proprietary code needing host 3D camera/light linkage and a built-in 3D renderer beyond SDK v3. |
| BCC Temporal Blur | fx-bcc-bcc-time-bcc-temporal-blur | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH, MULTI-FRAME-HISTORY | BCC Temporal Blur (Time) blurs an image over time by averaging two or more source frames to produce each output frame; skipped as closed-source proprietary code needing arbitrary frame fetching and multi-frame history beyond SDK v3. |
| BCC Text | fx-bcc-bcc-3d-objects-bcc-text | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-MOTION-BLUR, FONT-TEXT, MULTI-FRAME-HISTORY | BCC Text (3D Objects) creates vector-based 3D typography with per-letter animation and type-on tools; skipped as closed-source proprietary code needing 3D rendering, host camera/light linkage, motion-blur subframes, font text and temporal deflicker beyond SDK v3. |
| BCC Tile Mosaic | fx-bcc-bcc-art-looks-bcc-tile-mosaic | THIRD-PARTY-PROPRIETARY | BCC Tile Mosaic (Art Looks) is designed to emulate an image formed from cut ceramic or glass tiles; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Tile Wipe | fx-bcc-bcc-transitions-bcc-tile-wipe | THIRD-PARTY-PROPRIETARY | BCC Tile Wipe (Transitions) divides footage into tiles and animates tile scale and rotation to reveal the incoming layer; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Time Displacement | fx-bcc-bcc-time-bcc-time-displacement-1 | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH, INTERLACED-FIELDS | BCC Time Displacement (Time) displaces pixels through time using a map-layer channel, frame blending and deinterlace options; skipped as closed-source proprietary code needing arbitrary frame fetching and interlaced field handling beyond SDK v3. |
| BCC Title Studio | fx-bcc-bcc-3d-objects-bcc-title-studio | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, FONT-TEXT | BCC Title Studio (3D Objects) is an advanced plugin for 3D titling and animation; skipped as closed-source proprietary code needing a built-in 3D renderer and font/text rasterization beyond SDK v3. |
| BCC Trails | fx-bcc-bcc-time-bcc-trails | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH, MULTI-FRAME-HISTORY | BCC Trails (Time) creates motion trails, video echoes, and video feedback effects; skipped as closed-source proprietary code needing arbitrary frame fetching and multi-frame history beyond SDK v3. |
| BCC Trails Basic | fx-bcc-bcc-time-bcc-trails-basic | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH, MULTI-FRAME-HISTORY | BCC Trails Basic (Time) creates motion trails, video echoes, and video feedback effects; skipped as closed-source proprietary code needing arbitrary frame fetching and multi-frame history beyond SDK v3. |
| BCC Tritone | fx-bcc-bcc-color-and-tone-bcc-tritone | THIRD-PARTY-PROPRIETARY | BCC Tritone (Color and Tone) creates a toned image from the source image's luma channel or any of its RGB channels; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Tritone Dissolve | fx-bcc-bcc-transitions-bcc-tritone-dissolve | THIRD-PARTY-PROPRIETARY | BCC Tritone Dissolve (Transitions) produces a tint/tritone look with optional levels and gamma adjustments; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Turbulence | fx-bcc-bcc-warp-bcc-turbulence | THIRD-PARTY-PROPRIETARY | BCC Turbulence (Warp) generates auto-animated gel-like displacement fields from built-in Noise Map 2 turbulence; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Twirl | fx-bcc-bcc-warp-bcc-twirl | THIRD-PARTY-PROPRIETARY | BCC Twirl (Warp) rotates the image about a center point; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Twister | fx-bcc-bcc-transitions-bcc-twister | THIRD-PARTY-PROPRIETARY | BCC Twister (Transitions) transitions between images by imitating a tight twisting motion within the image plane; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Type-On Text | fx-bcc-bcc-3d-objects-bcc-type-on-text | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-MOTION-BLUR, HOST-MASK-PATH, EXTERNAL-DATA, FONT-TEXT | BCC Type-On Text (3D Objects) creates auto-animating 3D type-on/type-off text; skipped as closed-source proprietary code needing 3D rendering, host camera/light linkage, motion-blur subframes, host mask-path bevels, external textures and font text beyond SDK v3. |
| BCC Unsharp Mask | fx-bcc-bcc-blur-bcc-unsharp-mask | THIRD-PARTY-PROPRIETARY | BCC Unsharp Mask (Blur) applies a classic sharpening method comparable to the one used for film images; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC Video Morph | fx-bcc-bcc-warp-bcc-video-morph | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH | BCC Video Morph (Warp) warps and dissolves between two video clips using matched animated spline mask pairs; skipped as closed-source proprietary code needing host or Mocha mask paths beyond SDK v3. |
| BCC Videoscope | fx-bcc-bcc-color-and-tone-bcc-videoscope | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, EXTERNAL-DATA | BCC Videoscope (Color and Tone) is designed to help users measure chroma and luma values in a clip; skipped as closed-source proprietary code needing frame-wide statistics and external file data beyond SDK v3. |
| BCC VR Blur | fx-bcc-bcc-vr-bcc-vr-blur | THIRD-PARTY-PROPRIETARY, VR-CAMERA-METADATA | BCC VR Blur (VR) recreates the out-of-focus look of soft focus or a lens diffusion filter; skipped as closed-source proprietary code needing VR/stereo metadata handling beyond SDK v3. |
| BCC VR Flicker Fixer | fx-bcc-bcc-vr-bcc-vr-flicker-fixer | THIRD-PARTY-PROPRIETARY, VR-CAMERA-METADATA, GLOBAL-STATS, MULTI-FRAME-HISTORY, INTERLACED-FIELDS | BCC VR Flicker Fixer (VR) reduces 360 VR flicker with frame-analysis and temporal-smoothing methods; skipped as closed-source proprietary code needing VR/stereo metadata handling, frame-wide statistics, multi-frame history and interlaced field handling beyond SDK v3. |
| BCC VR insert | fx-bcc-bcc-vr-bcc-vr-insert | THIRD-PARTY-PROPRIETARY, VR-CAMERA-METADATA | BCC VR insert (VR) inserts a secondary clip, title or logo into mono or stereo 360 VR space with reorientation; skipped as closed-source proprietary code needing VR/stereo metadata handling beyond SDK v3. |
| BCC VR Reorient | fx-bcc-bcc-vr-bcc-vr-reorient | THIRD-PARTY-PROPRIETARY, VR-CAMERA-METADATA | BCC VR Reorient (VR) allows a VR 360 shot to be reoriented in true 360 VR space in either mono or stereo; skipped as closed-source proprietary code needing VR/stereo metadata handling beyond SDK v3. |
| BCC VR Sharpen | fx-bcc-bcc-vr-bcc-vr-sharpen | THIRD-PARTY-PROPRIETARY, VR-CAMERA-METADATA | BCC VR Sharpen (VR) sharpens 360 VR footage with four detail-scale passes and wrap-aware edge handling; skipped as closed-source proprietary code needing VR/stereo metadata handling beyond SDK v3. |
| BCC Warp | fx-bcc-bcc-warp-bcc-warp | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH | BCC Warp (Warp) produces static or animated image warps; skipped as closed-source proprietary code needing host or Mocha mask paths beyond SDK v3. |
| BCC Water Color | fx-bcc-bcc-art-looks-bcc-water-color | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY | BCC Water Color (Art Looks) accepts an image clip as input and produces a watercolor-stylized animation; skipped as closed-source proprietary code needing multi-frame history beyond SDK v3. |
| BCC Wild Cards | fx-bcc-bcc-particles-bcc-wild-cards | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-MOTION-BLUR, TEMPORAL-FRAME-FETCH | BCC Wild Cards (Particles) generates an array of 3D cards; skipped as closed-source proprietary code needing particle/3D rendering, host camera/lights, subframe motion blur and alternate-frame sampling beyond SDK v3. |
| BCC Wire Remover | fx-bcc-bcc-image-restoration-bcc-wire-remover | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | BCC Wire Remover (Image Restoration) removes wires or other unwanted objects from still or moving images; skipped as closed-source proprietary code needing arbitrary frame fetching beyond SDK v3. |
| BCC Z-blur | fx-bcc-bcc-blur-bcc-z-blur | THIRD-PARTY-PROPRIETARY | BCC Z-blur (Blur) works with a Z-map image to emulate rack focus; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Ambient Light | fx-bcc-bcc-lights-bcc-ambient-light | THIRD-PARTY-PROPRIETARY | BCC+ Ambient Light (Lights) adds non-directional light to a scene, raising overall brightness; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Atmospheric Glow | fx-bcc-bcc-film-style-bcc-atmospheric-glow | THIRD-PARTY-PROPRIETARY | BCC+ Atmospheric Glow (Film Style) is a glow-style mega-filter that brings instant atmospheric looks to an otherwise flat scene; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Atmospheric Glow Dissolve | fx-bcc-bcc-transitions-bcc-atmospheric-glow-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Atmospheric Glow Dissolve (Transitions) is a film-glow-based, auto-animating transition that adds atmospheric character to a flat scene; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Audio Visualizer | fx-bcc-bcc-time-bcc-audio-visualizer | THIRD-PARTY-PROPRIETARY, AUDIO-ABI, EXTERNAL-DATA, HOST-TRACKING, HOST-MASK-PATH, HOST-MOTION-BLUR | BCC+ Audio Visualizer (Time) generates auto-animating waveform or frequency graphics driven by an audio source; skipped as closed-source proprietary code needing audio/spectrum access, external audio files, Mocha tracking/masks and subframe corner-pin blur beyond SDK v3. |
| BCC+ Beauty Studio | fx-bcc-bcc-image-restoration-bcc-beauty-studio | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL, HOST-TRACKING, HOST-MASK-PATH | BCC+ Beauty Studio (Image Restoration) applies skin smoothing and digital makeup using an ML-generated facial/skin matte; skipped as closed-source proprietary code needing ML inference and Mocha mask paths/tracking beyond SDK v3. |
| BCC+ Black and White | fx-bcc-bcc-color-and-tone-bcc-black-and-white | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL, HOST-TRACKING, HOST-MASK-PATH | BCC+ Black and White (Color and Tone) converts color images to monochrome with photographic filter looks; skipped as closed-source proprietary code needing ML inference and Mocha mask paths/tracking beyond SDK v3. |
| BCC+ Bleach Bypass | fx-bcc-bcc-film-style-bcc-bleach-bypass | THIRD-PARTY-PROPRIETARY | BCC+ Bleach Bypass (Film Style) applies a film laboratory technique that skips the bleach stage in color processing; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Blur | fx-bcc-bcc-blur-bcc-blur | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | BCC+ Blur (Blur) emulates the look of shooting in soft focus or with lens diffusion; skipped as closed-source proprietary code needing layer-bounds/output resizing beyond SDK v3. |
| BCC+ Blur Dissolve | fx-bcc-bcc-transitions-bcc-blur-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Blur Dissolve (Transitions) auto-animates a blur between the outgoing and incoming clips to obscure the dissolve; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Borders | fx-bcc-bcc-art-looks-bcc-borders | THIRD-PARTY-PROPRIETARY | BCC+ Borders (Art Looks) lets you choose from a range of pre-made borders or create your own; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Bulge | fx-bcc-bcc-warp-bcc-bulge | THIRD-PARTY-PROPRIETARY | BCC+ Bulge (Warp) distorts an image by expanding or contracting pixels around a center point selected by the user; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Camera Shake | fx-bcc-bcc-lens-bcc-camera-shake | THIRD-PARTY-PROPRIETARY, HOST-MOTION-BLUR | BCC+ Camera Shake (Lens) reproduces realistic camera shake; skipped as closed-source proprietary code needing subframe motion-blur sampling beyond SDK v3. |
| BCC+ Camera Shake Dissolve | fx-bcc-bcc-transitions-bcc-camera-shake-dissolve | THIRD-PARTY-PROPRIETARY, HOST-MOTION-BLUR | BCC+ Camera Shake Dissolve (Transitions) auto-animates camera shake and distortion with subframe motion blur across the dissolve; skipped as closed-source proprietary code needing subframe motion-blur sampling beyond SDK v3. |
| BCC+ Center Spot | fx-bcc-bcc-optical-diffusion-bcc-center-spot | THIRD-PARTY-PROPRIETARY | BCC+ Center Spot (Optical Diffusion) diffuses and blurs distracting backgrounds while keeping a center spot in focus; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Channel Blur | fx-bcc-bcc-blur-bcc-channel-blur | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | BCC+ Channel Blur (Blur) blurs each RGBA channel independently with X/Y, edge and quality controls; skipped as closed-source proprietary code needing layer-bounds/output resizing beyond SDK v3. |
| BCC+ Channel Blur Dissolve | fx-bcc-bcc-transitions-bcc-channel-blur-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Channel Blur Dissolve (Transitions) creates a blur animation with independent blur-level controls for each RGBA color channel; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Channel Blur YUV | fx-bcc-bcc-blur-bcc-channel-blur-yuv | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | BCC+ Channel Blur YUV (Blur) blurs an image and offers options to control blur independently for each YUV channel; skipped as closed-source proprietary code needing layer-bounds/output resizing beyond SDK v3. |
| BCC+ Chroma Bands | fx-bcc-bcc-lights-bcc-chroma-bands | THIRD-PARTY-PROPRIETARY | BCC+ Chroma Bands (Lights) generates customizable rainbow diffraction patterns around a light source; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Chromatic Aberration | fx-bcc-bcc-lens-bcc-chromatic-aberration | THIRD-PARTY-PROPRIETARY | BCC+ Chromatic Aberration (Lens) simulates or corrects red/cyan, green/magenta and blue/yellow chromatic aberration fringes; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Color Gradient | fx-bcc-bcc-grads-and-tints-bcc-color-gradient | THIRD-PARTY-PROPRIETARY | BCC+ Color Gradient (Grads and Tints) colors and/or darkens just part of an image, allowing you to imitate any Color Gradient filter; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Color Infrared | fx-bcc-bcc-art-looks-bcc-color-infrared | THIRD-PARTY-PROPRIETARY | BCC+ Color Infrared (Art Looks) mimics the effect of infrared filters used with infrared-sensitive film or sensors; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Color Link | fx-bcc-bcc-color-and-tone-bcc-color-link | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, OUTPUT-DIMENSIONS, TEMPORAL-FRAME-FETCH | BCC+ Color Link (Color and Tone) colorizes a foreground layer with average or sampled colors from a background layer beneath it; skipped as closed-source proprietary code needing frame-wide statistics, layer-bounds/output resizing and arbitrary frame fetching beyond SDK v3. |
| BCC+ Color Paste | fx-bcc-bcc-key-and-blend-bcc-color-paste | THIRD-PARTY-PROPRIETARY | BCC+ Color Paste (Key and Blend) uses the foreground image's luminance values and applies them as color over the background; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Color Shadow | fx-bcc-bcc-art-looks-bcc-color-shadow | THIRD-PARTY-PROPRIETARY | BCC+ Color Shadow (Art Looks) creates a high-contrast image with a custom gradient laid over it; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Color Spot | fx-bcc-bcc-grads-and-tints-bcc-color-spot | THIRD-PARTY-PROPRIETARY | BCC+ Color Spot (Grads and Tints) tints the image with photographic filter presets while leaving a movable center spot uncorrected; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Colorize Gradient | fx-bcc-bcc-grads-and-tints-bcc-colorize-gradient | THIRD-PARTY-PROPRIETARY | BCC+ Colorize Gradient (Grads and Tints) applies multiple colors to the image based on the image's brightness values; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Composite | fx-bcc-bcc-key-and-blend-bcc-composite | THIRD-PARTY-PROPRIETARY | BCC+ Composite (Key and Blend) places a foreground over a background through a matte and can add drop shadows; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Crash Zoom Dissolve | fx-bcc-bcc-transitions-bcc-crash-zoom-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Crash Zoom Dissolve (Transitions) simulates a rapid zoom distortion in the source footage; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Cross Processing | fx-bcc-bcc-film-style-bcc-cross-processing | THIRD-PARTY-PROPRIETARY | BCC+ Cross Processing (Film Style) simulates C41/E6 cross-processing color shifts and contrast; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Cross Zom Dissolve | fx-bcc-bcc-transitions-bcc-cross-zom-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Cross Zom Dissolve (Transitions) reproduces a rapid zoom distortion in the source footage; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Curl | fx-bcc-bcc-warp-bcc-curl | THIRD-PARTY-PROPRIETARY | BCC+ Curl (Warp) produces organic, swirling warps that animate on their own and move fluidly through the image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Curl Dissolve | fx-bcc-bcc-transitions-bcc-curl-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Curl Dissolve (Transitions) creates a fluid, organic dissolve using animated curling distortions; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Day For Night | fx-bcc-bcc-film-style-bcc-day-for-night | THIRD-PARTY-PROPRIETARY | BCC+ Day For Night (Film Style) simulates daylight footage reprocessed to look like nighttime; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ DeBand | fx-bcc-bcc-image-restoration-bcc-deband | THIRD-PARTY-PROPRIETARY | BCC+ DeBand (Image Restoration) eliminates banding artifacts while preserving image detail; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ DeBlock | fx-bcc-bcc-image-restoration-bcc-deblock | THIRD-PARTY-PROPRIETARY | BCC+ DeBlock (Image Restoration) automatically helps remove blocking artifacts caused by high compression factors; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ DeFog | fx-bcc-bcc-color-and-tone-bcc-defog | THIRD-PARTY-PROPRIETARY | BCC+ DeFog (Color and Tone) restores contrast and color to foggy or misty scenes; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ DeFringe | fx-bcc-bcc-lens-bcc-defringe | THIRD-PARTY-PROPRIETARY | BCC+ DeFringe (Lens) separates out and eliminates several forms of color fringing; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Deinterlace ML | fx-bcc-bcc-image-restoration-bcc-deinterlace-ml | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL, INTERLACED-FIELDS, MULTI-FRAME-HISTORY | BCC+ Deinterlace ML (Image Restoration) converts interlaced footage to progressive frames, including 24p pulldown cadences; skipped as closed-source proprietary code needing bundled ML model inference, interlaced field handling and multi-frame history beyond SDK v3. |
| BCC+ DeNoise ML | fx-bcc-bcc-image-restoration-bcc-denoise-ml | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL | BCC+ DeNoise ML (Image Restoration) is a machine-learning image denoiser designed for straightforward drag-and-drop operation; skipped as closed-source proprietary code needing bundled ML model inference beyond SDK v3. |
| BCC+ Depth Map ML | fx-bcc-bcc-key-and-blend-bcc-depth-map-ml | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL, MULTI-FRAME-HISTORY | BCC+ Depth Map ML (Key and Blend) automatically creates a greyscale depth map of the filtered source for use in compositing; skipped as closed-source proprietary code needing bundled ML model inference and multi-frame history beyond SDK v3. |
| BCC+ Depth of Field | fx-bcc-bcc-optical-diffusion-bcc-depth-of-field | THIRD-PARTY-PROPRIETARY | BCC+ Depth of Field (Optical Diffusion) simulates depth of field by isolating and blurring only a portion of the image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Depth Wipe ML | fx-bcc-bcc-transitions-bcc-depth-wipe-ml | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL | BCC+ Depth Wipe ML (Transitions) creates an ML-driven depth wipe from foreground to background between clips; skipped as closed-source proprietary code needing bundled ML model inference beyond SDK v3. |
| BCC+ Detail | fx-bcc-bcc-blur-bcc-detail | THIRD-PARTY-PROPRIETARY | BCC+ Detail (Blur) presents a new method for selective sharpening, detail enhancement, and edge-aware smoothing; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Develop | fx-bcc-bcc-color-and-tone-bcc-develop | THIRD-PARTY-PROPRIETARY | BCC+ Develop (Color and Tone) supplies developing controls for globally adjusting an image's color and tonal scale; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Diffusion | fx-bcc-bcc-optical-diffusion-bcc-diffusion | THIRD-PARTY-PROPRIETARY | BCC+ Diffusion (Optical Diffusion) creates atmosphere by reducing contrast and producing a glow around highlights or shadows; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Directional Blur | fx-bcc-bcc-blur-bcc-directional-blur | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | BCC+ Directional Blur (Blur) enables image blurring with independent control over the blur level along the x and y axes; skipped as closed-source proprietary code needing layer-bounds/output resizing beyond SDK v3. |
| BCC+ Directional Blur Dissolve | fx-bcc-bcc-transitions-bcc-directional-blur-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Directional Blur Dissolve (Transitions) auto-animates directional blur across a dissolve to obscure the cut; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Displacement Dissolve | fx-bcc-bcc-transitions-bcc-displacement-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Displacement Dissolve (Transitions) auto-animates displacement and glitch effects across a dissolve between clips; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Displacement Map | fx-bcc-bcc-warp-bcc-displacement-map | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | BCC+ Displacement Map (Warp) displaces source pixels horizontally and vertically using a separate luma or color map; skipped as closed-source proprietary code needing external file data beyond SDK v3. |
| BCC+ Dissolve | fx-bcc-bcc-transitions-bcc-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Dissolve (Transitions) automatically handles animation of the clip-to-clip dissolve; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Double Fog | fx-bcc-bcc-optical-diffusion-bcc-double-fog | THIRD-PARTY-PROPRIETARY | BCC+ Double Fog (Optical Diffusion) gives the image a soft, hazy mist; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Dual Gradient | fx-bcc-bcc-grads-and-tints-bcc-dual-gradient | THIRD-PARTY-PROPRIETARY | BCC+ Dual Gradient (Grads and Tints) applies two photographic filters to an image and blends them with a gradient; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Edge Cleaner | fx-bcc-bcc-key-and-blend-bcc-edge-cleaner | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY | BCC+ Edge Cleaner (Key and Blend) provides spatial and temporal control over keyed edges; skipped as closed-source proprietary code needing multi-frame history beyond SDK v3. |
| BCC+ Edge Composite | fx-bcc-bcc-key-and-blend-bcc-edge-composite | THIRD-PARTY-PROPRIETARY | BCC+ Edge Composite (Key and Blend) automatically creates an edge matte from an existing alpha channel; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Enhancing | fx-bcc-bcc-color-and-tone-bcc-enhancing | THIRD-PARTY-PROPRIETARY | BCC+ Enhancing (Color and Tone) lets the user selectively boost any chosen color so it stands out; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Eye Light | fx-bcc-bcc-lights-bcc-eye-light | THIRD-PARTY-PROPRIETARY | BCC+ Eye Light (Lights) creates a targeted light that can be positioned around a person's eyes; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ F Stop | fx-bcc-bcc-color-and-tone-bcc-f-stop | THIRD-PARTY-PROPRIETARY | BCC+ F Stop (Color and Tone) adjusts channel exposure values in increments equivalent to photographic lens f-stops; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Face ML | fx-bcc-bcc-key-and-blend-bcc-face-ml | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL, HOST-TRACKING | BCC+ Face ML (Key and Blend) detects faces and auto-tracks segmented mask shapes for lips, eyes and other facial features; skipped as closed-source proprietary code needing bundled ML model inference and Mocha/host-level tracking beyond SDK v3. |
| BCC+ Film Glow | fx-bcc-bcc-film-style-bcc-film-glow | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | BCC+ Film Glow (Film Style) recreates the traditional bloom that occurs when a frame is exposed to a strong light source; skipped as closed-source proprietary code needing layer-bounds/output resizing beyond SDK v3. |
| BCC+ Film Glow Dissolve | fx-bcc-bcc-transitions-bcc-film-glow-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Film Glow Dissolve (Transitions) auto-animates film glow over a dissolve to obscure the cut; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Film Grunge | fx-bcc-bcc-film-style-bcc-film-grunge | THIRD-PARTY-PROPRIETARY | BCC+ Film Grunge (Film Style) overlays dirt, hair, scratches, stains, splotches, gate weave, flicker, vignetting, and grain; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Film Roll | fx-bcc-bcc-transitions-bcc-film-roll | THIRD-PARTY-PROPRIETARY | BCC+ Film Roll (Transitions) auto-animates a grungy, damaged, glowing film-roll transition; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Film Stocks | fx-bcc-bcc-film-style-bcc-film-stocks | THIRD-PARTY-PROPRIETARY | BCC+ Film Stocks (Film Style) simulates 294 photographic, motion-picture and historical film stocks; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Flashing | fx-bcc-bcc-film-style-bcc-flashing | THIRD-PARTY-PROPRIETARY | BCC+ Flashing (Film Style) lets you apply photographic filters that reduce contrast in shadows or highlights; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Florescent | fx-bcc-bcc-color-and-tone-bcc-florescent | THIRD-PARTY-PROPRIETARY | BCC+ Florescent (Color and Tone) removes the green cast produced by fluorescent light bulbs; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Flutter Cut | fx-bcc-bcc-transitions-bcc-flutter-cut | THIRD-PARTY-PROPRIETARY | BCC+ Flutter Cut (Transitions) creates a fluttering, strobe-like result throughout the transition; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Fog | fx-bcc-bcc-optical-diffusion-bcc-fog | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL, HOST-TRACKING, HOST-MASK-PATH | BCC+ Fog (Optical Diffusion) lays a soft, misty haze over the image and makes highlights glow; skipped as closed-source proprietary code needing ML inference and Mocha mask paths/tracking beyond SDK v3. |
| BCC+ Frame Fixer ML | fx-bcc-bcc-image-restoration-bcc-frame-fixer-ml | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL, TEMPORAL-FRAME-FETCH, MULTI-FRAME-HISTORY | BCC+ Frame Fixer ML (Image Restoration) repairs flash frames, glitches and damaged archival frames using an AI/ML engine; skipped as closed-source proprietary code needing bundled ML model inference, arbitrary frame fetching and multi-frame history beyond SDK v3. |
| BCC+ Frost | fx-bcc-bcc-optical-diffusion-bcc-frost | THIRD-PARTY-PROPRIETARY | BCC+ Frost (Optical Diffusion) makes highlights glow and lowers contrast while softening facial blemishes and wrinkles; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Gels | fx-bcc-bcc-grads-and-tints-bcc-gels | THIRD-PARTY-PROPRIETARY | BCC+ Gels (Grads and Tints) provides photographic color gels used in front of lights; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Glow | fx-bcc-bcc-lights-bcc-glow | THIRD-PARTY-PROPRIETARY | BCC+ Glow (Lights) adds glow and bloom effects around chosen regions of the image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Glow Darks | fx-bcc-bcc-lights-bcc-glow-darks | THIRD-PARTY-PROPRIETARY | BCC+ Glow Darks (Lights) adds glow and bloom effects around dark regions of the image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Glow Edges | fx-bcc-bcc-lights-bcc-glow-edges | THIRD-PARTY-PROPRIETARY | BCC+ Glow Edges (Lights) singles out lines and edges in an image, then applies glow only there, giving a stylized look; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Grade | fx-bcc-bcc-color-and-tone-bcc-grade | THIRD-PARTY-PROPRIETARY | BCC+ Grade (Color and Tone) adjusts color, saturation and shadows/midtones/highlights independently; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Grain | fx-bcc-bcc-film-style-bcc-grain | THIRD-PARTY-PROPRIETARY | BCC+ Grain (Film Style) is a revised film-grain emulation that supersedes the legacy BCC Film Grain filter; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Grid | fx-bcc-bcc-textures-bcc-grid | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, HOST-MOTION-BLUR | BCC+ Grid (Textures) creates customizable 2D grids with a tracked 3D DVE plane and corner pinning; skipped as closed-source proprietary code needing Mocha/host-level tracking and subframe motion-blur sampling beyond SDK v3. |
| BCC+ Halo | fx-bcc-bcc-optical-diffusion-bcc-halo | THIRD-PARTY-PROPRIETARY | BCC+ Halo (Optical Diffusion) reduces contrast and adds a glow to highlights; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Harris Shutter | fx-bcc-bcc-art-looks-bcc-harris-shutter | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | BCC+ Harris Shutter (Art Looks) assigns separate R/G/B sources or time-offset channel frames for Harris Shutter streaks; skipped as closed-source proprietary code needing arbitrary frame fetching beyond SDK v3. |
| BCC+ Haze | fx-bcc-bcc-color-and-tone-bcc-haze | THIRD-PARTY-PROPRIETARY | BCC+ Haze (Color and Tone) absorbs UV light to reduce excessive blue and removes haze; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ High Contrast | fx-bcc-bcc-color-and-tone-bcc-high-contrast | THIRD-PARTY-PROPRIETARY | BCC+ High Contrast (Color and Tone) lets you produce an extremely high-contrast image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Holdout Composite | fx-bcc-bcc-key-and-blend-bcc-holdout-composite | THIRD-PARTY-PROPRIETARY | BCC+ Holdout Composite (Key and Blend) is a two-layer/track effect for compositing images such as fire, explosions, and smoke; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Ice Halos | fx-bcc-bcc-lights-bcc-ice-halos | THIRD-PARTY-PROPRIETARY | BCC+ Ice Halos (Lights) produces atmospheric halo effects; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Infrared | fx-bcc-bcc-art-looks-bcc-infrared | THIRD-PARTY-PROPRIETARY | BCC+ Infrared (Art Looks) mimics the effect of infrared filters used with infrared-sensitive film or sensors; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Jump Cut ML | fx-bcc-bcc-transitions-bcc-jump-cut-ml | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL, OPTICAL-FLOW, HOST-MOTION-BLUR | BCC+ Jump Cut ML (Transitions) uses ML optical-flow warping and motion-blur sampling to hide jump cuts between clips; skipped as closed-source proprietary code needing bundled ML model inference, dense optical flow and subframe motion-blur sampling beyond SDK v3. |
| BCC+ Kelvin | fx-bcc-bcc-color-and-tone-bcc-kelvin | THIRD-PARTY-PROPRIETARY | BCC+ Kelvin (Color and Tone) adjusts color temperature in degrees Kelvin with tint and mix controls; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Key Light | fx-bcc-bcc-lights-bcc-key-light | THIRD-PARTY-PROPRIETARY | BCC+ Key Light (Lights) lets you relight an image using either a directional light or a point light; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Lens Blur | fx-bcc-bcc-blur-bcc-lens-blur | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS, PROPRIETARY-ML-MODEL | BCC+ Lens Blur (Blur) emulates lens-diaphragm bokeh with optional Z-layer or ML depth map; skipped as closed-source proprietary code needing layer-bounds/output resizing and bundled ML model inference beyond SDK v3. |
| BCC+ Lens Distortion | fx-bcc-bcc-lens-bcc-lens-distortion | THIRD-PARTY-PROPRIETARY | BCC+ Lens Distortion (Lens) corrects barrel and pincushion distortion caused by camera lenses; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Lens Flare | fx-bcc-bcc-lights-bcc-lens-flare | THIRD-PARTY-PROPRIETARY | BCC+ Lens Flare (Lights) adds photo-realistic lens flare effects to a scene; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Lens Flare Dissolve | fx-bcc-bcc-transitions-bcc-lens-flare-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Lens Flare Dissolve (Transitions) auto-animates stylized lens flares across the dissolve; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ License Plate ML | fx-bcc-bcc-match-move-bcc-license-plate-ml | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL, HOST-TRACKING, HOST-MASK-PATH | BCC+ License Plate ML (Match Move) uses ML or Mocha tracking to find, mask and obscure license plates across frames; skipped as closed-source proprietary code needing bundled ML model inference, Mocha/host-level tracking and host or Mocha mask paths beyond SDK v3. |
| BCC+ Light | fx-bcc-bcc-lights-bcc-light | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | BCC+ Light (Lights) lets you add light to a scene that previously had none; skipped as closed-source proprietary code needing external file data beyond SDK v3. |
| BCC+ Light Flicker | fx-bcc-bcc-film-style-bcc-light-flicker | THIRD-PARTY-PROPRIETARY | BCC+ Light Flicker (Film Style) makes it easy to add either precise or random light flicker to any shot; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Light Leaks | fx-bcc-bcc-lights-bcc-light-leaks | THIRD-PARTY-PROPRIETARY | BCC+ Light Leaks (Lights) imitates the look of light leaking through camera gaps and partly exposing film or sensor; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Light Leaks Dissolve | fx-bcc-bcc-transitions-bcc-light-leaks-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Light Leaks Dissolve (Transitions) auto-animates light-leak patterns across a dissolve between clips; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Light Wrap | fx-bcc-bcc-key-and-blend-bcc-light-wrap | THIRD-PARTY-PROPRIETARY | BCC+ Light Wrap (Key and Blend) reflects the background image around the foreground's edges to create a border; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Linear Color Key | fx-bcc-bcc-key-and-blend-bcc-linear-color-key | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH, HOST-TRACKING | BCC+ Linear Color Key (Key and Blend) builds an alpha key by color distance from a key color across multiple color spaces; skipped as closed-source proprietary code needing host or Mocha mask paths and Mocha/host-level tracking beyond SDK v3. |
| BCC+ Linear Luma Key | fx-bcc-bcc-key-and-blend-bcc-linear-luma-key | THIRD-PARTY-PROPRIETARY | BCC+ Linear Luma Key (Key and Blend) derives a key from one source channel; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Linear Wipe | fx-bcc-bcc-transitions-bcc-linear-wipe | THIRD-PARTY-PROPRIETARY | BCC+ Linear Wipe (Transitions) is an auto-animating effect that produces a straight-line linear wipe between two clips; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Looks | fx-bcc-bcc-film-style-bcc-looks | THIRD-PARTY-PROPRIETARY | BCC+ Looks (Film Style) simulates photographic/film looks, diffusion filters, lighting gels and film stocks; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Low Contrast | fx-bcc-bcc-color-and-tone-bcc-low-contrast | THIRD-PARTY-PROPRIETARY | BCC+ Low Contrast (Color and Tone) spreads highlights into darker areas, lowers contrast, and preserves bright areas as bright; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Magic Sharp | fx-bcc-bcc-image-restoration-bcc-magic-sharp | THIRD-PARTY-PROPRIETARY | BCC+ Magic Sharp (Image Restoration) enhances image detail while reducing artifacts typical of conventional sharpening tools; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Mate Refine ML | fx-bcc-bcc-key-and-blend-bcc-mate-refine-ml | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL | BCC+ Mate Refine ML (Key and Blend) helps users recover fine detail from a live keyed source; skipped as closed-source proprietary code needing bundled ML model inference beyond SDK v3. |
| BCC+ Math Composite | fx-bcc-bcc-key-and-blend-bcc-math-composite | THIRD-PARTY-PROPRIETARY | BCC+ Math Composite (Key and Blend) merges two clips through a single blend mode; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Mist | fx-bcc-bcc-optical-diffusion-bcc-mist | THIRD-PARTY-PROPRIETARY | BCC+ Mist (Optical Diffusion) reduces contrast while giving highlights a glow; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Mosaic | fx-bcc-bcc-stylize-bcc-mosaic | THIRD-PARTY-PROPRIETARY | BCC+ Mosaic (Stylize) produces a pixelated version of the source image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Mosaic Dissolve | fx-bcc-bcc-transitions-bcc-mosaic-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Mosaic Dissolve (Transitions) lays an animated mosaic pixel pattern over the combined incoming and outgoing dissolve; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Motion Blur ML | fx-bcc-bcc-blur-bcc-motion-blur-ml | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL, OPTICAL-FLOW, HOST-MOTION-BLUR | BCC+ Motion Blur ML (Blur) computes optical-flow motion and synthesizes directional motion blur using bundled ML models; skipped as closed-source proprietary code needing bundled ML model inference, dense optical flow and subframe motion-blur sampling beyond SDK v3. |
| BCC+ Multi-Star | fx-bcc-bcc-lights-bcc-multi-star | THIRD-PARTY-PROPRIETARY | BCC+ Multi-Star (Lights) produces multi-point star shapes within image highlights; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Multi-Star Dissolve | fx-bcc-bcc-transitions-bcc-multi-star-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Multi-Star Dissolve (Transitions) auto-animates multi-point highlight stars across a dissolve; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ ND Gradient | fx-bcc-bcc-grads-and-tints-bcc-nd-gradient | THIRD-PARTY-PROPRIETARY | BCC+ ND Gradient (Grads and Tints) darkens part of the image with a graduated neutral-density transition; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Net | fx-bcc-bcc-optical-diffusion-bcc-net | THIRD-PARTY-PROPRIETARY | BCC+ Net (Optical Diffusion) softens facial imperfections while retaining image clarity; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Night Vision | fx-bcc-bcc-art-looks-bcc-night-vision | THIRD-PARTY-PROPRIETARY | BCC+ Night Vision (Art Looks) reproduces the appearance of a night-vision lens; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Noise Map Studio | fx-bcc-bcc-textures-bcc-noise-map-studio | THIRD-PARTY-PROPRIETARY | BCC+ Noise Map Studio (Textures) generates evolving 3D procedural noise maps with auto-loop or keyframed evolution; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Non-Additive Mix | fx-bcc-bcc-key-and-blend-bcc-non-additive-mix | THIRD-PARTY-PROPRIETARY | BCC+ Non-Additive Mix (Key and Blend) combines two images by relative luminance and mix percentage; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Optical Dissolve | fx-bcc-bcc-key-and-blend-bcc-optical-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Optical Dissolve (Key and Blend) uses a power function to emulate an optical film dissolve; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Orbs | fx-bcc-bcc-film-style-bcc-orbs | THIRD-PARTY-PROPRIETARY | BCC+ Orbs (Film Style) produces colored orb shapes that animate automatically along random paths; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Orbs Dissolve | fx-bcc-bcc-transitions-bcc-orbs-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Orbs Dissolve (Transitions) adds colored orb shapes moving automatically in random directions throughout the dissolve; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Overexpose | fx-bcc-bcc-lights-bcc-overexpose | THIRD-PARTY-PROPRIETARY | BCC+ Overexpose (Lights) simulates overexposure from stopping down a film camera; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Photographic | fx-bcc-bcc-grads-and-tints-bcc-photographic | THIRD-PARTY-PROPRIETARY | BCC+ Photographic (Grads and Tints) provides a digital counterpart to the Kodak® Wratten® Gelatin Filters set; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Pixel Chooser | fx-bcc-bcc-key-and-blend-bcc-pixel-chooser | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH, HOST-TRACKING, PROPRIETARY-ML-MODEL | BCC+ Pixel Chooser (Key and Blend) generates image, gradient, vector and depth masks with Mocha and ML object-matte tools; skipped as closed-source proprietary code needing Mocha mask paths/tracking and ML inference beyond SDK v3. |
| BCC+ Polar Displacement | fx-bcc-bcc-warp-bcc-polar-displacement | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | BCC+ Polar Displacement (Warp) warps and wraps the source into a circular shape resembling a flattened sphere; skipped as closed-source proprietary code needing external file data beyond SDK v3. |
| BCC+ Polar Warp | fx-bcc-bcc-warp-bcc-polar-warp | THIRD-PARTY-PROPRIETARY | BCC+ Polar Warp (Warp) auto-animates polar wrapping and swirling of the source into a circular form; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Polarizer | fx-bcc-bcc-color-and-tone-bcc-polarizer | THIRD-PARTY-PROPRIETARY | BCC+ Polarizer (Color and Tone) simulates the effect of polarizing filters on footage; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Primatte Studio | fx-bcc-bcc-key-and-blend-bcc-primatte-studio | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, MULTI-FRAME-HISTORY, HOST-MASK-PATH, HOST-TRACKING, PROPRIETARY-ML-MODEL | BCC+ Primatte Studio (Key and Blend) extracts a transparency matte from single-color backgrounds using the Primatte keying algorithm; skipped as closed-source proprietary code needing frame-wide analysis, temporal smoothing, Mocha masks/tracking and ML inference beyond SDK v3. |
| BCC+ Prism | fx-bcc-bcc-stylize-bcc-prism | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | BCC+ Prism (Stylize) produces prismatic color aberrations in the filtered source; skipped as closed-source proprietary code needing layer-bounds/output resizing beyond SDK v3. |
| BCC+ Prism Dissolve | fx-bcc-bcc-transitions-bcc-prism-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Prism Dissolve (Transitions) auto-animates prismatic color aberration across a dissolve; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Rack Focus | fx-bcc-bcc-optical-diffusion-bcc-rack-focus | THIRD-PARTY-PROPRIETARY | BCC+ Rack Focus (Optical Diffusion) recreates true camera defocus by introducing lens bokeh effects; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Rack Focus Dissolve | fx-bcc-bcc-transitions-bcc-rack-focus-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Rack Focus Dissolve (Transitions) automatically animates a true camera defocus; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Radial Blur | fx-bcc-bcc-blur-bcc-radial-blur | THIRD-PARTY-PROPRIETARY | BCC+ Radial Blur (Blur) creates a blur around a specific point, simulating the effect of a camera zooming or rotating; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Radial Exposure | fx-bcc-bcc-lens-bcc-radial-exposure | THIRD-PARTY-PROPRIETARY | BCC+ Radial Exposure (Lens) brightens and/or darkens the center or edges of an image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Radial Tint | fx-bcc-bcc-grads-and-tints-bcc-radial-tint | THIRD-PARTY-PROPRIETARY | BCC+ Radial Tint (Grads and Tints) applies color tinting to an image with multi-color filters that graduate radially; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Radial Wipe | fx-bcc-bcc-transitions-bcc-radial-wipe | THIRD-PARTY-PROPRIETARY | BCC+ Radial Wipe (Transitions) produces an automatically animated circular wipe between two clips; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Rays | fx-bcc-bcc-lights-bcc-rays | THIRD-PARTY-PROPRIETARY | BCC+ Rays (Lights) creates volumetric light-ray effects expanding from image highlight areas; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Rays Dissolve | fx-bcc-bcc-transitions-bcc-rays-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Rays Dissolve (Transitions) auto-animates volumetric light rays across a dissolve between clips; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Rectangular Wipe | fx-bcc-bcc-transitions-bcc-rectangular-wipe | THIRD-PARTY-PROPRIETARY | BCC+ Rectangular Wipe (Transitions) produces an automatically animated rectangular wipe between two clips; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Reflector | fx-bcc-bcc-lights-bcc-reflector | THIRD-PARTY-PROPRIETARY | BCC+ Reflector (Lights) employs silver and gold reflectors to introduce white or gold light into shadow areas; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ ReLight | fx-bcc-bcc-lights-bcc-relight | THIRD-PARTY-PROPRIETARY | BCC+ ReLight (Lights) lets you add light to a scene where none existed before; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Retimer ML | fx-bcc-bcc-time-bcc-retimer-ml | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL, TEMPORAL-FRAME-FETCH, OPTICAL-FLOW, INTERLACED-FIELDS | BCC+ Retimer ML (Time) retimes clips for slow or super-slow motion using a trained ML engine; skipped as closed-source proprietary code needing bundled ML model inference, arbitrary frame fetching, dense optical flow and interlaced field handling beyond SDK v3. |
| BCC+ Ripple | fx-bcc-bcc-warp-bcc-ripple | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | BCC+ Ripple (Warp) simulates water ripples spreading outward from an origin point in a pool of water; skipped as closed-source proprietary code needing layer-bounds/output resizing beyond SDK v3. |
| BCC+ Ripple Dissolve | fx-bcc-bcc-transitions-bcc-ripple-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Ripple Dissolve (Transitions) auto-animates water-ripple distortion across a dissolve between clips; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Scanline | fx-bcc-bcc-stylize-bcc-scanline | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY | BCC+ Scanline (Stylize) generates rolling RGB scanlines with glitch and block-damage overlays over the source; skipped as closed-source proprietary code needing multi-frame history beyond SDK v3. |
| BCC+ Selective Saturation | fx-bcc-bcc-color-and-tone-bcc-selective-saturation | THIRD-PARTY-PROPRIETARY | BCC+ Selective Saturation (Color and Tone) lets the user adjust shadow, midtone, and highlight saturation independently; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Sepia | fx-bcc-bcc-grads-and-tints-bcc-sepia | THIRD-PARTY-PROPRIETARY | BCC+ Sepia (Grads and Tints) produces a warm brown tone that evokes a nostalgic feeling; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Shadows/Highlights | fx-bcc-bcc-color-and-tone-bcc-shadows-highlights | THIRD-PARTY-PROPRIETARY | BCC+ Shadows/Highlights (Color and Tone) reduces contrast uniformly across the image by lifting shadows and lowering highlights; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Silk | fx-bcc-bcc-optical-diffusion-bcc-silk | THIRD-PARTY-PROPRIETARY | BCC+ Silk (Optical Diffusion) softens wrinkles, blemishes, and fine detail to produce smooth skin textures; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Skin Tone | fx-bcc-bcc-grads-and-tints-bcc-skin-tone | THIRD-PARTY-PROPRIETARY | BCC+ Skin Tone (Grads and Tints) supplies a collection of colorization filters designed to enhance skin tones; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Smear Blur | fx-bcc-bcc-blur-bcc-smear-blur | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | BCC+ Smear Blur (Blur) smears pixels forward and backward along Z in straight or spiral paths; skipped as closed-source proprietary code needing layer-bounds/output resizing beyond SDK v3. |
| BCC+ Smoke and Fog | fx-bcc-bcc-film-style-bcc-smoke-and-fog | THIRD-PARTY-PROPRIETARY | BCC+ Smoke and Fog (Film Style) adds auto-evolving fog and smoke with color, speed and direction controls; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Smoke and Fog Dissolve | fx-bcc-bcc-transitions-bcc-smoke-and-fog-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Smoke and Fog Dissolve (Transitions) overlays realistic fog and smoke that evolve automatically throughout a dissolve transition; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Smoke Wipe | fx-bcc-bcc-transitions-bcc-smoke-wipe | THIRD-PARTY-PROPRIETARY | BCC+ Smoke Wipe (Transitions) auto-animates fog and smoke as a smoky wipe transition; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Spill Remover | fx-bcc-bcc-key-and-blend-bcc-spill-remover | THIRD-PARTY-PROPRIETARY | BCC+ Spill Remover (Key and Blend) removes green, blue or red screen spill or adds a light wrap around spill areas; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Spin Blur Dissolve | fx-bcc-bcc-transitions-bcc-spin-blur-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Spin Blur Dissolve (Transitions) auto-animates a clockwise or counterclockwise prismatic spin blur across a dissolve; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Split Field | fx-bcc-bcc-optical-diffusion-bcc-split-field | THIRD-PARTY-PROPRIETARY | BCC+ Split Field (Optical Diffusion) divides the image with a line that can be positioned, rotated, and blurred; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Split Tone | fx-bcc-bcc-grads-and-tints-bcc-split-tone | THIRD-PARTY-PROPRIETARY | BCC+ Split Tone (Grads and Tints) enables separate tinting of the shadows, midtones, and highlights; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ ST Map | fx-bcc-bcc-warp-bcc-st-map | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | BCC+ ST Map (Warp) warps a target layer using an ST map from the host timeline or an external file; skipped as closed-source proprietary code needing external file data beyond SDK v3. |
| BCC+ Streaks | fx-bcc-bcc-lights-bcc-streaks | THIRD-PARTY-PROPRIETARY | BCC+ Streaks (Lights) produces horizontal or vertical streaks around highlights in the image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Sunset | fx-bcc-bcc-grads-and-tints-bcc-sunset | THIRD-PARTY-PROPRIETARY | BCC+ Sunset (Grads and Tints) applies a warm sunset-style color look with mix-with-original and GPU rendering controls; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Super LED | fx-bcc-bcc-stylize-bcc-super-led | THIRD-PARTY-PROPRIETARY, AUDIO-ABI, EXTERNAL-DATA | BCC+ Super LED (Stylize) turns the source into a lit tiled LED sign with flicker, glow, glitch and smoke options; skipped as closed-source proprietary code needing audio sample/spectrum access and external file data beyond SDK v3. |
| BCC+ Swish Glow | fx-bcc-bcc-transitions-bcc-swish-glow | THIRD-PARTY-PROPRIETARY | BCC+ Swish Glow (Transitions) auto-animates a fast camera pan with soft film glow across the dissolve; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Swish Pan | fx-bcc-bcc-transitions-bcc-swish-pan | THIRD-PARTY-PROPRIETARY | BCC+ Swish Pan (Transitions) auto-animates a fast camera pan between outgoing and incoming clips; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Swish Prism | fx-bcc-bcc-transitions-bcc-swish-prism | THIRD-PARTY-PROPRIETARY | BCC+ Swish Prism (Transitions) auto-animates a fast camera pan with prismatic color split across the dissolve; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Swish Warp | fx-bcc-bcc-transitions-bcc-swish-warp | THIRD-PARTY-PROPRIETARY | BCC+ Swish Warp (Transitions) auto-animates a fast camera pan with lens distortion across the dissolve; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Texture Wipe | fx-bcc-bcc-transitions-bcc-texture-wipe | THIRD-PARTY-PROPRIETARY | BCC+ Texture Wipe (Transitions) auto-animates a luma-map texture wipe between outgoing and incoming clips; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Textures | fx-bcc-bcc-textures-bcc-textures | THIRD-PARTY-PROPRIETARY | BCC+ Textures (Textures) composites various built-in textures onto an image for stylized looks; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Three Strip | fx-bcc-bcc-film-style-bcc-three-strip | THIRD-PARTY-PROPRIETARY | BCC+ Three Strip (Film Style) recreates the saturated Technicolor Three Strip color process; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Time Displacement | fx-bcc-bcc-time-bcc-time-displacement | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH, EXTERNAL-DATA, INTERLACED-FIELDS | BCC+ Time Displacement (Time) moves pixels through time by blending frames sampled at different moments using a map; skipped as closed-source proprietary code needing arbitrary frame fetching, external file data and interlaced field handling beyond SDK v3. |
| BCC+ Tint | fx-bcc-bcc-grads-and-tints-bcc-tint | THIRD-PARTY-PROPRIETARY | BCC+ Tint (Grads and Tints) applies a chosen color to the whole image through multiple colorization modes; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Transform | fx-bcc-bcc-perspective-bcc-transform | THIRD-PARTY-PROPRIETARY, HOST-MOTION-BLUR, OUTPUT-DIMENSIONS | BCC+ Transform (Perspective) transforms an image with Position, Scale, Rotation, Corner-Pin, Shear, and Crop controls; skipped as closed-source proprietary code needing subframe motion-blur sampling and layer-bounds/output resizing beyond SDK v3. |
| BCC+ Two Strip | fx-bcc-bcc-film-style-bcc-two-strip | THIRD-PARTY-PROPRIETARY | BCC+ Two Strip (Film Style) emulates the Technicolor® Two Strip process, an early attempt at color motion pictures; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Two Way Key | fx-bcc-bcc-key-and-blend-bcc-two-way-key | THIRD-PARTY-PROPRIETARY | BCC+ Two Way Key (Key and Blend) keys out a chosen color while a keep color restores opacity to selected ranges; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ UpRes ML | fx-bcc-bcc-image-restoration-bcc-upres-ml | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL, OUTPUT-DIMENSIONS | BCC+ UpRes ML (Image Restoration) is a machine-learning image upscaler with a minimalist control panel for easy operation; skipped as closed-source proprietary code needing bundled ML model inference and layer-bounds/output resizing beyond SDK v3. |
| BCC+ Vector Blur | fx-bcc-bcc-blur-bcc-vector-blur | THIRD-PARTY-PROPRIETARY | BCC+ Vector Blur (Blur) moves pixels along a vector field to create complex directional blur and streaking effects; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Vector Blur Dissolve | fx-bcc-bcc-transitions-bcc-vector-blur-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Vector Blur Dissolve (Transitions) transitions between clips with directional motion-inspired vector blur and streaking; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Vector Displacement | fx-bcc-bcc-warp-bcc-vector-displacement | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | BCC+ Vector Displacement (Warp) uses the Map Layer's RGB channels to displace the image in three different directions; skipped as closed-source proprietary code needing external file data beyond SDK v3. |
| BCC+ Video Glitch | fx-bcc-bcc-stylize-bcc-video-glitch | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY | BCC+ Video Glitch (Stylize) simulates errors and artifacts that can appear during digital video playback; skipped as closed-source proprietary code needing multi-frame history beyond SDK v3. |
| BCC+ Video Glitch Dissolve | fx-bcc-bcc-transitions-bcc-video-glitch-dissolve | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY | BCC+ Video Glitch Dissolve (Transitions) auto-animates digital video glitches and block damage across a dissolve; skipped as closed-source proprietary code needing multi-frame history beyond SDK v3. |
| BCC+ Vignette | fx-bcc-bcc-film-style-bcc-vignette | THIRD-PARTY-PROPRIETARY | BCC+ Vignette (Film Style) creates the familiar photographic effect in which an image gradually fades into the background; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Vignette Wipe | fx-bcc-bcc-transitions-bcc-vignette-wipe | THIRD-PARTY-PROPRIETARY | BCC+ Vignette Wipe (Transitions) creates an automatically animated elliptical vignette wipe between two clips; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Waves | fx-bcc-bcc-warp-bcc-waves | THIRD-PARTY-PROPRIETARY | BCC+ Waves (Warp) distorts the source image with a set of parallel waves that move across the frame; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Waves Dissolve | fx-bcc-bcc-transitions-bcc-waves-dissolve | THIRD-PARTY-PROPRIETARY | BCC+ Waves Dissolve (Transitions) blends two shots using animated wave-based distortion; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Wide Angle Lens | fx-bcc-bcc-lens-bcc-wide-angle-lens | THIRD-PARTY-PROPRIETARY | BCC+ Wide Angle Lens (Lens) rapidly mimics a wide-angle lens by introducing controlled distortion into the image; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| BCC+ Witness Protection ML | fx-bcc-bcc-match-move-bcc-witness-protection-ml | THIRD-PARTY-PROPRIETARY, PROPRIETARY-ML-MODEL, HOST-TRACKING, HOST-MASK-PATH | BCC+ Witness Protection ML (Match Move) uses ML or Mocha tracking to find, mask and obscure faces across frames; skipped as closed-source proprietary code needing bundled ML model inference, Mocha/host-level tracking and host or Mocha mask paths beyond SDK v3. |
| BCC+ X-Ray | fx-bcc-bcc-art-looks-bcc-x-ray | THIRD-PARTY-PROPRIETARY | BCC+ X-Ray (Art Looks) reproduces the appearance of X-ray imagery; skipped as closed-source proprietary code with no portable SDK v3 implementation. |

### Boris FX Sapphire 2027 (298)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| AdvancedDefocus | fx-sapphire-advanceddefocus | THIRD-PARTY-PROPRIETARY, BUILT-IN-ASSET-LIBRARY | Proprietary Sapphire Blur+Sharpen circle-of-confusion defocus with iris shapes, a built-in custom-lens image library, vignette and grain; algorithm and assets are closed-source. |
| Aurora | fx-sapphire-aurora | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, HOST-MASK-PATH | Proprietary Sapphire Other Render aurora generator whose spline points can follow Mocha tracks or an AE Path in Follow Path mode; needs host tracking and host mask/path access. |
| AutoPaint | fx-sapphire-autopaint | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire AutoPaint & HalfTone effect: creates a paint-brushed copy of the source clip; closed-source algorithm/controls not reproducible exactly in v3. |
| BandPass | fx-sapphire-bandpass | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: produces an X-ray-style look with a band-pass filter; closed-source algorithm/controls not reproducible exactly in v3. |
| Beauty | fx-sapphire-beauty | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: applies smoothing, color correction, soft focus, and glow to skin areas; closed-source algorithm/controls not reproducible exactly in v3. |
| BleachBypass | fx-sapphire-bleachbypass | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Film Effects & Grain effect: reproduces a film process in which silver is retained in the negative rather than removed; closed-source algorithm/controls not reproducible exactly in v3. |
| Blur | fx-sapphire-blur | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: blurs the source clip by an arbitrary amount with a Gaussian, triangle, or box filter; closed-source algorithm/controls not reproducible exactly in v3. |
| BlurChannels | fx-sapphire-blurchannels | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: blurs individual channels of the source clip by arbitrary amounts using a Gaussian, triangle, or box filter; closed-source algorithm/controls not reproducible exactly in v3. |
| BlurChroma | fx-sapphire-blurchroma | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: splits the source into luminance and chrominance components; closed-source algorithm/controls not reproducible exactly in v3. |
| BlurDirectional | fx-sapphire-blurdirectional | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: blurs the source clip along a specified direction using a Gaussian, triangle, or box filter; closed-source algorithm/controls not reproducible exactly in v3. |
| BlurMoCurves | fx-sapphire-blurmocurves | THIRD-PARTY-PROPRIETARY, HOST-MOTION-BLUR, PARAM-HISTORY | Proprietary Sapphire Blur+Sharpen motion blur derived from animated Z Dist/Rotate/Shift transform curves between the current and next frame; needs parameter-curve subframe host motion-blur sampling not in v3. |
| BlurMotion | fx-sapphire-blurmotion | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: produces motion blur of the source clip between the From and To transformations you specify; closed-source algorithm/controls not reproducible exactly in v3. |
| BokehLights | fx-sapphire-bokehlights | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Lighting effect: creates randomized, out-of-focus light spots; closed-source algorithm/controls not reproducible exactly in v3. |
| BrushChalk | fx-sapphire-brushchalk | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire AutoPaint & HalfTone effect: mimics a chalk drawing by stacking brush strokes of varied sizes and directions; closed-source algorithm/controls not reproducible exactly in v3. |
| BrushOil | fx-sapphire-brushoil | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire AutoPaint & HalfTone effect: mimics an oil painting by layering brush strokes of varied sizes and directions; closed-source algorithm/controls not reproducible exactly in v3. |
| CardFlip | fx-sapphire-cardflip | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Transitions effect: acts as a transition between two clips: the outgoing clip slides or spins away to uncover the incoming clip behind it; closed-source algorithm/controls not reproducible exactly in v3. |
| Cartoon | fx-sapphire-cartoon | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire AutoPaint & HalfTone effect: creates a cartoon-style version of the source clip; closed-source algorithm/controls not reproducible exactly in v3. |
| CartoonPaint | fx-sapphire-cartoonpaint | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire AutoPaint & HalfTone effect: automatically produces a cartoon, paint-brushed version of the source clip; closed-source algorithm/controls not reproducible exactly in v3. |
| Caustics | fx-sapphire-caustics | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: simulates the light patterns formed when rays are reflected or refracted by a curved surface; closed-source algorithm/controls not reproducible exactly in v3. |
| ChannelSwitcher | fx-sapphire-channelswitcher | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: reorders the RGBA channels of the source clip; closed-source algorithm/controls not reproducible exactly in v3. |
| ClampChroma | fx-sapphire-clampchroma | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: lowers the chrominance of the input clip when necessary so it stays at or below a specified maximum; closed-source algorithm/controls not reproducible exactly in v3. |
| Clouds | fx-sapphire-clouds | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Fractal Clouds effect: creates a procedural noise texture; closed-source algorithm/controls not reproducible exactly in v3. |
| CloudsColorSmooth | fx-sapphire-cloudscolorsmooth | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Fractal Clouds effect: produces a full-color clouds texture, generating procedural noise independently for the red, green, and blue output channels; closed-source algorithm/controls not reproducible exactly in v3. |
| CloudsMultColor | fx-sapphire-cloudsmultcolor | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Fractal Clouds effect: creates procedural noise like S_Clouds and tints the colors with an additional color noise texture; closed-source algorithm/controls not reproducible exactly in v3. |
| CloudsPerspective | fx-sapphire-cloudsperspective | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Fractal Clouds effect: generates procedural noise that is transformed onto a 3D plane with perspective; closed-source algorithm/controls not reproducible exactly in v3. |
| CloudsPsyko | fx-sapphire-cloudspsyko | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Fractal Clouds effect: generates a procedural noise texture and passes it through a colorizing process; closed-source algorithm/controls not reproducible exactly in v3. |
| CloudsVortex | fx-sapphire-cloudsvortex | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Fractal Clouds effect: generates procedural noise that twists into a vortex; closed-source algorithm/controls not reproducible exactly in v3. |
| ColorFuse | fx-sapphire-colorfuse | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | Proprietary Sapphire Other Stylize color stylizer combining up to three user-selected external LUT files via file dialogs; v3 parameters and inputs cannot load arbitrary LUT files or reproduce its transforms. |
| Convolve | fx-sapphire-convolve | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: convolves a source image with a kernel, a mathematical operation in which the kernel acts as a filter shape for the source; closed-source algorithm/controls not reproducible exactly in v3. |
| ConvolveComp | fx-sapphire-convolvecomp | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: convolves front and back images with a kernel and composites them using a matte; closed-source algorithm/controls not reproducible exactly in v3. |
| Crosshatch | fx-sapphire-crosshatch | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire AutoPaint & HalfTone effect: simulates a pen-sketch crosshatched appearance with overlapping strokes; closed-source algorithm/controls not reproducible exactly in v3. |
| CutToDissolve | fx-sapphire-cuttodissolve | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects single-clip cut-to-dissolve effect that finds and analyzes the cut and blends frames around both sides; needs arbitrary past/future frame access beyond v3. |
| Deband | fx-sapphire-deband | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: removes banding artifacts by diffusing pixels across banded areas while preserving original edges; closed-source algorithm/controls not reproducible exactly in v3. |
| DefocusPrism | fx-sapphire-defocusprism | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: defocuses the source clip's color channels into rings; closed-source algorithm/controls not reproducible exactly in v3. |
| Diffuse | fx-sapphire-diffuse | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Film Effects & Grain effect: scrambles source pixels within an area determined by Diffuse Amount; closed-source algorithm/controls not reproducible exactly in v3. |
| DigitalDamage | fx-sapphire-digitaldamage | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Other Stylize digital TV corruption with freeze damage reusing every Nth source frame; needs arbitrary temporal frame fetch beyond v3 nearest-frame inputs. |
| Dissolve | fx-sapphire-dissolve | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: provides a basic cross-fade between two input clips; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveAutoPaint | fx-sapphire-dissolveautopaint | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: fades in a paint-brushed version of the starting clip; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveBlur | fx-sapphire-dissolveblur | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: transitions between two input clips while blurring each one; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveBubble | fx-sapphire-dissolvebubble | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: transitions between two input clips using a bubble warping function; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveDefocus | fx-sapphire-dissolvedefocus | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two input clips while shifting their focus; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveDiffuse | fx-sapphire-dissolvediffuse | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two input clips by scrambling pixels within a region whose size is set by Max Amount; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveDigitalDamage | fx-sapphire-dissolvedigitaldamage | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Dissolve Transitions digital-corruption dissolve whose freeze damage reuses every Nth frame; needs arbitrary temporal frame fetch beyond v3. |
| DissolveDistort | fx-sapphire-dissolvedistort | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two input clips while warping each with the gradient of the other; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveEdgeRays | fx-sapphire-dissolveedgerays | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two input clips into each other with animated edge rays added to the result; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveFilm | fx-sapphire-dissolvefilm | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two input clips with a film dissolve that offers selectable gamma; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveFlashbulbs | fx-sapphire-dissolveflashbulbs | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: mimics many flashbulbs going off during a dissolve between two clips; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveGlare | fx-sapphire-dissolveglare | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: two input clips dissolve into each other while animated glares are added to the result; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveGlint | fx-sapphire-dissolveglint | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two input clips with a bright glowing glint; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveGlintRainbow | fx-sapphire-dissolveglintrainbow | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two input clips using a bright glowing glint; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveGlow | fx-sapphire-dissolveglow | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two input clips with a bright glowing flash; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveLensFlare | fx-sapphire-dissolvelensflare | THIRD-PARTY-PROPRIETARY, BUILT-IN-ASSET-LIBRARY | Proprietary Sapphire Dissolve Transitions flare dissolve using the Flare Designer lens library and swept-hotspot controls; lens data and renderer are closed-source. |
| DissolveLightLeak | fx-sapphire-dissolvelightleak | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two input clips; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveLuma | fx-sapphire-dissolveluma | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two input clips using a pattern derived from their luminances; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolvePixelMosh | fx-sapphire-dissolvepixelmosh | THIRD-PARTY-PROPRIETARY, OPTICAL-FLOW, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Dissolve Transitions datamosh dissolve using dense optical-flow warping across held intervals and frames; needs optical flow and arbitrary temporal access beyond v3. |
| DissolvePixelSort | fx-sapphire-dissolvepixelsort | THIRD-PARTY-PROPRIETARY, CROSS-PIXEL-SORT, OUTPUT-DIMENSIONS | Proprietary Sapphire Dissolve Transitions pixel-sort dissolve that reorders pixels along scan lines before blending and can downsample output resolution; cross-pixel sorting and output resizing are unavailable in v3. |
| DissolvePuddle | fx-sapphire-dissolvepuddle | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two input clips while warping them with a circular wave pattern; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveRays | fx-sapphire-dissolverays | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two input clips into each other with animated rays added to the result; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveShake | fx-sapphire-dissolveshake | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two clips with a quick dissolve while applying a shaking motion that uses translation, zooming, and/or rotation; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveSpeckle | fx-sapphire-dissolvespeckle | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: blends two input clips using a speckled noise pattern; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveStatic | fx-sapphire-dissolvestatic | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: creates a transition between two input clips using randomized pixel static; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveTiles | fx-sapphire-dissolvetiles | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: transitions between two input clips by dividing each into tiles and shuffling them; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveUltraGlow | fx-sapphire-dissolveultraglow | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: creates a transition between two clips by producing a variety of glowing flashes; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveVortex | fx-sapphire-dissolvevortex | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: creates a transition between two clips with a vortex-based warping function; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveWaves | fx-sapphire-dissolvewaves | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: creates a transition between two clips with a warping function based on waves; closed-source algorithm/controls not reproducible exactly in v3. |
| DissolveZap | fx-sapphire-dissolvezap | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Dissolve Transitions effect: creates a transition between two clips with animated lightning bolts; closed-source algorithm/controls not reproducible exactly in v3. |
| Distort | fx-sapphire-distort | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Distort Effects effect: warps the source input clip using the gradient of the Lens input; closed-source algorithm/controls not reproducible exactly in v3. |
| DistortBlur | fx-sapphire-distortblur | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Distort Effects effect: blurs the source input clip in the direction of the Lens input's gradient; closed-source algorithm/controls not reproducible exactly in v3. |
| DistortChroma | fx-sapphire-distortchroma | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Distort Effects effect: warps the source input's chrominance by differing amounts, using the gradient of the Lens input; closed-source algorithm/controls not reproducible exactly in v3. |
| DistortRGB | fx-sapphire-distortrgb | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Distort Effects effect: warps the source input's red, green, and blue channels by different amounts, driven by the Lens input's gradient; closed-source algorithm/controls not reproducible exactly in v3. |
| DogVision | fx-sapphire-dogvision | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: produces a two-color-channel version of the input image, approximating how dogs' limited color vision might perceive it; closed-source algorithm/controls not reproducible exactly in v3. |
| DropShadow | fx-sapphire-dropshadow | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Lighting effect: uses the Foreground's alpha channel, or an optional Matte, to generate a shadow on the Background clip; closed-source algorithm/controls not reproducible exactly in v3. |
| DuoTone | fx-sapphire-duotone | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: performs an interpolation between two specified colors; closed-source algorithm/controls not reproducible exactly in v3. |
| Dust | fx-sapphire-dust | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: creates random specks of dust drifting across the screen; closed-source algorithm/controls not reproducible exactly in v3. |
| EdgeAwareBlur | fx-sapphire-edgeawareblur | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: blurs areas of similar color; closed-source algorithm/controls not reproducible exactly in v3. |
| EdgeBlur | fx-sapphire-edgeblur | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: detects edges in the Matte clip and applies blur to the Source clip at those locations; closed-source algorithm/controls not reproducible exactly in v3. |
| EdgeColorize | fx-sapphire-edgecolorize | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Edge Effects effect: gives edges in the source clip different colors according to their direction; closed-source algorithm/controls not reproducible exactly in v3. |
| EdgeDetect | fx-sapphire-edgedetect | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Edge Effects effect: detects edges in the source clip; raising the Edge Smooth parameter makes them thicker; closed-source algorithm/controls not reproducible exactly in v3. |
| EdgeDetectDouble | fx-sapphire-edgedetectdouble | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Edge Effects effect: runs edge detection twice to create a double-stranded edge appearance; closed-source algorithm/controls not reproducible exactly in v3. |
| EdgeFlash | fx-sapphire-edgeflash | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Composite effect: applies a glow from the Front clip to the Back clip and another from Back to Front, then composites Front over Back; closed-source algorithm/controls not reproducible exactly in v3. |
| EdgeRays | fx-sapphire-edgerays | THIRD-PARTY-PROPRIETARY, HOST-TRACKING | Proprietary Sapphire Light Beams edge-ray emitter whose center can follow a Mocha point track; needs host tracking data beyond v3. |
| EdgesInDirection | fx-sapphire-edgesindirection | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Edge Effects effect: locates edges in the source input that align with a specified direction; closed-source algorithm/controls not reproducible exactly in v3. |
| Effect | fx-sapphire-effect | THIRD-PARTY-PROPRIETARY, PROPRIETARY-EFFECT-GRAPH | Proprietary Sapphire Effect Builder that nests and combines arbitrary Sapphire effects and cross-effect presets; v3 has no compatible nested proprietary effect graph or preset engine. |
| Emboss | fx-sapphire-emboss | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Embossing effect: embosses the Source clip, treating the brightness of the Bumps input as a relief map; closed-source algorithm/controls not reproducible exactly in v3. |
| EmbossDistort | fx-sapphire-embossdistort | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Embossing effect: embosses and warps the Source clip, with Bumps serving as a relief map; the result is then distorted using Bumps as a lens image; closed-source algorithm/controls not reproducible exactly in v3. |
| EmbossGlass | fx-sapphire-embossglass | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Embossing effect: embosses and warps the Source using Bumps as both a relief map and a lens image; closed-source algorithm/controls not reproducible exactly in v3. |
| EmbossShiny | fx-sapphire-embossshiny | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Embossing effect: embosses the Source clip using the brightness of Bumps as a relief map; closed-source algorithm/controls not reproducible exactly in v3. |
| Etching | fx-sapphire-etching | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire AutoPaint & HalfTone effect: produces a version of the source clip from two sets of black-and-white lines with varying thickness; closed-source algorithm/controls not reproducible exactly in v3. |
| Feedback | fx-sapphire-feedback | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY | Proprietary Sapphire Time Effects feedback recurrence that stores each processed output and combines it with following frames up to Max Steps; needs persistent multi-frame history beyond stateless v3. |
| FeedbackBubble | fx-sapphire-feedbackbubble | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY | Proprietary Sapphire Time Effects bubble-distorting feedback recurrence that stores each processed output and combines it with following frames up to Max Steps; needs persistent multi-frame history beyond v3. |
| FeedbackDistort | fx-sapphire-feedbackdistort | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY | Proprietary Sapphire Time Effects lens-gradient feedback recurrence that stores and distorts prior outputs across following frames up to Max Steps; needs persistent multi-frame history beyond v3. |
| FieldRemove | fx-sapphire-fieldremove | THIRD-PARTY-PROPRIETARY, HOST-TIME-REMAPPING | Proprietary Sapphire Time Effects adaptive deinterlacer whose NTSC-to-Film and Half-Speed modes alter temporal field cadence while building an internal motion matte; needs host time-remapping and field sampling beyond v3. |
| FilmBurn | fx-sapphire-filmburn | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Film Effects & Grain effect: simulates effects that occur when film does not move through the camera at speed; closed-source algorithm/controls not reproducible exactly in v3. |
| FilmBurnTransition | fx-sapphire-filmburntransition | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Transitions effect: performs a dissolve between the two inputs; closed-source algorithm/controls not reproducible exactly in v3. |
| FilmDamage | fx-sapphire-filmdamage | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Film Effects & Grain effect: simulates damaged film with options for dust, hairs, stains, scratches, defocusing, flicker, and shake; closed-source algorithm/controls not reproducible exactly in v3. |
| FilmEffect | fx-sapphire-filmeffect | THIRD-PARTY-PROPRIETARY, BUILT-IN-ASSET-LIBRARY | Proprietary Sapphire Film Effects & Grain physically modeled Kodak negative/print stock pipeline with grain, glow and pulldown field modes; stock curves and model are closed-source. |
| FilmRoll | fx-sapphire-filmroll | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Transitions effect: transitions between two clips by rolling one vertically off screen while the other rolls on; closed-source algorithm/controls not reproducible exactly in v3. |
| Flashbulbs | fx-sapphire-flashbulbs | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Lighting effect: simulates many flashbulbs firing at once; closed-source algorithm/controls not reproducible exactly in v3. |
| Flicker | fx-sapphire-flicker | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Flicker Tools effect: scales the source clip's colors by differing amounts over time to create flicker; closed-source algorithm/controls not reproducible exactly in v3. |
| FlickerMatch | fx-sapphire-flickermatch | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, HOST-UI-STATE | Proprietary Sapphire Flicker Tools effect that measures region-average luminance of a Match clip against a Set Match Level capture; needs cross-pixel region statistics and interactive host UI state unavailable in v3. |
| FlickerMatchColor | fx-sapphire-flickermatchcolor | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, HOST-UI-STATE | Proprietary Sapphire Flicker Tools effect that measures region-average color of a Match clip against a Set Match Color capture; needs region statistics and interactive host UI state unavailable in v3. |
| FlickerMatchMatte | fx-sapphire-flickermatchmatte | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, HOST-UI-STATE | Proprietary Sapphire Flicker Tools effect that scales source flicker from matte-limited average luminance of a Match clip using a captured Match Level; needs region statistics and host UI state. |
| FlickerMchMatteColor | fx-sapphire-flickermchmattecolor | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, HOST-UI-STATE | Proprietary Sapphire Flicker Tools effect that matches matte-limited color flicker from a Match clip against a captured Match Color; needs region statistics and interactive host UI state. |
| FlickerRemove | fx-sapphire-flickerremove | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, HOST-UI-STATE | Proprietary Sapphire Flicker Tools effect that normalizes rectangle-average brightness against a Hold Level captured from a chosen frame; needs region statistics and interactive host UI state. |
| FlickerRemoveColor | fx-sapphire-flickerremovecolor | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, HOST-UI-STATE | Proprietary Sapphire Flicker Tools effect that normalizes rectangle-average color against a Hold Color captured from a chosen frame; needs region statistics and interactive host UI state. |
| FlickerRemoveMatte | fx-sapphire-flickerremovematte | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, HOST-UI-STATE | Proprietary Sapphire Flicker Tools effect that normalizes matte-limited average brightness against a captured Hold Level; needs region statistics and interactive host UI state. |
| FlickerRmMatteColor | fx-sapphire-flickerrmmattecolor | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, HOST-UI-STATE | Proprietary Sapphire Flicker Tools effect that normalizes matte-limited average color against a captured Hold Color; needs region statistics and interactive host UI state. |
| FlutterCut | fx-sapphire-fluttercut | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Transitions effect: transitions between two clips by alternating quickly between them, optionally inserting solid-color or inverted frames; closed-source algorithm/controls not reproducible exactly in v3. |
| FlysEyeCircles | fx-sapphire-flyseyecircles | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Kaleidoscopes effect: splits the image into circular tiles and transforms the image inside each one to produce a fly's-eye effect; closed-source algorithm/controls not reproducible exactly in v3. |
| FlysEyeHex | fx-sapphire-flyseyehex | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Kaleidoscopes effect: splits the image into hexagonal tiles and transforms the image within each tile for a fly's-eye effect; closed-source algorithm/controls not reproducible exactly in v3. |
| FlysEyeRect | fx-sapphire-flyseyerect | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Kaleidoscopes effect: splits the image into rectangular tiles and transforms the image inside each one to create a fly's-eye effect; closed-source algorithm/controls not reproducible exactly in v3. |
| FreeLens | fx-sapphire-freelens | THIRD-PARTY-PROPRIETARY, HOST-TRACKING | Proprietary Sapphire Blur+Sharpen free-lens distortion, defocus and leak simulator whose focal point can follow a smoothed Mocha track; needs host tracking data beyond v3. |
| FreezeFrame | fx-sapphire-freezeframe | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects frame-hold effect mapping output frames to earlier held source frames; needs arbitrary temporal frame fetch beyond v3 nearest-frame inputs. |
| Gamma | fx-sapphire-gamma | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: applies gamma correction to the input clip, with independent adjustment of the red, green, and blue channels; closed-source algorithm/controls not reproducible exactly in v3. |
| GetFrame | fx-sapphire-getframe | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects arbitrary frame-index retriever with optional subframe interpolation; needs full random access to source frames beyond v3. |
| Glare | fx-sapphire-glare | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Glints & Glares effect: composites rainbow halos and/or glint-like rays wherever the Source clip is brighter than the threshold; closed-source algorithm/controls not reproducible exactly in v3. |
| Glint | fx-sapphire-glint | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Glints & Glares effect: generates star-shaped glints wherever the Source clip is brighter than the threshold; closed-source algorithm/controls not reproducible exactly in v3. |
| GlintRainbow | fx-sapphire-glintrainbow | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Glints & Glares effect: creates star-shaped, rainbow-colored glints wherever the Source clip is brighter than the threshold; closed-source algorithm/controls not reproducible exactly in v3. |
| Glow | fx-sapphire-glow | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Glow Effects effect: creates glowing light from areas of the Source clip that exceed the given threshold; closed-source algorithm/controls not reproducible exactly in v3. |
| GlowAura | fx-sapphire-glowaura | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Glow Effects effect: creates radial colored aura lines that follow the Source clip's gradient; closed-source algorithm/controls not reproducible exactly in v3. |
| GlowDarks | fx-sapphire-glowdarks | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Glow Effects effect: regions in the source clip below the specified threshold are blurred and then composited with the original input; closed-source algorithm/controls not reproducible exactly in v3. |
| GlowDist | fx-sapphire-glowdist | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Glow Effects effect: creates glows derived from distances measured from edges in the source input; closed-source algorithm/controls not reproducible exactly in v3. |
| GlowEdges | fx-sapphire-glowedges | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Glow Effects effect: creates glowing light from edges in the source clip; closed-source algorithm/controls not reproducible exactly in v3. |
| GlowNoise | fx-sapphire-glownoise | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Glow Effects effect: generates glow from portions of the source clip exceeding the threshold; closed-source algorithm/controls not reproducible exactly in v3. |
| GlowOrthicon | fx-sapphire-gloworthicon | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Glow Effects effect: darkens areas surrounding portions of the source clip that exceed the threshold, creating an orthicon, or dark-glow, appearance; closed-source algorithm/controls not reproducible exactly in v3. |
| GlowRainbow | fx-sapphire-glowrainbow | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Glow Effects effect: produces rainbow-colored glows determined by distances from edges in the source input; closed-source algorithm/controls not reproducible exactly in v3. |
| GlowRings | fx-sapphire-glowrings | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Glow Effects effect: creates colored ring glows around source regions that exceed the threshold; closed-source algorithm/controls not reproducible exactly in v3. |
| Gradient | fx-sapphire-gradient | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Gradients, Grid & Shape effect: draws a smooth color gradient across the frame from the specified Start and End positions and colors; closed-source algorithm/controls not reproducible exactly in v3. |
| GradientMulti | fx-sapphire-gradientmulti | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Gradients, Grid & Shape effect: creates a smooth multi-color gradient across the frame using multiple control points; closed-source algorithm/controls not reproducible exactly in v3. |
| GradientRadial | fx-sapphire-gradientradial | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Gradients, Grid & Shape effect: produces a smooth elliptical radial color gradient controlled by Center, Inner Radius, and Outer Radius; closed-source algorithm/controls not reproducible exactly in v3. |
| Grain | fx-sapphire-grain | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Film Effects & Grain effect: adds monochrome and/or color grain to the source clip; closed-source algorithm/controls not reproducible exactly in v3. |
| GrainRemove | fx-sapphire-grainremove | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: smooths the source clip while preserving edges; closed-source algorithm/controls not reproducible exactly in v3. |
| GrainStatic | fx-sapphire-grainstatic | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Film Effects & Grain effect: applies random monochrome and/or color noise at specified amplitudes to every pixel in the source clip; closed-source algorithm/controls not reproducible exactly in v3. |
| Grid | fx-sapphire-grid | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Gradients, Grid & Shape effect: creates a line grid and composites it over a background clip; closed-source algorithm/controls not reproducible exactly in v3. |
| Grunge | fx-sapphire-grunge | THIRD-PARTY-PROPRIETARY, HOST-TRACKING | Proprietary Sapphire Other Stylize multi-stamp grunge generator whose stamp and frame centers can follow Mocha tracks; needs host tracking data beyond v3. |
| Halation | fx-sapphire-halation | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Lighting effect: creates a reddish glow that mimics the way bright areas on film softly bleed around dark-area edges; closed-source algorithm/controls not reproducible exactly in v3. |
| HalfTone | fx-sapphire-halftone | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire AutoPaint & HalfTone effect: produces a halftone rendition of the source clip with a black-and-white dot pattern; closed-source algorithm/controls not reproducible exactly in v3. |
| HalfToneColor | fx-sapphire-halftonecolor | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire AutoPaint & HalfTone effect: creates a version of the source clip using a colored dot pattern; closed-source algorithm/controls not reproducible exactly in v3. |
| HalfToneRings | fx-sapphire-halftonerings | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire AutoPaint & HalfTone effect: produces a duotone version of the source clip with a repeating concentric-ring pattern; closed-source algorithm/controls not reproducible exactly in v3. |
| Hotspots | fx-sapphire-hotspots | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: creates a hotspot image made up of source-clip areas that exceed a specified threshold; closed-source algorithm/controls not reproducible exactly in v3. |
| HueSatBright | fx-sapphire-huesatbright | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: modifies the input clip's hue, saturation, and brightness, and can also apply an offset adjustment; closed-source algorithm/controls not reproducible exactly in v3. |
| HyperPull | fx-sapphire-hyperpull | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Transitions effect: moves the foreground farther back along z before it dissolves into the background; closed-source algorithm/controls not reproducible exactly in v3. |
| HyperPush | fx-sapphire-hyperpush | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Transitions effect: moves the foreground closer along z before it dissolves into the background; closed-source algorithm/controls not reproducible exactly in v3. |
| InfiniteZoom | fx-sapphire-infinitezoom | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: zooms endlessly into repeating copies of an image, similar to certain drawings by M.C. Escher; closed-source algorithm/controls not reproducible exactly in v3. |
| Invert | fx-sapphire-invert | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: reverses the source clip's colors, turning black into white and white into black; closed-source algorithm/controls not reproducible exactly in v3. |
| JitterFrames | fx-sapphire-jitterframes | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects randomized frame selector spanning plus or minus Jitter Frame Dist around each frame; needs arbitrary temporal frame fetch beyond v3. |
| JpegDamage | fx-sapphire-jpegdamage | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: produces a version of the Source input with JPEG compression artifacts and errors; closed-source algorithm/controls not reproducible exactly in v3. |
| KaleidoDiamonds | fx-sapphire-kaleidodiamonds | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Kaleidoscopes effect: reflects the source clip into a pattern of diamonds; closed-source algorithm/controls not reproducible exactly in v3. |
| KaleidoOct | fx-sapphire-kaleidooct | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Kaleidoscopes effect: reflects the source clip into an octagonal pattern made of right triangles; closed-source algorithm/controls not reproducible exactly in v3. |
| KaleidoPolar | fx-sapphire-kaleidopolar | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Kaleidoscopes effect: warps the source clip into a disk shape and reflects it radially; closed-source algorithm/controls not reproducible exactly in v3. |
| KaleidoRadial | fx-sapphire-kaleidoradial | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Kaleidoscopes effect: simulates a conventional kaleidoscope with two or three mirrors; closed-source algorithm/controls not reproducible exactly in v3. |
| KaleidoSquares | fx-sapphire-kaleidosquares | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Kaleidoscopes effect: reflects the source clip into a pattern of squares; closed-source algorithm/controls not reproducible exactly in v3. |
| KaleidoTriangles | fx-sapphire-kaleidotriangles | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Kaleidoscopes effect: reflects the source clip into a pattern of equilateral triangles; closed-source algorithm/controls not reproducible exactly in v3. |
| LaserBeam | fx-sapphire-laserbeam | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Render effect: simulates a science-fiction laser blaster beam that travels from a source point to a target point over a number of frames; closed-source algorithm/controls not reproducible exactly in v3. |
| Layer | fx-sapphire-layer | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Composite effect: places the Foreground image over the Background image using one of several blending operations; closed-source algorithm/controls not reproducible exactly in v3. |
| LensFlare | fx-sapphire-lensflare | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, HOST-3D-CAMERA, BUILT-IN-ASSET-LIBRARY | Proprietary Sapphire LensFlares renderer with Mocha-driven hotspot/pivot tracks, a 3D comp-light and occlusion mode, and the Flare Designer lens library; needs host tracking, host 3D camera integration and proprietary assets. |
| LensFlareAutoTrack | fx-sapphire-lensflareautotrack | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, BUILT-IN-ASSET-LIBRARY | Proprietary Sapphire LensFlares renderer that auto-detects brightest hotspots and frames using the Flare Designer lens library; needs frame-wide peak statistics and proprietary lens assets. |
| Light3D | fx-sapphire-light3d | THIRD-PARTY-PROPRIETARY, 3D-CHANNEL-EXR | Proprietary Sapphire Other Lighting 3D relighting with four lights driven by an auxiliary normal-vector pass; RGBA8 v3 clips cannot supply float render normals. |
| LightLeak | fx-sapphire-lightleak | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire LensFlares effect: creates abstract colored patterns that mimic light entering through gaps in a camera body; closed-source algorithm/controls not reproducible exactly in v3. |
| Luna | fx-sapphire-luna | THIRD-PARTY-PROPRIETARY, HOST-TRACKING | Proprietary Sapphire Other Render lunar renderer with phase, date and atmosphere controls whose center can follow a Mocha track; needs host tracking data beyond v3. |
| MathOps | fx-sapphire-mathops | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Composite effect: combines two clips using one of several mathematical operations; closed-source algorithm/controls not reproducible exactly in v3. |
| MatteOps | fx-sapphire-matteops | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Composite effect: modifies the alpha channel of the Source input by expanding, contracting, or adding noise to it; closed-source algorithm/controls not reproducible exactly in v3. |
| MatteOpsComp | fx-sapphire-matteopscomp | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Composite effect: expands, contracts, or adds noise to the Foreground alpha channel's edges; closed-source algorithm/controls not reproducible exactly in v3. |
| Median | fx-sapphire-median | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: runs a median filter over the source image; closed-source algorithm/controls not reproducible exactly in v3. |
| MochaWhip | fx-sapphire-mochawhip | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, HOST-MASK-PATH | Proprietary Sapphire Other Transitions whip transition whose cutout section and motion are defined by a Mocha mask and track; needs host tracking and host mask/path data unavailable in v3. |
| Monochrome | fx-sapphire-monochrome | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: creates a monochrome version of the source clip from adjustable red, green, and blue channel weights; closed-source algorithm/controls not reproducible exactly in v3. |
| Mosaic | fx-sapphire-mosaic | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: creates a pixelated version of the source clip; closed-source algorithm/controls not reproducible exactly in v3. |
| MotionDetect | fx-sapphire-motiondetect | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects frame differencer comparing the current frame with a frame Delay Frames earlier; needs arbitrary lookback frame fetch beyond v3. |
| MultiTone | fx-sapphire-multitone | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: interpolates between up to eight specified colors based on the brightness of the source clip; closed-source algorithm/controls not reproducible exactly in v3. |
| MuzzleFlash | fx-sapphire-muzzleflash | THIRD-PARTY-PROPRIETARY, HOST-TRACKING | Proprietary Sapphire Other Render gunshot flash and smoke generator whose location can follow a Mocha track; needs host tracking data beyond v3. |
| NearestColor | fx-sapphire-nearestcolor | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects per-pixel color accumulator collecting nearest matches over Steps sequential frames; needs persistent multi-frame history and arbitrary frame fetch beyond v3. |
| NightSky | fx-sapphire-nightsky | THIRD-PARTY-PROPRIETARY, BUILT-IN-ASSET-LIBRARY | Proprietary Sapphire Other Render astronomical night-sky generator backed by an embedded star database for constellations and location/time ephemeris; data and model are closed-source. |
| OCIOTransform | fx-sapphire-ociotransform | THIRD-PARTY-PROPRIETARY, OCIO-ENGINE | Proprietary Sapphire Adjust color transform driven by an external OpenColorIO configuration selected through the OCIO environment/config popup; v3 has no OCIO engine. |
| ParallaxStrips | fx-sapphire-parallaxstrips | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: applies a set of 3D refracting glass strips that fragment the image; closed-source algorithm/controls not reproducible exactly in v3. |
| ParallaxStripsTransition | fx-sapphire-parallaxstripstransition | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Transitions effect: applies a set of 3D refracting glass strips; closed-source algorithm/controls not reproducible exactly in v3. |
| PixelMosh | fx-sapphire-pixelmosh | THIRD-PARTY-PROPRIETARY, OPTICAL-FLOW, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Other Stylize datamosh simulator using dense optical flow across held intervals and frames; needs optical-flow estimation and arbitrary temporal frame access beyond v3. |
| PixelSort | fx-sapphire-pixelsort | THIRD-PARTY-PROPRIETARY, CROSS-PIXEL-SORT, OUTPUT-DIMENSIONS | Proprietary Sapphire Other Stylize pixel sorter that reorders pixels along linear, radial or circular scan lines by threshold and can downsample output resolution; cross-pixel sorting and output resizing are unavailable in v3. |
| Posterize | fx-sapphire-posterize | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire AutoPaint & HalfTone effect: creates a posterized version of the input by reducing the number of colors in the source; closed-source algorithm/controls not reproducible exactly in v3. |
| PrismLens | fx-sapphire-prismlens | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, BUILT-IN-ASSET-LIBRARY | Proprietary Sapphire Other Stylize prism and reflection lens effect with Mocha-tracked positions, source and pivots plus Flare Designer light patterns; needs host tracking and proprietary lens assets. |
| PseudoColor | fx-sapphire-pseudocolor | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: adds color to the source image; closed-source algorithm/controls not reproducible exactly in v3. |
| PsykoBlobs | fx-sapphire-psykoblobs | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: PsykoBlobs blends the source clip with a field of blob-shaped elements and then colorizes the combined result; closed-source algorithm/controls not reproducible exactly in v3. |
| PsykoStripes | fx-sapphire-psykostripes | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: PsykoStripes merges the source clip with a stripe pattern before colorizing the combined result; closed-source algorithm/controls not reproducible exactly in v3. |
| QuadTone | fx-sapphire-quadtone | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: QuadTone takes the brightness of the source clip as its interpolating value; closed-source algorithm/controls not reproducible exactly in v3. |
| RackDefocus | fx-sapphire-rackdefocus | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: RackDefocus creates a defocused version of the source clip by convolving with a circle of confusion; closed-source algorithm/controls not reproducible exactly in v3. |
| RackDfComp | fx-sapphire-rackdfcomp | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: RackDfComp places the Foreground over the Background and applies a different amount of defocus to each layer; closed-source algorithm/controls not reproducible exactly in v3. |
| RandomEdits | fx-sapphire-randomedits | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects clip shuffler that randomly rearranges segments across the whole source clip; needs arbitrary temporal frame access across the clip beyond v3. |
| Rays | fx-sapphire-rays | THIRD-PARTY-PROPRIETARY, HOST-TRACKING | Proprietary Sapphire Light Beams light-ray generator whose center can follow a Mocha point track; needs host tracking data beyond v3. |
| RepairFrames | fx-sapphire-repairframes | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects frame repairer that replaces bad frames with a time-warped blend of surrounding frames; needs arbitrary past and future frame fetch beyond v3. |
| Retime | fx-sapphire-retime | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH, OPTICAL-FLOW, HOST-TIME-REMAPPING | Proprietary Sapphire Time Effects optical-flow retimer with speed, length, fps and curve modes, interpolation and motion blur; needs optical flow, arbitrary frame fetch and host time remapping. |
| ReverseClip | fx-sapphire-reverseclip | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects whole-clip reverser mapping output frames to reversed source positions and optionally swapping fields; needs arbitrary temporal frame access and clip-end knowledge. |
| ReverseEdits | fx-sapphire-reverseedits | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects segment reverser mapping each block to reversed source frames; needs arbitrary temporal frame fetch beyond v3. |
| RomanTile | fx-sapphire-romantile | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: RomanTile builds a mosaic pattern based on the Source clip; closed-source algorithm/controls not reproducible exactly in v3. |
| ScanLines | fx-sapphire-scanlines | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: ScanLines produces a version of the source clip with a scan-line pattern resembling a color TV monitor; closed-source algorithm/controls not reproducible exactly in v3. |
| ScanLinesMono | fx-sapphire-scanlinesmono | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: ScanLinesMono is the monochrome counterpart to ScanLines; closed-source algorithm/controls not reproducible exactly in v3. |
| Shake | fx-sapphire-shake | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: Shake adds a time-varying shaking motion to the source clip through translation, zooming, and/or rotation; closed-source algorithm/controls not reproducible exactly in v3. |
| Shape | fx-sapphire-shape | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Gradients, Grid & Shape effect: Shape draws a shape into the image; closed-source algorithm/controls not reproducible exactly in v3. |
| Sharpen | fx-sapphire-sharpen | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: Sharpen amplifies high-frequency content in the source clip, such as edges and details; closed-source algorithm/controls not reproducible exactly in v3. |
| ShowBadColors | fx-sapphire-showbadcolors | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: ShowBadColors identifies pixels whose values lie outside a given color range; closed-source algorithm/controls not reproducible exactly in v3. |
| Sketch | fx-sapphire-sketch | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire AutoPaint & HalfTone effect: Sketch gives the input a hand-drawn, sketched appearance; closed-source algorithm/controls not reproducible exactly in v3. |
| SoftFocus | fx-sapphire-softfocus | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Blur+Sharpen effect: SoftFocus blends a blurred copy of the source with the original to create a soft-focus effect; closed-source algorithm/controls not reproducible exactly in v3. |
| Solarize | fx-sapphire-solarize | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: produces a solarization look by inverting colors in the input clip wherever brightness exceeds the Threshold value; closed-source algorithm/controls not reproducible exactly in v3. |
| Sparkles | fx-sapphire-sparkles | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: generates a collection of sparkling glint elements; closed-source algorithm/controls not reproducible exactly in v3. |
| SparklesColor | fx-sapphire-sparklescolor | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: generates a collection of sparkling glint elements with varied colors; closed-source algorithm/controls not reproducible exactly in v3. |
| SpotLight | fx-sapphire-spotlight | THIRD-PARTY-PROPRIETARY, HOST-TRACKING | Proprietary Sapphire Other Lighting two-spotlight 3D-cone lighting effect whose light and aim positions can follow Mocha tracks; needs host tracking data beyond v3. |
| Streaks | fx-sapphire-streaks | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Light Beams effect: motion-blurs bright regions of the source, turning them into streaks between the From and To transformations; closed-source algorithm/controls not reproducible exactly in v3. |
| StretchFrameEdges | fx-sapphire-stretchframeedges | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: stretches the edges of a 4x3 image while preserving the center, which hides black vertical bars in a 16x9 comp; closed-source algorithm/controls not reproducible exactly in v3. |
| StripSlide | fx-sapphire-stripslide | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: divides a clip into strips and slides those strips off-screen one at a time; closed-source algorithm/controls not reproducible exactly in v3. |
| StripSlideTransition | fx-sapphire-stripslidetransition | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Transitions effect: splits two clips into strips and slides those strips off-screen one at a time; closed-source algorithm/controls not reproducible exactly in v3. |
| Swish3D | fx-sapphire-swish3d | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Transitions effect: cross-dissolves two input clips while applying 3D transformations to each; closed-source algorithm/controls not reproducible exactly in v3. |
| SwishPan | fx-sapphire-swishpan | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Transitions effect: slides one clip off the frame while bringing the other in, adding motion blur to create the look of a fast pan; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureCells | fx-sapphire-texturecells | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: produces an image made of procedural cellular shapes; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureChromaSpiral | fx-sapphire-texturechromaspiral | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: creates an abstract texture; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureFlux | fx-sapphire-textureflux | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: makes abstract textures filled with fluctuating liquid or cellular patterns; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureFolded | fx-sapphire-texturefolded | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: produces an abstract texture resembling folded cloth or liquid, and it can be animated for a dynamic turbulent effect; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureLoops | fx-sapphire-textureloops | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: generates an abstract texture of overlapping loop shapes; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureMicro | fx-sapphire-texturemicro | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: generates a procedural texture; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureMoire | fx-sapphire-texturemoire | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: forms an abstract Moire texture by adding two concentric ring patterns together; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureNeurons | fx-sapphire-textureneurons | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: makes an abstract texture resembling moving nerve-cell tendrils; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureNoiseEmboss | fx-sapphire-texturenoiseemboss | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: generates an abstract texture by running an EmbossShiny effect over noise generated procedurally; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureNoisePaint | fx-sapphire-texturenoisepaint | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: builds an abstract texture from noise generated procedurally; closed-source algorithm/controls not reproducible exactly in v3. |
| TexturePlasma | fx-sapphire-textureplasma | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: produces an abstract texture with an electrical-plasma look; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureRidges | fx-sapphire-textureridges | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: creates a noise texture procedurally, with bright low-frequency swirls and subtler, more detailed high-frequency swirls; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureSpots | fx-sapphire-texturespots | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: produces a field of spots that can be distorted and animated; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureTiles | fx-sapphire-texturetiles | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: draws a repeated pattern of tiles; closed-source algorithm/controls not reproducible exactly in v3. |
| TextureWeave | fx-sapphire-textureweave | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Procedural Textures effect: makes an abstract texture that looks like woven strands crossing at right angles; closed-source algorithm/controls not reproducible exactly in v3. |
| Threshold | fx-sapphire-threshold | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: sets each color channel of the source clip fully on or fully off according to a supplied threshold and softness; closed-source algorithm/controls not reproducible exactly in v3. |
| TileScramble | fx-sapphire-tilescramble | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Kaleidoscopes effect: breaks the image into rectangular tiles and shifts the picture within each tile; closed-source algorithm/controls not reproducible exactly in v3. |
| TimeAverage | fx-sapphire-timeaverage | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects temporal averager combining the current frame with a window of previous frames; needs persistent multi-frame history and arbitrary frame fetch beyond v3. |
| TimeDisplace | fx-sapphire-timedisplace | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects per-pixel time displacement selecting shifted source frames from matte brightness with interpolation; needs arbitrary temporal frame fetch beyond v3. |
| TimeSlice | fx-sapphire-timeslice | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects slicer assigning each region a different relative source frame across plus or minus Slice Number; needs arbitrary temporal frame fetch beyond v3. |
| TimeWarpRGB | fx-sapphire-timewarprgb | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH | Proprietary Sapphire Time Effects temporal chroma splitter that shifts red, green and blue by independent frame offsets; needs arbitrary temporal frame fetch beyond v3. |
| Tint | fx-sapphire-tint | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: tints dark and light regions of the input clip toward specified colors; closed-source algorithm/controls not reproducible exactly in v3. |
| Trails | fx-sapphire-trails | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY | Proprietary Sapphire Time Effects trails recurrence that stores each processed output and fades it into following frames up to Max Steps; needs persistent multi-frame history beyond v3. |
| TrailsDiffuse | fx-sapphire-trailsdiffuse | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY | Proprietary Sapphire Time Effects diffused-trails recurrence that stores and diffuses prior outputs into following frames up to Max Steps; needs persistent multi-frame history beyond v3. |
| Transition | fx-sapphire-transition | THIRD-PARTY-PROPRIETARY, PROPRIETARY-EFFECT-GRAPH | Proprietary Sapphire Transition Builder that nests and combines multiple Sapphire effects into transitions and loads any transition preset; v3 lacks the proprietary nested effect graph. |
| TriTone | fx-sapphire-tritone | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Adjust effect: interpolates among three specified colors; closed-source algorithm/controls not reproducible exactly in v3. |
| TVChannelChange | fx-sapphire-tvchannelchange | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | Proprietary Sapphire Other Transitions TV channel-change transition whose Downsample/Tv Pixels mode reduces output resolution; v3 renders same-size layers and the reception/static model is closed-source. |
| TVDamage | fx-sapphire-tvdamage | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | Proprietary Sapphire Other Stylize analog TV/VCR damage simulation whose Downsample/Tv Pixels mode changes output resolution; v3 renders same-size layers and the artifact model is closed-source. |
| UltraGlow | fx-sapphire-ultraglow | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Glow Effects effect: generates several kinds of glowing light from bright areas of the source clip; closed-source algorithm/controls not reproducible exactly in v3. |
| UltraGrain | fx-sapphire-ultragrain | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Film Effects & Grain effect: adds simulated digital-camera grain to the source clip; closed-source algorithm/controls not reproducible exactly in v3. |
| UltraZap | fx-sapphire-ultrazap | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, HOST-MASK-PATH, FONT-TEXT | Proprietary Sapphire Lightning Zaps spline/zap renderer supporting Mocha tracks and outlines, AE Paths and the current AE text layer; needs host tracking, host mask paths and host text/font access. |
| VHSDamage | fx-sapphire-vhsdamage | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS, BUILT-IN-ASSET-LIBRARY | Proprietary Sapphire Film Effects & Grain analog tape damage simulation that downsamples output resolution and uses built-in VHS LUT and noise models; dimensions and closed-source controls cannot be matched in v3. |
| Vignette | fx-sapphire-vignette | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH | Proprietary Sapphire Film Effects & Grain vignette generator whose VignetteMocha mode defines shape and location from a Mocha mask; needs host mask/path data and closed-source falloff controls. |
| VintageColor2Strip | fx-sapphire-vintagecolor2strip | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Film Effects & Grain effect: replicates the 1920s two-strip color film process; closed-source algorithm/controls not reproducible exactly in v3. |
| VintageColor3Strip | fx-sapphire-vintagecolor3strip | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Film Effects & Grain effect: replicates the three-strip color film process used from 1935 to 1955; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpBubble | fx-sapphire-warpbubble | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: distorts the source clip with a smooth noise function, which can produce heat-diffusion or underwater looks; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpBubble2 | fx-sapphire-warpbubble2 | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: distorts the source clip with two overlapping sets of bubble patterns, suitable for heat-diffusion or underwater looks; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpChroma | fx-sapphire-warpchroma | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: splits the source clip into spectral bands and warps each band; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpCornerPin | fx-sapphire-warpcornerpin | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: applies a 3D perspective warp that aligns the source image's corners with four specified points; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpDrops | fx-sapphire-warpdrops | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: warps the source clip with several concentric-wave patterns, each radiating from its own center; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpFishEye | fx-sapphire-warpfisheye | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: expands the center of the source clip as if it were seen through a fish-eye lens; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpMagnify | fx-sapphire-warpmagnify | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: magnifies an elliptical region within the source clip; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpPerspective | fx-sapphire-warpperspective | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: projects the source clip onto a 3D plane with perspective; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpPolar | fx-sapphire-warppolar | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: warps the source clip into a rounded disk; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpPuddle | fx-sapphire-warppuddle | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: warps the source clip with a concentric-wave pattern; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpPuff | fx-sapphire-warppuff | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: warps the source clip according to its gradient; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpRepeat | fx-sapphire-warprepeat | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: applies multiple transformations to the source input and averages the results; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpTransform | fx-sapphire-warptransform | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: warps the source clip using a combination of linear transformations; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpVortex | fx-sapphire-warpvortex | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: twists the source clip into a vortex around a specified Center location; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpWaves | fx-sapphire-warpwaves | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: warps the source clip with a wave pattern; closed-source algorithm/controls not reproducible exactly in v3. |
| WarpWaves2 | fx-sapphire-warpwaves2 | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Warps & Shake effect: warps the source clip using two overlapping sets of wave patterns; closed-source algorithm/controls not reproducible exactly in v3. |
| WhipLash | fx-sapphire-whiplash | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Transitions effect: WhipLash is a 2D-only counterpart to Swish3D, with optional Whip Out motion and RGB Split; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeBlobs | fx-sapphire-wipeblobs | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: wipes between two input clips using a pattern of blobs produced by a noise function; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeBubble | fx-sapphire-wipebubble | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: wipes between two input clips, applying a bubble-warp process inside the transition area; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeCells | fx-sapphire-wipecells | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: wipes between two input clips using a procedurally generated pattern of cellular shapes; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeChecker | fx-sapphire-wipechecker | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: wipes between two input clips using a grid of checkers that grow or shrink; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeCircle | fx-sapphire-wipecircle | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: wipes between two input clips using a circle that grows or shrinks; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeClock | fx-sapphire-wipeclock | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: performs a clock-style wipe between two input clips; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeClouds | fx-sapphire-wipeclouds | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: transitions from the first clip to the second using a cloud texture that moves; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeDiffuse | fx-sapphire-wipediffuse | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: wipes between two input clips using a pixel-diffusion process inside the transition area; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeDots | fx-sapphire-wipedots | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: wipes between two input clips using a grid of dots that grow or shrink; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeDoubleWedge | fx-sapphire-wipedoublewedge | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: wipes between two input clips using two wedge shapes; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeFlux | fx-sapphire-wipeflux | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: wipes between two input clips using a flux texture composed mainly of round cells; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeFourWedges | fx-sapphire-wipefourwedges | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: wipes between two input clips using four wedges that merge into an X shape; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeLine | fx-sapphire-wipeline | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: performs a basic line wipe between two input clips; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeMoire | fx-sapphire-wipemoire | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: wipes between two input clips using a pattern made from combined concentric rings; closed-source algorithm/controls not reproducible exactly in v3. |
| WipePixelate | fx-sapphire-wipepixelate | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: transitions between two input clips by placing pixel blocks from one clip onto the other in a semi-random sequence; closed-source algorithm/controls not reproducible exactly in v3. |
| WipePlasma | fx-sapphire-wipeplasma | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: wipes between two input clips using a plasma texture with tendrils that move; closed-source algorithm/controls not reproducible exactly in v3. |
| WipePointalize | fx-sapphire-wipepointalize | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: transitions between two input clips by placing brush-like polygonal shapes from one clip onto the other in a semi-random sequence; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeRectangle | fx-sapphire-wiperectangle | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: wipes between two input clips using a rectangle that grows or shrinks; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeRings | fx-sapphire-wiperings | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: WipeRings creates a wipe between two input clips using concentric rings; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeStar | fx-sapphire-wipestar | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: WipeStar transitions between two input clips with a star-shaped wipe; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeStripes | fx-sapphire-wipestripes | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: WipeStripes uses a series of stripes to wipe between two input clips; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeTiles | fx-sapphire-wipetiles | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: WipeTiles creates a wipe between two input clips using hexagons, triangles, diamonds, or stars that grow or shrink; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeWeave | fx-sapphire-wipeweave | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: WipeWeave performs a wipe between two input clips with a texture that looks like perpendicular woven strands; closed-source algorithm/controls not reproducible exactly in v3. |
| WipeWedge | fx-sapphire-wipewedge | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Wipe Transitions effect: WipeWedge applies a wedge-shaped wipe between two input clips; closed-source algorithm/controls not reproducible exactly in v3. |
| Zap | fx-sapphire-zap | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, HOST-MASK-PATH | Proprietary Sapphire Lightning Zaps spline lightning generator whose points can follow Mocha tracks or an AE Path in Follow Path mode; needs host tracking and host mask/path access. |
| ZapFrom | fx-sapphire-zapfrom | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Lightning Zaps effect: ZapFrom emits multiple lightning bolts outward from object edges in the FromObj input clip and renders them over a background input; closed-source algorithm/controls not reproducible exactly in v3. |
| ZapTo | fx-sapphire-zapto | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Lightning Zaps effect: ZapTo creates a forked lightning bolt; closed-source algorithm/controls not reproducible exactly in v3. |
| ZBlur | fx-sapphire-zblur | THIRD-PARTY-PROPRIETARY, 3D-CHANNEL-EXR | Proprietary Sapphire Blur+Sharpen depth-of-field blur that layers source pixels by an auxiliary ZBuffer depth pass; RGBA8 v3 inputs lack float depth data and the DOF/layer model is closed-source. |
| ZComp | fx-sapphire-zcomp | THIRD-PARTY-PROPRIETARY, 3D-CHANNEL-EXR | Proprietary Sapphire Composite depth compositing from separate DepthA and DepthB ZBuffer passes; those float depth inputs are unavailable to v3 RGBA8 layers. |
| ZConvolve | fx-sapphire-zconvolve | THIRD-PARTY-PROPRIETARY, 3D-CHANNEL-EXR | Proprietary Sapphire Blur+Sharpen convolution blur whose kernel size varies with an auxiliary ZBuffer depth pass unavailable as float depth data in RGBA8 v3 inputs. |
| ZDefocus | fx-sapphire-zdefocus | THIRD-PARTY-PROPRIETARY, 3D-CHANNEL-EXR | Proprietary Sapphire Blur+Sharpen depth-layered defocus driven by an auxiliary ZBuffer depth pass, which RGBA8 v3 inputs cannot supply as float depth data. |
| Zebrafy | fx-sapphire-zebrafy | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: Zebrafy applies sinusoidal modulation to the source clip's brightness; closed-source algorithm/controls not reproducible exactly in v3. |
| ZebrafyColor | fx-sapphire-zebrafycolor | THIRD-PARTY-PROPRIETARY | Proprietary Sapphire Other Stylize effect: ZebrafyColor modulates the source clip's brightness with a sinusoid on each color channel; closed-source algorithm/controls not reproducible exactly in v3. |
| ZFogExponential | fx-sapphire-zfogexponential | THIRD-PARTY-PROPRIETARY, 3D-CHANNEL-EXR | Proprietary Sapphire Other Stylize exponential depth fog computed from an auxiliary ZBuffer; v3 lacks auxiliary float depth channels. |
| ZFogLinear | fx-sapphire-zfoglinear | THIRD-PARTY-PROPRIETARY, 3D-CHANNEL-EXR | Proprietary Sapphire Other Stylize linear depth fog computed from an auxiliary ZBuffer; v3 lacks auxiliary float depth channels. |
| ZGlow | fx-sapphire-zglow | THIRD-PARTY-PROPRIETARY, 3D-CHANNEL-EXR | Proprietary Sapphire Glow Effects depth-layered glow driven by an auxiliary ZBuffer depth pass unavailable as float data to v3 RGBA8 inputs. |

### Universe (103)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| Analog | fx-rg-universe-analog | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER | Universe Analog converts footage through YUV signal processing, scanlines and noise while wrapping it on a curved 3D CRT monitor with camera and material lighting, needing a proprietary 3D renderer. |
| Array Gun | fx-rg-universe-array-gun | THIRD-PARTY-PROPRIETARY | Universe Array Gun procedurally builds layered line, shape and cell grids with randomized placement, colors and animation seeded inside its closed motion-graphics generator. |
| AV Club | fx-rg-universe-av-club | THIRD-PARTY-PROPRIETARY | Universe AV Club distorts source edges into fuzzy, blocky or freakout patterns with color quantization, sharpening, jitter and blinking shadows through closed alpha-edge shaders. |
| Blinds | fx-rg-universe-blinds | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-MOTION-BLUR | Universe Blinds splits the outgoing clip into 3D tiles that rotate away with camera dolly, local lighting and multi-instance shutter blur, requiring a proprietary 3D renderer and subframe motion-blur sampling. |
| Blur | fx-rg-universe-blur | THIRD-PARTY-PROPRIETARY | Universe Blur is a closed horizontal/vertical/directional blur with separate width and height, angle, proportional locking and gamma-linear processing controls. |
| Bokeh | fx-rg-universe-bokeh | THIRD-PARTY-PROPRIETARY | Universe Bokeh generates eight highlight-shape lens blurs with a grayscale blur map and Camera Focus focal-length/focus-field model implemented in a proprietary shader. |
| Bokeh Transition | fx-rg-universe-bokeh-transition | THIRD-PARTY-PROPRIETARY | Universe Bokeh Transition blends Transition B through preset-driven optical bokeh blur ramps whose closed lens-kernel controls and timeline transition setup are not portable to v3. |
| Camera Shake | fx-rg-universe-camera-shake | THIRD-PARTY-PROPRIETARY, HOST-MOTION-BLUR | Universe Camera Shake applies multi-axis procedural shake with scaling, edge tiling/cropping and quality-scaled frame-blending motion blur that needs subframe sampling. |
| Camera Shake Transition | fx-rg-universe-camera-shake-transition | THIRD-PARTY-PROPRIETARY, HOST-MOTION-BLUR | Universe Camera Shake Transition offsets, rotates and chromatically separates clips over Mix with an artificial shutter whose subframe motion-blur sampling exceeds v3. |
| Carousel | fx-rg-universe-carousel | THIRD-PARTY-PROPRIETARY | Universe Carousel applies vintage cross-processing, faded RGB channel mixing, hard/soft aspect framing, vignette and flickering light leaks using proprietary color and overlay models. |
| Carousel Transition | fx-rg-universe-carousel-transition | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER | Universe Carousel Transition moves both shots past a slide-film frame in z-space with filmic color processing, flicker and light leaks driven by its proprietary 3D compositor. |
| Channel Blur | fx-rg-universe-channel-blur | THIRD-PARTY-PROPRIETARY | Universe Channel Blur transitions between layers using independent RGB blur amounts, exponential Blur Main scaling, brightness/contrast boosts and Soften/dolly controls in a closed kernel. |
| Channel Surf | fx-rg-universe-channel-surf | THIRD-PARTY-PROPRIETARY | Universe Channel Surf combines analog-TV fractal noise, skew, turbulence displacement, rolling scanlines and hold-frame transition logic in a proprietary glitch engine. |
| Chromatic Aberration | fx-rg-universe-chromatic-aberration | THIRD-PARTY-PROPRIETARY | Universe Chromatic Aberration rotates and scales RGB channels along separate radial distortion paths with multi-pass interpolation, lens dirt and legacy mode in a closed shader. |
| Chromatic Glow | fx-rg-universe-chromatic-glow | THIRD-PARTY-PROPRIETARY | Universe Chromatic Glow combines thresholded highlight extraction, per-channel glow shifts, RGB split, tint and rectangular/elliptical masking in an undocumented multi-pass shader. |
| ChromaTown | fx-rg-universe-chromatown | THIRD-PARTY-PROPRIETARY | Universe ChromaTown warps and blurs an image into pseudo light rays between Start and End controls with completeness, falloff, lens distortion and banding quality in a closed shader. |
| Clock Wipe | fx-rg-universe-clock-wipe | THIRD-PARTY-PROPRIETARY | Universe Clock Wipe is a center-out clock-hand wipe with mirrored/reversed sweep, edge softness and preset animation curves that are tied to its closed implementation. |
| Color Mosaic Transition | fx-rg-universe-color-mosaic-transition | THIRD-PARTY-PROPRIETARY | Universe Color Mosaic Transition evolves a seeded, color-mapped mosaic pattern with glow and blend modes, relying on undocumented shader internals and host transition controls. |
| Color Stripe | fx-rg-universe-color-stripe | THIRD-PARTY-PROPRIETARY, HOST-MOTION-BLUR | Universe Color Stripe sweeps up to seven drop-shadowed bands across Transition B and renders multiple blur iterations between frames for its shutter-angle motion blur. |
| Compound Blur | fx-rg-universe-compound-blur | THIRD-PARTY-PROPRIETARY | Universe Compound Blur uses a control layer luminance to vary blur per pixel across selectable RGB/alpha/HSL channels with mask controls in a proprietary blur engine. |
| Cube | fx-rg-universe-cube | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-MOTION-BLUR | Universe Cube maps both shots onto a rotating 3D cube with dolly, four light types and local camera, plus multi-sample shutter motion blur unavailable to v3. |
| Custom Dither | fx-rg-universe-custom-dither | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | Universe Custom Dither exposes Bayer threshold, stippling and noise pattern layers with shared palette controls and imported palette data that v3 cannot load. |
| Diamond Wave | fx-rg-universe-diamond-wave | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-MOTION-BLUR | Universe Diamond Wave rotates diamond-shaped 3D tiles in offset directions with local lighting, camera dolly and multi-instance motion blur built on a proprietary 3D renderer. |
| Dither and Palettes | fx-rg-universe-dither-and-palettes | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA, SEQUENTIAL-ERROR-DIFFUSION | Universe Dither and Palettes covers palette import plus ordered, threshold, halftone and error-diffusion dithering, requiring external palette data and sequential neighbor error propagation in v3. |
| Dolly Fade | fx-rg-universe-dolly-fade | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-MOTION-BLUR | Universe Dolly Fade combines a z-space camera dolly with an opacity fade and multi-instance shutter blur, requiring 3D compositing and subframe sampling. |
| Ecto | fx-rg-universe-ecto | THIRD-PARTY-PROPRIETARY | Universe Ecto builds ghostly electric glows outward from text or alpha elements with fractal-field distortion, animated pulses, inner/outer colors and masks in a proprietary effects engine. |
| Edge Glow | fx-rg-universe-edge-glow | THIRD-PARTY-PROPRIETARY | Universe Edge Glow detects outlines and applies radius, brightness, saturation, tint and blend-mode shaping using closed edge-detection and glow kernels. |
| Electrify | fx-rg-universe-electrify | THIRD-PARTY-PROPRIETARY | Universe Electrify generates grungy electrical currents from fractal noise, image contours, alpha outlines or tiled textures with color, distortion, matte and mask stages in a closed generator. |
| Exposure Blur | fx-rg-universe-exposure-blur | THIRD-PARTY-PROPRIETARY | Universe Exposure Blur mixes Transition B while raising exposure, adding proportional H/V blur, z-zoom blur and a tinted overtone through its closed transition shader. |
| Film Transition | fx-rg-universe-film-transition | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | Universe Film Transition composites 11 bundled archival film-leader and test-strip transfers over Transition B, depending on scanned film assets and preset media not available to v3. |
| Finisher | fx-rg-universe-finisher | THIRD-PARTY-PROPRIETARY | Universe Finisher combines contrast shaping, exposure, saturation and detail enhancement with 16 preset looks in a closed single-pass grade. |
| Fisheye Fixer | fx-rg-universe-fisheye-fixer | THIRD-PARTY-PROPRIETARY | Universe Fisheye Fixer exposes four GoPro/Superview lens-angle presets plus a fine-tune warp to flatten wide-angle distortion through closed lens mapping. |
| Flicker Cut | fx-rg-universe-flicker-cut | THIRD-PARTY-PROPRIETARY | Universe Flicker Cut strobes between clips A, B and a color using configurable pattern cycles, invert, fade, contrast and noise controls implemented in proprietary transition logic. |
| Fold | fx-rg-universe-fold | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-MOTION-BLUR | Universe Fold hinges the outgoing layer onto the incoming one in 3D with directional lighting, local camera and multi-sample shutter motion blur. |
| Fractal Background | fx-rg-universe-fractal-background | THIRD-PARTY-PROPRIETARY | Universe Fractal Background renders seamlessly looping fractal noise with three-color mapping, transform controls and lower-third text-area masking through a closed noise generator. |
| Glimmer | fx-rg-universe-glimmer | THIRD-PARTY-PROPRIETARY | Universe Glimmer builds six independently colored streak groups with thresholded luminosity, fractal shimmer and scroll controls through a proprietary glint renderer. |
| Glitch | fx-rg-universe-glitch | THIRD-PARTY-PROPRIETARY | Universe Glitch combines internet-video compression, small/wide/difference glitches, RGB splitting, random seeds and audio-keyframe-driven glitch frequency in a proprietary artifact engine. |
| Glitch Transition | fx-rg-universe-glitch-transition | THIRD-PARTY-PROPRIETARY | Universe Glitch Transition layers 14 compression/glitch chunk styles, RGB splitting, displacement and colored glitch blends over Transition B using closed artifact generators. |
| Glo Fi | fx-rg-universe-glo-fi | THIRD-PARTY-PROPRIETARY | Universe Glo Fi is the legacy self-animating fractal glow engine for text and alpha elements with looped noise, two-color glow, diffuse controls and masks. |
| Glo Fi II | fx-rg-universe-glo-fi-ii | THIRD-PARTY-PROPRIETARY | Universe Glo Fi II combines randomized looping source-noise patterns with Gaussian and directional streak glow layers, opacity, masks and 36 color-scheme presets in a closed engine. |
| Glow | fx-rg-universe-glow | THIRD-PARTY-PROPRIETARY | Universe Glow applies thresholded multi-quality bloom with falloff, width/height, gamma, inner/outer colors and RGB aberration through closed shader stages. |
| Gradient Ramp | fx-rg-universe-gradient-ramp | THIRD-PARTY-PROPRIETARY | Universe Gradient Ramp generates two- or three-color linear/radial gradients with dithering noise, blend modes and preserve-alpha controls in a proprietary gradient shader. |
| Grain 16 | fx-rg-universe-grain-16 | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | Universe Grain 16 overlays scanned 16mm film grain from five real film-stock stocks with blend, color and exposure controls, relying on bundled grain-scan assets absent from v3. |
| Hacker Text | fx-rg-universe-hacker-text | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Universe Hacker Text scrambles and decrypts Source Text into Target Text with filler-character wipes and staged timing, requiring font glyph layout and rasterization absent from v3. |
| HalfLight | fx-rg-universe-halflight | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | Universe HalfLight overlays 15 optically captured lens-flare and light-leak presets with hue, saturation and flip controls, relying on bundled captured media. |
| Heatwave | fx-rg-universe-heatwave | THIRD-PARTY-PROPRIETARY | Universe Heatwave animates procedural heat-haze refraction and a blur map across three noise styles with an isolating mask using proprietary noise and displacement kernels. |
| Holomatrix II | fx-rg-universe-holomatrix-ii | THIRD-PARTY-PROPRIETARY, HOST-TIME-REMAPPING, TEMPORAL-FRAME-FETCH | Universe Holomatrix II bundles hologram damage, scanlines, glow and color modules with Frame Rate, Random Frame Rate and Freeze Frame time modules that resample the layer at alternative times outside v3. |
| HUD Components | fx-rg-universe-hud-components | THIRD-PARTY-PROPRIETARY, HOST-MOTION-BLUR | Universe HUD Components generates up to four linked sci-fi HUD elements with clone offsets and quality-scaled motion blur from a proprietary vector element library. |
| Inside Cube | fx-rg-universe-inside-cube | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-MOTION-BLUR | Universe Inside Cube maps both clips onto an inverse 3D cube with dolly, local lights, camera and multi-instance shutter blur. |
| Knoll Light Factory EZ | fx-rg-universe-knoll-light-factory-ez | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS | Universe Knoll Light Factory EZ builds ILM-style lens flares from presets and places the flare at the average position of non-black pixels in a Location Layer, requiring cross-pixel position statistics. |
| Knoll Light Transition | fx-rg-universe-knoll-light-transition | THIRD-PARTY-PROPRIETARY | Universe Knoll Light Transition animates 31 Knoll Light Factory flare presets along a path over a dissolve or wipe using Red Giant proprietary flare rendering. |
| Line | fx-rg-universe-line | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Universe Line draws an animated straight or curved connector with shaped endpoints and text labels, requiring glyph layout/rasterization plus its closed path and label renderer. |
| Linear Wipe | fx-rg-universe-linear-wipe | THIRD-PARTY-PROPRIETARY | Universe Linear Wipe adds mirrored/reversed sweeps, feathered edges and a two-part gradient stroke with glow to a basic wipe, bundled with closed preset curves. |
| Logo Motion | fx-rg-universe-logo-motion | THIRD-PARTY-PROPRIETARY, FONT-TEXT, HOST-CLIP-TIMING | Universe Logo Motion animates text or logo layers through entrance, idle and exit presets timed from host clip length, requiring text/vector content and host clip timing. |
| Long Shadow | fx-rg-universe-long-shadow | THIRD-PARTY-PROPRIETARY | Universe Long Shadow casts alpha-shaped shadows at configurable angle and length with source crop, tint, translucency, masking and composite-over-source controls in a closed shader. |
| Luster | fx-rg-universe-luster | THIRD-PARTY-PROPRIETARY, FONT-TEXT, HOST-MASK-PATH | Universe Luster bevels and reflects text with gradient sources, refraction, highlights and reflection-map layers, requiring glyph geometry and host mask sources. |
| Maxon Noise | fx-rg-universe-maxon-noise | THIRD-PARTY-PROPRIETARY, PROPRIETARY-NOISE-LIBRARY | Universe Maxon Noise reproduces 32 Cinema 4D procedural noise patterns with evolution, seamless looping, HDR preservation and range mapping that depend on Maxon proprietary noise library internals. |
| MisFire | fx-rg-universe-misfire | THIRD-PARTY-PROPRIETARY | Universe MisFire re-creates the 16-module Magic Bullet MisFire film-damage toolkit with scratches, dust, flicker, grain, gate weave and vignette controlled by closed procedural artifact generators. |
| Modes | fx-rg-universe-modes | THIRD-PARTY-PROPRIETARY | Universe Modes blends a background layer using two configurable blend modes, custom channel remapping and intensity controls beyond v3 single-stage blend math. |
| Multitone | fx-rg-universe-multitone | THIRD-PARTY-PROPRIETARY | Universe Multitone remaps luminance contrast into duotone or tritone highlight/midtone/shadow palettes with contrast and midpoint controls in a simple closed color shader. |
| Noir | fx-rg-universe-noir | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA, HOST-TIME-REMAPPING | Universe Noir applies optically captured vignette patterns, flicker, lens blur and 18 FPS frame-rate conversion, needing captured overlay data and host-style temporal resampling. |
| Numbers | fx-rg-universe-numbers | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Universe Numbers formats and animates counters, dates and times into styled text, requiring glyph rasterization and formatted-number layout absent from v3. |
| Overlight | fx-rg-universe-overlight | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | Universe Overlight composites a library of optically captured lens-flare and light-leak patterns with opacity, brightness, saturation, hue, flicker and flip controls, relying on bundled captured media. |
| Palettes | fx-rg-universe-palettes | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | Universe Palettes maps footage to imported or built-in palette files with dither bias and color correction, depending on external palette data. |
| Picture in Picture | fx-rg-universe-picture-in-picture | THIRD-PARTY-PROPRIETARY | Universe Picture in Picture composites Picture Source over a base layer with animated 3D-rotated framing, colored borders and drop shadows in a proprietary layout engine. |
| Point Zoom | fx-rg-universe-point-zoom | THIRD-PARTY-PROPRIETARY | Universe Point Zoom radiates zoom-blur rays from a chosen position with glow, blend modes and elliptical mask controls implemented in a proprietary shader. |
| Prism Displacement | fx-rg-universe-prism-displacement | THIRD-PARTY-PROPRIETARY | Universe Prism Displacement refracts pixels along a displacement-layer map with per-channel RGB offsets, map levels, edge-wrap modes and lighting in an undocumented shader. |
| Progresso | fx-rg-universe-progresso | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Universe Progresso renders arc, bar, sequence and pie progress graphics with numeric or time-code text readouts, needing glyph layout in addition to its closed chart generator. |
| Quantum | fx-rg-universe-quantum | THIRD-PARTY-PROPRIETARY | Universe Quantum animates streaked light trails with three independently colored glows, looped shimmer and position/threshold controls inside a closed trail generator. |
| Reframe | fx-rg-universe-reframe | THIRD-PARTY-PROPRIETARY | Universe Reframe composites Picture Source footage over the host layer with animated shrink-to-corner timing, gradient border, feather, crop and offset controls in a proprietary compositor. |
| Retrograde | fx-rg-universe-retrograde | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA, HOST-TIME-REMAPPING | Universe Retrograde emulates 8mm/16mm film using DPX scans of Kodak and Fuji stocks, grain, edge styles, 18 FPS conversion and procedural grime, requiring scanned assets and frame-rate resampling. |
| Retrograde Transition | fx-rg-universe-retrograde-transition | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | Universe Retrograde Transition scrolls both clips as an 8mm/16mm film strip with scanned film-stock color treatment, frame borders, vignette and light leaks. |
| RGB Separation | fx-rg-universe-rgb-separation | THIRD-PARTY-PROPRIETARY | Universe RGB Separation offsets red and blue channels around a centered green channel with radius, angle, radial distortion and linear mode in a simple closed shader. |
| Rubix Cube | fx-rg-universe-rubix-cube | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-MOTION-BLUR | Universe Rubix Cube divides layers into rotating 3D cube segments with opposing rotations, local lighting, camera and multi-sample shutter blur. |
| Screen Text | fx-rg-universe-screen-text | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Universe Screen Text scrolls and types user or randomized text line by line with cursor, glow and scanline effects, requiring font glyph layout and text rendering in v3. |
| Shape Wipe | fx-rg-universe-shape-wipe | THIRD-PARTY-PROPRIETARY | Universe Shape Wipe reveals Transition B through animated star, circle, square or rectangle shapes with direction-dependent stroke and rotation controls in a closed generator. |
| ShrinkRay | fx-rg-universe-shrinkray | THIRD-PARTY-PROPRIETARY | Universe ShrinkRay simulates tilt-shift focus with a rotated sharp band, falloff blur, brightness/saturation/contrast gains and two patch focus/blur regions in a closed masked-blur shader. |
| Sketchify | fx-rg-universe-sketchify | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | Universe Sketchify turns footage into pencil/canvas art with edge detection, stroke outlines, color smoothing and 15 bundled ink textures that v3 cannot load as external texture assets. |
| Slide | fx-rg-universe-slide | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-MOTION-BLUR | Universe Slide moves layers in 3D with camera dolly, optional blurred reflection, edge smoothing and multi-instance motion blur. |
| Socialize | fx-rg-universe-socialize | THIRD-PARTY-PROPRIETARY | Universe Socialize crops and frames footage to social-media aspect ratios with offset, matte, stroke and background blur/transparency controls in a closed layout generator. |
| Soft Edge Wipe | fx-rg-universe-soft-edge-wipe | THIRD-PARTY-PROPRIETARY | Universe Soft Edge Wipe adds angled/corner starts, feathered edges and optional gradient or solid stroke borders to a linear wipe through preset-driven proprietary math. |
| Soft Gradient Background | fx-rg-universe-soft-gradient-background | THIRD-PARTY-PROPRIETARY | Universe Soft Gradient Background builds looping fractal-noise or source-driven gradient backdrops with a four-color map, six texture types, edge mask, vignette and post contrast in a closed generator. |
| Spectralicious | fx-rg-universe-spectralicious | THIRD-PARTY-PROPRIETARY | Universe Spectralicious generates a composition-wide six-region gradient controlled by six numbered color/opacity points, master spread and preview crop using proprietary gradient math. |
| Spectralicious Transition | fx-rg-universe-spectralicious-transition | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH, GLOBAL-STATS | Universe Spectralicious Transition derives a six-point color spectrum from another time offset of the A/B footage and animates it through 23 styles, needing arbitrary frame fetch and frame-wide color analysis. |
| Spot Blur | fx-rg-universe-spot-blur | THIRD-PARTY-PROPRIETARY | Universe Spot Blur restricts blur to a feathered, rotated elliptical or rectangular region with invert and show-mask options using proprietary blur/mask math. |
| Stretch | fx-rg-universe-stretch | THIRD-PARTY-PROPRIETARY | Universe Stretch blurs and stretches outgoing and incoming clips through dissolve timing, exposure boost and directional ramp controls in a closed transition shader. |
| Swish Pan | fx-rg-universe-swish-pan | THIRD-PARTY-PROPRIETARY | Universe Swish Pan simulates directional whip-pan motion with layer blur, exposure boost and background-color blending using proprietary transition controls. |
| Symbol Mapper | fx-rg-universe-symbol-mapper | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Universe Symbol Mapper rebuilds footage as a grid of numbers, letters or symbols mapped to image brightness with wipes, scanlines and glow, requiring font glyph rasterization and grid text layout. |
| Text Tile | fx-rg-universe-text-tile | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Universe Text Tile lays out up to eight columns of random characters, numbers, dates, names or data with scrolling, highlighting and grid lines, needing font glyph rendering. |
| Texturize | fx-rg-universe-texturize | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA | Universe Texturize overlays 15 seamless tiling grunge textures with displacement, tint, blend and mask controls, relying on bundled scanned texture assets. |
| Texturize Motion | fx-rg-universe-texturize-motion | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA, HOST-STACK-INPUT, HOST-MASK-PATH, HOST-TIME-REMAPPING | Universe Texturize Motion animates 50-plus tiled texture looks with custom layer/mask/effects sources, displacement, jitter and posterized source time, needing external textures, host mask/stack sourcing and temporal resampling. |
| Title Motion | fx-rg-universe-title-motion | THIRD-PARTY-PROPRIETARY, FONT-TEXT, HOST-MOTION-BLUR | Universe Title Motion animates two-line styled titles with preset entrance/idle/exit moves, shape backdrops and quality-scaled shutter motion blur, requiring text rasterization and subframe blur. |
| Triangle Wave | fx-rg-universe-triangle-wave | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-MOTION-BLUR | Universe Triangle Wave breaks layers into 3D triangular tiles with dolly, local lighting, camera and multi-instance shutter blur. |
| Turbulence Noise | fx-rg-universe-turbulence-noise | THIRD-PARTY-PROPRIETARY | Universe Turbulence Noise generates animated fractal noise fields with selectable patterns, interpolation, evolution loops, transforms and HDR/clamped output modes in a closed noise engine. |
| Turbulence Transition | fx-rg-universe-turbulence-transition | THIRD-PARTY-PROPRIETARY | Universe Turbulence Transition drives its dissolve from a directional fractal gradient with pattern, evolution, detail and complexity controls in a closed noise shader. |
| Type Cast | fx-rg-universe-type-cast | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Universe Type Cast animates per-character or per-word color, opacity, size, position and rotation inside a text region, requiring live text layout and glyph metrics absent from v3. |
| Type On | fx-rg-universe-type-on | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Universe Type On reveals text in terminal style with directional/random typing, scrolling lines, filler characters, cursor, glow and scanlines, requiring font glyph layout and rasterization. |
| Typographic | fx-rg-universe-typographic | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Universe Typographic generates two-line animated lower-third and overlay layouts with shape/icon backdrops, gradients and intro/outro timing, requiring font layout plus its closed preset shape library. |
| Unfold | fx-rg-universe-unfold | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-MOTION-BLUR | Universe Unfold sends the outgoing layer out of frame while unfolding the incoming layer in 3D with lighting, local camera and multi-sample motion blur. |
| Unmult | fx-rg-universe-unmult | THIRD-PARTY-PROPRIETARY | Universe Unmult derives alpha from black or white backgrounds with tolerance and invert controls; the pixel extraction is simple, but presets and the commercial plug-in are closed. |
| VHS | fx-rg-universe-vhs | THIRD-PARTY-PROPRIETARY, FONT-TEXT, EXTERNAL-DATA, COLOR-LUT-FILE | Universe VHS combines analog tape damage, chroma/luma degradation, a VCR on-screen text generator, captured textural media and a tape-style LUT section, needing text rendering, external assets and LUT support. |
| VHS Transition | fx-rg-universe-vhs-transition | THIRD-PARTY-PROPRIETARY | Universe VHS Transition combines slide/wipe/cut movement with tape noise, bad-tracking, degauss, banded distortion, wrinkle, jitter and skew effects from a proprietary VHS model. |
| Warp | fx-rg-universe-warp | THIRD-PARTY-PROPRIETARY | Universe Warp zooms or slides clips through lens distortion, per-channel RGB distortion and zoom/slide blur using undocumented warp math and preset curves. |

### RE:Vision Effects (21)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| Color Genius | fx-revisionfx-color-genius | THIRD-PARTY-PROPRIETARY, MACHINE-LEARNING-INFERENCE, MULTI-FRAME-HISTORY, TEMPORAL-FRAME-FETCH | RE:Vision Color Genius runs machine-learning highlight, face, sky and foliage enhancement with embedded anti-flicker and optional pre-analysis, needing ML inference plus temporal frame history and analysis. |
| DE:Noise | fx-revisionfx-de-noise | THIRD-PARTY-PROPRIETARY, OPTICAL-FLOW, MULTI-FRAME-HISTORY, TEMPORAL-FRAME-FETCH | RE:Vision DE:Noise combines feature-sensitive spatial filtering with eight optical-flow-correlated temporal denoising methods across neighboring frames, needing dense optical flow and deep temporal frame access. |
| DEFlicker | fx-revisionfx-deflicker | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY, GLOBAL-STATS, OPTICAL-FLOW | RE:Vision DEFlicker tracks per-pixel motion and local color transfer across timelapse/HFR frames while smoothing average RGB and deviation statistics, needing optical flow, multi-frame history and global statistics. |
| Effections | fx-revisionfx-effections | THIRD-PARTY-PROPRIETARY, OPTICAL-FLOW, MULTI-FRAME-HISTORY, TEMPORAL-FRAME-FETCH, GLOBAL-STATS, COLOR-LUT-FILE, MACHINE-LEARNING-INFERENCE, VR-CAMERA-METADATA | RE:Vision Effections is a bundle SKU covering Twixtor, RSMB, DEFlicker, DE:Noise, FieldsKit, REZup, RE:Match, RE:Lens, RE:Map, RE:Flex, RE:Fill, RE:Grade, SmoothKit and Video Gogh, inheriting their optical-flow, temporal, LUT, ML and VR gaps. |
| FieldsKit | fx-revisionfx-fieldskit | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH, OPTICAL-FLOW, HOST-FIELD-DATA | RE:Vision FieldsKit deinterlaces, reinterlaces and animates pulldown cadence using field-order data and motion estimation across fields and frames, needing host field metadata, frame fetch and optical flow. |
| MV_Convert | fx-revisionfx-mv-convert | THIRD-PARTY-PROPRIETARY, MOTION-VECTOR-INPUT, HDR-INPUT | RE:Vision MV_Convert converts raw over-range 32-bit float motion-vector passes into RE:Vision normalized RG or normalized-plus-MaxDisplace format, needing float motion-vector input and greater-than-1.0 channel values. |
| PV Feather | fx-revisionfx-pv-feather | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH, HOST-MOTION-BLUR | RE:Vision PV Feather uses paired inner and outer AE masks for per-vertex feathering with optional RSMB-like matte motion blur and host shutter settings, needing host mask paths and subframe blur. |
| RE:Fill | fx-revisionfx-re-fill | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH, FLOOD-FILL, HOST-MASK-PATH | RE:Vision RE:Fill repairs matte-marked holes by nearest-good-pixel, mirroring or cloning from other regions or times with alpha grow/choke operators, needing region fill, host mattes and temporal frame cloning. |
| RE:Flex | fx-revisionfx-re-flex | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH, IMAGE-REGISTRATION, AUDIO-ABI | RE:Vision RE:Flex warps and morphs frames by matching hand-drawn host splines and polylines with automatic image registration, animated per-spline correspondences and an audio dissolve option, needing host paths, a registration solver and audio ABI. |
| RE:Flexor | fx-revisionfx-re-flexor | THIRD-PARTY-PROPRIETARY, TEMPORAL-FRAME-FETCH, OPTICAL-FLOW, AUDIO-ABI | RE:Vision RE:Flexor performs Cut Morph/View Morph frame interpolation, bad-frame repair, focus search, face-state morphing and integrated audio time remapping, needing optical flow, arbitrary frame fetch and audio ABI. |
| RE:Grade | fx-revisionfx-re-grade | THIRD-PARTY-PROPRIETARY, COLOR-LUT-FILE, HDR-INPUT | RE:Vision RE:Grade combines multi-resolution contrast/detail enhancement, normalize and tone-mapping variants with Hald CLUT input and 3D LUT/inverse-LUT workflows, needing HDR source values and LUT-file I/O. |
| RE:Lens | fx-revisionfx-re-lens | THIRD-PARTY-PROPRIETARY, VR-CAMERA-METADATA, HOST-TRACKING, OUTPUT-DIMENSIONS | RE:Vision RE:Lens converts fisheye, equirectangular, little-planet and mirror-ball projections, reprojects titles into non-rectilinear formats and spherical-stabilizes 360 footage via Track, needing VR metadata, host tracking and output-layout changes. |
| RE:Map | fx-revisionfx-re-map | THIRD-PARTY-PROPRIETARY | RE:Vision RE:Map performs UV, inverse-UV, planar, displace and distortion mapping with supersampling, mipmapping and edge/self-overlap handling in a closed texture-filtering toolkit. |
| RE:Match | fx-revisionfx-re-match | THIRD-PARTY-PROPRIETARY, GLOBAL-STATS, MULTI-FRAME-HISTORY, OPTICAL-FLOW | RE:Vision RE:Match aligns Source and Reference sequences using whole-image/region color statistics, reference stills and optical-flow stereo registration with occlusion handling, needing global stats, multi-frame history and optical flow. |
| RE:Zup | fx-revisionfx-re-zup | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS, MACHINE-LEARNING-INFERENCE, HDR-INPUT, MULTI-FRAME-HISTORY | RE:Vision RE:Zup (REZup) upscales, downscales or enhances resolution with DNN upscaling models, extended-range alpha-weighted processing and optional temporal denoise, needing output-dimension changes, ML inference, HDR input and frame history. |
| ReelSmart Motion Blur (RSMB) | fx-revisionfx-reelsmart-motion-blur-rsmb | THIRD-PARTY-PROPRIETARY, OPTICAL-FLOW, HOST-MOTION-BLUR, VR-CAMERA-METADATA, HOST-MASK-PATH, DEPTH-MAP-LAYER | RE:Vision ReelSmart Motion Blur (RSMB) tracks per-pixel motion into shutter-angle blur or sharpening with matte foreground separation, host-spline guidance, 360 edge-connected tracking, optional motion-vector/depth inputs and depth-sorted blur, needing optical flow, subframe blur, VR metadata, host splines and depth input. |
| Shade/Shape | fx-revisionfx-shade-shape | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER | RE:Vision Shade/Shape derives 3D volume, metallic/glass shading, bump and environment reflection from 2D outlines using shading-from-shape geometry and normal processing, requiring a proprietary 3D shading pipeline. |
| SmoothKit | fx-revisionfx-smoothkit | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY, DEPTH-MAP-LAYER, HOST-MASK-PATH | RE:Vision SmoothKit bundles edge-preserving blur/sharpen, compound and per-pixel directional filters, temporal multi-frame filtering and depth-map ZBlur, needing temporal history, depth-map inputs and spline directions. |
| Twixtor | fx-revisionfx-twixtor | THIRD-PARTY-PROPRIETARY, OPTICAL-FLOW, TEMPORAL-FRAME-FETCH, MULTI-FRAME-HISTORY, MACHINE-LEARNING-INFERENCE, VR-CAMERA-METADATA | RE:Vision Twixtor retimes clips by synthesizing in-between frames from per-pixel optical flow and a DNN model, with 360, interlaced and guiding workflows, needing optical flow, arbitrary frame fetch, ML inference and VR metadata. |
| VFR2CFR | fx-revisionfx-vfr2cfr | THIRD-PARTY-PROPRIETARY, VFR-TIMESTAMP-METADATA, HOST-TIME-REMAPPING, TEMPORAL-FRAME-FETCH, OPTICAL-FLOW | RE:Vision VFR2CFR resamples variable-frame-rate phone footage to equidistant times using host Interpret Footage options and retimer interpolation, needing per-frame timestamp metadata, time remapping, frame fetch and optical flow. |
| Video Gogh | fx-revisionfx-video-gogh | THIRD-PARTY-PROPRIETARY, SIMULATION-STATEFUL, OPTICAL-FLOW | RE:Vision Video Gogh paints footage with order-dependent animated brush strokes that grow, decay and follow motion vectors or direction maps, needing stateful brush simulation and optical flow. |

### Plugin Everything (16)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| AutoFill 2 | fx-plugineverything-autofill-2 | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH, HOST-LAYER-STACK | Plugin Everything AutoFill 2 drives animated style builds over up to five layers per instance with speed-map flow, turbulent noise, bridges and mask-boundary travel, needing multi-layer host stack access and AE mask geometry. |
| Cartoon Moblur | fx-plugineverything-cartoon-moblur | THIRD-PARTY-PROPRIETARY, HOST-MOTION-BLUR, TEMPORAL-FRAME-FETCH | Plugin Everything Cartoon Moblur adds cartoon-style motion trails to 2D/3D layers using shutter-angle blur length, gradient fills and easing, needing subframe/past-frame sampling for temporal trails. |
| Deep Glow | fx-plugineverything-deep-glow | THIRD-PARTY-PROPRIETARY, HDR-INPUT | Plugin Everything Deep Glow computes inverse-square bloom with HDR-aware thresholding, threshold smoothness, gamma correction, aspect/angle shaping and chromatic aberration, needing greater-than-1.0 HDR source values. |
| Digit Fiddler | fx-plugineverything-digit-fiddler | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Plugin Everything Digit Fiddler animates formatted currency, percentage, time and padded counter text from a single slider, requiring font glyph layout and rasterization. |
| Discotext | fx-plugineverything-discotext | THIRD-PARTY-PROPRIETARY, FONT-TEXT, HOST-MOTION-BLUR | Plugin Everything Discotext trims, offsets, staggers and clones live text paths with caps, dashes, transforms and sample-based motion blur, needing live font geometry and subframe blur. |
| Displacer Pro | fx-plugineverything-displacer-pro | THIRD-PARTY-PROPRIETARY, HOST-MOTION-BLUR | Plugin Everything Displacer Pro displaces pixels by translation, rotation and scale from a control map with iterations, chromatic aberration and simulated temporal motion blur beyond v3. |
| Effect Matte | fx-plugineverything-effect-matte | THIRD-PARTY-PROPRIETARY, FONT-TEXT, HOST-MASK-PATH | Plugin Everything Effect Matte fits an expandable, rounded and feathered matte to live text or video using continuous rasterization, Auto Set Matte and host matte bounds, needing text geometry and layer-matte/path linkage. |
| Extrude | fx-plugineverything-extrude | THIRD-PARTY-PROPRIETARY, FONT-TEXT, HOST-MASK-PATH, HOST-3D-CAMERA, PROPRIETARY-3D-RENDERER | Plugin Everything Extrude extrudes live text, shapes and mask paths in directional, vanishing or 3D-camera modes with bevels and gradients, needing text/path geometry, host 3D camera linkage and a 3D renderer. |
| FXAA | fx-plugineverything-fxaa | THIRD-PARTY-PROPRIETARY | Plugin Everything FXAA wraps Timothy Lottes-style spatial anti-aliasing in a closed final-frame commercial plug-in whose tuned edge kernel and preset behavior are not exposed in v3. |
| Odometer | fx-plugineverything-odometer | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Plugin Everything Odometer rolls numbers, words and glyphs with custom composition glyph textures, perspective, feathering and motion blur, requiring glyph/font atlasing and rasterization. |
| QCA3 | fx-plugineverything-qca3 | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | Plugin Everything QCA3 performs hue-aware RGB fringing, lens distortion, skew, blur and repeat-edge sampling and automatically expands the layer buffer, needing output-bounds growth unavailable in v3. |
| Repeater | fx-plugineverything-repeater | THIRD-PARTY-PROPRIETARY, FONT-TEXT, HOST-MASK-PATH, TEMPORAL-FRAME-FETCH | Plugin Everything Repeater tiles live text, shape, solid, footage or 3D layers with row/column offsets, mirroring and per-iteration time delays, needing live text/path geometry and temporal frame offsets. |
| Shadow Studio 3 | fx-plugineverything-shadow-studio-3 | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER | Plugin Everything Shadow Studio 3 ray-traces directional and point-light global illumination, ambient occlusion, subsurface scattering and glossy reflections from layer alpha, requiring a proprietary raytracer. |
| TextBorder | fx-plugineverything-textborder | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Plugin Everything TextBorder generates a live, per-side expandable and rounded border around text with gradients, dashes and transforms, requiring live font metrics and text layout. |
| TextBox 2 | fx-plugineverything-textbox-2 | THIRD-PARTY-PROPRIETARY, FONT-TEXT | Plugin Everything TextBox 2 generates a live shape behind text sized to source-text metrics, animated tracking and paragraph/vertical layout, requiring font metrics and text layout. |
| Thicc Stroke | fx-plugineverything-thicc-stroke | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH | Plugin Everything Thicc Stroke shapes variable-width gradient strokes along masks and shapes using unlimited width control points and trim values, needing host mask/shape paths and unbounded vertex-profile data. |

### Rowbyte (15)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| Atmosphere | fx-rowbyte-atmosphere | THIRD-PARTY-PROPRIETARY, HOST-3D-CAMERA, HOST-EXPRESSION | Rowbyte Atmosphere computes per-layer haze from 3D camera distance and applies via a helper command that creates a master null with hidden expression links, needing host 3D camera data and expressions. |
| Aura | fx-rowbyte-aura | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, SIMULATION-STATEFUL, HOST-3D-CAMERA | Rowbyte Aura emits camera-aware procedural 3D waves with frequency, lifespan, start/end interpolation and 3D-layer or motion-path producers, needing stateful particle-like simulation and host 3D camera data. |
| Bad TV | fx-rowbyte-bad-tv | THIRD-PARTY-PROPRIETARY | Rowbyte Bad TV applies analog-TV reception distortion, wavy scan distortion, horizontal/vertical sync offsets, ghosting bars, noise and scanlines through closed 2D distortion math. |
| Camera Mapper | fx-rowbyte-camera-mapper | THIRD-PARTY-PROPRIETARY, HOST-3D-CAMERA, PROPRIETARY-3D-RENDERER | Rowbyte Camera Mapper projects 2D footage onto stacked AE 3D solids using separate projection and render cameras, requiring host 3D camera linkage and stacked-plane 3D compositing. |
| Data Glitch | fx-rowbyte-data-glitch | THIRD-PARTY-PROPRIETARY | Rowbyte Data Glitch combines scan, block, offset and rect glitch generators with strip/image scan modes, compression quality and per-channel seeds in a proprietary artifact engine. |
| Depth | fx-rowbyte-depth | THIRD-PARTY-PROPRIETARY, HOST-3D-CAMERA, HOST-EXPRESSION | Rowbyte Depth derives grayscale depth passes from camera distance with input/output clamping and curve scaling, and its Depth Helper workflow relies on hidden host expression links. |
| Dot Pixels | fx-rowbyte-dot-pixels | THIRD-PARTY-PROPRIETARY | Rowbyte Dot Pixels pixelates footage into shaded circles or rings with radius, shading type, background fill and blend controls in a closed pixel-shaping shader. |
| Falloff Lighting | fx-rowbyte-falloff-lighting | THIRD-PARTY-PROPRIETARY, HOST-3D-CAMERA, HOST-EXPRESSION | Rowbyte Falloff Lighting adds inverse-distance 3D light falloff across comp layers through a master-layer helper command and hidden expression wiring, requiring host 3D lighting/camera data and expressions. |
| Fast Bokeh Pro | fx-rowbyte-fast-bokeh-pro | THIRD-PARTY-PROPRIETARY, DEPTH-MAP-LAYER | Rowbyte Fast Bokeh Pro derives depth-of-field blur radius from a grayscale depth-map layer and focus point with Gaussian, spherical, polygonal or custom-image iris shapes, needing depth-map input and its closed bokeh kernel. |
| Flipside | fx-rowbyte-flipside | THIRD-PARTY-PROPRIETARY, HOST-LAYER-TRANSFORM | Rowbyte Flipside maps a Backside Layer onto the rear face of a flipped layer and needs the host layer orientation/transform state plus back-face compositing. |
| Plexus | fx-rowbyte-plexus | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, EXTERNAL-DATA, HOST-MASK-PATH, HOST-3D-CAMERA, FONT-TEXT | Rowbyte Plexus builds modular 3D point, line, beam and facet scenes from masks, text outlines, AE lights/3D layers, OBJ files or sequences and renders them with its OpenGL 3D engine, needing external models, host paths/text and 3D camera/lighting linkage. |
| Rack Focus | fx-rowbyte-rack-focus | THIRD-PARTY-PROPRIETARY, HOST-3D-CAMERA, HOST-EXPRESSION | Rowbyte Rack Focus blurs layers by camera distance around near/far focal planes with optional bokeh circles of confusion, and its helper workflow relies on host 3D camera data and hidden expressions. |
| Separate RGB | fx-rowbyte-separate-rgb | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | Rowbyte Separate RGB transforms and blurs R, G and B channels independently and automatically grows layer boundaries to fit displaced channels, requiring output-bounds expansion unavailable in v3. |
| Stipple | fx-rowbyte-stipple | THIRD-PARTY-PROPRIETARY, SIMULATION-STATEFUL, PARTICLE-SIMULATION | Rowbyte Stipple simulates a fixed number of physics-driven dots across time from time zero with force fields and cached temporal coherence, requiring stateful particle simulation and deterministic pre-roll. |
| TV Pixel | fx-rowbyte-tv-pixel | THIRD-PARTY-PROPRIETARY | Rowbyte TV Pixel pixelates an image into RGB LCD-style subpixels with cell width/height, background fill and blend controls in a simple closed shader. |

### VFX Suite (13)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| Bang | fx-rg-vfxs-bang | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER | VFX Suite Bang generates procedural 3D muzzle-flash petals, sparks, glow, interactive background lighting and 20 preset profiles with masked 2D+depth or 3D placement, needing its proprietary 3D flash generator and profile-graph controls. |
| Chromatic Displacement | fx-rg-vfxs-chromatic-displacement | THIRD-PARTY-PROPRIETARY | VFX Suite Chromatic Displacement refracts pixels along another layer map with axis-uniform displacement, chroma spread, tint and alpha cutout options in a closed spectral displacement shader. |
| Depth Generator | fx-rg-vfxs-depth-generator | THIRD-PARTY-PROPRIETARY, MACHINE-LEARNING-INFERENCE, MULTI-FRAME-HISTORY, HOST-LAYER-GENERATION | VFX Suite Depth Generator runs an integrated AI depth model per frame, deflickers against the previous frame and creates or bakes a linked solid layer or media, needing ML inference, temporal history and host layer generation. |
| King Pin Tracker | fx-rg-vfxs-king-pin-tracker | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, HOST-MOTION-BLUR | VFX Suite King Pin Tracker planar-tracks a To Pins region across footage and warps between perspective pin quadrilaterals, with motion blur in From & To Pins Warp mode, needing host tracking and subframe blur. |
| Lens Distortion Matcher | fx-rg-vfxs-lens-distortion-matcher | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS, INTERACTIVE-UI | VFX Suite Lens Distortion Matcher solves lens distortion from user-traced straight lines and can resize layers or compositions to fit undistorted output, needing interactive line-tracing analysis and output-dimension changes. |
| Optical Glow | fx-rg-vfxs-optical-glow | THIRD-PARTY-PROPRIETARY, HDR-INPUT | VFX Suite Optical Glow blooms HDR highlights with per-axis/per-channel radius, rolloff, radiate, tint and glow-only modes, needing greater-than-1.0 HDR source values for Highlights Only and HDR rolloff behavior. |
| Primatte Keyer | fx-rg-vfxs-primatte-keyer | THIRD-PARTY-PROPRIETARY, INTERACTIVE-UI | VFX Suite Primatte Keyer uses the proprietary Primatte chroma-key algorithm with interactive four-step click-drag background/foreground sampling, spill suppression and edge-color replacement tools. |
| Real Lens Flares | fx-rg-vfxs-real-lens-flares | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-3D-LIGHTS, INTERACTIVE-UI | VFX Suite Real Lens Flares ray-traces its embedded 36-lens prescriptions, core projections, reflections and shimmer textures with a Designer UI, needing a proprietary lens renderer, host 3D light sources and its interactive designer. |
| Reflection | fx-rg-vfxs-reflection | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS, HOST-MOTION-BLUR | VFX Suite Reflection mirrors a clip across a movable T-bar plane with bend, displacement, softness and motion blur, and expands outside layer bounds when unclipped, needing bounds growth and subframe blur. |
| Scene Light | fx-rg-vfxs-scene-light | THIRD-PARTY-PROPRIETARY, MACHINE-LEARNING-INFERENCE, HOST-3D-LIGHTS, MULTI-FRAME-HISTORY | VFX Suite Scene Light uses two local AI models to estimate depth and surface facing and relights footage from host 3D composition lights, with multi-frame depth processing for video, needing ML inference, host 3D lights and frame history. |
| Shadow | fx-rg-vfxs-shadow | THIRD-PARTY-PROPRIETARY, OUTPUT-DIMENSIONS | VFX Suite Shadow casts alpha, lightness, luminance or color-channel shadows from a movable T-bar plane with bend, softness, fade and blend controls, expanding outside layer bounds when unclipped and needing bounds growth. |
| Spot Clone Tracker | fx-rg-vfxs-spot-clone-tracker | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, TEMPORAL-FRAME-FETCH, KEYFRAME-WRITE | VFX Suite Spot Clone Tracker clones texture from a source region onto a tracked target across forward/backward frames, color-matches it and auto-generates keyframes, needing host tracking, temporal frame access and keyframe export. |
| Supercomp | fx-rg-vfxs-supercomp | THIRD-PARTY-PROPRIETARY, HOST-LAYER-STACK, INTERACTIVE-UI | VFX Suite Supercomp pulls host composition layers into an internal panel-managed compositing stack with per-layer effects, blend modes and source relinking, needing multi-layer host stack access and a proprietary interactive compositor. |

### Trapcode Suite (12)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| Trapcode 3D Stroke | fx-rg-trapcode-3d-stroke | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH, HOST-3D-CAMERA, HOST-MOTION-BLUR | Trapcode 3D Stroke sweeps, tapers and repeats strokes along AE mask paths or SVG presets in virtual 3D space with comp camera and composition-shutter motion blur, needing host mask paths, 3D camera linkage and subframe blur. |
| Trapcode Echospace | fx-rg-trapcode-echospace | THIRD-PARTY-PROPRIETARY, HOST-EXPRESSION, HOST-LAYER-GENERATION | Trapcode Echospace duplicates 3D layers and nulls into the host timeline and wires each instance to effect controls via expressions with time-delayed copies, needing host layer generation and expression linkage. |
| Trapcode Form | fx-rg-trapcode-form | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-3D-LIGHTS, EXTERNAL-DATA | Trapcode Form renders a grid-based 3D particle system shaped by maps, fields, text/logos, masks and imported OBJ models with AE 3D camera/lights and DOF, needing particle simulation, a 3D renderer, host camera/lights and external models. |
| Trapcode Geo | fx-rg-trapcode-geo | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, EXTERNAL-DATA, HOST-3D-CAMERA, HOST-3D-LIGHTS | Trapcode Geo procedurally generates or imports 3D meshes, clones arrays and shades/textures them with AE 3D lights and an internal sun, needing a proprietary 3D renderer, OBJ import, host 3D camera and lights. |
| Trapcode Horizon | fx-rg-trapcode-horizon | THIRD-PARTY-PROPRIETARY, HOST-3D-CAMERA, PROPRIETARY-3D-RENDERER | Trapcode Horizon wraps gradients or image maps onto an infinite interior sphere locked to the AE 3D camera position and FOV, needing host 3D camera data and its spherical projection renderer. |
| Trapcode Lux | fx-rg-trapcode-lux | THIRD-PARTY-PROPRIETARY, HOST-3D-LIGHTS, HOST-3D-LAYER-GEOMETRY | Trapcode Lux visualizes AE point and spot lights with natural, distance or constant falloff and optional spotlight cones reaching 3D layers, needing host 3D light and 3D layer geometry data. |
| Trapcode Mir | fx-rg-trapcode-mir | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-3D-LIGHTS, EXTERNAL-DATA | Trapcode Mir builds OpenGL 3D meshes, imported OBJ/C4D models and displaced fractal terrains with texture mapping, ambient occlusion and AE point/ambient lights, needing a proprietary OpenGL renderer, external models, host 3D camera and lights. |
| Trapcode Particular | fx-rg-trapcode-trapcode-particular | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, SIMULATION-STATEFUL, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, HOST-3D-LIGHTS, EXTERNAL-DATA, HOST-MASK-PATH | Trapcode Particular runs up to 16 interacting particle systems with birth/life physics, emitters from points, boxes, spheres, lights, layers, 3D models, text and masks, sprites, AE 3D camera/lights and OBJ import, needing particle simulation, stateful physics, a 3D renderer, host camera/lights, external models and mask/text inputs. |
| Trapcode Shine | fx-rg-trapcode-shine | THIRD-PARTY-PROPRIETARY, HOST-3D-LIGHTS | Trapcode Shine renders radial crepuscular rays from a source point or AE 3D light with thresholding, colorize gradients, shimmer, fractal fog and masked radii, needing host 3D light linkage. |
| Trapcode Sound Keys | fx-rg-trapcode-sound-keys | THIRD-PARTY-PROPRIETARY, AUDIO-ABI, HOST-EXPRESSION, KEYFRAME-WRITE | Trapcode Sound Keys analyzes layer audio into three spectrum ranges and generates keyframes into its Output parameters for expression-driven animation, needing audio buffers, host expression linkage and keyframe generation. |
| Trapcode Starglow | fx-rg-trapcode-starglow | THIRD-PARTY-PROPRIETARY | Trapcode Starglow builds an eight-direction highlight glow with per-direction lengths, three color maps, threshold, mask, shimmer and blend modes in a closed directional streak shader. |
| Trapcode Tao | fx-rg-trapcode-tao | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-MASK-PATH, HOST-3D-CAMERA, HOST-3D-LIGHTS, EXTERNAL-DATA | Trapcode Tao generates 3D geometry along built-in paths, AE masks or TAO light motion paths with segments, repeaters, fractal displacement, materials, textures, AO and AE 3D lights/cameras, needing host mask paths, 3D lights/camera, external textures and a proprietary 3D renderer. |

### Digital Anarchy (8)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| Beauty Box Video | fx-digitalanarchy-beauty-box-video | THIRD-PARTY-PROPRIETARY, FACE-DETECTION, INTERACTIVE-UI, HOST-MASK-PATH | Digital Anarchy Beauty Box Video runs face detection and skin-tone analysis to build a smoothing mask, with project-stored analysis, Identify Faces and Export to AE Masks, needing facial analysis, interactive state and host masks. |
| Data StoryTeller | fx-digitalanarchy-data-storyteller | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA, EXTERNAL-APP-BRIDGE, FONT-TEXT | Digital Anarchy Data StoryTeller imports CSV data into a companion D3 charting app and renders animated bar, line, bubble, US and world map graphics in-host, needing external data/app integration and chart text layout. |
| Flicker Freak | fx-digitalanarchy-flicker-freak | THIRD-PARTY-PROPRIETARY | Digital Anarchy Flicker Freak blacks out frames using Freak Time, random duration variance and a darkest-area exclusion mask with contrast boost in a closed temporal flicker shader. |
| Flicker Free | fx-digitalanarchy-flicker-free | THIRD-PARTY-PROPRIETARY, MULTI-FRAME-HISTORY, TEMPORAL-FRAME-FETCH, GLOBAL-STATS | Digital Anarchy Flicker Free samples up to 39 frames around each frame with Time Radius and Step to estimate and smooth per-frame luminance, needing deep temporal history and frame-wide brightness analysis. |
| Light Wrap Fantastic | fx-digitalanarchy-light-wrap-fantastic | THIRD-PARTY-PROPRIETARY | Digital Anarchy Light Wrap Fantastic samples background colors around a foreground alpha edge, expands, blurs and composites the wrap in Composite or Wrap mode using a closed heuristic pipeline. |
| Samurai Sharpen | fx-digitalanarchy-samurai-sharpen | THIRD-PARTY-PROPRIETARY | Digital Anarchy Samurai Sharpen applies edge-aware sharpening with tunable radius, edge, shadow and highlight masks and halo controls using proprietary masked multi-scale filters. |
| Simple Gradient | fx-digitalanarchy-simple-gradient | THIRD-PARTY-PROPRIETARY | Digital Anarchy Simple Gradient draws a two-color linear or circular gradient with width, direction and position controls in a simple closed shader. |
| Ugly Box | fx-digitalanarchy-ugly-box | THIRD-PARTY-PROPRIETARY, FACE-DETECTION, INTERACTIVE-UI | Digital Anarchy Ugly Box uses Beauty Box face-detection and skin-analysis technology to locate skin and amplify pores and wrinkles through a Make Ugly analysis pass, needing facial analysis and interactive state. |

### Magic Bullet Suite (8)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| Colorista | fx-rg-magicbullet-colorista | THIRD-PARTY-PROPRIETARY, COLOR-LUT-FILE, HDR-INPUT, HOST-MASK-PATH, INTERACTIVE-UI | Magic Bullet Colorista V provides guided color correction, HDR grading, an HSL keyer, masked adjustments and LUT load/generate through modal keyer and masked-adjustment UI, needing HDR input, LUT-file support, host masks and interactive controls. |
| Cosmo | fx-rg-magicbullet-cosmo | THIRD-PARTY-PROPRIETARY | Magic Bullet Cosmo II samples skin hues, smooths selected skin while restoring detail and contour and balances skin color in a proprietary skin-selection and retouching pipeline. |
| Denoiser | fx-rg-magicbullet-denoiser | THIRD-PARTY-PROPRIETARY | Magic Bullet Denoiser III combines a closed noise-reduction pass with Smooth Colors, Preserve Details and edge-limited Sharpen controls for spatial video denoising. |
| Film | fx-rg-magicbullet-film | THIRD-PARTY-PROPRIETARY | Magic Bullet Film emulates the full photochemical camera-negative-to-print-stock process with footage-type interpretation, color, grain, vignette and strength sliders inside a proprietary color model. |
| Magic Bullet Looks | fx-rg-magicbullet-magic-bullet-looks | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA, COLOR-LUT-FILE, OCIO-ENGINE, INTERACTIVE-UI | Magic Bullet Looks provides a 200-plus preset library and a modal Designer tool chain of Selective, Camera, Color Correction and Film tools with a 1D LUT pipeline and OpenColorIO ACES management, needing look data, LUT-file/OCIO support and an interactive toolchain UI. |
| Mojo | fx-rg-magicbullet-mojo | THIRD-PARTY-PROPRIETARY | Magic Bullet Mojo II applies a unified warm-highlight/cool-shadow Hollywood grade with skin, blue, bleach, fade, contrast and LOG-profile handling that depend on its closed color model. |
| Parametric Curve | fx-rg-magicbullet-parametric-curve | THIRD-PARTY-PROPRIETARY, HDR-INPUT | Magic Bullet Parametric Curve edits up to five Bezier points per channel with numerically addressable RGB/alpha curves, inverse curves and HDR points beyond the graph edge, needing greater-than-1.0 HDR source values. |
| Renoiser | fx-rg-magicbullet-renoiser | THIRD-PARTY-PROPRIETARY | Magic Bullet Renoiser sharpens footage then synthesizes grain with size, texture influence, log/colorized modes and tonal-range balance in a closed grain generator. |

### Video Copilot (8)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| Color Vibrance | fx-videocopilot-color-vibrance | THIRD-PARTY-PROPRIETARY | Video Copilot Color Vibrance applies closed hot-colorization and saturation with optional matte/alpha generation; its legacy CS5-CC2015 compatibility and undocumented controls leave a third-party proprietary gap. |
| Element 3D | fx-videocopilot-element-3d | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, EXTERNAL-DATA, FONT-TEXT, HOST-MASK-PATH, PARTICLE-SIMULATION | Video Copilot Element 3D imports OBJ/C4D models with MTL textures, HDR/EXR maps and animated OBJ sequences, extrudes text and masks and renders PBR lighting, shadows, AO and 3D particles in a proprietary renderer, needing external models/textures, text/path geometry and particle simulation. |
| Heat Distortion | fx-videocopilot-heat-distortion | THIRD-PARTY-PROPRIETARY | Video Copilot Heat Distortion creates heat-haze noise, distortion and wind displacement with advanced noise controls in a legacy closed 2D distortion shader. |
| Optical Flares | fx-videocopilot-optical-flares | THIRD-PARTY-PROPRIETARY, HOST-3D-LIGHTS, EXTERNAL-DATA, INTERACTIVE-UI | Video Copilot Optical Flares is a 3D lens-flare studio with 12 core lens objects, 50 custom objects, 25-plus lens and dust textures, preset packs and AE 3D-light-driven placement, needing 3D light linkage, external flare assets and its interactive designer. |
| ORB | fx-videocopilot-orb | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-3D-LIGHTS, EXTERNAL-DATA | Video Copilot ORB renders a PBR 3D sphere with environment reflections, bump mapping, shadow masking, AE-light illumination and a 360-degree star background using built-in Earth textures, needing a proprietary 3D renderer, host 3D lights and external maps. |
| Reflection | fx-videocopilot-reflection | THIRD-PARTY-PROPRIETARY | Video Copilot Reflection is a legacy free reflection plug-in whose controls are undocumented beyond its reflection purpose, leaving the closed third-party plug-in as the gap. |
| Saber | fx-videocopilot-saber | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH, FONT-TEXT | Video Copilot Saber generates energy beams from mask paths and text outlines with core, glow, distortion and 50 preset looks, needing host mask paths, text glyph geometry and its closed beam renderer. |
| Twitch | fx-videocopilot-twitch | THIRD-PARTY-PROPRIETARY | Video Copilot Twitch synchronizes six random operators and 25 stylistic presets to produce glitch-like effects, with undocumented operator internals and bundled presets that are closed. |

### Cycore Systems (6)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| CSU MapDots | fx-cycoresystems-csu-mapdots | THIRD-PARTY-PROPRIETARY | CSU MapDots (Cycore CFX Sphere Utilities) generates evenly distributed dots in spherical angular coordinates for 2:1 equirectangular maps; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| CSU MapLine | fx-cycoresystems-csu-mapline | THIRD-PARTY-PROPRIETARY | CSU MapLine (Cycore CFX Sphere Utilities) draws geodesic lines, dashes and animated draw-on segments on equirectangular maps; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| CSU Mappit | fx-cycoresystems-csu-mappit | THIRD-PARTY-PROPRIETARY | CSU Mappit (Cycore CFX Sphere Utilities) places and animates a layer on a 2:1 equirectangular map between angular start/end points; skipped as closed-source proprietary code with no portable SDK v3 implementation. |
| CSU Remap | fx-cycoresystems-csu-remap | THIRD-PARTY-PROPRIETARY, HOST-3D-CAMERA | CSU Remap (Cycore CFX Sphere Utilities) realigns an equirectangular map via point/angle controls or an active host 3D camera; skipped as closed-source proprietary code needing host 3D camera/light linkage beyond SDK v3. |
| Rakka | fx-cycoresystems-rakka | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH, HOST-MOTION-BLUR | Rakka (Cycore CFX Path Tools) repeats a selected layer along a host mask path with randomized transforms and taper; skipped as closed-source proprietary code needing host or Mocha mask paths and subframe motion-blur sampling beyond SDK v3. |
| Wiggle Stroke | fx-cycoresystems-wiggle-stroke | THIRD-PARTY-PROPRIETARY, HOST-MASK-PATH | Wiggle Stroke (Cycore CFX Path Tools) draws a procedural brush stroke along a host mask path and wiggles position, radius and opacity; skipped as closed-source proprietary code needing host or Mocha mask paths beyond SDK v3. |

### Mettle (5)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| FLUX | fx-mettle-flux | THIRD-PARTY-PROPRIETARY, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, VR-CAMERA-METADATA, OUTPUT-DIMENSIONS | Mettle FLUX renders volumetric GPU fractal flames with force fields and 360 monoscopic/stereoscopic layouts using the AE 3D camera or built-in camera, needing a volumetric 3D renderer, host camera, VR projection metadata and layout handling. |
| FreeForm Pro | fx-mettle-freeform-pro | THIRD-PARTY-PROPRIETARY, MESH-GRID-DATA, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA | Mettle FreeForm Pro warps layers as 3D meshes with up to 400 control points, displacement, Fresnel materials, reflections, shadows, refraction, transfer modes and SkyDome backgrounds, needing dense mesh-grid data, a 3D renderer and host 3D camera. |
| Mantra VR | fx-mettle-mantra-vr | THIRD-PARTY-PROPRIETARY, VR-CAMERA-METADATA | Mettle Mantra VR applies Hyperbolix, Repeater, Escher Droste, Meridian Waves, Chrome Spheres and Turbulence looks to 360 VR and flat footage through a proprietary preset panel, needing VR projection metadata and its closed 360 reprojection engine. |
| ShapeShifter AE | fx-mettle-shapeshifter-ae | THIRD-PARTY-PROPRIETARY, FONT-TEXT, HOST-MASK-PATH, MESH-GRID-DATA, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA | Mettle ShapeShifter AE builds organic 3D text, logos, shapes and masks with displacement, Fresnel materials, reflections, shadows, refraction and render passes, needing live text/path geometry, mesh data, host 3D camera and a proprietary 3D renderer. |
| SkyBox | fx-mettle-skybox | THIRD-PARTY-PROPRIETARY, VR-CAMERA-METADATA, OUTPUT-DIMENSIONS | Mettle SkyBox is a legacy multi-module 360/VR editing, projection, conversion, rotate-sphere and player family that outputs linked equirectangular layouts, needing VR metadata and output-layout changes beyond v3. |

### FilmConvert (4)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| CineMatch | fx-filmconvert-cinematch | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA, HDR-INPUT, COLOR-LUT-FILE | FilmConvert CineMatch applies camera-specific sensor-matching profiles and color-space transforms with HDR-capable color management and a 3D LUT generator for monitor export, needing an external camera-profile database, HDR pipeline and LUT-file output. |
| Halation | fx-filmconvert-halation | THIRD-PARTY-PROPRIETARY, HDR-INPUT | FilmConvert Halation models red-channel celluloid anti-halation scatter around bright light sources using a proprietary highlight-tracing kernel, needing HDR source highlights. |
| Hazy | fx-filmconvert-hazy | THIRD-PARTY-PROPRIETARY | FilmConvert Hazy emulates mist-filter diffusion with filter-size presets, highlight bloom, custom highlight rolloff and input-gamma selection in a closed shader. |
| Nitrate | fx-filmconvert-nitrate | THIRD-PARTY-PROPRIETARY, EXTERNAL-DATA, COLOR-LUT-FILE | FilmConvert Nitrate applies camera-pack sensor profiles and modeled film-stock emulations with grain, authentic halation, per-stock curves and LUT export, needing external camera/film profiles and LUT-file support. |

### Boris FX (2)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| Mocha Pro | fx-borisfx-mochapro | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, HOST-MASK-PATH, PROPRIETARY-ML-MODEL, MULTI-FRAME-HISTORY | Mocha Pro (Boris FX host plug-in) provides Mocha planar/PowerMesh tracking, spline roto, removal, insert and stabilization; skipped as closed-source proprietary code needing host tracking, spline roto masks, ML models and multi-frame remove sampling beyond SDK v3. |
| Silhouette | fx-borisfx-silhouette | THIRD-PARTY-PROPRIETARY, HOST-TRACKING, HOST-MASK-PATH, PROPRIETARY-ML-MODEL, HOST-BRUSH-PAINT | Silhouette (Boris FX host plug-in) launches a node-based roto, paint, warp/morph, tracking and finishing environment; skipped as closed-source proprietary code needing host tracking, roto mask paths, ML models and interactive brush-paint state beyond SDK v3. |

### Motion Boutique (1)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| Newton 4 | fx-motionboutique-newton-4 | THIRD-PARTY-PROPRIETARY, SIMULATION-STATEFUL, HOST-UI-EXTENSION, HOST-MASK-PATH, KEYFRAME-WRITE | Motion Boutique Newton 4 is a composition-menu 2D rigid-body physics simulator, not an effect, that derives bodies from layer masks/shapes/text and bakes simulated motion into layer keyframes, needing a host command extension, stateful physics, path geometry and keyframe writeback. |

### Superluminal (1)

| Effect | Catalog ID | Gaps | Skip note |
| --- | --- | --- | --- |
| Stardust | fx-superluminal-stardust | THIRD-PARTY-PROPRIETARY, PARTICLE-SIMULATION, SIMULATION-STATEFUL, PROPRIETARY-3D-RENDERER, HOST-3D-CAMERA, EXTERNAL-DATA, FONT-TEXT, HOST-MASK-PATH | Superluminal Stardust is a node-based 3D particle/object system with emitters, forces, deformers, Replica, models, OpenVDB volumes, physical simulation and volumetric lighting, needing particle simulation, stateful physics, a 3D renderer, host camera, external models/volumes and text/path emitters. |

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
