New to this? You need [Python and NumPy](Install-Python) to start; the rest is optional. Stuck? See [Troubleshooting](Troubleshooting).

## Install

As a Claude Code plugin:

```sh
claude plugin marketplace add m4bwav/fractalwright
claude plugin install fractalwright@fractalwright
```

Other agents can read `skills/fractalwright/SKILL.md` and run `scripts/fw.py` from a clone.

## Needs

[Python 3.9 or later and NumPy](Install-Python). Pillow is optional: `sheet` needs it, and `measure` and `identify` need it to read an image file. Without NumPy a slow pure Python fallback renders small pictures. [ffmpeg](Install-Ffmpeg) is needed for video and audio. [Playwright](Install-Python#optional-playwright-for-3d-and-the-browser-route) with Edge or Chrome is needed for the explorer's browser route and for 3D. moderngl is reported by `doctor` but not used yet.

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

[Commands](Commands) covers stills and measuring; [Video and audio](Video-and-Audio), [Explorer](Explorer), [Generative](Generative) and [Neighbours and 3D](Neighbours-and-3D) cover the rest.
