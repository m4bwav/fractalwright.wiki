## Install

As a Claude Code plugin:

```sh
claude plugin marketplace add m4bwav/fractalwright
claude plugin install fractalwright@fractalwright
```

Other agents can read `skills/fractalwright/SKILL.md` and run `scripts/fw.py` from a clone.

## Needs

Python 3.9 or later and NumPy. Pillow is optional and lets `measure` read image files. Without NumPy a slow pure Python fallback renders small pictures. moderngl, Playwright and ffmpeg are reported by `doctor` but are not used yet.

## Check the setup

```sh
python scripts/fw.py doctor
```

It prints one line per dependency: the version found, or `missing`, and what it is for.

## First render

```sh
python scripts/fw.py render seahorse -o seahorse.png --size 640x360
```

```text
wrote seahorse.png and seahorse.json
```

`seahorse.json` is the recipe. Render it again and you get the same pixels; see [Recipe format](Recipe-Format).

## Next

[Commands](Commands) lists the rest: `explain`, `measure`, `identify`, `palette`.
