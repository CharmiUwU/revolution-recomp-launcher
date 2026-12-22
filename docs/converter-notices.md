# Reader sources and notices

Revolution is an unofficial fan project. The player package includes converter source, mapping tables and import recipes. It requires locally supplied games. Keep the notices and corresponding source with the tools.

- Orre Launcher's GameCube readers and JavaScript modules by Chase Myers retain their license in Converters/orre-trial/src/launcher/LICENSE. The 3DS tools are under src/launcher/scripts/3ds2pkx.
- The GameCube DAT importer and the Wii SDR reader include their licenses at Converters/orre-trial/data/usum/addon/LICENSE and Converters/orre-trial/src/game/tools/pbr2pkx/LICENSE.
- The Switch conversion tools include the ooz decompressor by Powzix, the sse2neon headers, and bcdec. Their source, copyright headers and available license files are under Converters/switch-trial/tools. The GPL version 3 text is included with the SDR reader.
- For expanded imports the installer fetches the [wwiser reader](https://github.com/bnnm/wwiser) and event identifiers from [wwiser-utils](https://github.com/bnnm/wwiser-utils) by bnnm. The pinned revisions and SHA-256 hashes are in revolution.py. The player installs vgmstream and Node separately.
- The local build fetches the pinned pbr-pc-port source, the PAL symbol map and nodtool. Their origins and checksums appear in revolution.py. The base build retains the upstream notice file in its downloaded source tree.
- Model export credits belong with the user's local source files. No trainer packs or audio banks are supplied with the launcher.

The portable edition adjusts converter path resolution, keeps the active data links separate from the tools, and builds native helpers locally.

The Windows ZIP includes CPython 3.12.10 and its original license in Runtime/LICENSE.txt. The Mac launcher icon is generated from launcher/Icon.swift.
