---
name: mainfx-bcc-linear-luma-key
description: mainfx-bcc-linear-luma-key usage notes for the NinoCut MainFX suite.
---

# BCC+ Linear Luma Key

Use `com.themikudev.mainfx.bcc_linear_luma_key` (clean-room BCC+ Linear Luma Key) to key the source from one channel (Luma/Red/Green/Blue) with four key types, matte finishing, ROI shapes, gel outputs and matte views.

- **Inputs:** none (source only). Output rgba8, same dimensions.
- **Effect controls:** `view` (Output, Matte, Matte Invert, Mask Transparent Pixels), `channel` (Luma default, Red, Green, Blue), `output_mode` (Composite, Composite-Inv Alpha, Show Matte, Show Invert Matte, Gel, Gel-invert-alpha), `gel_color` (#00ff00), `key_type` (Key Out Darker default, Key Out Brighter, Key Out Similar, Key Out Dissimilar), `threshold` 0..100% (25), `similarity` 0..100% (20; range half-width around Threshold for Similar/Dissimilar), `softness` 0..100% (10; 0 = hard step).
- **Matte finish:** `post_blur` 0..50 px (5-tap cross on matte), `choke` -100..100% (positive = 4-neighbor min tighten, negative = 4-neighbor max expand, from base pass matte), `gamma` -100..100% (positive spreads/opacifies alpha), `alpha_offset` -100..100% (adds to alpha).
- **Region Group:** `region` (All, Inside Rectangle, Outside Rectangle, Inside Oval, Outside Oval), `region_top_left` [0,0], `region_bottom_right` [1,1] normalized, `outside_region` (Crop sets matte 0 outside; Use Existing Alpha keeps source alpha).
- **Key formulas:** Brighter keys v > T, ramp over softness below T; Darker keys v < T, ramp above T; Similar keys |v-T| <= S; Dissimilar keys |v-T| > S.
- **Gel outputs:** Gel composites gel color with alpha (1-m) over source; Gel-invert-alpha uses alpha m.
- **Presets:** key_dark, key_bright, key_similar, key_dissimilar, red_channel_key, blue_channel_key, gel_green, gel_invert_red, matte_view, invert_alpha, soft_blur_choke, oval_region, outside_existing_alpha, mask_transparent_view.
- **Clean-room limits:** vendor page has no formulas/defaults; defaults above are NinoCut choices. Choke neighbors use the pre-blur base matte. GPU Rendering, PixelChooser and host masks omitted.
- **Fuel:** 1 matte pass + shader; 1 base pass tap/pixel, +4 only when Post Blur > 0, +4 only when Choke != 0. Output rgba8, same dimensions.
