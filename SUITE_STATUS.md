# NinoCut-MainFX — Suite Status

Status of the After Effects porting effort tracked in inventory/effects.json. Research date: 2026-12-18. SDK: NinoCut plugin SDK 1.5.1 (Build.exe 1.5.1). Test client: NinoCut CLI 1.5.1 (portable). Suite schema: ninocut.plugin-suite/v1. Manifest schema: ninocut.plugin/v3.

See SDK_GAPS_V3.md for the full skip/gap report covering skipped native effects and the audited third-party catalog. SDK_GAPS.md is the historical v1.3 report.

## Status legend

| Status | Meaning |
| --- | --- |
| implemented | Plugin project exists under plugins/<slug>/, passes SDK 1.5.1 check/build, and was installed and rendered with NinoCut CLI 1.5.1. |
| skipped | Audited; blocked by a missing SDK/host capability, proprietary closed-source third-party algorithm, or external engine/data. Gaps recorded in gaps[] and SDK_GAPS_V3.md. |
| deferred | Expressible with SDK v3 but not yet ported (backlog). |
| pending | Not yet audited. |

## Totals

| Status | Count | Native AE | Third-party |
| --- | --- | --- | --- |
| implemented | 186 | 186 | 0 |
| skipped | 975 | 117 | 858 |
| deferred | 0 | 0 | 0 |
| pending | 0 | 0 | 0 |
| **total catalog effects** | **1161** | **303** | **858** |

Native After Effects 27.0.1 triage: **303 = 186 implemented + 117 skipped + 0 deferred**. Third-party catalog: **858 = 858 skipped + 0 pending**. Every catalog entry is classified implemented or skipped once deferred and pending are both 0.

## Implemented effects (186)

Each plugin lives in plugins/<slug>/ with marketplace.json, effect.ncut, plugin.wasm, README.md and SKILL.md. Plugin IDs use the com.themikudev.mainfx.<slug> namespace; original IDs are preserved.

### Blur & Sharpen (15)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/bilateral_blur | Bilateral Blur | fx-native-bilateral-blur | com.themikudev.mainfx.bilateral_blur | 3 | radius, threshold, colorize |
| plugins/camera_lens_blur | Camera Lens Blur | fx-native-camera-lens-blur | com.themikudev.mainfx.camera_lens_blur | 13 | blur_radius, shape, roundness, aspect_ratio, rotation, diffraction_fringe, highlight_gain, highlight_threshold, highl... |
| plugins/cc_cross_blur | CC Cross Blur | fx-native-cc-cross-blur | com.themikudev.mainfx.cc_cross_blur | 4 | radius_x, radius_y, transfer_mode, repeat_edge_pixels |
| plugins/cc_radial_blur | CC Radial Blur | fx-native-cc-radial-blur | com.themikudev.mainfx.cc_radial_blur | 4 | blur_type, amount, quality, center |
| plugins/cc_radial_fast_blur | CC Radial Fast Blur | fx-native-cc-radial-fast-blur | com.themikudev.mainfx.cc_radial_fast_blur | 3 | center, amount, zoom |
| plugins/cc_vector_blur | CC Vector Blur | fx-native-cc-vector-blur | com.themikudev.mainfx.cc_vector_blur | 6 | type, amount, angle_offset, ridge_smoothness_revolutions, property, map_softness |
| plugins/channel_blur | Channel Blur | fx-native-channel-blur | com.themikudev.mainfx.channel_blur | 6 | red_blurriness, green_blurriness, blue_blurriness, alpha_blurriness, blur_dimensions, repeat_edge_pixels |
| plugins/compound_blur | Compound Blur | fx-native-compound-blur | com.themikudev.mainfx.compound_blur | 3 | invert_blur, maximum_blur, stretch_map_to_fit |
| plugins/directional_blur | Directional Blur | fx-native-directional-blur | com.themikudev.mainfx.directional_blur | 2 | direction, blur_length |
| plugins/fast_box_blur | Fast Box Blur | fx-native-fast-box-blur | com.themikudev.mainfx.fast_box_blur | 4 | blur_radius, iterations, blur_dimensions, repeat_edge_pixels |
| plugins/gaussian_blur | Gaussian Blur | fx-native-gaussian-blur | com.themikudev.mainfx.gaussian_blur | 3 | blurriness, blur_dimensions, repeat_edge_pixels |
| plugins/radial_blur | Radial Blur | fx-native-radial-blur | com.themikudev.mainfx.radial_blur | 4 | blur_type, center, amount, quality |
| plugins/sharpen | Sharpen | fx-native-sharpen | com.themikudev.mainfx.sharpen | 1 | amount |
| plugins/smart_blur | Smart Blur | fx-native-smart-blur | com.themikudev.mainfx.smart_blur | 3 | radius, threshold, mode |
| plugins/unsharp_mask | Unsharp Mask | fx-native-unsharp-mask | com.themikudev.mainfx.unsharp_mask | 3 | amount, radius, threshold |

