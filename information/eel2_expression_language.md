# EEL2 Expression Language Reference

MilkDrop uses the EEL2 (Expression Evaluation Library 2) for its per-frame, per-vertex, and custom shape/wave equations. It is a C-like language designed for high-performance mathematical evaluations.

## Syntax

- **Statements**: Separated by semicolons (`;`).
- **Assignment**: Use `=`. (e.g., `x = 5;`)
- **Precedence**: Use parentheses `(` and `)` to control order of operations.

## Operators

| Operator | Description |
| :--- | :--- |
| `+`, `-`, `*`, `/` | Basic arithmetic |
| `\|` | Bitwise OR (converts operands to integer) |
| `&` | Bitwise AND (converts operands to integer) |
| `%` | Remainder (converts operands to integer) |

## Built-in Functions

### Mathematical Functions
- `int(x)`: Returns the integer value (rounds toward zero).
- `abs(x)`: Absolute value.
- `sqr(x)`: Square (`x * x`).
- `sqrt(x)`: Square root.
- `pow(x, y)`: `x` raised to the power of `y`.
- `exp(x)`: `e` raised to the power of `x`.
- `log(x)`: Natural logarithm (base `e`).
- `log10(x)`: Logarithm base 10.
- `sign(x)`: Returns `1` if `x > 0`, `-1` if `x < 0`, and `0` otherwise.
- `min(x, y)`, `max(x, y)`: Minimum and maximum of two values.
- `sigmoid(x, y)`: Sigmoid function value.

### Trigonometric Functions
- `sin(x)`: Sine (radians).
- `cos(x)`: Cosine (radians).
- `tan(x)`: Tangent (radians).
- `asin(x)`: Arcsine.
- `acos(x)`: Arccosine.
- `atan(x)`: Arctangent.

### Logical and Conditional Functions
- `equal(x, y)`: Returns `1` if `x == y`, else `0`.
- `above(x, y)`: Returns `1` if `x > y`, else `0`.
- `below(x, y)`: Returns `1` if `x < y`, else `0`.
- `if(cond, val_true, val_false)`: Returns `val_true` if `cond` is non-zero, otherwise `val_false`.
- `bor(x, y)`: Boolean OR (returns `1` if `x != 0` OR `y != 0`).
- `bnot(x)`: Boolean NOT (returns `1` if `x == 0`, else `0`).

### Randomization
- `rand(x)`: Returns a random integer between `0` and `x-1`.

## Custom Variables

You can declare your own variables simply by assigning to them (e.g., `my_var = bass * 0.5;`).
- Custom variables in `per-frame` and `init` sections persist across frames.
- Custom variables in `per-vertex` or `per-point` sections are usually treated as scratch variables and do not reliably persist or carry over between vertices/points (use `q` or `t` variables for that).
