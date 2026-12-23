You need **Python 3.9 or later**, with the NumPy package, to use fractalwright. Its script, `fw.py`, is what the agent runs to render, measure, animate and explain fractals. Pillow and Playwright are optional extras, below.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
python --version
```

On macOS and Linux, try `python3 --version` too. If it prints `Python 3.9` or any later version, skip to [Getting started](Getting-Started). If it prints an older version, or an error such as `'python' is not recognized` or `command not found`, install it below.

## Windows

1. Go to the official download page, <https://www.python.org/downloads/windows/>, and click the newest "Windows installer (64-bit)".
2. Run the downloaded file. On the first screen, tick **Add python.exe to PATH** at the bottom, then click **Install Now**.
3. When it says "Setup was successful", click **Close**.
4. Close the terminal and open a new one, so it sees the new PATH.

If you prefer the command line, Windows 10 and 11 ship with winget, Microsoft's package manager, which installs the same python.org build:

```sh
winget install --id Python.Python.3.14 --exact
```

## macOS

Not tested on macOS; written from the official guide at <https://docs.python.org/3/using/mac.html>, read 2026-12-06.

1. Go to <https://www.python.org/downloads/macos/> and download the newest "macOS 64-bit universal2 installer".
2. Open the `.pkg` file and click through the installer.
3. Open a new Terminal window and use `python3` (macOS has no plain `python` command).

## Linux

These steps are for Debian and Ubuntu.

Most Ubuntu and Debian installs already have Python 3. If not:

```sh
sudo apt update
sudo apt install python3 python3-pip
```

Use `python3` where this wiki writes `python`. Other distributions: not tested; use your package manager's `python3` package.

## Check the install

```sh
python --version
```

```text
Python 3.14.6
```

That is from Windows 11 on 2026-12-06; Ubuntu 26.04 printed `Python 3.14.4` for `python3 --version`. Any 3.9 or later works.

## Add NumPy, and Pillow if you like

NumPy does the rendering. Without it a slow pure Python fallback draws only small pictures. Pillow is optional: `sheet` needs it, and `measure` and `identify` need it to read an image file. Install them with Python's own installer:

```sh
python -m pip install numpy pillow
```

On Ubuntu, `sudo apt install python3-numpy python3-pil` does the same without pip.

## Optional: Playwright for 3D and the browser route

`fw.py 3d render` and `render --route browser` draw on the graphics card through a headless browser. They need Playwright:

```sh
python -m pip install playwright
```

fractalwright uses the Edge or Chrome you already have. Without either, run `python -m playwright install chromium` once.

## Check with doctor

From the plugin folder, `python scripts/fw.py doctor` prints one line per part. On this PC on 2026-12-06 it began:

```text
python      3.14.6                                   required (3.9+)
numpy       2.5.2                                    core: render, measure (pure Python fallback for small renders)
Pillow      12.3.0                                   optional: sheet, and measure and identify on image files (PNG writing is built in)
```

## If something goes wrong

- `'python' is not recognized` (Windows) means Python is not on the PATH. Run the installer again, choose **Modify**, then **Next**, and tick **Add Python to environment variables**. Open a new terminal.
- Typing `python` opens the Microsoft Store: that is a Windows shortcut, not Python. Install from python.org as above, or turn the shortcut off in Settings, Apps, Advanced app settings, App execution aliases.
- `error: externally-managed-environment` from pip on Linux: use `sudo apt install python3-numpy python3-pil` instead.
- More in [Troubleshooting](Troubleshooting).
