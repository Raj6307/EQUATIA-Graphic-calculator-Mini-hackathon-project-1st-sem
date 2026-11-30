# EQUATIA

**A Desmos-class graphing calculator written entirely in C.**
No web view, no GUI toolkit, no graphics library. EQUATIA ships its own expression compiler, numerical analysis engine, anti-aliased rasterizer, vector font renderer, PNG encoder, widget toolkit and window layer. The only things it talks to are the operating system's window API (Win32 on Windows, Xlib on Linux) and libc.

![EQUATIA overview](docs/01-butterfly.png)

| | |
|---|---|
| ![Tools](docs/02-tools.png) | ![Gallery](docs/05-gallery.png) |
| ![Light theme](docs/04-light-theme-inequalities.png) | ![Console](docs/06-console.png) |

---

## Quick start

### Windows (MinGW-w64, MSYS2, Code::Blocks, Dev-C++)

```
build.bat
equatia.exe
```

If you prefer an IDE, create a plain C project, add every `.c` file in `src/` **except** `platform_x11.c`, and link with `-lgdi32 -luser32 -lm -mwindows`.

### Linux

```
sudo apt install build-essential libx11-dev     # Debian, Ubuntu
./build.sh          # or: make
./equatia
```

### Run the tests

```
make test
```

Command line options: `equatia --help`

---

## What it can do

### Graph types
| Type | Example |
|------|---------|
| Explicit function | `y = x^2 - 3x + 1` , or just `sin(x)/x` |
| Function of y | `x = sin(y)` , `x = 3` |
| Implicit curve | `x^2 + y^2 = 9` , `(x^2+y^2-1)^3 = x^2*y^3` |
| Inequality with shading | `y > x^2` , `x^2 + y^2 <= 9` , `-2 < x < 2` |
| Parametric curve | `(cos(t), sin(t)) {0 <= t <= 2pi}` |
| Polar curve | `r = 1 + cos(theta)` |
| Points and point lists | `(2, 3)` , `[(1,2), (2,4.1), (3,5.9)]` |
| Piecewise functions | `y = {x < 0: -x, x}` |
| Restricted graphs | `y = x^2 {x > 0}` , `{-1 <= x <= 1, y > 0}` |
| Your own functions | `f(x) = x^2` , `g(x,y) = x + y` , then `y = f(x) + 1` |
| Sliders | `a = 2` creates a slider. Undefined letters get sliders automatically. Press play to animate |
| Calculus inside equations | `deriv(sin(x))` , `int(sin(t), t, 0, x)` , `sum(1/k^2, k, 1, 50)` , `prod(k, k, 1, 8)` |
| Notes and calculator rows | `2 + 2` shows `= 4`, a row starting with `"` is a note |

### 70+ built-in functions
`sin cos tan cot sec csc` and inverses (`asin`, `arcsin`, `sin^-1(x)`), hyperbolic family, `exp ln log log2 log10 log(x, base)`, `sqrt cbrt root abs sign floor ceil round trunc fract mod`, `gamma lgamma fact erf erfc sinc`, `nCr nPr gcd lcm fib isprime`, `min max mean median stdev total clamp lerp`, `saw sqw tri step`, `atan2 hypot pow`, `deg rad`, constants `pi tau phi e inf`. Implicit multiplication works (`2x`, `3sin(x)`, `(x+1)(x-1)`, `xy`), so do `|x|`, `5!`, `sin^2(x)`, `2pi` and unicode input (`π`, `√`, `≤`, `²`).

### Domain and range, computed automatically
Press the **ƒ** button on any row (or open the **Tools** tab) and EQUATIA analyses the function numerically and prints exact looking answers:

| Function | Domain | Range |
|----------|--------|-------|
| `1/x` | (-∞, 0) ∪ (0, ∞) | (-∞, 0) ∪ (0, ∞) |
| `sqrt(1-x^2)` | [-1, 1] | [0, 1] |
| `ln(x)` | (0, ∞) | (-∞, ∞) |
| `tan(x)` | x ≠ π/2 + n·π, n ∈ ℤ | (-∞, ∞) |
| `(x^2-1)/(x-1)` | (-∞, 1) ∪ (1, ∞) | (-∞, 2) ∪ (2, ∞) |
| `atan(x)` | (-∞, ∞) | (-π/2, π/2) |
| `exp(-x^2)` | (-∞, ∞) | (0, 1] |
| `floor(x)` | (-∞, ∞) | integers ℤ |
| `sign(x)` | (-∞, ∞) | {-1} ∪ {0} ∪ {1} |

It finds boundaries by bisection, snaps them to recognisable values (integers, multiples of π/12), detects poles, removable holes and jump discontinuities, recognises periodic exclusions, decides open or closed endpoints, and tests for unbounded growth. Parametric and polar curves get their x and y extents. The full regression suite is in `tests/test_numeric.c`.

### Graph canvas
* Buttery-smooth zoom with animated easing, centred on the cursor
* Mouse wheel, `Ctrl+wheel` (x only), `Shift+wheel` (y only), drag with inertia, drag along the axis numbers to rescale one axis, right-drag or `Shift`-drag to zoom to a box, big zoom buttons, 1:1 aspect lock
* Adaptive curve tracer: curves stay smooth at any zoom, asymptotes are not joined, domain edges are located by bisection, sub-pixel anti-aliasing and optional neon glow
* Implicit curves with adaptive refinement (marching squares), shaded inequalities with a fast path for `y > f(x)`
* **Automatic special points**: roots, extrema, y-intercepts and intersections between any two curves (explicit, implicit or `x = f(y)`)
* **Hover trace** with coordinates and slope, click to pin points
* Cartesian or polar grid, minor grid, axes in multiples of π, degrees or radians
* Three themes: Aurora, Paper, Blueprint
* Export the graph as PNG (`PNG` button or `Ctrl+E`), save and load workspaces (`Ctrl+S`), the session is restored automatically

