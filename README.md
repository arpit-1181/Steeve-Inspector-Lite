<p align="center">
  <img src="steeve_inspector_lite_icon_512x512.png" width="120" height="120" alt="Steeve Inspector Lite Icon" />
</p>

<h1 align="center">Steeve Inspector Lite (v1.2)</h1>

<p align="center">
  A lightweight NBT Minecraft Bedrock world inspector for Android by <strong>SBT Studio (Mister Steeve)</strong>.<br/>
  ⭐ <em>If you find this app helpful, please give this repository a Star!</em>
</p>


---

## 📥 Download & Install
👉 **[Download Steeve Inspector Lite v1.2 (Build 8) APK](../../releases/latest)**

1. Download `Steeve-Inspector-Lite_v1.2.apk` exclusively from the official **[Releases](../../releases)** page.
2. Open the downloaded file on your Android device.
3. Enable **Install from unknown sources** if prompted, then tap **Install**.

> **Important:** Please read the [Terms of Use & Notice](#-terms-of-use--notice) below before downloading or sharing this app.

---

## 📱 Screenshots

<p align="center">
  <img src="Screenshot_20261231_095945.png" width="210" alt="Home Dashboard" />
  <img src="Screenshot_20261231_100007.png" width="210" alt="Chunk Map" />
  <img src="Screenshot_20261231_100016.png" width="210" alt="Terrain & Dimension Controls" />
</p>
<p align="center">
  <img src="Screenshot_20261231_100023.png" width="210" alt="Player Inventory" />
  <img src="Screenshot_20261231_100029.png" width="210" alt="More Options" />
  <img src="Screenshot_20261231_100113.png" width="210" alt="Structure Finder" />
</p>

---

## 📖 Full Technical Documentation

Want to see how **Steeve Inspector Lite** works under the hood (Pure-Java LevelDB & NBT engines, 1.18+ seed/biome math, supported data formats, and permissions)?

👉 **[Read Detailed Technical Documentation (`Detailed_documentation.md`)](Detailed_documentation.md)**


## 🛡️ Security, Privacy & VirusTotal Verification

* **Official VirusTotal Scan Report:** [View Live Scan Results (SHA-256 Verified)](https://www.virustotal.com/gui/file/c55504d0bb4504e1dda8c340eaa74552b4a2c181c8e8222d44d9cee5f31fc291/detection)
* **APK SHA-256 Checksum:** `c55504d0bb4504e1dda8c340eaa74552b4a2c181c8e8222d44d9cee5f31fc291` *(matches the official `Steeve-Inspector-Lite_v1.2.apk` asset in Releases)*
* **100% Offline & Private:** Steeve Inspector Lite requires **no login**, collects **zero personal or device data**, contains **no tracking SDKs**, and works **100% offline**.
* **Permissions Used:** Only requests **Storage / All Files Access** (`MANAGE_EXTERNAL_STORAGE` / `READ_EXTERNAL_STORAGE`) so you can select and inspect your local Minecraft Bedrock `worlds` folder (`games/com.mojang/minecraftWorlds`).
* **Closed-Source Notice:** Source code is kept private solely to protect original work and prevent unauthorized clones or paid re-uploads (see [Terms of Use](#-terms-of-use--notice)).

### 🔍 Why 3 Antivirus Scanners Show Generic Heuristic Alerts (False Positives)
Over **60+ major security engines** (including Kaspersky, Avast, Bitdefender Core, ESET, McAfee, and Malwarebytes) mark this APK **100% Clean / Undetected**. The 3 generic alerts shown on VirusTotal are known technical false positives common to indie Android/Sketchware Minecraft tools:

1. **`BitDefenderFalx — Android.Riskware.TestKey.rA`:** Appears because this Lite build was signed using Sketchware's standard Android `testkey` certificate rather than a commercial Play Store signing key. It is a signature warning, not malware.
2. **`Google — Detected`:** Automated generic flag triggered on sideloaded APKs compiled with Sketchware's standard Android build template and legacy external storage flags (`requestLegacyExternalStorage`) needed to access Minecraft world folders on Android.
3. **`Ikarus — Trojan.AndroidOS.Killfiles`:** Generic heuristic trigger caused by standard Java file-deletion/modification APIs (`java.io.File.delete()` / `RandomAccessFile`), which are legitimately required by the app's **Chunk Map → Unload Chunk** feature to remove or update `.ldb` chunk entries inside your selected Minecraft world folder.


## ✨ Features in Lite Version (v1.2)

* **Chunk Map:** View your world's 2D chunk map with **Select** and **Unload** chunk options to save storage and explore your world.
* **Player Inventory & Ender Chest:** View all items inside a player's Inventory and Ender Chest *(Read-only mode; editing is disabled in Lite)*.
* **Biome Finder:** Locate specific biomes across your world.
* **Structure Finder:** Find villages, woodland mansions, temples, strongholds, and other structures.
* **Last Death Tracker:** Check the exact coordinates of a player's last death location.
* **Nether ↔ Overworld Calculator:** Instantly convert coordinates between the Overworld and the Nether.
* **Achievement Status:** View whether achievements are currently enabled (`ON`) or disabled (`OFF`) for the world *(Read-only)*.
* **Entities Viewer:** Inspect entities and find lost pets or mobs in your world *(Read-only; copying, teleporting, and editing are disabled in Lite)*.
* **Settings:** All standard app settings work normally.

---

## 🚀 Full Version & Co-Developer Opportunity

The **fully featured version of Steeve Inspector** (with full Inventory/Ender Chest editing, Achievement toggling, Entity copying/teleporting/editing, and all unlocked Chunk Map tools) is **100% built and ready**!

To publish the official full version on the **Google Play Store**, I need **₹2,500** (~$25 USD) to cover the one-time Google Play Developer registration fee:

* **Community Milestone:** If **Steeve Inspector Lite** reaches **10,000+ downloads** here on GitHub, I will officially publish the full version on the Google Play Store.
* **Sponsor / Co-Developer Offer:** If anyone would like to support the project by helping cover the **₹2,500** Play Store registration fee, I will officially credit and add you as a **Co-Developer** of the original **Steeve Inspector** app!

📩 **Interested in supporting or collaborating?** Reach out to me directly:
* **Telegram:** [t.me/sbtstudiosteeve](https://t.me/sbtstudiosteeve)
* **Instagram:** [@steeve__1181](https://instagram.com)

---

## 📜 Terms of Use & Notice

* **No Reuse of Assets or Code:** You are not permitted to use any assets, files, code, or other resources from this app in your own projects or work.
* **No Modification or Commercial Use:** Modifying, decompiling, re-signing, or selling this app or its files in any way is strictly prohibited.
* **Permitted Personal Use:** You may only use this app to explore and learn.
* **Sharing & Promotion Rules:** You are allowed to promote, review, or post about this app, provided you **do not** re-upload or distribute the `.apk` or app files directly—please share **only the official GitHub page link**.

---

*Copyright © 2026 SBT Studio (Mister Steeve). All Rights Reserved.*
