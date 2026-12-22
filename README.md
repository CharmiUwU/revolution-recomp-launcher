# Revolution Launcher

Install Pokémon Battle Revolution from your own PAL Wii disc image on Mac or Windows. Play the campaign or use **Full Setup** to build the expanded library from your own game files.

**Version 1.5.0 · Untested preview** &nbsp; [Release notes](https://github.com/CharmiUwU/revolution-recomp-launcher/releases/tag/v1.5.0) · [SHA-256 checksums](SHA256SUMS.txt)

| Download | Requirements | Setup guide |
| --- | --- | --- |
| [**Mac · Apple silicon**](https://github.com/CharmiUwU/revolution-recomp-launcher/releases/download/v1.5.0/Revolution-Launcher-Apple-Silicon.zip) | macOS 14 or newer, writable local APFS folder | [Mac installation](docs/game-library.md) |
| [**Windows · x64**](https://github.com/CharmiUwU/revolution-recomp-launcher/releases/download/v1.5.0/Revolution-Launcher-Windows-x64.zip) | Windows 10 or 11, NTFS, SSE4.1 and OpenGL 4.1 | [Windows installation](docs/windows.md) |

Download the ZIP for your platform and extract the entire folder. The green **Code** button and GitHub’s automatic source archives contain only this download page, documentation and checksums.

## First launch

- **Mac** — Open `Set Up Tools.command`, then `Launch Revolution.command`. The launcher is ad hoc signed. Follow the [Mac guide](docs/game-library.md#first-launch) for the initial tool installation.
- **Windows** — Extract to a short path such as `C:\Games\Revolution` and open `Revolution.exe`. Keep the Runtime and Converters folders alongside the executable.

For **the campaign**, select the European or Australian Wii disc, game ID `RPBP01`, revision 0. The launcher builds the game locally.

For **Full Setup**, put the disc, [nine additional games](docs/game-library.md#which-files-to-select) and [Masters EX trainer exports](docs/game-library.md#include-the-masters-ex-trainers) in one dedicated folder. Choose **Full Setup** and select that folder. See the [Mac folder example](docs/game-library.md#full-setup-from-one-folder) or the [Windows folder example](docs/windows.md#full-setup-from-one-folder). To import games from separate drives, add them individually and select **All content**.

Allow over 100 GiB of working space for a full import, plus room for temporary copies. First setup downloads tools and build dependencies. Keep the original files connected during import and play. If conversion stops after the sources are linked, use **All content → Resume Import**.

## What the downloads contain

The launchers include setup and conversion code, file identifiers and import instructions. Players supply the original games, readable updated RomFS data where required, and trainer models with their textures. An IPA by itself may contain only one trainer.

This is an unofficial fan project. No game images, keys, prebuilt game, artwork from the games, audio recordings, models, animation files, trainer packs or saves are supplied. Keep your installed folder private. It contains your own paths, saves and imported game data.

Both packages are untested previews. Installation, full conversion and gameplay have not been verified for this release. See [component notices](docs/converter-notices.md) for the tools used by the launcher.
