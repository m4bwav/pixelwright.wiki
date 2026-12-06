Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `pxw.py` starts.** The Python is older than 3.9. Install a newer one.

## Packages

- **`doctor` prints `"ok": false` and `"missing": "No module named 'numpy'"`** (or `'PIL'`). Run `python -m pip install numpy pillow` with the same `python` the agent uses ([Install Python](Install-Python#add-numpy-and-pillow)).
- **Installed the packages but `doctor` still says missing.** You have two Pythons, and pip installed into the other one. `python -m pip` always installs into the `python` you name, so run both with the same command.
- **`error: externally-managed-environment`** from pip on Linux. Install from the distribution instead: `sudo apt install python3-numpy python3-pil`.
- **`No module named 'tifffile'`** from the `model_rotate` effect only. Run `python -m pip install tifffile`.

## The plugin

- **The skills never fire.** Check the plugin is installed and enabled: in Claude Code, `/plugin` lists it. Other agents must be pointed at the `skills/` folder ([Getting started](Getting-Started)).