### Channel (12)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/arithmetic | Arithmetic | fx-native-arithmetic | com.themikudev.mainfx.arithmetic | 5 | operator, red_value, green_value, blue_value, clip_result_values |
| plugins/blend | Blend | fx-native-blend | com.themikudev.mainfx.blend | 3 | mode, blend_with_original, if_layer_sizes_differ |
| plugins/calculations | Calculations | fx-native-calculations | com.themikudev.mainfx.calculations | 8 | input_channel, invert_input, second_layer_channel, second_layer_opacity, invert_second_layer, stretch_second_layer, p... |
| plugins/channel_combiner | Channel Combiner | fx-native-channel-combiner | com.themikudev.mainfx.channel_combiner | 5 | use_second_layer, from, to, invert, solid_alpha |
| plugins/compound_arithmetic | Compound Arithmetic | fx-native-compound-arithmetic | com.themikudev.mainfx.compound_arithmetic | 5 | operator, channels, overflow_behavior, stretch_second_source, blend_with_original |
| plugins/invert | Invert | fx-native-invert | com.themikudev.mainfx.invert | 2 | channel, blend_with_original |
| plugins/minimax | Minimax | fx-native-minimax | com.themikudev.mainfx.minimax | 3 | operation, direction, radius |
| plugins/remove_color_matte | Remove Color Matting | fx-native-remove-color-matting | com.themikudev.mainfx.remove_color_matte | 2 | background_color, clip_hdr_values |
| plugins/set_channels | Set Channels | fx-native-set-channels | com.themikudev.mainfx.set_channels | 8 | take_red_from, take_red_channel, take_green_from, take_green_channel, take_blue_from, take_blue_channel, take_alpha_f... |
| plugins/set_matte | Set Matte | fx-native-set-matte | com.themikudev.mainfx.set_matte | 5 | use_for_matte, invert_matte, stretch_matte_to_fit, composite_matte_with_original, premultiply_matte_layer |
| plugins/shift_channels | Shift Channels | fx-native-shift-channels | com.themikudev.mainfx.shift_channels | 4 | take_red_from, take_green_from, take_blue_from, take_alpha_from |
| plugins/solid_composite | Solid Composite | fx-native-solid-composite | com.themikudev.mainfx.solid_composite | 4 | source_opacity, color, opacity, blending_mode |

### Color Correction (26)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/black_white | Black & White | fx-native-black-white | com.themikudev.mainfx.black_white | 8 | reds, yellows, greens, cyans, blues, magentas, tint, tint_color |
| plugins/brightness_contrast | Brightness & Contrast | fx-native-brightness-contrast | com.themikudev.mainfx.brightness_contrast | 2 | brightness, contrast |
| plugins/broadcast_colors | Broadcast Colors | fx-native-broadcast-colors | com.themikudev.mainfx.broadcast_colors | 3 | broadcast_locale, how_to_make_color_safe, maximum_signal_amplitude |
| plugins/cc_color_neutralizer | CC Color Neutralizer | fx-native-cc-color-neutralizer | com.themikudev.mainfx.cc_color_neutralizer | 17 | shadows_unbalance, midtones_unbalance, highlights_unbalance, shadows_r, shadows_g, shadows_b, midtones_r, midtones_g,... |
| plugins/cc_color_offset | CC Color Offset | fx-native-cc-color-offset | com.themikudev.mainfx.cc_color_offset | 4 | red_phase, green_phase, blue_phase, overflow |
| plugins/cc_kernel | CC Kernel | fx-native-cc-kernel | com.themikudev.mainfx.cc_kernel | 12 | l1_c1, l1_c2, l1_c3, l2_c1, l2_c2, l2_c3, l3_c1, l3_c2, l3_c3, divider, absolute_values, blend_with_original |
| plugins/cc_toner | CC Toner | fx-native-cc-toner | com.themikudev.mainfx.cc_toner | 7 | tones, shadows, darktones, midtones, brights, highlights, blend_with_original |
| plugins/change_color | Change Color | fx-native-change-color | com.themikudev.mainfx.change_color | 9 | view, hue_transform, lightness_transform, saturation_transform, color_to_change, matching_tolerance, matching_softnes... |
| plugins/change_to_color | Change to Color | fx-native-change-to-color | com.themikudev.mainfx.change_to_color | 10 | from_color, to_color, change, change_by, change_percent, view_correction_matte, hue_tolerance, lightness_tolerance, s... |
| plugins/channel_mixer | Channel Mixer | fx-native-channel-mixer | com.themikudev.mainfx.channel_mixer | 13 | red_red, red_green, red_blue, red_const, green_red, green_green, green_blue, green_const, blue_red, blue_green, blue_... |
| plugins/color_balance | Color Balance | fx-native-color-balance | com.themikudev.mainfx.color_balance | 10 | shadow_red, shadow_green, shadow_blue, midtone_red, midtone_green, midtone_blue, highlight_red, highlight_green, high... |
| plugins/color_balance_hls | Color Balance (HLS) | fx-native-color-balance-hls | com.themikudev.mainfx.color_balance_hls | 3 | hue, lightness, saturation |
| plugins/colorama | Colorama | fx-native-colorama | com.themikudev.mainfx.colorama | 17 | get_phase_from, add_phase_from, add_mode, phase_shift, output_cycle, cycle_repetitions, interpolate_palette, modify, ... |
| plugins/curves | Curves | fx-native-curves | com.themikudev.mainfx.curves | 4 | master_curve, red_curve, green_curve, blue_curve |
| plugins/exposure | Exposure | fx-native-exposure | com.themikudev.mainfx.exposure | 13 | master_exposure, master_offset, master_gamma, red_exposure, red_offset, red_gamma, green_exposure, green_offset, gree... |
| plugins/gamma_pedestal_gain | Gamma/Pedestal/Gain | fx-native-gamma-pedestal-gain | com.themikudev.mainfx.gamma_pedestal_gain | 13 | black_stretch, master_gamma, master_pedestal, master_gain, red_gamma, red_pedestal, red_gain, green_gamma, green_pede... |
| plugins/hue_saturation | Hue/Saturation | fx-native-hue-saturation | com.themikudev.mainfx.hue_saturation | 25 | master_hue, master_saturation, master_lightness, colorize, colorize_hue, colorize_saturation, colorize_lightness, red... |
| plugins/leave_color | Leave Color | fx-native-leave-color | com.themikudev.mainfx.leave_color | 5 | color_to_leave, amount_to_decolor, tolerance, edge_softness, match_colors |
| plugins/levels | Levels | fx-native-levels | com.themikudev.mainfx.levels | 8 | channel, input_black, input_white, gamma, output_black, output_white, clip_to_output_black, clip_to_output_white |
| plugins/levels_individual_controls | Levels (Individual Controls) | fx-native-levels-individual-controls | com.themikudev.mainfx.levels_individual_controls | 27 | rgb_input_black, rgb_input_white, rgb_gamma, rgb_output_black, rgb_output_white, r_input_black, r_input_white, r_gamm... |
| plugins/photo_filter | Photo Filter | fx-native-photo-filter | com.themikudev.mainfx.photo_filter | 4 | filter, color, density, preserve_luminosity |
| plugins/selective_color | Selective Color | fx-native-selective-color | com.themikudev.mainfx.selective_color | 6 | method, colors, cyan, magenta, yellow, black |
| plugins/tint | Tint | fx-native-tint | com.themikudev.mainfx.tint | 4 | map_black, map_white, amount_to_tint, swap_colors |
| plugins/tritone | Tritone | fx-native-tritone | com.themikudev.mainfx.tritone | 4 | dark_color, mid_color, bright_color, blend_with_original |
| plugins/vibrance | Vibrance | fx-native-vibrance | com.themikudev.mainfx.vibrance | 2 | vibrance, saturation |
| plugins/video_limiter | Video Limiter | fx-native-video-limiter | com.themikudev.mainfx.video_limiter | 6 | luminance_min, luminance_max, limit_luminance, chroma_min, chroma_max, limit_chrominance |

