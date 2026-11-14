## Neighbours

Patterns that sit next to fractals. Reaction-diffusion and tilings are not fractals, and `measure box` says so. Each command writes a PNG and a recipe JSON.

Gray-Scott reaction-diffusion, presets coral, mitosis, default (`--f F --k K --steps N --seed N`):

```sh
python fw.py rd coral -o coral.png
```

```text
wrote coral.png and coral.json (B max 0.434)
```

Cellular automata, an elementary rule number or a Life-like rule such as `B3/S23` (`--steps N`):

```sh
python fw.py ca 90 -o rule90.png
```

```text
wrote rule90.png and rule90.json (6561 live cells)
```

Tilings: square, triangle, hex, penrose (`--n N`):

```sh
python fw.py tiling penrose -o penrose.png
```

```text
wrote penrose.png and penrose.json (4660 edges). A tiling is not a fractal: fw.py measure box on it should not say fractal-like.
```

```sh
python fw.py measure box penrose.png
```

<!-- outputs: skip (excerpt of the full output) -->
```text
dimension: 1.6645
verdict: not fractal over this range: local slope drifts 1.15..1.90 (no single scaling range)
```

Kleinian limit sets: `apollonian` (the Apollonian gasket) or `grandma` (a two-generator group from Grandma's recipe, `--ta T --tb T`):

```sh
python fw.py kleinian apollonian -o gasket.png
```

```text
wrote gasket.png and gasket.json
```

## 3D

Sphere-traced distance-estimated fractals in headless Edge: mandelbulb, mandelbox, quatjulia, menger, hybrid. Needs Playwright with a browser; there is no NumPy fallback. `--view whole|close` picks the framing, and `--remedy ao|shadow|fog|trap|dof|aa|camera|all` turns on a look. In blind comparisons shadow, ao and the composed camera helped and fog did not. The recipe it writes has the camera made explicit.

```sh
python fw.py 3d render mandelbulb -o bulb.png
```

<!-- outputs: skip (render time varies per run) -->
```text
wrote bulb.png and bulb.json (0.05 s)
```

The time in brackets varies per run. `fw.py 3d recipe ...` prints the recipe without rendering, and `fw.py 3d gate -o DIR` renders every formula with every remedy as contact sheets.
