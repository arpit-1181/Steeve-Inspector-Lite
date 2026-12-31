# Steeve Inspector Lite

**Steeve Inspector Lite** is a native Android utility built with **Sketchware Pro** for inspecting and analyzing **Minecraft Bedrock Edition** (`MCPE` / `MCBE`) world saves, LevelDB databases, player NBT data, entities, chunks, biomes, and structures—entirely offline on the device.

> **Developer Note:** Built by **Mister Steeve** for educational and development purposes for creators and developers working with Bedrock NBT and LevelDB files (not for hacking).

---

## App Metadata

| Property | Value |
| --- | --- |
| **App Name** | Steeve Inspector Lite |
| **Package Name** | `com.steeve.inspector.lite` |
| **Version** | `1.2` (Version Code: `8`) |
| **Edition** | Lite (`Lite.LITE = true`) |
| **Minimum Android SDK** | API `21` (Android 5.0 Lollipop) |
| **Target Android SDK** | API `33` (Android 13) |
| **Built With** | Sketchware Pro (Java + AndroidX AppCompat) |
| **Network / Analytics** | None (no `INTERNET` permission, no Firebase, no AdMob) |

---

## How It Works

Steeve Inspector Lite operates completely locally without external servers or native C++ LevelDB libraries. It implements its own pure-Java engines:

1. **World Access (Dual Mode)**
   - **Folder Picker (Storage Access Framework / SAF):** Uses `ACTION_OPEN_DOCUMENT_TREE` with persistable URI permissions so users can select a Minecraft world folder or its `db` folder on modern Android versions (including scoped storage).
   - **World List (Direct File Path):** Scans `games/com.mojang/minecraftWorlds` directly for worlds containing `db/CURRENT` and reads `levelname.txt` (requires All Files Access on Android 11+ or legacy storage write permission on Android 6–10).

2. **Pure-Java LevelDB Engine (`LevelDb.java`)**
   - Opens Minecraft Bedrock world databases (`db/` containing `CURRENT`, `.ldb`, and `.log` files).
   - Copies `.ldb` files into app cache for fast indexed reads, supports zlib `Inflater` decompression, and parses write-ahead `.log` files.
   - Stages changes in an in-memory `pending` map and commits them back to the world only when the user taps **SAVE DB** / **SAVE CHANGES** (write actions are locked in Lite).

3. **Pure-Java Little-Endian NBT Parser & Serializer (`BedrockNbtParser.java`)**
   - Parses and serializes Bedrock Edition binary NBT tags (Byte, Short, Int, Long, Float, Double, Byte Array, String, List, Compound, Int Array, Long Array) up to depth `512`.
   - Reads `~local_player`, `level.dat`, chunk keys, block entities, legacy entities, and `actorprefix` / `digp` entity records.

4. **Pure-Java Seed & Biome/Structure Engine (`BedrockSeedFinder.java` & `BedrockPlacement.java`)**
   - Implements **1.18+ multi-noise biome sampling** (Xoroshiro128++ PRNG, MD5-seeded named RNGs, and Perlin noise—pure Java).
   - Implements Bedrock **Mersenne Twister** and `java.util.Random` (Trial Chambers) region placement math to compute structure coordinates for **any seed**, including unexplored chunks.

5. **Chunk Renderer (`ChunkArt.java` & `ChunkMapView.java`)**
   - Renders explored chunks from LevelDB across **Overworld (0)**, **Nether (1)**, and **The End (2)** in both **Terrain Map** and **Biome Map** modes, with an optional 16×16 chunk grid overlay and hideable UI.

6. **Backup Utility Resource Pack (`Export_Template_UI.mcpack`)**
   - Bundles a Minecraft Bedrock resource pack (`manifest.json` + JSON UI overrides for `settings_screen.json` and `world_section.json`) targeting **MCBE 26.60+** (`min_engine_version: [1, 21, 100]`).
   - Saves the pack to `Downloads` (Android 10+) or external app storage (Android 5–9) and launches Minecraft (`com.mojang.minecraftpe`) to import it, re-enabling the **Export Template** button for world backups.

---

## Features & What It Does

### Home & Navigation
- **Splash Screen** (`SplashActivity`): 3-second animated loading screen with status stages and custom vector art (`SplashArt`).
- **Home Dashboard** (`MainActivity` / `HomeUi`): Shows active world name, path, `~local_player` status, and total chunk count; includes global search across tools, settings, and Minecraft IDs.
- **Dark Theme UI**: Consistent dark slate theme with **Poppins** (`Poppins-Regular.ttf`, `Poppins-Bold.ttf`) typography and custom Canvas vector icons.