### Distort (28)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/bezier_warp | Bezier Warp | fx-native-bezier-warp | com.themikudev.mainfx.bezier_warp | 12 | top_left, top_left_out, top_right_in, top_right, top_right_out, bottom_right_in, bottom_right, bottom_right_out, bott... |
| plugins/bulge | Bulge | fx-native-bulge | com.themikudev.mainfx.bulge | 6 | horizontal_radius, vertical_radius, bulge_height, taper_radius, antialiasing, pin_all_edges |
| plugins/cc_bend_it | CC Bend It | fx-native-cc-bend-it | com.themikudev.mainfx.cc_bend_it | 5 | bend, start, end, render_prestart, distort |
| plugins/cc_bender | CC Bender | fx-native-cc-bender | com.themikudev.mainfx.cc_bender | 5 | amount, style, adjust_to_distance, base, top |
| plugins/cc_blobbylize | CC Blobbylize | fx-native-cc-blobbylize | com.themikudev.mainfx.cc_blobbylize | 15 | property, softness, cut_away, using, light_intensity, light_color, light_type, light_height, light_position, light_di... |
| plugins/cc_flo_motion | CC Flo Motion | fx-native-cc-flo-motion | com.themikudev.mainfx.cc_flo_motion | 8 | finer_controls, knot1, knot2, amount1, amount2, falloff, tile_edges, antialiasing |
| plugins/cc_griddler | CC Griddler | fx-native-cc-griddler | com.themikudev.mainfx.cc_griddler | 5 | horizontal_scale, vertical_scale, tile_size, rotation, cut_tiles |
| plugins/cc_lens | CC Lens | fx-native-cc-lens | com.themikudev.mainfx.cc_lens | 3 | center, size, convergence |
| plugins/cc_page_turn | CC Page Turn | fx-native-cc-page-turn | com.themikudev.mainfx.cc_page_turn | 9 | controls, fold_position, fold_direction, fold_radius, light_direction, render, back_opacity, paper_color, shadow_opacity |
| plugins/cc_power_pin | CC Power Pin | fx-native-cc-power-pin | com.themikudev.mainfx.cc_power_pin | 10 | top_left, top_right, bottom_left, bottom_right, perspective, unstretch, expansion_top, expansion_left, expansion_righ... |
| plugins/cc_slant | CC Slant | fx-native-cc-slant | com.themikudev.mainfx.cc_slant | 6 | slant, stretching, height, floor, set_color, color |
| plugins/cc_smear | CC Smear | fx-native-cc-smear | com.themikudev.mainfx.cc_smear | 4 | from, to, reach, radius |
| plugins/cc_split | CC Split | fx-native-cc-split | com.themikudev.mainfx.cc_split | 3 | point_a, point_b, split |
| plugins/cc_split_2 | CC Split 2 | fx-native-cc-split-2 | com.themikudev.mainfx.cc_split_2 | 6 | point_a, point_b, split1, split2, split_percent, profile |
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
| plugins/warp | Warp | fx-native-warp | com.themikudev.mainfx.warp | 9 | warp_style, bend, horizontal_distortion, vertical_distortion, wave_height, wave_width, wave_direction, wave_phase, co... |
| plugins/wave_warp | Wave Warp | fx-native-wave-warp | com.themikudev.mainfx.wave_warp | 8 | wave_type, wave_height, wave_width, direction, wave_speed, pinning, phase, antialiasing |

