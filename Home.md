![fractalwright banner](https://raw.githubusercontent.com/m4bwav/fractalwright/main/.github/images/banner.jpg)

fractalwright is a plugin for AI coding agents that renders, animates, explains and measures fractals. Its script, `fw.py`, renders in float64 with NumPy (perturbation for deep zooms) and writes a recipe JSON next to every picture and video, so any of them can be redrawn exactly.

Version 0.11.0 covers stills and deep zooms (on the CPU, or on the GPU with double-float perturbation), measuring and identifying, zoom, morph and loop videos with a flash check and an opt-in AI styling pass (`--ai`), music videos from a song, a browser explorer, flames, L-systems, attractors, IFS, fractal interpolation, terrain, the non-fractal neighbours (reaction-diffusion, automata, tilings, Kleinian limit sets) and 3D fractals in the browser, path traced by default, and printable STL or multi-colour 3MF meshes of them.

## Pages

- [Getting started](Getting-Started): install, check the setup, first render.
- [Commands](Commands): stills, deep zoom, palettes, sheets, measuring and identifying.
- [Command list](Command-List): every command of `fw.py` 0.15.4 with its options, from the tool's own help.
- [Video and audio](Video-and-Audio): zoom, morph and loop videos, the AI styling pass, the flash check, music videos.
- [Explorer](Explorer): the browser page, share links and the browser render route and GPU deep zoom.
- [Generative](Generative): flames, L-systems, attractors, IFS, fractal interpolation, terrain.
- [Neighbours and 3D](Neighbours-and-3D): reaction-diffusion, automata, tilings, Kleinian sets, 3D fractals.
- [Recipe format](Recipe-Format): the JSON that redraws a picture.
- [Works with](Works-With): the other plugins it hands files to.
- [FAQ](FAQ): why a dimension reads low, and other questions.
- [Development](Development): tests, layout, how changes land.
