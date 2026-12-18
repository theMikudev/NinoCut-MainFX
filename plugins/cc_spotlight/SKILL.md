---
name: mainfx-cc-spotlight
description: mainfx-cc-spotlight usage notes for the NinoCut MainFX suite.
---

# CC Spotlight

Use `com.themikudev.mainfx.cc_spotlight` to project a virtual spotlight cone over the source layer. `from` and `to` are normalized vec2 layer positions; `height` 1..1000 sets the light's Z height above the layer in percent of half the longer layer side (100 = 0.5*max(W,H) px); `cone_angle` 1..179 degrees is the full cone opening; `edge_softness` 0..100% feathers the rim inward; `light_color` tints the light/gel; `intensity` 0..400%; `ambient` 0..100% (NinoCut extension) keeps unlit source visible in the Shadow modes. `render` = Light Only, Light Add (default), Light Add+, Light Shadow, Gel Only, Gel Add, Gel Add+, Gel Shadow. Gel modes sample the optional `--effect-input gel=<image>` (role map, full image mapped over the cone footprint, y down); absent gel reads transparent. Single pass, closed form, no distance falloff. Presets: classic_spot, light_only, light_plus, shadow_cookie, warm_soft, tight_beam, gel_only, gel_add, gel_plus, gel_shadow.