### Generate (16)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/4_color_gradient | 4-Color Gradient | fx-native-4-color-gradient | com.themikudev.mainfx.4_color_gradient | 12 | point1_position, point1_color, point2_position, point2_color, point3_position, point3_color, point4_position, point4_... |
| plugins/advanced_lightning | Advanced Lightning | fx-native-advanced-lightning | com.themikudev.mainfx.advanced_lightning | 26 | start, end, lightning_type, outer_radius, conductivity_state, segments, turbulence, complexity, fractal_type, forking... |
| plugins/beam | Beam | fx-native-beam | com.themikudev.mainfx.beam | 10 | start, end, length, time, start_thickness, end_thickness, softness, inside_color, outside_color, blending_mode |
| plugins/cc_light_burst_2_5 | CC Light Burst 2.5 | fx-native-cc-light-burst-2-5 | com.themikudev.mainfx.cc_light_burst_2_5 | 7 | center, intensity, ray_length, burst, halo_alpha, replace_colors, color |
| plugins/cc_light_rays | CC Light Rays | fx-native-cc-light-rays | com.themikudev.mainfx.cc_light_rays | 10 | intensity, center, radius, warp_softness, shape, direction, color_from_source, allow_brightening, color, transfer_mode |
| plugins/cc_light_sweep | CC Light Sweep | fx-native-cc-light-sweep | com.themikudev.mainfx.cc_light_sweep | 9 | center, direction, shape, width, sweep_intensity, edge_intensity, edge_thickness, light_color, light_reception |
| plugins/cc_threads | CC Threads | fx-native-cc-threads | com.themikudev.mainfx.cc_threads | 8 | width, height, overlaps, direction, center, coverage, shadowing, texture |
| plugins/cell_pattern | Cell Pattern | fx-native-cell-pattern | com.themikudev.mainfx.cell_pattern | 16 | cell_pattern, invert, contrast_sharpness, overflow, disperse, size, offset, enable_tiling, cells_horizontal, cells_ve... |
| plugins/checkerboard | Checkerboard | fx-native-checkerboard | com.themikudev.mainfx.checkerboard | 9 | anchor, size_from, corner, width, height, feather, color, opacity, blending_mode |
| plugins/circle | Circle | fx-native-circle | com.themikudev.mainfx.circle | 8 | center, edge, edge_radius, radius, thickness, feather, invert_circle, blending_mode |
| plugins/ellipse | Ellipse | fx-native-ellipse | com.themikudev.mainfx.ellipse | 9 | center, size, softness, inside_outside, thickness, inside_color, outside_color, stroke_color, blending_mode |
| plugins/eyedropper_fill | Eyedropper Fill | fx-native-eyedropper-fill | com.themikudev.mainfx.eyedropper_fill | 5 | sample_point, sample_radius, average_pixel_color, maintain_original_alpha, blend_with_original |
| plugins/fractal | Fractal | fx-native-fractal | com.themikudev.mainfx.fractal | 18 | set_choice, center_x, center_y, magnification, rotation, exponent, escape_limit, palette, palette_gradient, hue, cycl... |
| plugins/gradient_ramp | Gradient Ramp | fx-native-gradient-ramp | com.themikudev.mainfx.gradient_ramp | 7 | start_of_ramp, start_color, end_of_ramp, end_color, ramp_shape, ramp_scatter, blend_with_original |
| plugins/grid | Grid | fx-native-grid | com.themikudev.mainfx.grid | 11 | anchor, size_from, corner, width, height, border, feather, invert_grid, color, opacity, blending_mode |
| plugins/lens_flare | Lens Flare | fx-native-lens-flare | com.themikudev.mainfx.lens_flare | 19 | center, brightness, lens_type, flare_scale, glow_radius, glow_intensity, tint, chroma, halo_radius, halo_width, halo_... |

