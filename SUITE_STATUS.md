# NinoCut-MainFX — Suite Status

Status of the After Effects porting effort tracked in inventory/effects.json. Research date: 2026-12-18. SDK: NinoCut plugin SDK 1.5.1 (Build.exe 1.5.1). Test client: NinoCut CLI 1.5.1 (portable). Suite schema: ninocut.plugin-suite/v1. Manifest schema: ninocut.plugin/v3.

See SDK_GAPS_V3.md for the new skip/gap report (true SDK/host gaps and the v3-expressible deferred backlog). SDK_GAPS.md is the historical v1.3 report.

## Status legend

| Status | Meaning |
| --- | --- |
| implemented | Plugin project exists under plugins/<slug>/, passes SDK 1.5.1 check/build, and was installed and rendered with NinoCut CLI 1.5.1. |
| skipped | Audited against SDK v3; blocked by a missing SDK/host capability or external engine/data. Gaps recorded in gaps[] and SDK_GAPS_V3.md. |
| deferred | Expressible with SDK v3 but not ported in this pass. Recorded in SDK_GAPS_V3.md section 5. |
| pending | Not yet audited (all third-party vendors). |

## Totals

| Status | Count |
| --- | --- |
| implemented | 105 |
| skipped (missing SDK/host capability) | 94 |
| deferred (v3-expressible backlog) | 104 |
| pending audit (third-party) | 858 |
| **total catalog effects** | **1161** |

Native After Effects 27.0.1 effects are fully triaged: **303** = 105 implemented + 94 skipped + 104 deferred. All third-party catalog effects remain pending audit.

## Implemented effects (105)

Each plugin lives in plugins/<slug>/ with marketplace.json, effect.ncut, plugin.wasm, README.md and SKILL.md. Plugin IDs use the com.themikudev.mainfx.<slug> namespace; the original five IDs are preserved.

### Blur & Sharpen (9)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/cc_cross_blur | CC Cross Blur | fx-native-cc-cross-blur | com.themikudev.mainfx.cc_cross_blur | 4 | radius_x, radius_y, transfer_mode, repeat_edge_pixels |
| plugins/cc_radial_fast_blur | CC Radial Fast Blur | fx-native-cc-radial-fast-blur | com.themikudev.mainfx.cc_radial_fast_blur | 3 | center, amount, zoom |
| plugins/channel_blur | Channel Blur | fx-native-channel-blur | com.themikudev.mainfx.channel_blur | 6 | red_blurriness, green_blurriness, blue_blurriness, alpha_blurriness, blur_dimensions, repeat_edge_pixels |
| plugins/directional_blur | Directional Blur | fx-native-directional-blur | com.themikudev.mainfx.directional_blur | 2 | direction, blur_length |
| plugins/fast_box_blur | Fast Box Blur | fx-native-fast-box-blur | com.themikudev.mainfx.fast_box_blur | 4 | blur_radius, iterations, blur_dimensions, repeat_edge_pixels |
| plugins/gaussian_blur | Gaussian Blur | fx-native-gaussian-blur | com.themikudev.mainfx.gaussian_blur | 3 | blurriness, blur_dimensions, repeat_edge_pixels |
| plugins/radial_blur | Radial Blur | fx-native-radial-blur | com.themikudev.mainfx.radial_blur | 4 | blur_type, center, amount, quality |
| plugins/sharpen | Sharpen | fx-native-sharpen | com.themikudev.mainfx.sharpen | 1 | amount |
| plugins/unsharp_mask | Unsharp Mask | fx-native-unsharp-mask | com.themikudev.mainfx.unsharp_mask | 3 | amount, radius, threshold |

