# Revolution Launcher 1.5.0 for Windows x64

**Untested Windows preview.** This version has not been run on a Windows PC. The counts below describe the reference library. Your installation produces its own report.

Download **Revolution-Launcher-Windows-x64.zip** under **Assets** in the [GitHub release](https://github.com/CharmiUwU/revolution-recomp-launcher/releases/tag/v1.5.0). The automatic Source code archives omit the converters. Extract the whole launcher ZIP to a short, writable local NTFS path such as `C:\Games\Revolution`. Keep Runtime and Converters beside Revolution.exe. Start **Revolution.exe** as your normal user.

Use Windows 10 or 11 x64 with SSE4.1 and a graphics driver supporting OpenGL 4.1. Allow over 100 GiB of free space on the launcher drive, plus room for temporary disc and RomFS copies. First setup needs internet for pinned tools, source code and the function map. The launcher includes Python and checks the SHA-256 hashes of tool downloads. The installer runs locally. It does not upload your game files.

First-time audio import fetches the pinned wwiser reader and three event-name lists from their upstream repositories. The original recordings come from your game files.

## Full setup from one folder

1. Gather your original games and trainer exports in a dedicated local folder. Keep each game separate and preserve the filenames inside each RomFS and trainer export. See the example below.
2. Choose **Full setup…** and select the parent folder, such as `D:\Revolution Sources`. Review the selected path and available space, then choose **OK**. Full setup replaces the current source links and rebuilds the game. Your saves stay separate.
3. The launcher identifies the games by their contents, checks for missing sources and sound banks, builds the Wii game, and starts **All content**. Keep the window open. Use **Open log** for the current step or a missing file.
4. Open **View results** after completion. Confirm the trainer count against your exports. If a conversion stopped after the links were saved, choose **All content → Resume import**. This reuses completed caches and repeats the checks. Running **Full setup** again also repeats the disc build.

```text
D:\Revolution Sources\
    Battle Revolution.rvz
    Ultra Sun.3ds
    Black.nds
    Colosseum.iso
    XD.iso
    Legends Z-A\romfs\
    Scarlet\romfs\
    Legends Arceus\romfs\
    Sword\romfs\
    Brilliant Diamond\Data\StreamingAssets\
    Masters EX\
        Pokemon Master Models\
            (numbered costume folders with models and textures)
        Extra actors.ipa
```

The game names in this example are labels. Keep one copy of each game. Put game images directly in the parent folder or one folder below it. A Switch folder may itself be a RomFS or contain a folder named `romfs`. For Brilliant Diamond, select the layout shown above or use a folder containing the entire RomFS. Keep ZIP and IPA trainer exports at the top level or directly inside **Masters EX**. Leave unrelated archives outside the setup folder.

Full setup expects the Wii disc, all nine additional games and at least one readable Masters EX source. An IPA alone may supply just one trainer. To reproduce the reference roster, supply the model collection and the extra actors together.

## Games on separate drives or a smaller installation

- **Wii campaign.** Drag in the European or Australian Wii disc, RPBP01 revision 0. Supported formats include ISO, RVZ, WIA, WBFS, GCZ and CISO. Wait for the title screen check, then choose **Campaign**.
- **Additional content.** Use **Add folders**, **Add files**, or drop a group of originals onto the window. Each row has a menu for changing a source. Select **Check sources only → Check files** for a preliminary check, then choose **All content → Start import**. With no Masters EX sources, this path builds both game modes without custom trainers.
- **Selected imports.** Use **Campaign models**, **Expanded Battles** or **Trainer cards** when only those sources are available. The lists below describe the inputs for each mode.

## Start playing

Choose **Campaign with updated models** or **Expanded Battles**. For a new pair of teams, the game plays through the opening menus in the background to create a separate rental save. Leave the launcher open. The Windows launcher allows up to 30 minutes for this step on slow graphics drivers.

In Expanded Battles, press F6 for Battle Passes and P for trainers. Use the arrows to pick a trainer or costume, Enter to accept and Space to confirm the passes. Use Free Battle, Two-Player Battle and the prepared rental passes.

Keep the original drives connected and leave the installation in place. The launcher uses directory junctions. If you move the installation, choose the original sources again and rebuild.

## Original inputs

**Campaign models** uses all five of these sources. The importer chooses the newest supported model for each form.

- Legends Z-A with the merged update v393216
- Scarlet with the merged 4.0.0 update
- Legends Arceus with the Pokémon and field archives
- Sword with the merged 1.3.2 update, including battle sequences, fields and sound banks
- Ultra Sun as a readable .3ds or .cci image with game code CTR-P-A2AA

**Expanded Battles** and **All content** also need these four games.

- XD Gale of Darkness, US GameCube disc GXXE01
- Colosseum, US GameCube disc GC6E01
- Black, English .nds cartridge IRBO
- Brilliant Diamond 1.3.0, RomFS or the Data folder containing StreamingAssets

Use complete Switch RomFS folders, folders containing romfs, or plain .romfs or romfs.bin filesystem images. Include updates and sound banks together. Encrypted containers and XCI or NSP packages cannot be read. No keys are requested. GameCube ISO and GCM files work directly. RVZ, WIA, GCZ and CISO discs are converted locally.

## Animated Masters EX trainers

Include the original numbered costume folders and textures. Add multiple sources to combine them.

- PMX model folder or ZIP with PNG textures in their original subfolders
- Readable LMD0 actors with KTX textures and materials in a folder or ZIP
- An IPA containing readable BundleActors

The reference set has 1,009 unique PMX trainers and one more actor from the IPA, making 1,010 cards. The count depends on the readable actors in your files. An IPA alone may have only one. No mobile installation or account is needed.

**Found** counts distinct models. **Verified** counts cards from the linked sources that passed the last import. **Trainer cards** builds fitted meshes, hands, portraits, facial animation where supported and Wii stances. Include Sword and Ultra Sun to fit and check the Z-Move and Dynamax motions. If you add those games later, run **All content** again.

**All content** includes the 493 campaign replacements, regular and shiny battle forms, Shadow Lugia, cries, music, stadiums, previews, rental teams and all linked trainer cards. It checks move data from Sword, Scarlet and Ultra Sun. As on Mac, the engine builds the selected matchup's moves, transformations, effects and cameras from those sources when needed.

## Confirm a complete installation

**Check sources only** reads the original games, checks the stadium renderer, opens move scripts and decodes the linked trainer models and textures. It leaves the full conversion for **All content**. Keep the original files connected and wait for the final step to finish.

Choose **View results** after the import to open `.local\game-library\current\Import report.txt`. The report belongs to this set of links. After changing sources, import again to refresh it. The complete reference installation includes the following items.

| Area | Expected result |
| --- | --- |
| Campaign | 493 species and 1,286 model palettes |
| Expanded models | 1,599 form entries in normal and shiny colors, five single-palette Starmobiles and Shadow Lugia |
| Audio | 1,600 cry entries and 142 music tracks |
| Battle Pass editor | 3,985 rentals, 449 stadium previews and 3,102 portraits |
| Masters EX | All linked cards verified, 19 native stance clips per card and 93 checks per trainer rig |
| Opening battle | Two six-member rental passes built in a temporary profile, leaving your teams and saves alone |

Check the trainer line even if both game modes are ready. Trainer totals depend on the exports you supplied. A single readable actor in an IPA produces one card. Add the full model export and run **All content** again for the reference collection. A setup without Masters EX still supports both game modes.

The opening battle is ready to use after verification. Other teams, move effects, cameras and transformations are prepared when you choose that matchup. Leave the source drives connected during play.

## Troubleshooting and saves

- **Repair** means a source needs attention. Reconnect the drive and refresh, or choose a replacement on that row. Forgetting a link leaves the original intact.
- **Open log** shows the latest task. Look in .local\logs for launcher.log, boot.log and play.log. Detailed trainer checks are in .local\masters\import-report.json. Fix the reported file and retry to reuse completed conversions.
- If a download fails, check the connection and Windows curl availability. If the title test fails, check the GPU driver and boot.log. **Verify game** checks the executable and Wii data. **Rebuild** keeps your saves.
- **Back up save** saves the campaign. Keep a separate copy of the whole Player Data folder with the game closed to preserve settings, passes and expanded profiles. Avoid sharing any played installation.
- This development build retains prior Windows builds under .local\installs. Keep the current installation and all junction targets intact.

## Command line

For one-folder setup, run this command from the extracted launcher folder in PowerShell.

```powershell
& '.\Revolution CLI.cmd' full-setup -- 'D:\Revolution Sources'
```

The command immediately starts setup and replaces links once the inputs are accepted. For individual operations, use the following commands.

```powershell
& '.\Revolution CLI.cmd' prepare 'D:\Games\Battle Revolution.rvz'
& '.\Revolution CLI.cmd' library add -- 'D:\Games\Sword\romfs' 'D:\Games\Trainer models'
& '.\Revolution CLI.cmd' library status --quick
& '.\Revolution CLI.cmd' library build check
& '.\Revolution CLI.cmd' library build all
& '.\Revolution CLI.cmd' verify
& '.\Revolution CLI.cmd' play --expanded --fast-start
```

Add each of the listed sources before running the complete checks. Use --help for the other commands. See docs\converter-notices.md and Runtime\LICENSE.txt for tool credits.
