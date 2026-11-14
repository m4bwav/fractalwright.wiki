Every video command writes the exact frames in `<out>_frames/`, an H.264 mp4 (yuv420p, CRF 18) and `<out>.json` with an `animation` block (keyframes, fps, duration). All take `--size WxH` (even numbers for H.264), `--fps` and `--duration`. They need ffmpeg. Every video is flash checked before it is reported.

## zoom

Exponential width from the recipe's width (or `--from-width`) to `--to-width`, with an eased centre move when `--to-centre re,im` is given.

```sh
python fw.py zoom seahorse --to-width 0.001 -o zoom.mp4 --size 160x90 --fps 12 --duration 1
```

```text
wrote zoom.mp4, zoom.json and 12 frames
note: AI styling: no ComfyUI host reachable, exact video kept
flashcheck: 1 swings/s (limit 3) pass
```

## morph

Moves a parameter along keyframes: the Julia `c` by default, another one with `--vary`.

```sh
python fw.py morph julia-rabbit --path "-0.12,0.75;-0.8,0.156" -o morph.mp4 --size 160x90 --fps 12 --duration 1
```

```text
wrote morph.mp4, morph.json and 12 frames
note: AI styling: no ComfyUI host reachable, exact video kept
flashcheck: 2 swings/s (limit 3) pass
```

## loop

A closed path (`--circle re,im,r`, optional `--phase`) whose last frame wraps to the first, so the video loops without a seam.

```sh
python fw.py loop julia-rabbit --circle 0,0,0.7885 -o loop.mp4 --size 160x90 --fps 12 --duration 1 --no-ai
```

```text
wrote loop.mp4, loop.json and 12 frames
note: AI styling off (--no-ai): exact video
flashcheck: 2 swings/s (limit 3) pass
```

## The AI styling pass

On by default for `zoom`, `morph`, `loop` and `audio`; `--no-ai` turns it off. When a ComfyUI host in `FW_COMFY_HOSTS` answers (default the local ports 8188 and 8199), each exact frame goes through Z-Image Turbo img2img (Apache 2.0) at denoise 0.3 with one fixed seed. The added texture is smoothed over time so it does not flicker, and the result is written as `<out>_ai.mp4`, `<out>_ai_frames/` and `<out>_ai.json`, marked `interpreted` with the model, licence, denoise, seed and flicker.

The exact frames and video are always kept. With no host the run stays exact and says so (the runs above set `FW_COMFY_HOSTS=""`). A host error records `ai_pass.status: failed` and keeps the exact video. A busy GPU is waited on in its queue for up to `FW_AI_TIMEOUT_S` seconds (default 1800).

## flashcheck

Runs alone on a video or a frame folder; the video commands run it for you. It applies the WCAG 2.x general flash and red flash thresholds: the frame is cut into a grid of cells, and the cells that flash more than 3 times a second must cover no more than 25% of any box a third of the screen wide and high (341x256 at 1024x768). A small blinking region passes; a full-screen strobe fails. It exits 4 on a failure.

```sh
python fw.py flashcheck zoom.mp4
```

```text
frames: 12
fps: 12.0000
swings: 2
max_swings_per_s: 2
limit_per_s: 3
luminance_range: [0.274, 0.455]
general_flash_area: 0.0989
red_flash_area: 0.0000
area_limit: 0.2500
max_cell_flashes_per_s: 4.0000
pass: True
```

A last `method:` line names the rule. `max_swings_per_s` is the older whole-frame count, kept for reference; `pass` comes from the two area rules. A video that fails is reported, not shipped.

## audio

A music video from a song. Envelopes (bands, loudness, onsets, beats, chroma) come from musicwright's `mw.py envelopes` when an installed musicwright has it, else from a built-in NumPy fallback, and the recipe says which. Bass swells the Julia `c` and pulses the zoom, beats kick it (at most about 3 a second), mids drift the colour, chroma sets the hue, treble the palette density, and loudness drives `mandel-dive`'s zoom travel. Nothing moves in silence.

Options: `--preset julia-pulse|mandel-dive`, `--recipe R`, `--size`, `--fps`, `--duration`, `--intensity 0.6`, `--route auto|browser|numpy`, and the AI pass flags. Frames pass a flash limiter, then `flashcheck` (exit 4 on a failure), and ffmpeg muxes the song cut to the frame count. MP3 is refused unless `--allow-mp3`.

```sh
python fw.py audio song.wav -o song.mp4 --size 160x90 --fps 12 --duration 2 --route numpy --no-ai
```

<!-- outputs: skip (the envelopes note names a local musicwright path; shortened here) -->
```text
wrote song.mp4, song.json and 24 frames
note: envelopes: musicwright at <path>/mw.py has no usable envelopes command (...); internal fallback
note: route: numpy
note: AI styling off (--no-ai): exact video
flash limiter damped 0 frames; flashcheck: 1 swings/s (limit 3) pass
```

`song.wav` here is a two-second test tone. `fw.py serve` also serves a live page at `/audio` (a file or the microphone, the same mappings and a flash limiter, behind a photosensitivity warning); see [Explorer](Explorer).