### Channel (9)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/arithmetic | Arithmetic | fx-native-arithmetic | com.themikudev.mainfx.arithmetic | 5 | operator, red_value, green_value, blue_value, clip_result_values |
| plugins/blend | Blend | fx-native-blend | com.themikudev.mainfx.blend | 3 | mode, blend_with_original, if_layer_sizes_differ |
| plugins/invert | Invert | fx-native-invert | com.themikudev.mainfx.invert | 2 | channel, blend_with_original |
| plugins/minimax | Minimax | fx-native-minimax | com.themikudev.mainfx.minimax | 3 | operation, direction, radius |
| plugins/remove_color_matte | Remove Color Matting | fx-native-remove-color-matting | com.themikudev.mainfx.remove_color_matte | 2 | background_color, clip_hdr_values |
| plugins/set_channels | Set Channels | fx-native-set-channels | com.themikudev.mainfx.set_channels | 8 | take_red_from, take_red_channel, take_green_from, take_green_channel, take_blue_from, take_blue_channel, take_alpha_f... |
| plugins/set_matte | Set Matte | fx-native-set-matte | com.themikudev.mainfx.set_matte | 5 | use_for_matte, invert_matte, stretch_matte_to_fit, composite_matte_with_original, premultiply_matte_layer |
| plugins/shift_channels | Shift Channels | fx-native-shift-channels | com.themikudev.mainfx.shift_channels | 4 | take_red_from, take_green_from, take_blue_from, take_alpha_from |
| plugins/solid_composite | Solid Composite | fx-native-solid-composite | com.themikudev.mainfx.solid_composite | 4 | source_opacity, color, opacity, blending_mode |

### Color Correction (22)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/black_white | Black & White | fx-native-black-white | com.themikudev.mainfx.black_white | 8 | reds, yellows, greens, cyans, blues, magentas, tint, tint_color |
| plugins/brightness_contrast | Brightness & Contrast | fx-native-brightness-contrast | com.themikudev.mainfx.brightness_contrast | 2 | brightness, contrast |
| plugins/broadcast_colors | Broadcast Colors | fx-native-broadcast-colors | com.themikudev.mainfx.broadcast_colors | 3 | broadcast_locale, how_to_make_color_safe, maximum_signal_amplitude |
| plugins/cc_color_neutralizer | CC Color Neutralizer | fx-native-cc-color-neutralizer | com.themikudev.mainfx.cc_color_neutralizer | 17 | shadows_unbalance, midtones_unbalance, highlights_unbalance, shadows_r, shadows_g, shadows_b, midtones_r, midtones_g,... |
| plugins/cc_color_offset | CC Color Offset | fx-native-cc-color-offset | com.themikudev.mainfx.cc_color_offset | 4 | red_phase, green_phase, blue_phase, overflow |
| plugins/cc_toner | CC Toner | fx-native-cc-toner | com.themikudev.mainfx.cc_toner | 7 | tones, shadows, darktones, midtones, brights, highlights, blend_with_original |
| plugins/change_color | Change Color | fx-native-change-color | com.themikudev.mainfx.change_color | 9 | view, hue_transform, lightness_transform, saturation_transform, color_to_change, matching_tolerance, matching_softnes... |
| plugins/channel_mixer | Channel Mixer | fx-native-channel-mixer | com.themikudev.mainfx.channel_mixer | 13 | red_red, red_green, red_blue, red_const, green_red, green_green, green_blue, green_const, blue_red, blue_green, blue_... |
| plugins/color_balance | Color Balance | fx-native-color-balance | com.themikudev.mainfx.color_balance | 10 | shadow_red, shadow_green, shadow_blue, midtone_red, midtone_green, midtone_blue, highlight_red, highlight_green, high... |
| plugins/color_balance_hls | Color Balance (HLS) | fx-native-color-balance-hls | com.themikudev.mainfx.color_balance_hls | 3 | hue, lightness, saturation |
| plugins/curves | Curves | fx-native-curves | com.themikudev.mainfx.curves | 4 | master_curve, red_curve, green_curve, blue_curve |
| plugins/exposure | Exposure | fx-native-exposure | com.themikudev.mainfx.exposure | 13 | master_exposure, master_offset, master_gamma, red_exposure, red_offset, red_gamma, green_exposure, green_offset, gree... |
| plugins/gamma_pedestal_gain | Gamma/Pedestal/Gain | fx-native-gamma-pedestal-gain | com.themikudev.mainfx.gamma_pedestal_gain | 13 | black_stretch, master_gamma, master_pedestal, master_gain, red_gamma, red_pedestal, red_gain, green_gamma, green_pede... |
| plugins/hue_saturation | Hue/Saturation | fx-native-hue-saturation | com.themikudev.mainfx.hue_saturation | 25 | master_hue, master_saturation, master_lightness, colorize, colorize_hue, colorize_saturation, colorize_lightness, red... |
| plugins/leave_color | Leave Color | fx-native-leave-color | com.themikudev.mainfx.leave_color | 5 | color_to_leave, amount_to_decolor, tolerance, edge_softness, match_colors |
| plugins/levels | Levels | fx-native-levels | com.themikudev.mainfx.levels | 8 | channel, input_black, input_white, gamma, output_black, output_white, clip_to_output_black, clip_to_output_white |
| plugins/levels_individual_controls | Levels (Individual Controls) | fx-native-levels-individual-controls | com.themikudev.mainfx.levels_individual_controls | 27 | rgb_input_black, rgb_input_white, rgb_gamma, rgb_output_black, rgb_output_white, r_input_black, r_input_white, r_gamm... |
| plugins/photo_filter | Photo Filter | fx-native-photo-filter | com.themikudev.mainfx.photo_filter | 4 | filter, color, density, preserve_luminosity |
| plugins/tint | Tint | fx-native-tint | com.themikudev.mainfx.tint | 4 | map_black, map_white, amount_to_tint, swap_colors |
| plugins/tritone | Tritone | fx-native-tritone | com.themikudev.mainfx.tritone | 4 | dark_color, mid_color, bright_color, blend_with_original |
| plugins/vibrance | Vibrance | fx-native-vibrance | com.themikudev.mainfx.vibrance | 2 | vibrance, saturation |
| plugins/video_limiter | Video Limiter | fx-native-video-limiter | com.themikudev.mainfx.video_limiter | 6 | luminance_min, luminance_max, limit_luminance, chroma_min, chroma_max, limit_chrominance |

