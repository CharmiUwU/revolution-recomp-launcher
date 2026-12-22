# Revolution Launcher 1.5.0 for Apple silicon

**Untested preview.** Download **Revolution-Launcher-Apple-Silicon.zip** under **Assets** in the [GitHub release](https://github.com/CharmiUwU/revolution-recomp-launcher/releases/tag/v1.5.0). GitHub’s automatic source archives omit the converters. Supply your own original games and trainer exports.

## First launch

1. Use an Apple silicon Mac with macOS 14 or later. Extract the entire ZIP to a writable local APFS folder. Keep Revolution.app, Converters, arena, scripts and the other files together. Avoid cloud-only folders. For a full library, allow over 100 GiB on the launcher drive plus room to expand compressed discs and plain RomFS images.
2. Open **Set Up Tools.command**. It checks for Xcode Command Line Tools and offers to install missing dependencies with Homebrew. If it asks you to install the command line tools or [Homebrew](https://brew.sh/), finish that installation and run **Set Up Tools.command** again. Internet is required for the first setup. Your game files stay local.
3. Open **Launch Revolution.command**. A new installation opens **Library**. Press **⌘L** to return there later. The supplied app is ad hoc signed. You can also build it locally by running `./scripts/build-launcher.sh` from the extracted folder.

First-time audio import fetches the pinned wwiser reader and three event-name lists from their upstream repositories. The original recordings come from your game files.

## Full setup from one folder

1. Gather your PAL Wii disc, all nine additional games and at least one readable Masters EX trainer export in a dedicated folder. Keep it separate from the launcher. Use the example below and check the supported versions under **Which files to select**.
2. Choose **Full Setup…** in **Library** or press **⇧⌘O**. Select the parent folder, such as `Revolution Sources`, and click **Use This Folder**. Review the path and available space, then click **Start Full Setup**.
3. The launcher identifies each game by its contents and checks the required sources and sound banks. It builds the Wii game, replaces the source links and starts **All content** automatically. Saves stay separate. Keep the window open and the source drives connected during conversion and play.
4. Choose **View Results** to see the installed counts and opening teams. If conversion stops after linking, reopen **Library** and choose **All content → Resume Import** to reuse completed conversions. Running **Full Setup** again repeats the Wii build.

```text
Revolution Sources/
    Battle Revolution.rvz
    Ultra Sun.3ds
    Black.nds
    Colosseum.iso
    XD.iso
    Legends Z-A/romfs/
    Scarlet/romfs/
    Legends Arceus/romfs/
    Sword/romfs/
    Brilliant Diamond/Data/StreamingAssets/
    Masters EX/
        Pokemon Master Models/
            (numbered costume folders with models and textures)
        Extra actors.ipa
```

Use one copy of each game. Game image files can sit at the top level or one folder down. Keep filenames inside each RomFS and trainer export intact. Place trainer ZIPs and IPAs directly in the parent folder or inside **Masters EX**. Leave unrelated archives outside the setup folder. An IPA alone may contain just one actor. For the complete reference roster, include the model collection and the extra actors together.

## Games on separate drives or a smaller installation

- For the Wii campaign alone, use **Choose Disc**. Supply Pokémon Battle Revolution for Europe or Australia, RPBP01 revision 0. Supported formats include ISO, RVZ, WIA, WBFS, GCZ and CISO. Wait for the title screen check, then choose **Play**.
- To link games individually, choose **Add Games…**, use **Choose…** on a row, or drop files and folders onto **Library**. You can add multiple trainer sources. If any input fails identification, the launcher discards that group of new links.
- To review the sources first, select **Check sources only → Check Files**. For a smaller import, choose **Campaign models**, **Expanded Battles** or **Trainer cards**. **All content → Start Import** builds both game modes and any linked trainers. In this mode, Masters EX is optional.

Open **Expanded Battles** and press **F6** to edit your passes. Press **P** for trainers. Choose **Free Battle → Two-Player Battle** with the prepared rental passes. The campaign uses its own save.

## Which files to select

**Campaign models** uses these five sources. The importer chooses the newest available model separately for each form, from Legends Z-A through Ultra Sun.

- **Legends Z-A** — merged update v393216. The tested archive index starts with SHA-256 d1beb3763dea.
- **Scarlet** — merged 4.0.0 update. The tested archive index starts with aff6097d82c8.
- **Legends Arceus** — RomFS containing bin/archive/pokemon and bin/archive/field.
- **Sword** — merged 1.3.2 update with models, move sequences, fields and sound banks.
- **Ultra Sun** — a readable, unencrypted .3ds or .cci image with game code CTR-P-A2AA.

**Expanded Battles** and **All content** use those five plus the following four games.

- **XD • Gale of Darkness** — US GameCube disc GXXE01.
- **Colosseum** — US GameCube disc GC6E01.
- **Black** — English .nds cartridge IRBO.
- **Brilliant Diamond** — version 1.3.0 RomFS, or the Data directory containing StreamingAssets.

For Switch, select a complete extracted RomFS folder, the folder containing romfs, or a plain .romfs or romfs.bin filesystem image. Keep updated data and sound banks together. The launcher reads unprotected files. It cannot open encrypted containers, XCI or NSP packages. No keys are requested. The GameCube reader accepts ISO and GCM directly. RVZ, WIA, GCZ and CISO discs are converted locally with the same pinned disc tool used by the Wii installer.

## Include the Masters EX trainers

Select multiple trainer files in the Masters EX row or drop them with the other games. Keep the numbered costume directories intact. Each of these sources can be added separately.

- A PMX model folder or ZIP with the corresponding PNG textures, including any texture subfolders. The importer uses one pose per costume, preferring T-pose over A-pose.
- Readable LMD0 actors in a folder or ZIP with their KTX textures and materials.
- An IPA containing readable BundleActors. Only those bundled actors are imported. No app execution, account or PlayCover is required.

The reference collection has **1,010 cards**. Its model export contributes **1,009** and its IPA contributes one additional Red. Another export may have a different count. An IPA alone can contain just one actor. Keep both sources linked when reproducing the complete set. Console ROMs do not contain the mobile trainers.

Use **Manage → Add Sources** to extend the list, or **Replace Sources** to choose a new list in one operation. Repeating an import keeps previous card IDs and skips duplicate costume keys. Removing trainer links keeps installed cards and saves. **Trainer Report** reveals the per-card results in Finder.

**All content** includes every linked trainer. It also builds the campaign replacements, normal and shiny models, Shadow Lugia, voices, arenas, previews, music and the Battle Pass editor. It checks move scripts from Sword, Scarlet and Ultra Sun. When you choose a team, the game builds its specific moves, effects, alternate forms and cameras from the linked originals. Keep them available during play.

**Trainer cards** alone imports portraits, fitted hands, facial expressions where present and native Wii stances. With Sword and Ultra Sun linked, the importer also checks Dynamax and Z-Move choreography against the fitted rigs. Otherwise, link those games later and run **All content** before playing Expanded Battles. Trainers use the fitted Wii and battle motion sets. Individual PMX models do not need to include separate dance files.

To use the cards, open **Expanded Battles**, press **F6**, then **P**. Search by trainer or costume, choose a card with the arrow keys and switch sides with Left or Right. Press Return to accept, then Space to confirm your passes.

## Confirm a complete installation

**Check sources only** reads the original games, checks the stadium renderer, opens move scripts and decodes the linked trainer models and textures. It leaves the full conversion for **All content**. Keep the original files connected and wait for the final step to finish.

Choose **View Results** after the import to open `.local/game-library/current/Import report.txt`. The report belongs to this set of links. After changing sources, import again to refresh it. The complete reference installation includes the following items.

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

## How to recover

- **Linked** means a location is saved. Refresh checks the inputs again. If a drive was disconnected, reconnect it or use **Manage → Choose Another**. **Remove Link** leaves the source, local copies, converted files and saves in place.
- **Wrong version** usually means an update alone, a different edition or an incomplete dump. Check the title and version above. The archive indexes for Scarlet and Legends Z-A have the same filenames.
- **Missing tools** means the complete Converters folder must be next to Revolution.app. A source checkout alone does not include this folder. Run **Set Up Tools.command** before retrying. To install the dependencies manually, install Xcode Command Line Tools and run `brew install python@3.12 cmake ninja sdl2 node vgmstream`.
- **Import stopped** — use **View log** to see the failed step, correct the source or free disk space, then retry. Finished conversions are cached. Keep the app running until it reports completion. The setup log is .local/logs/launcher.log. Individual trainer results are in .local/masters/import-report.json.
- Use **Saves** to make a backup before changing installations. Do not share a folder you have played from. It contains local caches, paths, save data and files from your games. Share only the clean player package after reviewing the included notices.

## Terminal controls

Run commands from the extracted launcher folder. For a full setup from one folder, use your own path in the following command.

```sh
python3.12 revolution.py full-setup -- "$HOME/Revolution Sources"
```

For a manual setup, the following commands show individual steps. Link all required games before building. To resume an interrupted full import with the same links, run only `python3.12 revolution.py library build all`.

```sh
python3.12 revolution.py prepare "/path/to/Battle Revolution.rvz"
python3.12 revolution.py library add "/path/to/Sword/romfs" "/path/to/Ultra Sun.3ds"
python3.12 revolution.py library add --game masters "/path/to/Masters EX Models.zip" "/path/to/your app.ipa"
python3.12 revolution.py library status
python3.12 revolution.py library build check
python3.12 revolution.py library build all
python3.12 revolution.py play --fast-start
```

Use `library add --game masters --replace-trainers` followed by the full new list to change trainer links. For individual jobs, replace all with models, expanded or trainers. Run `python3.12 revolution.py library remove sword` to forget one link. The library keeps its active configuration under .local/game-library/current. Only the launcher should change these links.