### Immersive Video (10)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/vr_blur | VR Blur | fx-native-vr-blur | com.themikudev.mainfx.vr_blur | 4 | blurriness, frame_layout, horizontal_fov, vertical_fov |
| plugins/vr_chromatic_aberrations | VR Chromatic Aberrations | fx-native-vr-chromatic-aberrations | com.themikudev.mainfx.vr_chromatic_aberrations | 9 | frame_layout, point_of_interest, aberration_red, aberration_green, aberration_blue, falloff_distance, falloff_invert,... |
| plugins/vr_color_gradients | VR Color Gradients | fx-native-vr-color-gradients | com.themikudev.mainfx.vr_color_gradients | 16 | frame_layout, points_number, gradient_power, gradient_blend, point_1_color, point_1_position, point_2_color, point_2_... |
| plugins/vr_de_noise | VR De-Noise | fx-native-vr-de-noise | com.themikudev.mainfx.vr_de_noise | 5 | noise_type, noise_level, frame_layout, horizontal_fov, vertical_fov |
| plugins/vr_digital_glitch | VR Digital Glitch | fx-native-vr-digital-glitch | com.themikudev.mainfx.vr_digital_glitch | 30 | frame_layout, point_of_interest, poi_scale, poi_aspect_ratio, master_amplitude, color_distortion, geometry_distortion... |
| plugins/vr_fractal_noise | VR Fractal Noise | fx-native-vr-fractal-noise | com.themikudev.mainfx.vr_fractal_noise | 21 | fractal_type, contrast, brightness, invert, complexity, evolution, scale, tilt, pan, roll, sub_influence, sub_scaling... |
| plugins/vr_glow | VR Glow | fx-native-vr-glow | com.themikudev.mainfx.vr_glow | 9 | luma_threshold, glow_radius, glow_brightness, glow_saturation, use_tint_color, tint_color, frame_layout, horizontal_f... |
| plugins/vr_plane_to_sphere | VR Plane to Sphere | fx-native-vr-plane-to-sphere | com.themikudev.mainfx.vr_plane_to_sphere | 12 | frame_layout, scale_degrees, stereo_disparity_degrees, feather, rotate_source_x, rotate_source_y, rotate_source_z, ro... |
| plugins/vr_rotate_sphere | VR Rotate Sphere | fx-native-vr-rotate-sphere | com.themikudev.mainfx.vr_rotate_sphere | 7 | frame_layout, invert_rotation, tilt_x, pan_y, roll_z, horizontal_fov, vertical_fov |
| plugins/vr_sharpen | VR Sharpen | fx-native-vr-sharpen | com.themikudev.mainfx.vr_sharpen | 4 | sharpen_amount, frame_layout, horizontal_fov, vertical_fov |

### Keying (8)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/advanced_spill_suppressor | Advanced Spill Suppressor | fx-native-advanced-spill-suppressor | com.themikudev.mainfx.advanced_spill_suppressor | 3 | method, key_color, color_space |
| plugins/cc_simple_wire_removal | CC Simple Wire Removal | fx-native-cc-simple-wire-removal | com.themikudev.mainfx.cc_simple_wire_removal | 7 | point_a, point_b, removal_style, thickness, slope, mirror_blend, frame_offset |
| plugins/color_difference_key | Color Difference Key | fx-native-color-difference-key | com.themikudev.mainfx.color_difference_key | 11 | key_color, color_a, color_b, color_matching_accuracy, view, matte_in_black, matte_in_white, matte_out_black, matte_ou... |
| plugins/color_range | Color Range | fx-native-color-range | com.themikudev.mainfx.color_range | 11 | color_space, key_color, min_c1, max_c1, min_c2, max_c2, min_c3, max_c3, fuzziness, invert_matte, view |
| plugins/difference_matte | Difference Matte | fx-native-difference-matte | com.themikudev.mainfx.difference_matte | 5 | view, if_layer_sizes_differ, matching_tolerance, matching_softness, blur_before_difference |
| plugins/extract | Extract | fx-native-extract | com.themikudev.mainfx.extract | 5 | channel, black_point, white_point, black_softness, white_softness |
| plugins/linear_color_key | Linear Color Key | fx-native-linear-color-key | com.themikudev.mainfx.linear_color_key | 6 | view, key_operation, match_colors, key_color, matching_tolerance, matching_softness |
| plugins/unmult | Unmult | fx-native-unmult | com.themikudev.mainfx.unmult | 6 | background_color, black_level, white_level, softness, remove_color_matting, clip_hdr_results |

### Matte (2)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/matte_choker | Matte Choker | fx-native-matte-choker | com.themikudev.mainfx.matte_choker | 8 | geometric_softness, choke, gray_level_softness, geometric_softness_2, choke_2, gray_level_softness_2, iterations, view |
| plugins/simple_choker | Simple Choker | fx-native-simple-choker | com.themikudev.mainfx.simple_choker | 2 | choke_matte, view |

