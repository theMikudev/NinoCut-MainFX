---
name: mainfx-sapphire-edgeflash
description: mainfx-sapphire-edgeflash usage notes for the NinoCut MainFX suite.
---

# EdgeFlash

Use `com.themikudev.mainfx.sapphire_edgeflash` to flash light between a Foreground clip (the implicit source input) and an optional Background clip, then composite Front over Back (clean-room Sapphire EdgeFlash remake).

- **Inputs:** source = Foreground (current layer). Optional `background` (Back clip; when omitted it reads as transparent black, so Comp/Foreground outputs equal the flashed Front and Background output is transparent black). Optional `matte`: monochrome Foreground opacity, `matte_use` Alpha (default) or Luma, flipped by `invert_matte`; when no matte is supplied the Foreground alpha is used. Pass `--effect-input background=bg.png` and/or `--effect-input matte=matte.png`.
- **Mode** (`mode`): `Original` (default) adds raw 5-tap Gaussian blurs of Front and Back; `LightWrap` normalizes each blur by its blurred coverage, confines the Front wrap to `(1 - Front opacity)` outside the Front matte, and blends with Screen.
- **Flash:** `flash_width` (default 0.088) = Gaussian sigma in pixels as a fraction of min(width,height); `subpixel_widths` on = fractional sigma, off (default) = whole-pixel sigma. `fg_flash_amp` (0.8) flashes Front onto Back; `bg_flash_amp` (0.8) flashes Back onto Front. 0 disables a direction.
- **Tone:** `fg_lights/bg_lights` (1), `fg_darks/bg_darks` (0), `fg_saturation/bg_saturation` (1) adjust each layer before blurring: saturation around Rec.709 luma -> lights scale -> `c + darks*(1-c)`; clamped 0..1 before flash.
- **Output:** `output` = `Comp` (default: flashed Front over flashed Back), `Foreground` (flashed Front only), `Background` (flashed Back only). `opacity` = Normal (default), All Opaque (alpha 1), As Premult (stored RGB already premultiplied). `comp_premult` on (default) unpremultiplies Foreground by the matte; off treats RGB as straight when a separate matte is passed.
- **Presets:** `classic_flash` (defaults), `lightwrap_subtle`, `soft_halo`, `foreground_only_glow` (needs background), `background_bleed`, `wide_warm_wrap`, `opaque_subpixel_flash`. Example: `--effect-plugin com.themikudev.mainfx.sapphire_edgeflash --effect-preset classic_flash --effect-input background=bg.png`.
- **Limits / clean-room notes:** RGBA8 premultiplied output, same dimensions. 4 blur passes (5 taps each) + shader = 5 passes; 5 horizontal + 5 vertical Gaussian taps per layer (Front reads source + optional matte per tap, Back reads background per tap). Caps: flash_width 0..4, amps 0..4, lights/darks -8..8, saturation 0..8. Sapphire internals are undocumented: blur kernel (5-tap Gaussian, sigma = width * short side), LightWrap and Matte-use/opacity details are documented NinoCut approximations, not bit-exact with Sapphire. "Show Flash Width" (a host on-screen widget only) is omitted; Mocha/tracking and host preset UI are not included.
