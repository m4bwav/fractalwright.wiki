Errors a missing or wrong prerequisite gives, and their fixes. Run `python scripts/fw.py doctor` first: it lists each part and what it is for.

## Python and NumPy

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **Renders are very slow, or refuse large sizes.** NumPy is missing and the pure Python fallback is running. Install it ([Install Python](Install-Python#add-numpy-and-pillow-if-you-like)) with the same `python` that runs `fw.py`.

## Playwright

- **`fw.py 3d` says it needs the playwright route.** Install Playwright ([the optional section](Install-Python#optional-playwright-for-3d-and-the-browser-route)). 3D has no NumPy fallback.
- **`Executable doesn't exist` from Playwright.** No browser was found. Install Edge or Chrome, or run `python -m playwright install chromium`.

## ffmpeg

- **`zoom`, `morph`, `loop` or `audio` stop with ffmpeg `missing`.** See [Install ffmpeg](Install-Ffmpeg), then open a new terminal.