### Core Inspection & Editing Tools
- **Player & NBT Inspector** (`PlayerEditorActivity` / `EditorUi`):
  - Views **Player Inventory** (slots `0–35`, armor, offhand) and **Ender Chest** (slots `0–26`).
  - Displays item counts, durability/damage, enchantment indicators, and full read-only NBT details in Lite.
  - Full version supports editing IDs/counts/slots, 38 enchantments, custom `display.Name`, and raw NBT tag tree editing/adding/removing.
- **Chunk Map** (`ChunkMapActivity` / `MapUi`):
  - Interactive map for **Overworld (Dim 0)**, **Nether (Dim 1)**, and **The End (Dim 2)**.
  - Switch between **Terrain Map** and **Biome Map** views; toggle **16×16 chunk grid lines** and **Hide/Show UI**.
  - Tap any chunk to inspect **biome**, **SubChunks count**, **block entities count**, **entities count**, and safe **teleport Y height**.
  - **Unload Chunks** removes selected chunks from LevelDB so Minecraft regenerates them (reduces world file size).
  - Full version unlocks Copy/Cut/Paste chunks (up to `1,024` chunks within the same dimension), Save Chunk (`.sbtchunk`), and Player Teleport.
- **Structure Finder** (`StructureFinderActivity` / `FinderUi`):
  - Finds the **3 nearest** structures within a `16,000`-block radius from any numeric or text seed and X/Z origin.
  - Supports **17 entries**: Village, Ruined Portal, Ancient City, Trial Chambers, Stronghold *(listed as unsupported yet)*, Desert Pyramid, Jungle Temple, Witch Hut, Pillager Outpost, Woodland Mansion, Ocean Monument, Shipwreck, Buried Treasure, Trail Ruins, Nether Fortress, Bastion Remnant, and End City.
  - Auto-fills seed and player X/Z from the selected world; provides **COPY /TP** and **OPEN IN CHUNK MAP**.
- **Biome Finder** (`BiomeFinderActivity` / `FinderUi`):
  - Finds the **3 nearest** occurrences within `16,000` blocks (sampled every `16` blocks in Nether, `64` blocks in Overworld).
  - Supports **26 biomes**: Plains, Desert, Jungle, Bamboo Jungle, Swamp, Mangrove Swamp, Cherry Grove, Pale Garden, Badlands (Mesa), Mushroom Fields, Dark Forest, Snowy Plains, Ice Spikes, Jagged Peaks, Deep Dark, Lush Caves, Warm Ocean, Soul Sand Valley, Crimson Forest, Warped Forest, Basalt Deltas, Forest, Taiga, Savanna, Beach, and Ocean.
- **More Options** (`MoreOptionsActivity` / `MoreUi`):
  - **Last Death Location**: Reads `DeathPositionX/Y/Z` and `DeathDimension` from `~local_player` and provides a one-tap **Copy**.
  - **Entities** (`EntitiesActivity` / `EntityUi`): Lists and searches entities (`actorprefix` + legacy chunk entities) across All / Overworld / Nether / The End by `CustomName`, mob identifier, or X/Z coordinates, displaying dimension, coordinates, and HP.
  - **Achievement & World Settings** (`AchievementSettingsActivity` / `LevelUi`): Reads `level.dat` (achievements status, experimental features flag, world name, game mode, difficulty, seed with tap-to-copy, game rules, and active resource/behavior packs from JSON).
  - **Coordinate Calculator** (`CalculatorActivity` / `CalculatorUi`): Bidirectional **Overworld ↔ Nether** portal coordinate converter (`1:8` ratio, Nether Y clamped to `32–120`) with one-tap **COPY COORDS** and **COPY /TP COMMAND**.
- **Minecraft Names & IDs Database** (`MinecraftNamesActivity` / `MinecraftUi`):
  - Offline searchable directory of **900+ official Bedrock IDs** (Blocks, Items, Tools, Armor, Food & Potions, Spawn Eggs & Mobs).
  - Tap to copy short ID; long-press for full ID (`minecraft:...`), category, and max stack size.
- **Settings & Community** (`SettingsActivity`, `SavedChunksActivity`, `BackupActivity`, `GoldenSupporterActivity`, `AboutActivity`, `FeedbackActivity`):
  - **Show Grid Lines** toggle (persisted in `SharedPreferences` `sbt_prefs`).
  - **Saved Chunks** viewer for `.sbtchunk` files stored in app internal storage (`saved_chunks/`), with delete support.
  - **Backup from application** with the bundled `Export_Template_UI.mcpack` installer and 6-step guide.
  - **Golden Supporter**, **About**, and **Feedback** (links to developer Instagram/Telegram and copies bug reports to clipboard for pasting in the Telegram group).

