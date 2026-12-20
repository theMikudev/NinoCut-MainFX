---
name: mainfx-sapphire-warppuddle
description: mainfx-sapphire-warppuddle usage notes for the NinoCut MainFX suite.
---

# WarpPuddle

Use `com.themikudev.mainfx.sapphire_warppuddle` for a single concentric elliptical ripple/puddle warp around an adjustable center, with animated outward/inward phase, radius envelopes and zoom. Clean-room remake of Boris FX Sapphire 2027 WarpPuddle (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Wave: amplitude (default 0.1, +/-4), frequency (default 8, 0.01..64 cycles per R = 0.5*min(W,H)), rel_height (default 0.75, 0.01..16), rotate_puddle (degrees, default 0; no effect when rel_height 1), center (vec2 frame-width offset, default [0,0]).
- Phase and envelope: phase_start (cycles, default 0), phase_speed (cycles/s, default 1; positive = outward, negative = inward), inner_radius (default 0, +/-8) + inner_softness (default 0.1), outer_radius (default 1.4, 0..8) + outer_softness (default 0.42); smoothstep ramps. No waves inside inner_radius or at/outside outer_radius.
- Transform/wrap: z_dist (default 1, 0.001..64; >1 zooms out, <1 zooms in); wrap_x / wrap_y in No / Tile / Reflect (default Reflect / Reflect); filter is a no-op (nearest single tap); opacity All Opaque / Normal / As Premult.
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (default 0; 5-tap cross when >0), invert_mask; matte scales waves + zoom amplitude.

## Presets

- default_puddle, rain_ripple, pond_swell, macro_drop, transparent_edge, inward_ring.

## Approximations and fuel

- Single shader; one hypot + one sin per pixel plus rotation trig and exactly one nearest source tap. Amplitude 0, matte 0, zero envelope and Wrap No OOB skip work/sampling.
- Clean-room radial-gradient wave model with smoothstep envelopes; phase in cycles. Filter is a no-op. Optional matte adds up to 5 nearest taps.
- Crop, Mocha, motion blur, OCIO, widgets not implemented. Fuel linear in pixel count, HD-viable.