### Distort (17)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/bulge | Bulge | fx-native-bulge | com.themikudev.mainfx.bulge | 6 | horizontal_radius, vertical_radius, bulge_height, taper_radius, antialiasing, pin_all_edges |
| plugins/cc_lens | CC Lens | fx-native-cc-lens | com.themikudev.mainfx.cc_lens | 3 | center, size, convergence |
| plugins/cc_power_pin | CC Power Pin | fx-native-cc-power-pin | com.themikudev.mainfx.cc_power_pin | 10 | top_left, top_right, bottom_left, bottom_right, perspective, unstretch, expansion_top, expansion_left, expansion_righ... |
| plugins/cc_slant | CC Slant | fx-native-cc-slant | com.themikudev.mainfx.cc_slant | 6 | slant, stretching, height, floor, set_color, color |
| plugins/cc_tiler | CC Tiler | fx-native-cc-tiler | com.themikudev.mainfx.cc_tiler | 3 | scale, center, blend_with_original |
| plugins/corner_pin | Corner Pin | fx-native-corner-pin | com.themikudev.mainfx.corner_pin | 4 | upper_left, upper_right, lower_left, lower_right |
| plugins/displacement_map | Displacement Map | fx-native-displacement-map | com.themikudev.mainfx.displacement_map | 5 | max_horizontal_displacement, max_vertical_displacement, displacement_map_behavior, expand_output, wrap_pixels_around |
| plugins/magnify | Magnify | fx-native-magnify | com.themikudev.mainfx.magnify | 10 | shape, center, magnification, link, size, feather, opacity, scaling, blending_mode, resize_layer |
| plugins/mirror | Mirror | fx-native-mirror | com.themikudev.mainfx.mirror | 2 | reflection_center, reflection_angle |
| plugins/offset | Offset | fx-native-offset | com.themikudev.mainfx.offset | 2 | shift_center_to, blend_with_original |
| plugins/optics_compensation | Optics Compensation | fx-native-optics-compensation | com.themikudev.mainfx.optics_compensation | 6 | field_of_view, reverse_lens_distortion, fov_orientation, view_center, optimal_pixels, resize |
| plugins/polar_coordinates | Polar Coordinates | fx-native-polar-coordinates | com.themikudev.mainfx.polar_coordinates | 2 | interpolation, type_of_conversion |
| plugins/ripple | Ripple | fx-native-ripple | com.themikudev.mainfx.ripple | 7 | radius, center, type_of_conversion, wave_speed, wave_width, wave_height, ripple_phase |
| plugins/spherize | Spherize | fx-native-spherize | com.themikudev.mainfx.spherize | 3 | radius, center, quality |
| plugins/turbulent_displace | Turbulent Displace | fx-native-turbulent-displace | com.themikudev.mainfx.turbulent_displace | 11 | displacement, amount, size, offset_turbulence, complexity, evolution, cycle_evolution, cycle, random_seed, pinning, r... |
| plugins/twirl | Twirl | fx-native-twirl | com.themikudev.mainfx.twirl | 3 | angle, twirl_radius, center |
| plugins/wave_warp | Wave Warp | fx-native-wave-warp | com.themikudev.mainfx.wave_warp | 8 | wave_type, wave_height, wave_width, direction, wave_speed, pinning, phase, antialiasing |

