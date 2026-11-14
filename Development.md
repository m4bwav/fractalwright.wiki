## Layout

- `scripts/fw.py`: the whole CLI, one file.
- `skills/fractalwright/SKILL.md`: the hub skill agents read.
- `references/`: research notes by topic (escape time, deep zoom, IFS, L-systems, noise, 3D, measuring, audio visuals, AI models, prior art), each with dated sources.
- `tests/test_fw.py`: proof bars: determinism, symmetry, dimensions of known shapes, Mandelbrot area.
- `CODEMAP.md`: where each function lives.
- Evergreen files at the root (`evergreen.json`, `RESEARCH.md`, `LEARNINGS.md`, `TESTS.md`) keep the research on a refresh schedule.

## Tests

```sh
python -m pytest -q tests
```

On 2026-11-14 all 30 tests passed in about 53 seconds. Measured errors per test are logged in `TESTS.md`.

## Changes

Work happens on a branch per change and merges into `main`. The licence is MIT; `SECURITY.md` says how to report a security problem.
