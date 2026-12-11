[Deutsch](DE-Sicherheit) · [English](EN-Safety) · [Wiki / Home](Home)

# Safety & help

## Safety

> **Important:** The native PY16 console runs cartridge code as ordinary Python code. There is no sandbox.

Cartridges can read, modify or delete files, make network connections and access available devices with the permissions of the user running the console. This also applies to PDF cartridges. The Web Player is not a dedicated security sandbox either.

- Only run trusted cartridges and apps.
- Review unfamiliar code before execution; F6 opens the code editor, F8 loads there without direct execution, and F9 runs code. Also review imported modules and embedded content.
- Do not run PY16 as administrator or root.
- Back up important files and your projects regularly.

## Frequently asked questions

| Problem | Suggested solution |
| --- | --- |
| Python reports `ModuleNotFoundError: py16` | Install `py-16` in the same Python environment used to launch it. |
| No PDF export | Install `py-16[pdf]`. |
| A game does not appear in the BIOS | Check the file format and cartridge directory. |
| A game does not work in the browser | Try the native console; not every cartridge is browser-compatible. |
| A game hangs or an editor is open | Try F12 to return to the BIOS. If the process is blocked, close the window if necessary. |

## Report an issue

Open a [GitHub issue](https://github.com/ProfPlanloz/py16/issues) with your operating system, Python version, PY16 version, reproduction steps and error message. Remove personal data from logs.

The main console is licensed under GPLv3. Games and assets use their respective licenses.

See also: [Inspecting cartridges without execution](EN-Cartridge-Inspection) · [Performance and debugging](EN-Debugging) · [Installation](EN-Installation)
