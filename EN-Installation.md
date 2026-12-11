[Deutsch](DE-Installation) · [English](EN-Installation) · [Wiki / Home](Home)

# Installation

## Requirements

Python 3.9 or newer, pip and Pygame (at least 2.5). The native console requires a graphical desktop environment.

## Installation

Recommended for all optional features:

```bash
python -m pip install "py-16[all]"
```

For the basic runtime, `python -m pip install py-16` is sufficient. If the package installation is unavailable, install from source:

```bash
git clone https://github.com/ProfPlanloz/py16.git
cd py16
python -m pip install ".[all]"
```

On Linux/macOS, the Python command may be `python3`. If needed, create a virtual environment (`python -m venv .venv`) and activate it before installation.

## Launch

```bash
python -c "import py16; py16.run()"
```

The console opens the BIOS or loads an existing `boot.p16` after a countdown. Press any key to cancel the countdown.

## Optional packages

| Extra | Feature |
| --- | --- |
| `py-16[fast]` | NumPy acceleration |
| `py-16[pdf]` | PDF export |
| `py-16[covers]` | PDF cover previews |
| `py-16[recording]` | MP4 recording |
| `py-16[all]` | All optional dependencies |

To play compatible games without a local installation, open the [Web Player](https://profplanloz.github.io/py16-web-player/).

For Raspberry Pi and custom hardware see [Raspberry Pi and single-board computers](EN-Raspberry-Pi).

Next: [Playing and controls](EN-Playing).