### Generate (9)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/4_color_gradient | 4-Color Gradient | fx-native-4-color-gradient | com.themikudev.mainfx.4_color_gradient | 12 | point1_position, point1_color, point2_position, point2_color, point3_position, point3_color, point4_position, point4_... |
| plugins/beam | Beam | fx-native-beam | com.themikudev.mainfx.beam | 10 | start, end, length, time, start_thickness, end_thickness, softness, inside_color, outside_color, blending_mode |
| plugins/cc_light_sweep | CC Light Sweep | fx-native-cc-light-sweep | com.themikudev.mainfx.cc_light_sweep | 9 | center, direction, shape, width, sweep_intensity, edge_intensity, edge_thickness, light_color, light_reception |
| plugins/cell_pattern | Cell Pattern | fx-native-cell-pattern | com.themikudev.mainfx.cell_pattern | 16 | cell_pattern, invert, contrast_sharpness, overflow, disperse, size, offset, enable_tiling, cells_horizontal, cells_ve... |
| plugins/checkerboard | Checkerboard | fx-native-checkerboard | com.themikudev.mainfx.checkerboard | 9 | anchor, size_from, corner, width, height, feather, color, opacity, blending_mode |
| plugins/circle | Circle | fx-native-circle | com.themikudev.mainfx.circle | 8 | center, edge, edge_radius, radius, thickness, feather, invert_circle, blending_mode |
| plugins/ellipse | Ellipse | fx-native-ellipse | com.themikudev.mainfx.ellipse | 9 | center, size, softness, inside_outside, thickness, inside_color, outside_color, stroke_color, blending_mode |
| plugins/gradient_ramp | Gradient Ramp | fx-native-gradient-ramp | com.themikudev.mainfx.gradient_ramp | 7 | start_of_ramp, start_color, end_of_ramp, end_color, ramp_shape, ramp_scatter, blend_with_original |
| plugins/grid | Grid | fx-native-grid | com.themikudev.mainfx.grid | 11 | anchor, size_from, corner, width, height, border, feather, invert_grid, color, opacity, blending_mode |

