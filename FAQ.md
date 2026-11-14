## Why does the Sierpinski carpet measure 1.81 and not 1.89?

Grid (Kronecker) fractals read 0.05 to 0.07 low when the box sizes are not powers of the grid factor, because the counts swing log-periodically. On boxes of size 3^j the carpet reads exact; the tests record both. Read the `local_slopes` line and the verdict, not the single number.

## What does "descriptor only" mean?

The fit covered under two decades of box size. Below that, a box-counting slope describes the picture but is not a trustworthy dimension. Render larger to get more decades.

## Is the Mandelbrot area exact?

No. Pixel counting at 512 px and 10 000 iterations gave 1.5071 against the reference 1.5066. More pixels expose more boundary points that have not escaped at that iteration count, so the error does not fall evenly with size.

## Why float64 and not the GPU?

In the benchmark behind the design, float32 already failed at a view width of 1e-4. NumPy float64 is the reference; GPU and browser routes are optional accelerators that are not wired up yet.

## Does it use AI to draw fractals?

No. Renders are exact math. An AI pass (restyle, upscale, video) is an optional hand-over to comfyui-gen, recorded in the recipe's `ai_pass` field.

## When is the first release?

When the eval suite is written. There is no tag yet.