---

## Lite vs Full Version Limitations

In this build (`Lite.LITE = true`), read/inspection tools work freely, while write/modification actions open a **"Full Version Only"** dialog pointing to a Play Store search for *Steeve Inspector*:

| Feature | Lite Version | Full Version |
| --- | --- | --- |
| World scanning, Chunk Map viewing & Terrain/Biome modes | Included | Included |
| Chunk inspection (biome, subchunks, entities) & Unload Chunks | Included | Included |
| Structure Finder & Biome Finder (seed-based) | Included | Included |
| Minecraft Names & IDs Directory (`900+` IDs) | Included | Included |
| Last Death Location & Overworld ↔ Nether Calculator | Included | Included |
| Viewing Player Inventory / Ender Chest NBT (`Item details`) | View-only | Full Edit |
| Viewing Entities list & searching | View-only | Edit / Rename / Move / Copy `/tp` |
| Viewing Achievement / `level.dat` settings & copying seed | View-only | Toggle / Edit / Save |
| Editing & saving player NBT / enchantments / `display.Name` | Locked | Included |
| Chunk Copy / Cut / Paste / Save `.sbtchunk` / Use Saved Chunk | Locked | Included |
| Player Teleport from Chunk Map | Locked | Included |

---

## Inputs & Data Formats

- **Reads:**
  - Minecraft Bedrock world folder or `db/` folder (`CURRENT`, `.ldb`, `.log`)
  - `level.dat` (8-byte header + little-endian NBT) & `levelname.txt`
  - `world_resource_packs.json` & `world_behavior_packs.json`
  - `~local_player` NBT, `digp` & `actorprefix` entity records
  - User-entered world seeds (numeric or text), coordinates (`X`, `Y`, `Z`), and search queries
  - `.mcpack` / `.mcaddon` files (for forwarding to Minecraft in Backup screen)
  - `.sbtchunk` exported chunk archive files (stored in internal app files)
- **Writes / Outputs:**
  - Clipboard text (Minecraft IDs, coordinates, `/tp @s X Y Z` commands, world seed, feedback text)
  - `Export_Template_UI.mcpack` written to `Downloads` (API 29+) or app external files dir (API 21–28)
  - App preferences (`studio` and `sbt_prefs` `SharedPreferences`)
  - Temporary `.ldb` cache inside app `cacheDir`
  - *(Full version writes)* LevelDB changes, `level.dat` (with internal backup `level_backup_<timestamp>.dat`), `levelname.txt`, `world_*_packs.json`, and `.sbtchunk` files

---

## Permissions

Declared in `data/permission`:

1. `android.permission.MANAGE_EXTERNAL_STORAGE`
   - **Why:** Allows direct browsing of `games/com.mojang/minecraftWorlds` on Android 11+ (API 30+) when using the **World list (file path)** option. Optional if using the **Folder picker** (SAF).
2. `android.permission.READ_EXTERNAL_STORAGE`
   - **Why:** Reads Minecraft world files and backups on Android 5.0–10 (API 21–29).
3. `android.permission.WRITE_EXTERNAL_STORAGE`
   - **Why:** Saves edits to world folders and writes `Export_Template_UI.mcpack` on Android 5.0–10 (API 21–29).

**Notable omissions:** No `INTERNET`, `CAMERA`, `LOCATION`, `CONTACTS`, `MICROPHONE`, or background service permissions are requested.

---

## Project Structure (Inside `.swb`)

- `project`, `data/file`, `data/library`, `data/logic`, `data/view`, `data/resource` — Encrypted Sketchware Pro project definitions (17 activities, AndroidX AppCompat enabled, ProGuard/R8 and StringFog disabled).
- `data/permission`, `data/project_config`, `data/proguard-rules.pro` — Permissions, SDK versions (`21–33`), and ProGuard rules.
- `data/Injection/androidmanifest/activity_launcher.txt` — Sets `splash` as the launcher activity.
- `data/files/java/` — 32 Java source files implementing all UI screens, LevelDB, NBT, chunk rendering, and seed-finding engines.
- `data/files/assets/` — `Export_Template_UI.mcpack`, `Poppins-Regular.ttf`, `Poppins-Bold.ttf`.
- `data/files/app-icon/` & `resources/icons/` — App icon assets across `mdpi`–`xxxhdpi` mipmaps.

---

## Important Safety Note

Always **close Minecraft completely** and **back up your world folder** before editing or saving changes to any LevelDB database or `level.dat` file.
