# Levels (Individual Controls)

NinoCut MainFX effect `com.themikudev.mainfx.levels_individual_controls` (After Effects 27.0.1 Levels (Individual Controls), catalog `fx-native-levels-individual-controls`).

## Behavior
For each channel, input value `v` is remapped as:
1. `t = (v - input_black) / (input_white - input_black)` (0 if input range is degenerate).
2. Clamp `t` to 0..1 when Clip To Output Black/White are enabled.
3. Apply gamma: `g = max(t, 0) ^ (1 / gamma)`.
4. Output: `output_black + g * (output_white - output_black)`.

RGB composite levels are applied first to all three additive channels on straight RGB, then individual Red, Green and Blue levels, then output is clamped 0..1. Alpha levels are applied to the alpha channel; RGB is re-premultiplied by the resulting alpha. With Clip options off, values above 1 may extrapolate before the RGBA8 output is clamped by the host.

Histogram display is an After Effects UI readout and has no plugin parameter. Adobe does not publish numeric defaults; NinoCut defaults are identity (in 0, out 0, in 1, out 1, gamma 1, clipping on).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| rgb_input_black | float | 0 | 0..1 | Master RGB Input Black |
| rgb_input_white | float | 1 | 0..1 | Master RGB Input White |
| rgb_gamma | float | 1 | 0.1..10 | Master RGB Gamma |
| rgb_output_black | float | 0 | 0..1 | Master RGB Output Black |
| rgb_output_white | float | 1 | 0..1 | Master RGB Output White |
| r_input_black | float | 0 | 0..1 | Red Input Black |
| r_input_white | float | 1 | 0..1 | Red Input White |
| r_gamma | float | 1 | 0.1..10 | Red Gamma |
| r_output_black | float | 0 | 0..1 | Red Output Black |
| r_output_white | float | 1 | 0..1 | Red Output White |
| g_input_black | float | 0 | 0..1 | Green Input Black |
| g_input_white | float | 1 | 0..1 | Green Input White |
| g_gamma | float | 1 | 0.1..10 | Green Gamma |
| g_output_black | float | 0 | 0..1 | Green Output Black |
| g_output_white | float | 1 | 0..1 | Green Output White |
| b_input_black | float | 0 | 0..1 | Blue Input Black |
| b_input_white | float | 1 | 0..1 | Blue Input White |
| b_gamma | float | 1 | 0.1..10 | Blue Gamma |
| b_output_black | float | 0 | 0..1 | Blue Output Black |
| b_output_white | float | 1 | 0..1 | Blue Output White |
| a_input_black | float | 0 | 0..1 | Alpha Input Black |
| a_input_white | float | 1 | 0..1 | Alpha Input White |
| a_gamma | float | 1 | 0.1..10 | Alpha Gamma |
| a_output_black | float | 0 | 0..1 | Alpha Output Black |
| a_output_white | float | 1 | 0..1 | Alpha Output White |
| clip_to_output_black | bool | true | bool | Clip To Output Black |
| clip_to_output_white | bool | true | bool | Clip To Output White |
