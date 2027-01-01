# dmEdit — releases

[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/mdalacu)

**dmEdit** is a full-screen text editor and file manager for the terminal by
**Dalacu Marius** — [sites.google.com/site/dmsimpleapps](https://sites.google.com/site/dmsimpleapps).

It shows almost any file the way it is meant to be read: source code and
configuration files in 84 languages highlighted, Markdown and HTML
rendered, CSV / XLSX / ODS as tables, DOCX / ODT / EPUB / PDF as
documents, mails, pictures drawn in character cells, archives and disk
images as folders, binaries in a hex editor. Next to the editor: a
two-panel file manager, Git, system usage and logs, a web browser in
text, a proxy, and dmEdit itself in a browser (`dmEdit --serve`). Every
command is in a palette (`Alt+P`); the full manual is built in (`F1`,
*Help > Documentation*, or `dmEdit --help-doc`).

This repository holds the **released binaries** only. dmEdit is
proprietary freeware: free to use, see [LICENSE.txt](LICENSE.txt). The
libraries it is built with are named, with their licences, in
`THIRD-PARTY-NOTICES.txt` of each release from 24.5.0 on.

## Install

| System | How |
|---|---|
| Windows 10 / 11 (x64) | `winget install mdalacu.dmEdit`, or download `dmEdit.exe` from the [latest release](https://github.com/mdalacu/dmEdit-releases/releases/latest). A new version reaches winget some time after it is released here. |
| Linux (x86_64) | download `dmEdit` from the [latest release](https://github.com/mdalacu/dmEdit-releases/releases/latest), `chmod +x dmEdit`; or the `x86_64` AppImage |
| Linux (arm64: Raspberry Pi 4 / 5 with a 64-bit system, ARM servers) | download `dmEdit-linux-arm64` from the [latest release](https://github.com/mdalacu/dmEdit-releases/releases/latest), `chmod +x dmEdit-linux-arm64`; or the `aarch64` AppImage |

Every release lists the SHA-256 of each file.

## Reporting a problem

Open an [issue](https://github.com/mdalacu/dmEdit-releases/issues) with
the dmEdit version (`dmEdit --version`), the system, and what you
did; `dmEdit --paths` shows where dmEdit keeps its files.

## Support dmEdit

dmEdit is free, at home and at work, with nothing kept back. If it saves
you time, you can buy me a coffee. It helps me keep working on it. Thank you!

<a href="https://buymeacoffee.com/mdalacu"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black&style=for-the-badge"></a>
