# MilkDrop Preset (.milk) File Structure

MilkDrop presets are saved as plain text files with the `.milk` extension. The format is primarily line-based, consisting of key-value pairs and serialized code blocks.

## General Format

- **Key-Value Pairs**: Most parameters are defined using the syntax `key=value`.
- **Comments**: While not strictly defined in the parser, many presets use `//` for comments within code blocks. The parser generally ignores lines it doesn't recognize or handles them as part of code blocks.
- **Line Endings**: Typically Windows-style (`\r\n`), but most parsers (including this one) handle Unix-style (`\n`) as well.

## Versioning

Presets include version information to ensure compatibility:

- `MILKDROP_PRESET_VERSION`: Usually `100` (MilkDrop 1) or `200`+ (MilkDrop 2).
- `PSVERSION`: Pixel Shader version (for MilkDrop 2 presets).
- `PSVERSION_WARP`: Warp shader specific version (2 or 3).
- `PSVERSION_COMP`: Composite shader specific version (2 or 3).

## Parameter Types

1.  **Booleans**: Represented as `0` (false) or `1` (true).
2.  **Integers**: Standard integer values (e.g., `nWaveMode=3`).
3.  **Floats**: Floating-point values (e.g., `zoom=1.00000`).
4.  **Code Blocks**: Multi-line EEL2 or HLSL code.

## Code Block Serialization

Since the format is line-based, multi-line code blocks (like `per_frame` equations or shaders) are serialized by splitting the code into multiple lines, each with a numbered suffix:

```text
per_frame_init_1=my_var = 0.5;
per_frame_init_2=q1 = my_var;
```

Common code block prefixes:
- `per_frame_init_`: Preset initialization code (runs once).
- `per_frame_`: Per-frame equations.
- `per_pixel_`: Per-vertex (pixel) equations.
- `warp_`: Warp pixel shader code.
- `comp_`: Composite pixel shader code.
- `wave_N_init_`: Initialization for custom wave N.
- `wave_N_per_frame_`: Per-frame for custom wave N.
- `wave_N_per_point_`: Per-point for custom wave N.
- `shape_N_init_`: Initialization for custom shape N.
- `shape_N_per_frame_`: Per-frame for custom shape N.

## Component Prefixes

Custom waves and shapes use specific prefixes for their properties:

- `wavecode_N_`: Properties for custom wave N (e.g., `wavecode_0_enabled=1`).
- `shapecode_N_`: Properties for custom shape N (e.g., `shapecode_0_enabled=1`).

## Schema Overview

A typical `.milk` file starts with versioning and general parameters, followed by wave and motion parameters, then custom wave/shape definitions, and finally the shader code.

Example:
```text
MILKDROP_PRESET_VERSION=201
fRating=5.000000
fGammaAdj=1.000
fDecay=0.980
...
zoom=1.00000
rot=0.00000
...
warp_1={
warp_2=  ret = tex2D(sampler_main, uv).xyz;
warp_3=  ret *= 0.97;
warp_4=}
```