### Noise & Grain (12)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/add_grain | Add Grain | fx-native-add-grain | com.themikudev.mainfx.add_grain | 34 | preset, intensity, size, softness, aspect_ratio, channel_intensity_red, channel_intensity_green, channel_intensity_bl... |
| plugins/curl_noise | Curl Noise | fx-native-curl-noise | com.themikudev.mainfx.curl_noise | 29 | input_noise, input_speed, direction, source_mapping, mirror_at_edge, input_softness, rotation, uniform_scaling, scale... |
| plugins/dust_and_scratches | Dust & Scratches | fx-native-dust-scratches | com.themikudev.mainfx.dust_and_scratches | 2 | radius, threshold |
| plugins/fractal_noise | Fractal Noise | fx-native-fractal-noise | com.themikudev.mainfx.fractal_noise | 25 | fractal_type, noise_type, invert, contrast, brightness, overflow, rotation, uniform_scaling, scale, scale_width, scal... |
| plugins/match_grain | Match Grain | fx-native-match-grain | com.themikudev.mainfx.match_grain | 36 | sample_position, sample_size, compensate_for_existing_noise, intensity, size, softness, aspect_ratio, channel_intensi... |
| plugins/median | Median | fx-native-median | com.themikudev.mainfx.median | 1 | radius |
| plugins/median_legacy | Median (Legacy) | fx-native-median-legacy | com.themikudev.mainfx.median_legacy | 2 | radius, operate_on_alpha_channel |
| plugins/noise | Noise | fx-native-noise | com.themikudev.mainfx.noise | 3 | amount_of_noise, use_color_noise, clipping |
| plugins/noise_alpha | Noise Alpha | fx-native-noise-alpha | com.themikudev.mainfx.noise_alpha | 8 | noise, amount, original_alpha, overflow, random_seed, noise_phase, cycle_noise, cycle_revolutions |
| plugins/noise_hls | Noise HLS | fx-native-noise-hls | com.themikudev.mainfx.noise_hls | 6 | noise, hue, lightness, saturation, grain_size, noise_phase |
| plugins/noise_hls_auto | Noise HLS Auto | fx-native-noise-hls-auto | com.themikudev.mainfx.noise_hls_auto | 6 | noise, hue, lightness, saturation, grain_size, noise_animation_speed |
| plugins/turbulent_noise | Turbulent Noise | fx-native-turbulent-noise | com.themikudev.mainfx.turbulent_noise | 21 | fractal_type, noise_type, invert, contrast, brightness, overflow, rotation, uniform_scaling, scale, scale_width, scal... |

### Obsolete (8)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/basic_3d | Basic 3D | fx-native-basic-3d | com.themikudev.mainfx.basic_3d | 5 | swivel, tilt, distance_to_image, specular_highlight, preview_wireframe |
| plugins/color_key | Color Key | fx-native-color-key | com.themikudev.mainfx.color_key | 4 | key_color, color_tolerance, edge_thin, edge_feather |
| plugins/fast_blur | Fast Blur | fx-native-fast-blur | com.themikudev.mainfx.fast_blur | 3 | blurriness, blur_dimensions, repeat_edge_pixels |
| plugins/gaussian_blur_legacy | Gaussian Blur (Legacy) | fx-native-gaussian-blur-legacy | com.themikudev.mainfx.gaussian_blur_legacy | 3 | blurriness, blur_dimensions, repeat_edge_pixels |
| plugins/lightning | Lightning | fx-native-lightning | com.themikudev.mainfx.lightning | 26 | start, end, segments, amplitude, detail_level, detail_amplitude, branching, rebranching, branch_angle, branch_seg_len... |
| plugins/luma_key | Luma Key | fx-native-luma-key | com.themikudev.mainfx.luma_key | 5 | key_type, threshold, tolerance, edge_thin, edge_feather |
| plugins/reduce_interlace_flicker | Reduce Interlace Flicker | fx-native-reduce-interlace-flicker | com.themikudev.mainfx.reduce_interlace_flicker | 1 | softness |
| plugins/spill_suppressor | Spill Suppressor | fx-native-spill-suppressor | com.themikudev.mainfx.spill_suppressor | 4 | color_to_suppress, color_accuracy, suppression, color_space |

### Perspective (8)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/3d_glasses | 3D Glasses | fx-native-3d-glasses | com.themikudev.mainfx.3d_glasses | 6 | scene_convergence, vertical_alignment, units, swap_views, view_mode, balance |
| plugins/bevel_alpha | Bevel Alpha | fx-native-bevel-alpha | com.themikudev.mainfx.bevel_alpha | 7 | bevel_direction, light_angle, light_color, light_intensity, ambient, edge_thickness, blend_with_original |
| plugins/bevel_edges | Bevel Edges | fx-native-bevel-edges | com.themikudev.mainfx.bevel_edges | 7 | light_angle, light_color, light_intensity, ambient, edge_thickness, bevel_height, blend_with_original |
| plugins/cc_cylinder | CC Cylinder | fx-native-cc-cylinder | com.themikudev.mainfx.cc_cylinder | 17 | position_x, position_y, position_z, rotation_x, rotation_y, rotation_z, radius, render, light_intensity, light_color,... |
| plugins/cc_sphere | CC Sphere | fx-native-cc-sphere | com.themikudev.mainfx.cc_sphere | 18 | rotation_x, rotation_y, rotation_z, radius, offset, render, light_intensity, light_color, light_height, light_directi... |
| plugins/cc_spotlight | CC Spotlight | fx-native-cc-spotlight | com.themikudev.mainfx.cc_spotlight | 9 | from, to, height, cone_angle, edge_softness, light_color, intensity, ambient, render |
| plugins/drop_shadow | Drop Shadow | fx-native-drop-shadow | com.themikudev.mainfx.drop_shadow | 6 | shadow_color, opacity, direction, distance, softness, shadow_only |
| plugins/radial_shadow | Radial Shadow | fx-native-radial-shadow | com.themikudev.mainfx.radial_shadow | 9 | shadow_color, opacity, light_source, projection_distance, softness, render, color_influence, shadow_only, resize_layer |