### Keying (5)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/advanced_spill_suppressor | Advanced Spill Suppressor | fx-native-advanced-spill-suppressor | com.themikudev.mainfx.advanced_spill_suppressor | 3 | method, key_color, color_space |
| plugins/difference_matte | Difference Matte | fx-native-difference-matte | com.themikudev.mainfx.difference_matte | 5 | view, if_layer_sizes_differ, matching_tolerance, matching_softness, blur_before_difference |
| plugins/extract | Extract | fx-native-extract | com.themikudev.mainfx.extract | 5 | channel, black_point, white_point, black_softness, white_softness |
| plugins/linear_color_key | Linear Color Key | fx-native-linear-color-key | com.themikudev.mainfx.linear_color_key | 6 | view, key_operation, match_colors, key_color, matching_tolerance, matching_softness |
| plugins/unmult | Unmult | fx-native-unmult | com.themikudev.mainfx.unmult | 6 | background_color, black_level, white_level, softness, remove_color_matting, clip_hdr_results |

### Matte (1)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/simple_choker | Simple Choker | fx-native-simple-choker | com.themikudev.mainfx.simple_choker | 2 | choke_matte, view |

### Noise & Grain (3)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/noise | Noise | fx-native-noise | com.themikudev.mainfx.noise | 3 | amount_of_noise, use_color_noise, clipping |
| plugins/noise_alpha | Noise Alpha | fx-native-noise-alpha | com.themikudev.mainfx.noise_alpha | 8 | noise, amount, original_alpha, overflow, random_seed, noise_phase, cycle_noise, cycle_revolutions |
| plugins/noise_hls | Noise HLS | fx-native-noise-hls | com.themikudev.mainfx.noise_hls | 6 | noise, hue, lightness, saturation, grain_size, noise_phase |

### Obsolete (6)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/color_key | Color Key | fx-native-color-key | com.themikudev.mainfx.color_key | 4 | key_color, color_tolerance, edge_thin, edge_feather |
| plugins/fast_blur | Fast Blur | fx-native-fast-blur | com.themikudev.mainfx.fast_blur | 3 | blurriness, blur_dimensions, repeat_edge_pixels |
| plugins/gaussian_blur_legacy | Gaussian Blur (Legacy) | fx-native-gaussian-blur-legacy | com.themikudev.mainfx.gaussian_blur_legacy | 3 | blurriness, blur_dimensions, repeat_edge_pixels |
| plugins/luma_key | Luma Key | fx-native-luma-key | com.themikudev.mainfx.luma_key | 5 | key_type, threshold, tolerance, edge_thin, edge_feather |
| plugins/reduce_interlace_flicker | Reduce Interlace Flicker | fx-native-reduce-interlace-flicker | com.themikudev.mainfx.reduce_interlace_flicker | 1 | softness |
| plugins/spill_suppressor | Spill Suppressor | fx-native-spill-suppressor | com.themikudev.mainfx.spill_suppressor | 4 | color_to_suppress, color_accuracy, suppression, color_space |

### Perspective (1)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/drop_shadow | Drop Shadow | fx-native-drop-shadow | com.themikudev.mainfx.drop_shadow | 6 | shadow_color, opacity, direction, distance, softness, shadow_only |

