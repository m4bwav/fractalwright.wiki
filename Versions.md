Current version: **0.2.2** (2026-11-14). `python fw.py --version` prints it. Full history in the [CHANGELOG](https://github.com/m4bwav/fractalwright/blob/main/CHANGELOG.md).

## 0.2.2

- The AI styling pass is off by default for `zoom`, `morph`, `loop` and `audio`. Pass `--ai` to turn it on; `--no-ai` still works. See [Video and audio](Video-and-Audio#the-ai-styling-pass).

Upgrading from 0.2.0 or 0.2.1: scripts that relied on the AI copy being made add `--ai`. Scripts that passed `--no-ai` need no change.

## 0.2.1

- `--ai-prompt`, `--ai-denoise` (default 0.3, checked before rendering) and `--ai-seed` on the video commands; they reach every img2img call and the `_ai.json` recipe.
- `fw.py rd` takes `--palette` and `--video OUT.mp4` with `--frames` and `--fps`. See [Neighbours and 3D](Neighbours-and-3D).

## 0.2.0

First release with the AI styling pass (then on by default), the neighbours (`rd`, `ca`, `tiling`, `kleinian`), Julia deep zoom, the WCAG area flash rule and 3D as a normal route.
