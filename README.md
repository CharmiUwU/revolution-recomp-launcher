<h1 align="center"><img src="docs/images/revolution.svg" alt="Revolution Launcher" width="100%"></h1>

<p align="center">
  <strong>Play Pokémon Battle Revolution on Mac or Windows using your own PAL Wii disc image.</strong><br>
  Start with the original campaign or build two custom teams for Expanded Battles.
</p>

<p align="center">
  <a href="https://github.com/CharmiUwU/revolution-recomp-launcher/releases/tag/v1.6.2"><strong>v1.6.2</strong></a> ·
  <a href="SHA256SUMS.txt">Checksums</a> ·
  <a href="#choose-your-setup">Setup</a> ·
  <a href="#your-first-expanded-battle">First battle</a>
</p>

<table>
  <tr>
    <th width="50%"><a href="https://github.com/CharmiUwU/revolution-recomp-launcher/releases/download/v1.6.2/Revolution-Launcher-Apple-Silicon.zip">↓ Mac ZIP</a><br><sub>Apple silicon · 4.4 MiB</sub></th>
    <th width="50%"><a href="https://github.com/CharmiUwU/revolution-recomp-launcher/releases/download/v1.6.2/Revolution-Launcher-Windows-x64.zip">↓ Windows ZIP</a><br><sub>x64 preview · 14.2 MiB</sub></th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a href="docs/images/mac-library.webp"><img src="docs/images/mac-library.webp" alt="Mac Game Library with Full Setup at the top right and Choose Disc in the base game row" width="100%"></a>
      <a href="docs/game-library.md">Mac guide →</a>
    </td>
    <td align="center" valign="top">
      <a href="docs/images/windows-library.webp"><img src="docs/images/windows-library.webp" alt="Windows launcher with Full setup at the top, the game list on the left and import options on the right" width="100%"></a>
      <a href="docs/windows.md">Windows guide →</a>
    </td>
  </tr>
</table>

<sub>Open either screenshot for a closer look. The Windows interface was captured under Wine.</sub>

**Download and extract the entire launcher ZIP.** GitHub’s automatic source archives contain documentation only.

- **Mac** · On macOS 14 or later, extract to a writable APFS folder. Open `Set Up Tools.command`, then `Launch Revolution.command`. The app is ad hoc signed.
- **Windows** · On Windows 10 or 11, extract to a local NTFS folder such as `C:\Games\Revolution`. Open `Revolution.exe` with `Runtime` and `Converters` alongside it. Requires SSE4.1 and OpenGL 4.1.

> **Mac** · Version 1.6.2 was tested in Expanded double battles at four imported stadiums. The full import was last run from an empty folder with 1.6.0, and the import code has not changed since. Other Macs and a full campaign playthrough have not been tested.
>
> **Windows preview** · This version has not been run on a Windows PC. Please report what you find.

## Choose your setup

| What you want to play | What to choose | Files you supply |
| --- | --- | --- |
| Original campaign | **Choose Disc** on Mac or **Add files** on Windows | European or Australian Wii disc, `RPBP01` revision 0 |
| Campaign with updated models for all 493 original species | **Campaign models** | Wii disc and [five model sources](docs/game-library.md#which-files-to-select) |
| Custom teams, stadiums and moves | **Expanded Battles** | Wii disc and [nine additional games](docs/windows.md#original-inputs) |
| Both modes with animated trainer cards | **Full Setup** | All ten games plus a [Masters EX model export with textures](docs/game-library.md#include-the-masters-ex-trainers) |

### Full Setup from one folder

1. Put each game and trainer export in a dedicated parent folder. Keep the files inside each RomFS and model export together. See the [Mac folder example](docs/game-library.md#full-setup-from-one-folder) or [Windows folder example](docs/windows.md#full-setup-from-one-folder).
2. Choose **Full Setup**, select the parent folder and review the available space. Allow **over 100 GiB** plus space for temporary copies. The first setup needs internet for tools and dependencies.
3. Keep the originals connected. When the import finishes, open **View Results** to review your trainer count and opening teams.

<details>
<summary><strong>See all nine game sources and what each one adds</strong></summary>

The Mac Library lists the supported versions and formats. Switch games need complete, readable RomFS data with the required updates and sound banks. For trainers, include the full model export. An IPA alone can contain just one actor.

[![Full Mac source list showing the five Switch games, Ultra Sun, both GameCube discs, Black and the separate Masters EX trainer row](docs/images/mac-sources.webp)](docs/images/mac-sources.webp)

</details>

<details>
<summary><strong>Using several drives or resuming an import?</strong></summary>

Use **Add Games** on Mac or **Add files** and **Add folders** on Windows. Select **Check sources only** to review the links. Choose **All content → Start Import** for both game modes and any linked trainers. This route also works without Masters EX.

If conversion stops after linking, reconnect the drives and choose **All content → Resume Import**. The launcher reuses completed conversions. Running **Full Setup** again rebuilds the Wii game and replaces the source links.

</details>

## Your first expanded battle

Expanded Battles uses a separate save. Ultra Sun supplies Mega Evolution and Z-Moves. Sword supplies Dynamax, Gigantamax and Galar stadiums. The launcher prepares each matchup from your original files, so a new team can take a few minutes to load.

1. Open **Expanded Battles** and press <kbd>F6</kbd> to edit your Battle Passes.
2. If you imported trainer cards, press <kbd>P</kbd> to choose a trainer. Use the arrow keys to choose a costume or switch sides, <kbd>Enter</kbd> to accept and <kbd>Space</kbd> to confirm your passes.
3. Choose **Free Battle → Two-Player Battle** and select the prepared rental passes.

### Display and controls on Mac

| Graphics settings | Keyboard and controllers |
| :--- | :--- |
| [![Mac Settings showing resolution, widescreen, vertical sync, filtering and anti-aliasing](docs/images/mac-settings.webp)](docs/images/mac-settings.webp) | [![Mac Controls mapping Wii Remote inputs to the mouse, keyboard and controller, with game shortcuts](docs/images/mac-controls.webp)](docs/images/mac-controls.webp) |
| Choose a graphics preset or set the resolution and filtering individually. Press <kbd>F1</kbd> for settings during play. | Aim with the mouse or right stick. Hold <kbd>Shift</kbd> for precision and press <kbd>F12</kbd> to capture a screenshot. |

## Files and saves

The ZIPs include launcher and conversion code, file identifiers and import instructions. You supply the games and trainer exports. **Keep your installed folder private.** It contains your local paths, saves and imported game data.

[Mac recovery](docs/game-library.md#how-to-recover) · [Windows troubleshooting and saves](docs/windows.md#troubleshooting-and-saves) · [Component notices](docs/converter-notices.md)

This is an unofficial fan project. No ROMs, keys, prebuilt game, game artwork, audio recordings, models, animations, trainer packs or saves are distributed.