### Tools tab
* **Tangent and normal** at any x with `f`, `f'`, `f''`, curvature and one-click "add as row"
* **Area under a curve** with exact, left, right, midpoint and trapezoid sums drawn as rectangles, plus the error
* **Table of values**
* **Regression**: linear, quadratic, cubic, exponential, power and logarithmic fits on a point list, with R² and one-click plotting
* **Window**: type exact xmin, xmax, ymin, ymax

### Console tab (a math toolbox)
```
solve x^2 - 2                 real roots          limit sin(x)/x at 0
deriv x^3 at 2                derivative          integrate exp(-x^2) from -inf to inf
tangent sin(x) at 1           tangent line        table x^2 from 0 to 3 step 1
roots 1 -6 11 -6              polynomial roots, complex included
factor 360                    prime factors       primes 1 100      isprime 97
gcd 12 18     lcm 4 6         base 255 2          fib 50
stats 4 8 15 16 23 42         mean, median, sd, quartiles
fit linear 1 2 2 4 3 6.1      regression with R²
det 1 2 3 4    inv 2 0 0 2    lsolve 2 1 5 1 3 10
convert 100 c f               plot y=x^3         ans (previous result)
```

### Gallery
24 ready-made graphs (heart, butterfly curve, spirograph, Fourier square wave, Lissajous, normal distribution, Cassini ovals, calculus trio, Taylor series and more). Every card is drawn live by the engine. Click to open, `Ctrl`+click to add to the current graph.

### Everything else
On-screen keypad, undo and redo, colour, dash and thickness per curve, stacked-fraction math typesetting for rows that are not being edited, adjustable UI scale, HiDPI aware.

---

## Controls

| Action | How |
|--------|-----|
| Pan | drag |
| Zoom | wheel, `+` `-`, big buttons |
| Stretch one axis | `Ctrl+wheel`, `Shift+wheel`, or drag along the axis numbers |
| Zoom to a box | right-drag or `Shift`-drag |
| Pin a point | click on a curve |
| Style a curve | right-click its colour dot, or the `···` button |
| Show or hide a curve | click its colour dot |
| Next row, previous row | `Enter`, `Up`, `Down` |
| Home view, fit to points | `0`, `F` |
| Grid, theme | `G`, `T` |
| Undo, redo | `Ctrl+Z`, `Ctrl+Y` |
| Save, export PNG | `Ctrl+S`, `Ctrl+E` |
| Gallery, help | `Ctrl+K`, `F1` |

---

## How it is built

Roughly 9,400 lines of C11, no comments, no external libraries.

| File | Responsibility |
|------|----------------|
| `src/expr.c` | tokenizer, recursive-descent parser with implicit multiplication, AST evaluator, user functions, piecewise, sums, products, numeric derivative and Gauss-Kronrod integral |
| `src/numeric.c` | root finding, extrema, Ridders differentiation, domain and range analysis, regression, polynomial roots (Durand-Kerner), statistics |
| `src/plot.c` | grid and axes, adaptive curve tracer, marching squares, inequality fill, special points, hover search, tool overlays |
| `src/gfx.c` | canvas, signed-distance primitives, coverage masks, scanline glyph rasterizer for embedded vector fonts, PNG encoder with its own deflate |
| `src/typeset.c` | math typesetting (fractions, exponents, roots, Greek) |
| `src/ui.c`, `sidebar.c`, `modal.c` | immediate-mode widget toolkit, text editing, sidebar, tools, console tab, gallery, keypad, settings |
| `src/app.c` | document model, row compiler, sliders, undo, save and load |
| `src/console.c` | the command console |
| `src/platform_win32.c`, `platform_x11.c` | window, events, clipboard, cursors, framebuffer present |
| `tools/fontgen.c` | one-off generator that turns TTF/OTF outlines into `src/font_data.c` |

The whole program renders into a plain `uint32_t` framebuffer that the platform layer presents. That is why the same code runs on Windows and Linux and why a headless mode is free:

```
equatia --fresh --preset 5 --size 1920x1080 --shot butterfly.png
equatia --script tests/demo.script          # drive the UI without a window
```

---

## Syntax cheat sheet

```
y = x^2           x^2 + y^2 = 4        y > sin(x)         -1 < x < 1
(cos(t), sin(t))  r = 2 sin(3 theta)   (2, 3)             [(1,2),(3,5)]
f(x) = x^2        a = 1.5              y = a sin(x)
y = {x < 0: -x, x}                     y = x {x > 0}
sum(k^2, k, 1, 10)   prod(k, k, 1, 5)  int(x^2, x, 0, 3)  deriv(x^3)
```

Comparison operators: `<  >  <=  >=` (also `≤ ≥`). Typing `(` closes the bracket for you.

---

## Credits and license

EQUATIA is released under the MIT license (`LICENSE`). Embedded typefaces are listed in `THIRD_PARTY.md`.
