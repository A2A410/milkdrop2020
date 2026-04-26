# MilkDrop Pixel Shaders Reference

MilkDrop 2+ presets use programmable pixel shaders written in HLSL. There are two primary shaders per preset: **Warp** and **Composite**.

## The Warp Shader

The Warp shader is responsible for the recursive movement and image processing from frame to frame. It samples the previous frame and outputs the new frame to an internal canvas.

- **Main Purpose**: Creates perceived motion by sampling the previous frame with warped UV coordinates.
- **Persistence**: Any effect in the Warp shader (like darkening or color shifting) is "baked" into the image and persists into future frames.

## The Composite Shader

The Composite shader is the final step in the rendering pipeline, drawing the current frame to the actual screen.

- **Main Purpose**: Final color correction, post-processing effects (e.g., video echo, overbrightening), and compositing.
- **Persistence**: Effects here are for display only and do **not** affect the internal canvas used for the next frame.

## Shader Inputs

### Per-Vertex Inputs
- `uv`: Warped (in Warp shader) or undistorted (in Composite shader) texture coordinates.
- `uv_orig`: Original, undistorted texture coordinates (Warp shader only).
- `rad`: Distance of the current pixel from the center (0..1).
- `ang`: Angle of the current pixel from the center (0..2*PI).

### Per-Frame Constants
- `time`, `fps`, `frame`, `progress`
- `bass`, `mid`, `treb`, `vol` (and `_att` versions)
- `q1` - `q32` (or grouped as `_qa` - `_qh` float4s)
- `aspect`: `.xy` = multipliers to fit image fullscreen; `.zw` = inverse.
- `texsize`: `.xy` = (width, height); `.zw` = (1/width, 1/height).
- `rand_frame`, `rand_preset`: 4 random floats [0..1].
- `roam_cos`, `roam_sin`, `slow_roam_cos`, `slow_roam_sin`: Oscillating values.

### Rotational Matrices
- `rot_s1` - `rot_s4`: Static rotations (randomized at load).
- `rot_d1` - `rot_d4`: Slowly changing rotations.
- `rot_f1` - `rot_vf1` - `rot_uf1`: Fast, very fast, and ultra fast rotations.

## Textures and Samplers

### Built-in Textures
- `sampler_main`: The internal rendering canvas.
- `sampler_blur1`, `sampler_blur2`, `sampler_blur3`: Progressively blurrier versions of the main canvas.
- `sampler_noise_lq`, `sampler_noise_mq`, `sampler_noise_hq`: Random noise textures.

### Sampler Variants
Prefixes can be added to samplers to control filtering and wrapping:
- `sampler_fc_`: Bilinear filtering, Clamp.
- `sampler_pw_`: Point sampling, Wrap.
- `sampler_pc_`: Point sampling, Clamp.
- `sampler_fw_` (or `sampler_`): Bilinear filtering, Wrap (Default).

### Custom Textures
Textures can be loaded from disk and sampled:
- `sampler_billy`: Loads `billy.jpg` (or `.dds`, `.png`, etc.) from the textures directory.

## Intrinsic Functions

Standard HLSL functions are available:
- `tex2D(sampler, uv)`: Sample a 2D texture.
- `GetBlur1(uv)`, `GetBlur2(uv)`, `GetBlur3(uv)`: Sample blurred versions.
- `abs`, `frac`, `floor`, `saturate`, `max`, `min`, `sqrt`, `pow`, `exp`, `log`, `lerp`, `dot`, `length`, `normalize`.
- `sin`, `cos`, `atan2`: Trigonometric (relatively slow).
- `lum(color)`: Helper to get luminance (dot product with `float3(0.32, 0.49, 0.29)`).

## HLSL Syntax Basics

- **Types**: `float`, `float2`, `float3`, `float4`, `half`, `float3x3`, `float4x3`.
- **Swizzling**: `var.xyz`, `var.xw`, etc.
- **Entry Point**: Code is written within a `shader_body { ... }` block.
- **Output**: The final color is assigned to the `ret` variable (a `float3`).
