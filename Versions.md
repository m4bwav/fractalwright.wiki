Current version: **0.5.1** (2026-11-14). `python fw.py --version` prints it. Full history in the [CHANGELOG](https://github.com/m4bwav/fractalwright/blob/main/CHANGELOG.md).

## 0.5.1

- Agent-facing only: the skill text is shorter (route, AI and audio detail moved to `references/13-route-details.md`) and the value evals were fixed. No command changes.

## 0.5.0

- GPU deep deltas are double-float by default: 0.1-1% escape-count mismatches against the CPU route instead of 3.5-19%, for a little more time. `--gpu-precision float32` keeps the 0.3.0 shader. See [Explorer](Explorer#gpu-deep-zoom-render---route-browser).
- `fw.py serve` zooms past float32: the page asks the loopback `POST /orbit` endpoint for the reference orbit and draws it on the GPU.

Upgrading from 0.3.x or 0.4.0: GPU deep renders change slightly (more exact). Pass `--gpu-precision float32` to reproduce the old pixels.

## 0.4.0

- `fw.py 3d render --pt N` path traces, with `--bounces` and `--seed`. See [Neighbours and 3D](Neighbours-and-3D#path-tracing).

## 0.3.0

- `render --route browser` and `zoom --route browser` run perturbation on the GPU for deep views (`--deep`, width under 1e-12, or too deep for float32), down to width 1e-60. Before this, such views fell back to NumPy.
- `fw.py rd --size 64` means 64x64; a bad size gives a usage message.

Upgrading from 0.2.x: browser-route renders of deep Mandelbrot and Julia views now come from the GPU, not NumPy, and differ on a small share of boundary pixels. Drop `--route browser` for the CPU result.

## 0.2.2

- The AI styling pass is off by default for `zoom`, `morph`, `loop` and `audio`. Pass `--ai` to turn it on; `--no-ai` still works. See [Video and audio](Video-and-Audio#the-ai-styling-pass).

Upgrading from 0.2.0 or 0.2.1: scripts that relied on the AI copy being made add `--ai`. Scripts that passed `--no-ai` need no change.

## 0.2.1

- `--ai-prompt`, `--ai-denoise` (default 0.3, checked before rendering) and `--ai-seed` on the video commands; they reach every img2img call and the `_ai.json` recipe.
- `fw.py rd` takes `--palette` and `--video OUT.mp4` with `--frames` and `--fps`. See [Neighbours and 3D](Neighbours-and-3D).

## 0.2.0

First release with the AI styling pass (then on by default), the neighbours (`rd`, `ca`, `tiling`, `kleinian`), Julia deep zoom, the WCAG area flash rule and 3D as a normal route.