### Stylize (11)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/cc_threshold | CC Threshold | fx-native-cc-threshold | com.themikudev.mainfx.cc_threshold | 4 | threshold, channel, invert, blend_with_original |
| plugins/cc_threshold_rgb | CC Threshold RGB | fx-native-cc-threshold-rgb | com.themikudev.mainfx.cc_threshold_rgb | 7 | red_threshold, green_threshold, blue_threshold, invert_red, invert_green, invert_blue, blend_with_original |
| plugins/cc_vignette | CC Vignette | fx-native-cc-vignette | com.themikudev.mainfx.cc_vignette | 4 | amount, angle_of_view, center, pin_highlights |
| plugins/color_emboss | Color Emboss | fx-native-color-emboss | com.themikudev.mainfx.color_emboss | 4 | direction, relief, contrast, blend_with_original |
| plugins/emboss | Emboss | fx-native-emboss | com.themikudev.mainfx.emboss | 4 | direction, relief, contrast, blend_with_original |
| plugins/find_edges | Find Edges | fx-native-find-edges | com.themikudev.mainfx.find_edges | 2 | invert, blend_with_original |
| plugins/glow | Glow | fx-native-glow | com.themikudev.mainfx.glow | 14 | glow_based_on, glow_threshold, glow_radius, glow_intensity, composite_original, glow_operation, glow_colors, color_a,... |
| plugins/mosaic | Mosaic | fx-native-mosaic | com.themikudev.mainfx.mosaic | 3 | horizontal_blocks, vertical_blocks, sharp_colors |
| plugins/motion_tile | Motion Tile | fx-native-motion-tile | com.themikudev.mainfx.motion_tile | 8 | tile_center, tile_width, tile_height, output_width, output_height, mirror_edges, phase, horizontal_phase_shift |
| plugins/posterize | Posterize | fx-native-posterize | com.themikudev.mainfx.posterize | 1 | level |
| plugins/threshold | Threshold | fx-native-threshold | com.themikudev.mainfx.threshold | 1 | level |

### Transition (11)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/block_dissolve | Block Dissolve | fx-native-block-dissolve | com.themikudev.mainfx.block_dissolve | 3 | completion, block_width, block_height |
| plugins/cc_grid_wipe | CC Grid Wipe | fx-native-cc-grid-wipe | com.themikudev.mainfx.cc_grid_wipe | 7 | completion, center, rotation, border, tiles, shape, reverse_transition |
| plugins/cc_image_wipe | CC Image Wipe | fx-native-cc-image-wipe | com.themikudev.mainfx.cc_image_wipe | 6 | completion, border_softness, auto_softness, property, blur, inverse_gradient |
| plugins/cc_jaws | CC Jaws | fx-native-cc-jaws | com.themikudev.mainfx.cc_jaws | 7 | completion, center, direction, height, width, shape, reverse_transition |
| plugins/cc_light_wipe | CC Light Wipe | fx-native-cc-light-wipe | com.themikudev.mainfx.cc_light_wipe | 8 | completion, center, intensity, shape, direction, color_from_source, color, reverse_transition |
| plugins/cc_line_sweep | CC Line Sweep | fx-native-cc-line-sweep | com.themikudev.mainfx.cc_line_sweep | 5 | completion, direction, thickness, slant, flip_direction |
| plugins/gradient_wipe | Gradient Wipe | fx-native-gradient-wipe | com.themikudev.mainfx.gradient_wipe | 6 | completion, softness, gradient_placement, invert_gradient, gradient_width, gradient_height |
| plugins/iris_wipe | Iris Wipe | fx-native-iris-wipe | com.themikudev.mainfx.iris_wipe | 5 | points, use_inner_radius, inner_radius, outer_radius, center |
| plugins/linear_wipe | Linear Wipe | fx-native-linear-wipe | com.themikudev.mainfx.linear_wipe | 3 | completion, wipe_angle, feather |
| plugins/radial_wipe | Radial Wipe | fx-native-radial-wipe | com.themikudev.mainfx.radial_wipe | 5 | completion, start_angle, wipe, center, feather |
| plugins/venetian_blinds | Venetian Blinds | fx-native-venetian-blinds | com.themikudev.mainfx.venetian_blinds | 3 | completion, direction, width |

### Utility (1)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/cineon_converter | Cineon Converter | fx-native-cineon-converter | com.themikudev.mainfx.cineon_converter | 7 | conversion_type, ten_bit_black_point, internal_black_point, ten_bit_white_point, internal_white_point, gamma, highlig... |

## Native After Effects audit by category

