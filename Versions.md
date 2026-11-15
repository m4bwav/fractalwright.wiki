Current version: **0.11.0** (2026-11-15). `python fw.py --version` prints it. Full history in the [CHANGELOG](https://github.com/m4bwav/fractalwright/blob/main/CHANGELOG.md).

## 0.11.0

- Explorer: progressive preview from the last orbit while a deep `/orbit` request is pending; stale requests are aborted (see [Explorer](Explorer)).

## 0.10.0

- `fw.py 3d mesh -o x.3mf --colors N --palette ...`: multi-colour 3MF coloured by the orbit trap (see [Neighbours and 3D](Neighbours-and-3D#multi-colour-3mf)).

## 0.9.0

- `fw.py 3d mesh --wall-mm X`: thickens thin parts to X mm walls (see [Neighbours and 3D](Neighbours-and-3D#printable-mesh)).

Upgrading from 0.8.0: nothing changes unless the new flags are used.

## 0.8.0

- `fw.py 3d render` and `3d recipe` with a formula path trace by default at 256 samples. `--pt 0` gives the shadow and ao look; recipe files keep their own setting.

Upgrading from 0.7.x or earlier: 3D renders from a formula look different and take longer. Pass `--pt 0` to get the old look.

## 0.7.0

- Icon attractor presets checked against *Symmetry in Chaos*; four added: icon-halloween, icon-clam, icon-streamers, icon-flower.
- New flows: chen, lu, multiscroll.
- `kleinian grandma --method dfs|random`, depth-first by default.
- `render --deep --series`: opt-in series approximation for Mandelbrot perturbation.
- Explorer: rotation control (`[` and `]`), stop palettes in the share hash (`ps=`).

Upgrading: `kleinian grandma` images change, since DFS is the new default; pass `--method random` for the old sampling.

## 0.6.0

- `fw.py 3d mesh`: printable STL from a 3D formula (see [Neighbours and 3D](Neighbours-and-3D#printable-mesh)).
- flashcheck's area rule counts only cells that flash together, and the verdict line names the failed rule. Some videos that failed before on moving detail now pass.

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
