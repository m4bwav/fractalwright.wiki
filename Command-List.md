<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `fw.py` 0.15.5, printed from the tool's own help.

| command | what it does |
|---|---|
| [`doctor`](#doctor) | probe dependencies and accelerators |
| [`explain`](#explain) | formula and method of a family |
| [`render`](#render) | recipe JSON or preset -> PNG + recipe |
| [`serve`](#serve) | interactive WebGL2 explorer on 127.0.0.1 (pan, zoom, share hash, export, exact render) |
| [`export`](#export) | share URL or hash from the explorer -> recipe JSON |
| [`measure`](#measure) | box/lacunarity of an image, profile/katz of numbers, heightmap, IFS ratios, Mandelbrot area |
| [`identify`](#identify) | hand-built features of a preset, recipe, image or Julia c |
| [`palette`](#palette) | list palettes, print one, or write a swatch |
| [`sheet`](#sheet) | contact sheet: vary one param or palette over N values |
| [`zoom`](#zoom) | keyframed zoom video (exponential width) -> frames + mp4 + recipe |
| [`morph`](#morph) | interpolate a param along keyframes (default julia c) |
| [`loop`](#loop) | closed path video whose last frame wraps to the first |
| [`flashcheck`](#flashcheck) | luminance swings per second of a video or frame folder (limit 3) |
| [`attractor-search`](#attractor-search) | Sprott quadratic-map search ranked by D2 1.1-1.5 and small L |
| [`ifs`](#ifs) | chaos-game IFS preset (\|det\| probabilities, discard, envelope frame) |
| [`terrain`](#terrain) | fBm heightfield: spectral (default) or midpoint (diamond-square) |
| [`fif`](#fif) | fractal interpolation curve through points (vertical scalings d) |
| [`flame`](#flame) | fractal flame: preset, recipe JSON, or seeded random (scored) |
| [`lsystem`](#lsystem) | L-system turtle drawing -> PNG + SVG + recipe |
| [`attractor`](#attractor) | Clifford, de Jong, icon, Lorenz with density shading; --search |
| [`rd`](#rd) | Gray-Scott reaction-diffusion -> PNG + recipe |
| [`ca`](#ca) | cellular automaton: elementary rule 0-255 or Life-like B/S rule |
| [`tiling`](#tiling) | regular or Penrose P3 tiling edges -> PNG + recipe |
| [`kleinian`](#kleinian) | Kleinian limit set: Apollonian gasket or Grandma's two-generator recipe |
| [`audio`](#audio) | song -> frame-stepped fractal video driven by its bands, beats and chroma, muxed with the song printable STL) |
| [`3d`](#3d) |  |

## doctor

Probe dependencies and accelerators

<details><summary>Usage and options</summary>

```text
usage: fw.py doctor [-h] [--json]

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## explain

Formula and method of a family

<details><summary>Usage and options</summary>

```text
usage: fw.py explain [-h] [--plot {cobweb,bifurcation}] [--r R] [-o OUT] family

positional arguments:
  family

options:
  -h, --help            show this help message and exit
  --plot {cobweb,bifurcation}
                        logistic: draw a PNG
  --r R                 logistic r for the cobweb
  -o, --out OUT
```

</details>

## render

Recipe JSON or preset -> PNG + recipe

<details><summary>Usage and options</summary>

```text
usage: fw.py render [-h] [-o OUT] [--size SIZE] [--iter ITER]
                    [--palette {classic,fire,ocean,ultra,grey}] [--supersample SUPERSAMPLE]
                    [--colour {smooth,de}] [--edge-px EDGE_PX] [--mask MASK] [--power POWER]
                    [--deep] [--series] [--route {auto,numpy,browser}]
                    [--gpu-precision {df,float32}]
                    recipe

positional arguments:
  recipe                preset (mandelbrot-full, seahorse, julia-dendrite, julia-rabbit, burning-
                        ship-full, burning-ship-armada, tricorn-full, multibrot-3, kronecker-
                        carpet, kronecker-vicsek, kronecker-cantor-dust) or recipe.json

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --size SIZE           WxH
  --iter ITER
  --palette {classic,fire,ocean,ultra,grey}
  --supersample SUPERSAMPLE
  --colour {smooth,de}  de: distance estimate, draws the set's edge at a fixed pixel width so thin
                        filaments stay visible (NumPy route; also burning-ship and tricorn)
  --edge-px EDGE_PX     --colour de: edge width in output pixels (default 1.5)
  --mask MASK           kronecker mask: carpet, vicsek, cantor-dust, sierpinski or rows like
                        111,101,111
  --power POWER         kronecker power (side = k^power)
  --deep                perturbation route (automatic below width 1e-12); with --route browser it
                        runs on the GPU
  --series              numpy perturbation, Mandelbrot: series approximation skips the first
                        iterations (probe-checked; same counts as plain perturbation within its
                        own error)
  --route {auto,numpy,browser}
                        browser: headless Edge WebGL2 (float32 plain; --deep, width < 1e-12 or
                        views too deep for plain float32 use GPU perturbation; numpy when no
                        browser)
  --gpu-precision {df,float32}
                        GPU deep deltas: df (double-float, default since 0.5.0, 10-40x fewer
                        escape-count mismatches) or float32 (faster)
```

</details>

## serve

Interactive WebGL2 explorer on 127.0.0.1 (pan, zoom, share hash, export, exact render)

<details><summary>Usage and options</summary>

```text
usage: fw.py serve [-h] [--host HOST] [--port PORT] [--out-dir OUT_DIR] [--open]

options:
  -h, --help         show this help message and exit
  --host HOST        loopback only; any other host is refused
  --port PORT
  --out-dir OUT_DIR  where Export writes recipe JSON
  --open             open the page in the default browser
```

</details>

## export

Share URL or hash from the explorer -> recipe JSON

<details><summary>Usage and options</summary>

```text
usage: fw.py export [-h] [-o OUT] share

positional arguments:
  share          http://127.0.0.1:8765/#f=... or #f=... (quote it)

options:
  -h, --help     show this help message and exit
  -o, --out OUT  recipe path (default: print)
```

</details>

## measure

Box/lacunarity of an image, profile/katz of numbers, heightmap, IFS ratios, Mandelbrot area

<details><summary>Usage and options</summary>

```text
usage: fw.py measure [-h] [--ratios RATIOS] [--offsets OFFSETS] [--seed SEED] [--keep-specks]
                     [--threshold THRESHOLD] [--invert] [--size SIZE] [--iter ITER] [--json]
                     {box,lacunarity,profile,katz,heightmap,ifs,area} [image]

positional arguments:
  {box,lacunarity,profile,katz,heightmap,ifs,area}
  image                 image or .npy (box, lacunarity, heightmap); numbers file (profile, katz)

options:
  -h, --help            show this help message and exit
  --ratios RATIOS       ifs: piece scale ratios, comma separated
  --offsets OFFSETS     box: random grid offsets per size
  --seed SEED
  --keep-specks         box: do not remove 1-2 pixel specks
  --threshold THRESHOLD
                        grey level; darker pixels count as filled
  --invert              lighter pixels count as filled
  --size SIZE           area grid side
  --iter ITER
  --json
```

</details>

## identify

Hand-built features of a preset, recipe, image or Julia c

<details><summary>Usage and options</summary>

```text
usage: fw.py identify [-h] [--c C] [--json] [target]

positional arguments:
  target

options:
  -h, --help  show this help message and exit
  --c C       Julia parameter re,im
  --json
```

</details>

## palette

List palettes, print one, or write a swatch

<details><summary>Usage and options</summary>

```text
usage: fw.py palette [-h] [-o OUT] [name]

positional arguments:
  name

options:
  -h, --help     show this help message and exit
  -o, --out OUT
```

</details>

## sheet

Contact sheet: vary one param or palette over N values

<details><summary>Usage and options</summary>

```text
usage: fw.py sheet [-h] [-o OUT] [--vary VARY] [--values VALUES] [--palettes PALETTES]
                   [--tile TILE] [--cols COLS] [--iter ITER]
                   recipe

positional arguments:
  recipe

options:
  -h, --help           show this help message and exit
  -o, --out OUT
  --vary VARY          recipe path, e.g. params.max_iter, view.width, params.c, colouring.density
  --values VALUES      comma separated; complex pairs as re:im
  --palettes PALETTES  comma separated palette names
  --tile TILE          tile WxH (default 200x150)
  --cols COLS
  --iter ITER
```

</details>

## zoom

Keyframed zoom video (exponential width) -> frames + mp4 + recipe

<details><summary>Usage and options</summary>

```text
usage: fw.py zoom [-h] [-o OUT] [--size SIZE] [--iter ITER]
                  [--palette {classic,fire,ocean,ultra,grey}] [--fps FPS] [--duration DURATION]
                  [--ai | --no-ai] [--ai-prompt AI_PROMPT] [--ai-denoise AI_DENOISE]
                  [--ai-seed AI_SEED] --to-width TO_WIDTH [--from-width FROM_WIDTH]
                  [--to-centre TO_CENTRE] [--route {auto,numpy,browser}]
                  [--gpu-precision {df,float32}]
                  recipe

positional arguments:
  recipe                preset or recipe.json

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --size SIZE           WxH (even numbers for H.264)
  --iter ITER
  --palette {classic,fire,ocean,ultra,grey}
  --fps FPS
  --duration DURATION   seconds
  --ai, --no-ai         AI styling pass (off by default): img2img via ComfyUI to <out>_ai.mp4;
                        exact video always kept
  --ai-prompt AI_PROMPT
                        img2img prompt for the AI pass
  --ai-denoise AI_DENOISE
                        img2img denoise in (0, 1] (default 0.3)
  --ai-seed AI_SEED     sampler seed, the same for every frame
  --to-width TO_WIDTH
  --from-width FROM_WIDTH
  --to-centre TO_CENTRE
                        re,im: eased centre move
  --route {auto,numpy,browser}
                        browser: every frame by GPU perturbation (mandelbrot/julia, any depth to
                        1e-60; double-float deltas, see --gpu-precision)
  --gpu-precision {df,float32}
                        GPU deep deltas: df (double-float, default since 0.5.0, 10-40x fewer
                        escape-count mismatches) or float32 (faster)
```

</details>

## morph

Interpolate a param along keyframes (default julia c)

<details><summary>Usage and options</summary>

```text
usage: fw.py morph [-h] [-o OUT] [--size SIZE] [--iter ITER]
                   [--palette {classic,fire,ocean,ultra,grey}] [--fps FPS] [--duration DURATION]
                   [--ai | --no-ai] [--ai-prompt AI_PROMPT] [--ai-denoise AI_DENOISE]
                   [--ai-seed AI_SEED] --path PATH [--vary VARY]
                   recipe

positional arguments:
  recipe                preset or recipe.json

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --size SIZE           WxH (even numbers for H.264)
  --iter ITER
  --palette {classic,fire,ocean,ultra,grey}
  --fps FPS
  --duration DURATION   seconds
  --ai, --no-ai         AI styling pass (off by default): img2img via ComfyUI to <out>_ai.mp4;
                        exact video always kept
  --ai-prompt AI_PROMPT
                        img2img prompt for the AI pass
  --ai-denoise AI_DENOISE
                        img2img denoise in (0, 1] (default 0.3)
  --ai-seed AI_SEED     sampler seed, the same for every frame
  --path PATH           keyframe values: 're,im;re,im;...' (or single numbers)
  --vary VARY
```

</details>

## loop

Closed path video whose last frame wraps to the first

<details><summary>Usage and options</summary>

```text
usage: fw.py loop [-h] [-o OUT] [--size SIZE] [--iter ITER]
                  [--palette {classic,fire,ocean,ultra,grey}] [--fps FPS] [--duration DURATION]
                  [--ai | --no-ai] [--ai-prompt AI_PROMPT] [--ai-denoise AI_DENOISE]
                  [--ai-seed AI_SEED] [--circle CIRCLE] [--phase]
                  recipe

positional arguments:
  recipe                preset or recipe.json

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --size SIZE           WxH (even numbers for H.264)
  --iter ITER
  --palette {classic,fire,ocean,ultra,grey}
  --fps FPS
  --duration DURATION   seconds
  --ai, --no-ai         AI styling pass (off by default): img2img via ComfyUI to <out>_ai.mp4;
                        exact video always kept
  --ai-prompt AI_PROMPT
                        img2img prompt for the AI pass
  --ai-denoise AI_DENOISE
                        img2img denoise in (0, 1] (default 0.3)
  --ai-seed AI_SEED     sampler seed, the same for every frame
  --circle CIRCLE       julia c circle: re,im,radius
  --phase               cycle the palette phase once
```

</details>

## flashcheck

Luminance swings per second of a video or frame folder (limit 3)

<details><summary>Usage and options</summary>

```text
usage: fw.py flashcheck [-h] [--fps FPS] [--json] src

positional arguments:
  src

options:
  -h, --help  show this help message and exit
  --fps FPS   frame folder fps (default 24)
  --json
```

</details>

## attractor-search

Sprott quadratic-map search ranked by D2 1.1-1.5 and small L

<details><summary>Usage and options</summary>

```text
usage: fw.py attractor-search [-h] [--hits HITS] [--seed SEED] [--iters ITERS] [-o OUT]

options:
  -h, --help     show this help message and exit
  --hits HITS
  --seed SEED
  --iters ITERS
  -o, --out OUT  PNG of the best hit
```

</details>

## ifs

Chaos-game IFS preset (\|det\| probabilities, discard, envelope frame)

<details><summary>Usage and options</summary>

```text
usage: fw.py ifs [-h] [-o OUT] [--probs {det,equal}] [--discard DISCARD] [--points POINTS]
                 [--frame {envelope,points}] [--seed SEED]
                 {sierpinski,fern,unequal-tiles}

positional arguments:
  {sierpinski,fern,unequal-tiles}

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --probs {det,equal}
  --discard DISCARD
  --points POINTS
  --frame {envelope,points}
  --seed SEED
```

</details>

## terrain

FBm heightfield: spectral (default) or midpoint (diamond-square)

<details><summary>Usage and options</summary>

```text
usage: fw.py terrain [-h] [-o OUT] [--method {spectral,midpoint}] [--k K] [--H H] [--seed SEED]
                     [--erode [ERODE]] [--K K] [--m M] [--talus TALUS] [--relief RELIEF] [--sea]
                     [--fill]

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --method {spectral,midpoint}
  --k K                 side 2^k
  --H H
  --seed SEED
  --erode [ERODE]       stream-power erosion steps with MFD drainage, then talus (bare flag: 50)
  --K K                 erosion rate
  --m M                 drainage-area exponent
  --talus TALUS         talus angle in degrees
  --relief RELIEF       height range over domain width
  --sea                 keep cells at height <= 0 fixed as sea
  --fill                with --erode: fill depressions before routing so rivers reach the edge
```

</details>

## fif

Fractal interpolation curve through points (vertical scalings d)

<details><summary>Usage and options</summary>

```text
usage: fw.py fif [-h] --points POINTS --d D [-o OUT] [--numbers NUMBERS]

options:
  -h, --help         show this help message and exit
  --points POINTS    x,y;x,y;...
  --d D              one scaling per interval, |d| < 1
  -o, --out OUT
  --numbers NUMBERS  write the y samples (one per line)
```

</details>

## flame

Fractal flame: preset, recipe JSON, or seeded random (scored)

<details><summary>Usage and options</summary>

```text
usage: fw.py flame [-h] [-o OUT] [--size SIZE] [--points POINTS] [--supersample SUPERSAMPLE]
                   [--gamma GAMMA] [--vibrancy VIBRANCY] [--palette PALETTE] [--seed SEED]
                   [--tries TRIES]
                   [recipe]

positional arguments:
  recipe                preset (sierpinski, swirl-sierpinski) or recipe.json; omit for random

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --size SIZE
  --points POINTS
  --supersample SUPERSAMPLE
  --gamma GAMMA
  --vibrancy VIBRANCY
  --palette PALETTE
  --seed SEED
  --tries TRIES         random: candidates scored
```

</details>

## lsystem

L-system turtle drawing -> PNG + SVG + recipe

<details><summary>Usage and options</summary>

```text
usage: fw.py lsystem [-h] [-o OUT] [--n N] [--size SIZE] [--seed SEED] preset

positional arguments:
  preset         koch, koch-snowflake, dragon, hilbert, sierpinski-arrowhead, plant-a, plant-b,
                 plant-d, plant-e, plant-f, plant-stochastic or recipe.json

options:
  -h, --help     show this help message and exit
  -o, --out OUT
  --n N          iterations (default per preset)
  --size SIZE
  --seed SEED
```

</details>

## attractor

Clifford, de Jong, icon, Lorenz with density shading; --search

<details><summary>Usage and options</summary>

```text
usage: fw.py attractor [-h] [-o OUT] [--params PARAMS] [--points POINTS] [--size SIZE]
                       [--palette PALETTE] [--search] [--hits HITS] [--seed SEED]
                       {clifford,dejong,icon,icon-3,icon-halloween,icon-clam,icon-streamers,icon-flower,lorenz,chen,lu,multiscroll}

positional arguments:
  {clifford,dejong,icon,icon-3,icon-halloween,icon-clam,icon-streamers,icon-flower,lorenz,chen,lu,multiscroll}

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --params PARAMS       comma separated coefficients
  --points POINTS
  --size SIZE
  --palette PALETTE
  --search
  --hits HITS
  --seed SEED
```

</details>

## rd

Gray-Scott reaction-diffusion -> PNG + recipe

<details><summary>Usage and options</summary>

```text
usage: fw.py rd [-h] [-o OUT] [--size SIZE] [--steps STEPS] [--f F] [--k K] [--seed SEED]
                [--palette {classic,fire,ocean,ultra,grey}] [--video OUT.mp4] [--frames FRAMES]
                [--fps FPS]
                preset

positional arguments:
  preset                default, coral, mitosis or recipe.json

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --size SIZE
  --steps STEPS
  --f F
  --k K
  --seed SEED
  --palette {classic,fire,ocean,ultra,grey}
                        colour B through an fw.py palette (default grey)
  --video OUT.mp4       write the run as a video: frames, mp4, recipe, flashcheck
  --frames FRAMES       video frames, evenly spaced over --steps
  --fps FPS
```

</details>

## ca

Cellular automaton: elementary rule 0-255 or Life-like B/S rule

<details><summary>Usage and options</summary>

```text
usage: fw.py ca [-h] [-o OUT] [--steps STEPS] [--width WIDTH] [--init {single,random}]
                [--size SIZE] [--density DENSITY] [--seed SEED]
                rule

positional arguments:
  rule                  e.g. 90, 30, B3/S23, B36/S23

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --steps STEPS
  --width WIDTH         elementary: cells per row (default 2*steps+1)
  --init {single,random}
  --size SIZE           Life-like grid
  --density DENSITY
  --seed SEED
```

</details>

## tiling

Regular or Penrose P3 tiling edges -> PNG + recipe

<details><summary>Usage and options</summary>

```text
usage: fw.py tiling [-h] [-o OUT] [--n N] [--size SIZE] {square,triangle,hex,penrose}

positional arguments:
  {square,triangle,hex,penrose}

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --n N                 tiles across (regular) or substitution steps (penrose)
  --size SIZE
```

</details>

## kleinian

Kleinian limit set: Apollonian gasket or Grandma's two-generator recipe

<details><summary>Usage and options</summary>

```text
usage: fw.py kleinian [-h] [-o OUT] [--size SIZE] [--min-r MIN_R] [--ta TA] [--tb TB]
                      [--method {dfs,random}] [--points POINTS] [--width WIDTH] [--seed SEED]
                      {apollonian,grandma}

positional arguments:
  {apollonian,grandma}

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --size SIZE
  --min-r MIN_R         apollonian: smallest radius (default half a pixel)
  --ta TA               grandma: trace of a (complex, e.g. 1.87+0.1j)
  --tb TB
  --method {dfs,random}
                        grandma: Indra's Pearls depth-first word search (default) or random
                        inverse iteration
  --points POINTS       grandma --method random only
  --width WIDTH
  --seed SEED
```

</details>

## audio

Song -> frame-stepped fractal video driven by its bands, beats and chroma, muxed with the song printable STL)

<details><summary>Usage and options</summary>

```text
usage: fw.py audio [-h] [--preset {julia-pulse,mandel-dive}] [--recipe RECIPE] [-o OUT]
                   [--size SIZE] [--iter ITER] [--palette PALETTE] [--fps FPS]
                   [--duration DURATION] [--bands BANDS] [--intensity INTENSITY]
                   [--route {auto,browser,numpy}] [--allow-mp3] [--ai | --no-ai]
                   [--ai-prompt AI_PROMPT] [--ai-denoise AI_DENOISE] [--ai-seed AI_SEED]
                   song

positional arguments:
  song                  WAV or FLAC (MP3 refused unless --allow-mp3)

options:
  -h, --help            show this help message and exit
  --preset {julia-pulse,mandel-dive}
  --recipe RECIPE       start from this preset or recipe.json instead of the audio preset's view
  -o, --out OUT
  --size SIZE           WxH (even numbers for H.264)
  --iter ITER
  --palette PALETTE
  --fps FPS
  --duration DURATION   render only the first N seconds
  --bands BANDS
  --intensity INTENSITY
                        modulation depth 0..1 (the flash limiter still applies)
  --route {auto,browser,numpy}
  --allow-mp3
  --ai, --no-ai         AI styling pass (off by default): img2img via ComfyUI to <out>_ai.mp4;
                        exact video always kept
  --ai-prompt AI_PROMPT
                        img2img prompt for the AI pass
  --ai-denoise AI_DENOISE
                        img2img denoise in (0, 1] (default 0.3)
  --ai-seed AI_SEED     sampler seed, the same for every frame
```

</details>

## 3d

<details><summary>Usage and options</summary>

```text
usage: fw.py 3d [-h] [-o OUT] [--view VIEW] [--size SIZE] [--remedy REMEDY] [--pt N]
                [--bounces BOUNCES] [--seed SEED] [--res RES] [--size-mm SIZE_MM] [--iter ITER]
                [--wall-mm WALL_MM] [--colors N] [--palette PALETTE]
                [--engine {auto,skimage,numpy}]
                {recipe,render,gate,mesh} [target]

positional arguments:
  {recipe,render,gate,mesh}
  target                recipe.json or a formula (mandelbulb, mandelbox, quatjulia, menger,
                        hybrid)

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --view VIEW           whole or close (the formula's named views)
  --size SIZE           WxH, default 768x512
  --remedy REMEDY       repeatable, added to the default (shadow, ao, camera): ao, shadow, fog,
                        trap, dof, aa, camera, all; none clears them first
  --pt N                path trace with N samples per pixel (diffuse, sky + sun, cosine-weighted
                        bounces). Default 256 for a formula name; 0 = the faster shadow/ao look; a
                        recipe file keeps its own setting
  --bounces BOUNCES     path tracer indirect bounces (default 2)
  --seed SEED           path tracer seed (default 1); same seed, same pixels
  --res RES             mesh: grid points per side (default 200)
  --size-mm SIZE_MM     mesh: longest side in millimetres (default 60)
  --iter ITER           mesh: formula iterations (Menger defaults to level 3 for printing)
  --wall-mm WALL_MM     mesh: thicken thin parts so printed walls reach this many mm (meshes the
                        offset surface DE = wall/2, e.g. 0.9 for FDM)
  --colors N            mesh: also write a multi-colour 3MF (orbit-trap colour, N filaments,
                        default 4 when -o ends in .3mf; max 8); the STL is written beside it
  --palette PALETTE     mesh: comma-separated hex colours for the 3MF (default
                        white,black,red,blue,...)
  --engine {auto,skimage,numpy}
                        mesh: marching cubes from scikit-image if installed (auto), or NumPy
                        marching tetrahedra
```

</details>