| Adobe category | Total | Implemented | Skipped | Deferred |
| --- | --- | --- | --- | --- |
| 3D Channel | 8 | 0 | 8 | 0 |
| Audio | 14 | 0 | 14 | 0 |
| Blur & Sharpen | 16 | 9 | 1 | 6 |
| Boris FX Mocha | 1 | 0 | 1 | 0 |
| Channel | 13 | 9 | 1 | 3 |
| CINEMA 4D | 1 | 0 | 1 | 0 |
| Color Correction | 40 | 22 | 13 | 5 |
| Distort | 37 | 17 | 7 | 13 |
| Expression Controls | 8 | 0 | 8 | 0 |
| Generate | 26 | 9 | 10 | 7 |
| Immersive Video | 12 | 0 | 2 | 10 |
| Keying | 11 | 5 | 1 | 5 |
| Matte | 5 | 1 | 1 | 3 |
| Noise & Grain | 13 | 3 | 0 | 10 |
| Obsolete | 10 | 6 | 2 | 2 |
| Perspective | 10 | 1 | 2 | 7 |
| Simulation | 18 | 0 | 6 | 12 |
| Stylize | 26 | 11 | 0 | 15 |
| Text | 2 | 0 | 2 | 0 |
| Time | 8 | 0 | 8 | 0 |
| Transition | 17 | 11 | 0 | 6 |
| Utility | 7 | 1 | 6 | 0 |

## Gap codes (skipped effects)

| Gap code | Effects | Missing capability |
| --- | --- | --- |
| AUDIO-ABI | 16 | Audio sample/DSP processing; v3 has no audio buffers or audio ABI. |
| HOST-MASK-PATH | 12 | Needs host layer masks / animated mask paths (or mask-mode combinations) selected inside the effect; v3 path params are static, <=64 points and not host masks. |
| 3D-CHANNEL-EXR | 8 | Reads auxiliary 3D/EXR channels (Z-depth, Object/Material ID, normals, Cryptomatte and ProEXR metadata) unavailable to v3, whose inputs are RGBA8 only. |
| HOST-EXPRESSION | 8 | Non-image Expression Controls controller consumed by host expressions on other properties; v3 effects only transform pixels and cannot expose linked controls. |
| MULTI-FRAME-HISTORY | 7 | Needs arbitrary neighbouring/reference frames beyond the declared nearest +/-1 previous_frame/next_frame inputs (temporal smoothing, pivot frames, multi-frame windows). |
| SIMULATION-STATEFUL | 7 | Needs persistent per-particle/grid simulation state across frames (birth/lifetime physics, collisions, PDE wave solver, pre-roll) that stateless v3 cannot hold. |
| GLOBAL-STATS | 6 | Needs frame-wide or cross-pixel reduction/statistics (histogram, percentile, mean, clustering) that independent per-pixel passes cannot compute. |
| FONT-TEXT | 5 | Requires font glyph rasterization/text layout (AE fonts/styles); v3 has no fonts or text rasterizer. |
| OCIO-ENGINE | 5 | Needs OpenColorIO config-driven transforms/looks and/or external .ccc/.cube files. |
| TEMPORAL-FRAME-FETCH | 5 | Needs arbitrary past/future frame sampling or another layer time-offset frame beyond nearest +/-1 prev/next inputs. |
| HOST-TRACKING | 4 | Host-level motion/planar tracking, camera solve, stabilization or external roto/tracking data. |
| OPTICAL-FLOW | 4 | Needs dense optical-flow/motion-vector estimation across frames. |
| PARAM-HISTORY | 4 | Needs past animated parameter/brush keyframe history over a trailing time window (pulse waveform, painted brush path), unavailable in the per-frame ABI. |
| HDR-INPUT | 3 | Needs >1.0 float/HDR source values; v3 implicit source and image inputs are RGBA8 premultiplied (rgba32f applies only to passes/output). |
| OUTPUT-DIMENSIONS | 3 | Needs output/layer-bounds growth or changed output dimensions/layout; host ABI renders same-size layers and does not grow bounds. |
| EXTERNAL-DATA | 2 | Needs user-selected external files/formats (3D LUT .cube/.3dl, Photoshop .acv arbitrary map) not representable by v3 params/inputs. |
| HOST-MOTION-BLUR | 2 | Needs host subframe/intermediate motion-blur sampling or synthesized motion-vector subframes. |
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

