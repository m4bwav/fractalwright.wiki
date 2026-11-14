All commands run as `python scripts/fw.py <command>`. Outputs below come from a run on 2026-11-14 on Windows with Python 3.14 and NumPy 2.5.

## doctor

Probes Python, NumPy, Pillow, moderngl, Playwright with a browser, and ffmpeg, and says what each is for.

## explain

```sh
python fw.py explain mandelbrot
```

```text
mandelbrot
  formula: z <- z^2 + c, z0 = 0, c = pixel
  how: Escape time: iterate each pixel's c until |z| > R or max_iter. Points that never escape form the set (area ~1.50659). Smooth colour mu = n + 1 - log(log|z|)/log 2 with R >= 256.
  presets: mandelbrot-full, seahorse
  more: references/02-escape-time.md#mandelbrot
```

## render

Takes a preset name or a recipe JSON. Options: `-o`, `--size WxH`, `--iter`, `--palette`, `--supersample`, and for the Kronecker family `--mask` and `--power`.

Presets: mandelbrot-full, seahorse, julia-dendrite, julia-rabbit, burning-ship-full, burning-ship-armada, tricorn-full, multibrot-3, kronecker-carpet, kronecker-vicsek, kronecker-cantor-dust.

```sh
python fw.py render kronecker-carpet -o carpet.png
```

```text
wrote carpet.png and carpet.json
```

## palette

```sh
python fw.py palette
```

```text
classic  cosine
fire     cosine
ocean    cosine
ultra    stops
grey     stops
```

## measure

Subcommands: `box`, `lacunarity`, `profile`, `katz`, `heightmap`, `ifs`, `area`. Add `--json` for machine output.

Box-counting dimension of the carpet rendered above (true value log 8 / log 3 = 1.8928):

```sh
python fw.py measure box carpet.png
```

```text
measure: box-dimension
dimension: 1.8114
r2: 0.9997
curvature: 0.0222
fit_px: [2, 182]
decades: 1.9590
sizes: [2, 3, 4, 5, 7, 9, 12, 16, 22, 30, 40, 55, 74, 100, 135, 182]
counts: [82680.000, 39706.500, 23378.250, 15429.625, 8290.375, 5094.500, 3017.125, 1781.500, 993.625, 561.875, 333.500, 189.250, 109.750, 69.625, 40.250, 24.750]
local_slopes: [1.837, 1.866, 1.868, 1.859, 1.847, 1.831, 1.831, 1.818, 1.812, 1.749, 1.726, 1.694]
slope_spread: 0.1745
offsets: 8
seed: 0
specks_removed: 0
image: [729, 729]
verdict: descriptor only: fit range 1.96 decades is under 2
warnings: ['coarse boxes bias D; read the local-slope curve, not one number']
image_file: carpet.png
```

The verdict line matters more than the number: under two decades of fit the result is a descriptor, not a measurement. Why this one reads low is in the [FAQ](FAQ).

Similarity dimension from scale ratios (Sierpinski triangle):

```sh
python fw.py measure ifs --ratios 0.5,0.5,0.5
```

```text
measure: similarity-dimension
ratios: [0.500, 0.500, 0.500]
dimension: 1.5850
note: exact only when the pieces do not overlap (open set condition); with overlap it is an upper bound
```

Area of the Mandelbrot set:

```sh
python fw.py measure area --size 512
```

```text
measure: mandelbrot-area
size: 512
max_iter: 10000
area: 1.5071
reference: 1.5066
error: 0.0005
```

## identify

Takes a preset, recipe, image, or `--c re,im` for a Julia parameter.

```sh
python fw.py identify julia-dendrite
```

```text
identify: v1
features: {'family': 'escape-time', 'formula': 'julia', 'julia_connected': True}
hints: ['connected Julia set: the orbit of 0 stays bounded, so c is in the Mandelbrot set']
```
