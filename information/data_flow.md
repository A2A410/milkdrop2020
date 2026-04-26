# MilkDrop Data Flow and Variable Persistence

MilkDrop uses a complex system of variable "pools" and special variables (`q1`-`q32`, `t1`-`t8`) to manage data across different stages of the visualization pipeline.

## Variable Pools

There are three primary variable pools. Variables defined within a pool persist from frame to frame but are not directly visible to other pools.

1.  **Preset Pool**: `preset init` code + `preset per-frame` code.
2.  **Custom Wave Pool**: `wave init` code + `wave per-frame` code.
3.  **Custom Shape Pool**: `shape init` code + `shape per-frame` code.

## The Q Variable System

The `q1` through `q32` variables are the primary mechanism for "bridging the gap" between different stages of the pipeline.

### Data Flow for Q Variables:

1.  **Preset Init Code**: Sets the "sticky" or default values for `q1`-`q32`.
2.  **Preset Per-Frame Code**: Receives the default `q` values. Any modifications made here are passed on to:
    -   Preset Per-Vertex Code
    -   All Custom Wave stages (Per-Frame, Per-Point)
    -   All Custom Shape stages (Per-Frame)
    -   All Pixel Shaders (Warp, Composite)
3.  **Frame Reset**: At the start of every new frame, `q1`-`q32` are reset to the values they had at the end of the **Preset Init Code**. Changes made in `per-frame` or other stages do **not** persist to the next frame.

## The T Variable System

The `t1` through `t8` variables are specific to custom waves and custom shapes.

### Custom Wave T Variables:
-   Initialized in `custom wave init`.
-   Modified in `custom wave per-frame`.
-   Passed to `custom wave per-point` (and can carry from point to point).
-   Persist frame-to-frame within the same custom wave.

### Custom Shape T Variables:
-   Initialized in `custom shape init`.
-   Modified in `custom shape per-frame`.
-   Persist frame-to-frame within the same custom shape.

## Pipeline Execution Order (Simplified)

1.  **Audio Analysis**: Compute `bass`, `mid`, `treb` from current audio block.
2.  **Preset Per-Frame**: Update global parameters and `q` variables.
3.  **Warping Generation**:
    -   **Preset Per-Vertex**: Interpolate motion parameters across the grid.
    -   **Warp Shader**: Apply high-frequency warping and frame-to-frame effects.
4.  **Component Drawing**:
    -   **Custom Shapes**: Execute per-frame code, then render.
    -   **Custom Waves**: Execute per-frame code, then per-point code for each sample, then render.
5.  **Final Compositing**:
    -   **Composite Shader**: Apply post-processing and draw to the screen.
