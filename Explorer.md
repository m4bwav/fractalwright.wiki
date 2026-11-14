## serve

<!-- snippets: skip (starts a server; not run by the verification script) -->
```sh
python fw.py serve --port 8765 --out-dir out --open
```

A WebGL2 explorer on 127.0.0.1 only; any other host is refused. Drag to pan, wheel or pinch to zoom, shift-click to pick a Julia `c`. Formula, iterations and a cosine palette sit in the side panel. The URL hash holds the whole view, so the address is a share link. A precision box warns when float32 nears its limit. **Render exact** asks the server for a NumPy (or perturbation) PNG of the same view, and **Export** writes a recipe JSON to the out folder. `/audio` is the live audio page described in [Video and audio](Video-and-Audio#audio).

## export

The same export from the command line, from a share URL or its hash:

```sh
python fw.py export "#f=mandelbrot&cx=-0.75&cy=0&w=3&it=200" -o shared.json
```

```text
wrote shared.json
```

The hash needs `f=` set to one of mandelbrot, julia, burning-ship, tricorn or multibrot.

## render --route browser

Renders with headless Edge (or Chrome) through Playwright and the explorer's shader:

```sh
python fw.py render julia-rabbit -o rabbit_b.png --size 160x90 --route browser
```

```text
wrote rabbit_b.png and rabbit_b.json (browser route)
```

The browser computes in float32. Views too deep for it (width under 1e-3 of the coordinate, or a pixel under 1e-6 of it) go to NumPy with a note. The Burning Ship is the least exact family in float32.
