<h1 align="center">Ren Py 8 - Visual Novel Scripting Engine on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-7e57c2?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Ren Py 8 - visual novel engine, branching narrative, Python scripting, dialogue language</i></p>

<p align="center"><img src="./assets/cover.png" alt="Ren Py 8 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🔧 Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://woods6205.github.io/ren-py-8/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a save game compatibility checker that flags scripts referencing removed Python 2 syntax before a build starts.
* Fixed a crash in the dialogue history screen when a line contained inline ruby text combined with a custom text tag.
* Improved the image prediction pass so layered character sprites preload one screen earlier, reducing first-frame stalls.
* Updated the bundled Python runtime to 3.12.7 and rebuilt the Windows launcher with a 64-bit only toolchain.
* Removed the legacy `renpy.transition` alias from the default script template and replaced it with the current syntax.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 8.4.2 | 2026-02-18 | Save compatibility checker, ruby text crash fix, Python 3.12.7 runtime |
| 8.4.1 | 2026-01-27 | Sprite preload timing, launcher DPI fix, archive repack speedup |
| 8.4.0 | 2025-12-09 | New script language features, layered image editor, theme picker |
| 8.3.6 | 2025-10-21 | Save file repair tool, voice sync fix, accessibility labels |
| 8.3.5 | 2025-09-30 | Dialogue spacing fix, build archive naming, translation import update |

## Core features

* Write branching narrative in a dedicated dialogue language that mixes directly with Python blocks in `.rpy` script files.
* Build dictionary-based persistent state for variables, flags, and unlockables that survive across playthroughs.
* Package Windows builds into distributable archives with a single launcher command, handling asset compression automatically.
* Render layered character sprites with composite images, per-layer expressions, and conditional attribute display.
* Rewind through dialogue history with a rollback system that restores screen state, variables, and audio position.
* Translate scripts through generated translation files with a built-in editor for line-by-line review.
* Choose from built-in GUI templates, or restyle screens through the editable `screens.rpy` and `gui.rpy` files.
* Handle voices, music channels, sound effects, and timed audio transitions through named audio channels.

## Migration from previous versions

Ren Py 8 drops Python 2 support entirely, so any script still using Python 2 print statements, `unicode()` calls, or old `xrange` loops will fail to compile. The default script templates changed in 8.4.0: the starter `script.rpy` no longer uses the removed `renpy.transition` alias, and the bundled launcher now stores project preferences in `%APPDATA%` instead of the install directory. Save files written by Ren Py 7 still load, but persistent data migrates on first launch and cannot be read back by older versions.

Upgrade by running the 8.4.2 installer over your existing installation, then launch the Ren Py 8 launcher and use the **Migrate** option on each project in the project list. Before the first launch after upgrading, copy the `~/.renpy` or `%APPDATA%/RenPy` save directory to a backup folder, and confirm any editor imports in `options.rpy` still point at valid paths. Run the script checker from the launcher once per project before building.

## FAQ
​
### How does Ren Py 8 handle saved games from earlier projects?
Save files store the script version they were created with. When a project's script changes, Ren Py offers to repair saves by replaying from the last unchanged point, so players keep their progress across updates.

### Can Ren Py 8 combine dialogue scripts with regular Python files?
Yes. `.rpy` files can contain both dialogue and Python blocks, and you can add plain `.py` modules next to them for reusable logic that the dialogue language calls directly.

### What happens to removed Python 2 syntax in old projects?
The launcher's script checker reports each removed call with file and line before a build runs. Projects must be updated to Python 3 syntax and rebuild their rpyc files before packaging.

### Does Ren Py 8 still build Android and web versions?
The launcher can target Android from the same project tree. Web builds require the separate web build distribution, which is downloaded from the launcher's SDK setup screen.

## Notes

Ren Py is an open-source project maintained by the Ren Py development community and distributed under its own license. Ren Py 8 bundles Python, which is covered by the Python Software Foundation license included in the SDK folder.

<!-- m:e8a9e11ef3 -->