### Stylize (23)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/cc_block_load | CC Block Load | fx-native-cc-block-load | com.themikudev.mainfx.cc_block_load | 4 | completion, scans, start_cleared, bilinear |
| plugins/cc_burn_film | CC Burn Film | fx-native-cc-burn-film | com.themikudev.mainfx.cc_burn_film | 9 | burn, center, random_seed, radius, burn_color, ember_color, glow_width, glow_intensity, blend |
| plugins/cc_glass | CC Glass | fx-native-cc-glass | com.themikudev.mainfx.cc_glass | 16 | property, softness, height, displacement, using, light_intensity, light_color, light_type, light_height, light_positi... |
| plugins/cc_hextile | CC HexTile | fx-native-cc-hextile | com.themikudev.mainfx.cc_hextile | 6 | render, radius, center, lock_center_tile, rotate, smearing |
| plugins/cc_kaleida | CC Kaleida | fx-native-cc-kaleida | com.themikudev.mainfx.cc_kaleida | 5 | center, size, mirroring, rotation, floating_center |
| plugins/cc_mr_smoothie | CC Mr. Smoothie | fx-native-cc-mr-smoothie | com.themikudev.mainfx.cc_mr_smoothie | 6 | property, softness, sample_a, sample_b, phase, color_loop |
| plugins/cc_plastic | CC Plastic | fx-native-cc-plastic | com.themikudev.mainfx.cc_plastic | 19 | property, softness, height, cut_min, cut_max, using, light_intensity, light_color, light_type, light_height, light_po... |
| plugins/cc_repetile | CC RepeTile | fx-native-cc-repetile | com.themikudev.mainfx.cc_repetile | 6 | expand_right, expand_left, expand_down, expand_up, tiling, blend_borders |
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
| plugins/roughen_edges | Roughen Edges | fx-native-roughen-edges | com.themikudev.mainfx.roughen_edges | 15 | edge_type, edge_color, border, edge_sharpness, fractal_influence, scale, stretch_width, stretch_height, offset, rotat... |
| plugins/scatter | Scatter | fx-native-scatter | com.themikudev.mainfx.scatter | 4 | scatter_amount, grain, scatter_randomness, randomize_every_frame |
| plugins/strobe_light | Strobe Light | fx-native-strobe-light | com.themikudev.mainfx.strobe_light | 8 | strobe_color, blend_with_original, strobe_duration, strobe_period, random_strobe_probability, strobe, strobe_operator... |
| plugins/texturize | Texturize | fx-native-texturize | com.themikudev.mainfx.texturize | 4 | light_direction, texture_contrast, texture_placement, texture_amount |
| plugins/threshold | Threshold | fx-native-threshold | com.themikudev.mainfx.threshold | 1 | level |

### Transition (17)

| Directory | After Effects effect | Catalog ID | Plugin ID | Params | Parameter names |
| --- | --- | --- | --- | --- | --- |
| plugins/block_dissolve | Block Dissolve | fx-native-block-dissolve | com.themikudev.mainfx.block_dissolve | 3 | completion, block_width, block_height |
| plugins/card_wipe | Card Wipe | fx-native-card-wipe | com.themikudev.mainfx.card_wipe | 15 | transition_completion, transition_width, rows_columns, rows, columns, card_scale, flip_axis, flip_direction, flip_ord... |
| plugins/cc_glass_wipe | CC Glass Wipe | fx-native-cc-glass-wipe | com.themikudev.mainfx.cc_glass_wipe | 3 | completion, softness, displacement_amount |
| plugins/cc_grid_wipe | CC Grid Wipe | fx-native-cc-grid-wipe | com.themikudev.mainfx.cc_grid_wipe | 7 | completion, center, rotation, border, tiles, shape, reverse_transition |
| plugins/cc_image_wipe | CC Image Wipe | fx-native-cc-image-wipe | com.themikudev.mainfx.cc_image_wipe | 6 | completion, border_softness, auto_softness, property, blur, inverse_gradient |
| plugins/cc_jaws | CC Jaws | fx-native-cc-jaws | com.themikudev.mainfx.cc_jaws | 7 | completion, center, direction, height, width, shape, reverse_transition |
| plugins/cc_light_wipe | CC Light Wipe | fx-native-cc-light-wipe | com.themikudev.mainfx.cc_light_wipe | 8 | completion, center, intensity, shape, direction, color_from_source, color, reverse_transition |
| plugins/cc_line_sweep | CC Line Sweep | fx-native-cc-line-sweep | com.themikudev.mainfx.cc_line_sweep | 5 | completion, direction, thickness, slant, flip_direction |
| plugins/cc_radial_scalewipe | CC Radial ScaleWipe | fx-native-cc-radial-scalewipe | com.themikudev.mainfx.cc_radial_scalewipe | 3 | completion, center, reverse_transition |
| plugins/cc_scale_wipe | CC Scale Wipe | fx-native-cc-scale-wipe | com.themikudev.mainfx.cc_scale_wipe | 3 | scale, center, direction |
| plugins/cc_twister | CC Twister | fx-native-cc-twister | com.themikudev.mainfx.cc_twister | 8 | completion, center, axis, shading, twist_angle, twist_radius, shading_strength, wipe_softness |
| plugins/cc_warpomatic | CC WarpoMatic | fx-native-cc-warpomatic | com.themikudev.mainfx.cc_warpomatic | 6 | completion, reactor, smoothness, warp_amount, warp_direction, blend_span |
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
| Blur & Sharpen | 16 | 15 | 1 | 0 |
| Boris FX Mocha | 1 | 0 | 1 | 0 |
| Channel | 13 | 12 | 1 | 0 |
| CINEMA 4D | 1 | 0 | 1 | 0 |
| Color Correction | 40 | 26 | 14 | 0 |
| Distort | 37 | 28 | 9 | 0 |
| Expression Controls | 8 | 0 | 8 | 0 |
| Generate | 26 | 16 | 10 | 0 |
| Immersive Video | 12 | 10 | 2 | 0 |
| Keying | 11 | 8 | 3 | 0 |
| Matte | 5 | 2 | 3 | 0 |
| Noise & Grain | 13 | 12 | 1 | 0 |
| Obsolete | 10 | 8 | 2 | 0 |
| Perspective | 10 | 8 | 2 | 0 |
| Simulation | 18 | 0 | 18 | 0 |
| Stylize | 26 | 23 | 3 | 0 |
| Text | 2 | 0 | 2 | 0 |
| Time | 8 | 0 | 8 | 0 |
| Transition | 17 | 17 | 0 | 0 |
| Utility | 7 | 1 | 6 | 0 |