## Third-party backlog (pending audit)

| Vendor / product context | Effects | Status |
| --- | --- | --- |
| Boris FX Continuum 2027 | 337 | pending audit |
| Boris FX Sapphire 2027 | 298 | pending audit |
| Universe | 103 | pending audit |
| RE:Vision Effects | 21 | pending audit |
| Plugin Everything | 16 | pending audit |
| Rowbyte | 15 | pending audit |
| VFX Suite | 13 | pending audit |
| Trapcode Suite | 12 | pending audit |
| Digital Anarchy | 8 | pending audit |
| Video Copilot | 8 | pending audit |
| Magic Bullet Suite | 8 | pending audit |
| Cycore Systems | 6 | pending audit |
| Mettle | 5 | pending audit |
| FilmConvert | 4 | pending audit |
| Boris FX | 2 | pending audit |
| Motion Boutique | 1 | pending audit |
| Superluminal | 1 | pending audit |

## Validation record

- Build.exe 1.5.1 --check --json: **105/105 ok** (all diagnostics empty).
- Build.exe 1.5.1 build --json: **105/105 ok** (plugin.wasm written in every plugin directory).
- NinoCut CLI 1.5.1 local install (isolated NINOCUT_PLUGIN_ROOT): **105/105 installed, 105 enabled**.
- Preset render test at 64x64 NinoCut project (solid #4080C0) with 64x64 solid #E03020 second image input for extra image inputs: **444/444 presets rendered ok**.
- Default/first-preset smoke test: **105/105 ok**.
- Keyframed parameter test: glow with glow_intensity keyframes (frame 0 = 1.0, frame 30 = 2.0, ease) rendered at frame 15 ok.
- Extra image input plumbing: two-input transitions and map-input effects rendered with --effect-input; Linear Wipe quarter preset shows the second image at pixel (1,1) and original source at center (32,32) and (62,32); missing required inputs fail with a typed error.
- Plugin skills: NinoCut CLI 1.5.1 --get-skills --dir skills-v151 --json succeeded and wrote SKILL.md files (bundled + plugin skills).
- Suite manifest: 105 entries, unique ids, assets <slug>.wasm, paths plugins/<slug>, nested manifests strictly equal to plugins/<slug>/marketplace.json; 105 release assets built with Build.exe --out match committed plugin.wasm SHA-256 hashes.
- Batch 2 integration: 50 additional deferred effects implemented in parallel batches and validated with Build.exe 1.5.1 check/build, CLI local install/enable, per-preset renders (295 new + 149 existing = 444/444) and smoke renders (105/105).
- NinoCut 1.5.1 enforces a 200M WASM fuel budget per process_v2 call which scales with frame size; all 444 preset/default renders pass at 64x64, but maximum-cost multi-tap/iterative effects can exhaust fuel at higher resolutions (see SDK_GAPS_V3.md section 7).

## Build and local test workflow

~~~powershell
$sdk = "D:\path\to\NinoCut-1.5.1-plugin-sdk"   # extracted from NinoCut-1.5.1-plugin-sdk.zip
$cli = "D:\path\to\NinoCut-Portable.exe"         # from the v1.5.1 release
$env:NINOCUT_PLUGIN_ROOT = "D:\path\to\isolated-plugin-root"

foreach ($d in Get-ChildItem plugins -Directory) {
  & "$sdk\Build.exe" --dir $d.FullName --check --json
  & "$sdk\Build.exe" --dir $d.FullName --json
  & $cli plugin install $d.FullName --version 1.5.1 --json
}

& $cli render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.glow --effect-preset soft_bloom `
  --session-id <ID> --json
~~~

The root suite manifest is generated from the plugin manifests and release assets are built with Build.exe --out <assets-dir>\<slug>.wasm; see README.md.
