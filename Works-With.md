Every partner is optional and every pairing goes through files on disk.

| Plugin | What flows |
|---|---|
| comfyui-gen (private) | fractalwright hands over the exact render, a depth or edge pass and the licence class; comfyui-gen runs the AI pass (restyle, upscale, video) on a local ComfyUI. |
| [threewright](https://github.com/m4bwav/threewright) | Formula, view and palette from a recipe become three.js or WebGL shaders and 3D fractals in the browser. |
| [musicwright](https://github.com/m4bwav/musicwright) | `mw.py` measures loudness, onsets and bands; fractalwright maps them to zoom speed, colour cycling and parameters. |
| [cinewright](https://github.com/m4bwav/cinewright) | Zoom and morph frames go there for encoding, delivery and use as film shots. |
| [artwright](https://github.com/m4bwav/artwright) | Judges and critiques renders and ranks palettes or views blind. |
| [polywright](https://github.com/m4bwav/polywright) | Heightmaps and 3D fractals become meshes and terrain; polywright-print makes printable solids. |
| [pixelwright](https://github.com/m4bwav/pixelwright) | A render snapped to a grid and a small palette becomes pixel-art tiles or sprites. |
| [askwright](https://github.com/m4bwav/askwright) | Views, palettes and takes go on a local decision page when a person has to choose. |
| [everscout](https://github.com/m4bwav/everscout) | The `fractal-art` beat brings in new tools, techniques and threads for refreshes. |
| [readwright](https://github.com/m4bwav/readwright) | Reads fractal books a chapter at a time, to check formulas against the source. |
| [chartwright](https://github.com/m4bwav/chartwright) | Plots the log-log box counts behind a dimension, so the fit range can be seen. |

`audio` calls musicwright's `mw.py envelopes` when an installed musicwright has it, and the AI styling pass talks to a local ComfyUI directly. The other hand-overs go through files (PNG, mp4, recipe JSON, `measure --json`) that an agent passes on.