## Native gap codes (skipped native effects)

| Gap code | Effects | Missing capability |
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
| PARAM-COMPLEX | 1 |  |
| PROPRIETARY-GRAIN-MODEL | 1 | Proprietary statistical grain sampling/removal model not publicly specified. |
| PROPRIETARY-STYLIZATION | 1 | Proprietary multi-pass stylization pipeline not exactly specified and fuel-heavy. |

## Third-party catalog audit

| Vendor / product context | Total | Skipped | Pending |
| --- | --- | --- | --- |
| Boris FX Continuum 2027 | 337 | 337 | 0 |
| Boris FX Sapphire 2027 | 298 | 298 | 0 |
| Universe | 103 | 103 | 0 |
| RE:Vision Effects | 21 | 21 | 0 |
| Plugin Everything | 16 | 16 | 0 |
| Rowbyte | 15 | 15 | 0 |
| VFX Suite | 13 | 13 | 0 |
| Trapcode Suite | 12 | 12 | 0 |
| Digital Anarchy | 8 | 8 | 0 |
| Magic Bullet Suite | 8 | 8 | 0 |
| Video Copilot | 8 | 8 | 0 |
| Cycore Systems | 6 | 6 | 0 |
| Mettle | 5 | 5 | 0 |
| FilmConvert | 4 | 4 | 0 |
| Boris FX | 2 | 2 | 0 |
| Motion Boutique | 1 | 1 | 0 |
| Superluminal | 1 | 1 | 0 |

### Third-party gap codes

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

## Validation record

- Build.exe 1.5.1 --check --json: **186/186 ok** (all diagnostics empty).
- Build.exe 1.5.1 build --json: **186/186 ok** (plugin.wasm written in every plugin directory).
- NinoCut CLI 1.5.1 local install (isolated NINOCUT_PLUGIN_ROOT): **186/186 installed, 186 enabled**.
- Preset/default render test at 64x64 NinoCut project (solid #4080C0) with 64x64 solid #E03020 second image input for extra image inputs: **1130/1130 rendered ok**.
- Default/first-preset smoke test: **186/186 ok**.
- Parallel CLI validation: 1,316 renders (1,130 named presets + 186 default-parameter runs) across 12 isolated sessions at 64x64, frame 0: 1,316/1,316 ok, 0 failures; all 1,316 output PNGs decode successfully as 64x64.
- Keyframed parameter test: glow with glow_intensity keyframes (frame 0 = 1.0, frame 30 = 2.0, ease) rendered at frame 15 ok.
- Extra image input plumbing: 35 required inputs and all image/matte/map inputs supplied via --effect-input; two-input transitions, map-driven effects, and required-input error paths tested.
- Plugin skills: NinoCut CLI 1.5.1 --get-skills --dir skills-v151-final --json wrote 195 SKILL.md files (bundled + plugin skills).
- Catalog completion: 1,161 = 186 implemented native + 117 skipped native + 858 skipped third-party; 0 deferred, 0 pending. Third-party audit: Sapphire 298/298, Continuum/BorisFX/Cycore 345/345, remaining vendors 215/215, all with per-entry gap codes and notes.
- Suite manifest: 186 entries, unique ids, assets <slug>.wasm, paths plugins/<slug>, nested manifests strictly equal to plugins/<slug>/marketplace.json; 186 release assets built with Build.exe --out match committed plugin.wasm SHA-256 hashes.
- NinoCut 1.5.1 enforces a 200M WASM fuel budget per process_v2 call which scales with frame size; all 1,316 preset/default renders pass at 64x64, but maximum-cost multi-tap/iterative effects can exhaust fuel at higher resolutions (see SDK_GAPS_V3.md section 7).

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
