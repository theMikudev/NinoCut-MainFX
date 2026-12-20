---
name: mainfx-sapphire-warpdrops
description: mainfx-sapphire-warpdrops usage notes for the NinoCut MainFX suite.
---

# WarpDrops

Use `com.themikudev.mainfx.sapphire_warpdrops` for multiple concentric ripple wave patterns driven by an optional painted Centers clip (white dots/blobs on black > Threshold Cntrs). Clean-room remake of Boris FX Sapphire 2027 WarpDrops (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Wave: amplitude (default 1, +/-4), frequency (default 8, 0.01..64 cycles per radius unit R = 0.5*min(W,H)), rel_height (default 1, 0.01..16), rotate_rel_h (degrees, default 0; no effect when rel_height 1).
- Centers: pass --effect-input centers=centers.png. The red channel is probed on a fixed 4x4 anchor lattice; anchors with brightness > threshold_cntrs (default 0.6) launch waves, brightness scales amplitude. max_centers (default 20, 1..64; behaves as 16) limits scanned anchors. No centers input = no waves (Z Dist only).
- Phase and envelope: phase_start (cycles), phase_speed (cycles/s, default 0; positive = outward, negative = inward), inner_radius (default 0) + inner_softness (0.1), outer_radius (0.5) + outer_softness (0.5); smoothstep ramps.
- Transform/wrap: z_dist (default 1, 0.001..64; >1 zooms out); wrap_x/wrap_y No/Tile/Reflect (default Reflect/Reflect); filter is a no-op (nearest single tap); opacity All Opaque / Normal / As Premult.
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (default 0; 5-tap cross when >0), invert_mask; matte scales wave + zoom amplitude.

## Presets

- default_drops, rain_ripples, big_slow_swells, elliptical_pulses, transparent_dots, inward_tide, dense_centers.

## Approximations and fuel

- Single shader. Centers are approximated by probing up to 16 fixed 4x4 lattice anchors (red channel brightness > threshold) instead of connected-component centroid extraction; paint dots around (0.125, 0.375, 0.625, 0.875) normalized positions for reliable hits. Max Centers caps at 16.
- Source uses exactly one nearest tap; Filter is a no-op. Early-outs for missing centers, amplitude 0, matte 0, empty envelopes.
- Optional matte adds up to 5 nearest taps; center probe adds up to 16 red-channel taps. Crop, Mocha, motion blur, OCIO, widgets not implemented. Fuel linear in pixel count, HD-viable.
