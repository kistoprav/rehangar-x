<p align="center">
  <img width="2064" height="512" alt="ReHangar X - The classic they can't take away" src="docs/media/banner_rehangar_x_en.png" />
</p>

<p align="right"><a href="README.md">Русская версия -></a></p>

## "The classic they can't take away"

Tired of one-sided 3-minute stomps in modern tank games? Burned out by bloated mechanics and endless gimmicky vehicles that make you want to uninstall? If you miss the era when tanks felt genuinely responsive, matches had room to breathe, and landing a lucky artillery shell gave you a story for the rest of the night - **ReHangar X** is here to revive the **classic World of Tanks** era. As of **v2.1.2**, it supports both **World of Tanks 0.8.2** and **World of Tanks 0.7.5**, linked by shared cross-version Career progression.

---

## What's inside

* **Two classic clients with shared Career progression:**
  * **World of Tanks 0.8.2** (one-click switch in the launcher): **Classic 0.8.2** (`253` vehicles, 6 nations, `33` maps, `6` hangars) and **Extended Battles** (`372` vehicles, 7 nations up through Japan and Waffentrager auf E 100, `45` maps, `15` hangars).
  * **World of Tanks 0.7.5:** the pure 2012 nostalgia build (`213` vehicles, `39` working tank horns via `H`, authentic 0.7.5 battle results, victory/defeat themes, base-capture siren, and selectable classic magnetic `0.7.5` or `0.8.2` physics).
  * **Cross-version Career Vault:** one shared save (`%APPDATA%\Wargaming.net\WorldOfTanks\ReHangarX\shared_career\`) syncs your credits, gold, free XP, premium time, garage slots, barracks, unlocks, vehicle XP, and crew XP between `0.8.2` and `0.7.5`. Extended `0.8.2` custom tanks stay safely preserved with all equipment, ammo, and crew whenever you play `0.7.5` or Classic `0.8.2`.
* **Fully offline hangar & fair economy:** zero server dependency. **Career Mode** starts you at Tier I with starter vehicles, crew training, equipment, camo, gold rewards for Mastery badges, medals, and tier milestones, plus a built-in Credits-to-Gold exchange. Want to test anything freely? Flip to the isolated **Sandbox Mode** with `x1.0..x5.0` economy multipliers, AI difficulty presets, and custom balancer rules without touching your main Career.
* **Battle modes & offline bot platoons:** Standard Battle, Encounter, Assault, **Team Deathmatch (`TDM 15x15`)** with fast respawns, and **Free-For-All (`FFA`)**. In `0.8.2`, form an offline **platoon with up to 2 AI wingmen** right in the hangar and issue live orders (`F2` focus fire, `F4` hold position, `F7` follow/cover).
* **Battle Missions 2.0 & accurate 0.8.2 medals:** 3 daily missions, 9 multi-stage marathons, Large Consumables credited straight to your Depot, and the "Special Department" with 16 rare collectible vehicles (`Type 59`, `M6A2E1`, `KV-220`, `E 25`, `Type 59 G`, `VK 72.01 (K)`, `Object 907`, and more), alongside authentic 0.8.2 medal tracking.
* **Smart bots, honest physics & smooth FPS:** bots aim with authentic per-tank XML dispersion, perks, and equipment, use real map cover, sidescrape, pull back on reloads, and never shoot through allies. Battle logic, physics, and AI run on a dedicated 120 Hz local Rust server, paired with deep native DX9/flora/water/shadow optimizations and true 120+ Hz UI responsiveness.
* **Smart Minimap, 2-row carousel, 2K/4K & night battles:** built-in live **1-row / 2-row tank carousel** toggle, floating borderless hitlog, efficiency strip, and smart minimap with 4 individual toggles for third-party mod compatibility, true 1:1 Borderless `1920x1080` windowing, working FPS cap, native UI and reticle scaling for 2K/4K displays, plus night battles with headlights and dynamic gun/explosion lighting.
* **Launcher v2.1 & 3D Route Studio:** the upgraded `ReHangarLauncher.exe` lets you switch `0.8.2 <-> 0.7.5` right on the home screen, shows your shared Career status, opens "What's New", and manages hangars, graphics, FPS limits, replays, and updates (with automatic `.user_mod.bak` backup for custom SWFs). `ReHangarStudio.exe` lets you inspect 3D cover layers, edit bot routes, and spectate live battles.

Full v2.1.2 changelog (RU): [RELEASE_NOTES_v2.1.2.md](RELEASE_NOTES_v2.1.2.md).

---

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/screen_hangar_ny.jpg" alt="New Year Winter Hangar" /><br />
      <sub>Winter atmosphere hangar in ReHangar X v2.0</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/media/screen_battle_night.jpg" alt="Night Battle with Headlights" /><br />
      <sub>0.8.2 night battle with dynamic lighting and borderless HUD</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/screen_075_nostalgia.jpg" alt="World of Tanks 0.7.5 in ReHangar X" /><br />
      <sub>Classic WoT 0.7.5 client with shared Career progression</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/media/screen_launcher_en.jpg" alt="ReHangar X Launcher v2.0" /><br />
      <sub>Launcher v2.0: instant 0.8.2 / 0.7.5 switch, hangars, and settings</sub>
    </td>
  </tr>
</table>

---

## Installation

1. **Get the clean base client(s)** and extract to your preferred folder:
   * **World of Tanks 0.8.2:** [Download RU (`#349`)](https://public-repo.com/wot/World-of-tanks-pre1.0/0.8.02/RU/World_of_Tanks_0.08.02.00.00_RU_0349_SD.7z) | [Download EU (`#335`)](https://public-repo.com/wot/World-of-tanks-pre1.0/0.8.02/EU/World_of_Tanks_0.08.02.00.00_EU_0335_SD.7z)
   * **World of Tanks 0.7.5:** [Download RU (`#261`)](https://public-repo.com/wot/World-of-tanks-pre1.0/0.7.05/RU/World_of_Tanks_0.07.05.00.00_RU_0261_SD.7z) | [Download EU (`#242`)](https://public-repo.com/wot/World-of-tanks-pre1.0/0.7.05/EU/World_of_Tanks_0.07.05.00.00_EU_0242_SD.7z)
   * *Looking for NA or other regional archives? Check [wot-offline.global](https://wot-offline.global/).*
2. **Install ReHangar X v2.1.2:** grab the archive from [Releases](../../releases/latest) and extract into the client root folder, overwriting files when prompted (`ReHangarX_v2.1.2.zip` for `0.8.2`, `ReHangarX_075_v2.1.2.zip` for `0.7.5`).
3. **Launch and play:** run `ReHangarLauncher.exe`, pick your version (`0.8.2` or `0.7.5`) and mode, and hit **PLAY**. The optional **Expansion Pack** (all 372 vehicles and 45 maps for `0.8.2 Extended Battles`) can be downloaded and installed in one click right inside `ReHangarLauncher.exe` (or extracted manually to `res_mods/0.8.2/packages/`).

Updates, previews, and community chat: Telegram [**@rehangar_x**](https://t.me/rehangar_x).

---

## FAQ

**Do I need an internet connection to play?**
No. The hangar, economy, crew progression, bots, and local battle server all run locally on your PC. You only need a connection once to download the files (or check for updates in the launcher).

**Where are my profile, saves, and replays stored?**
* **Shared Career (`0.8.2` & `0.7.5`):** `%APPDATA%\Wargaming.net\WorldOfTanks\ReHangarX\shared_career\`
* **Sandbox saves, per-client settings, and replays:** inside the client folder under `res_mods/0.8.2/scripts/client/gui/mods/rehangar/rehx/` (and `res_mods/0.7.5/scripts/client/gui/mods/rehangar/rehx/` for `0.7.5` - `profiles/`, `replays/`, and `config.json`).

Copying `shared_career` (and optionally `rehx/`) transfers everything cleanly to another PC.

**Where can I get builds, updates, and news?**
All official builds, expansion packs, `SHA256SUMS.txt` checksums, and VirusTotal scan links are published in [Releases](../../releases/latest). Follow development updates and community polls on Telegram: [**@rehangar_x**](https://t.me/rehangar_x).

---

## Credits & Acknowledgements

Huge thanks to everyone who helped make **ReHangar X** possible:

* **My Telegram channel community** - for your patience, encouragement, testing, and endless great ideas.
* **fr3asikx** - creator of [`WoT-0.8.2-offline-Battles`](https://github.com/fr3asikx/WoT-0.8.2-offline-Battles), for early collaboration and consultations.
* **pengw0048** - author of `wot-offline-battles`, for research and consultations on bot physics and navigation.
* **Sudo (`sudo ./god`) & Arrofur** - developers of *OFFHANGAR 2.0*, for inspiring the bot system.
* **FireToG** - developer of the 0.9.1 offline mod and CBT tester.
* **SigmaTel71, DrWeb7_1, goofy67** - creators of the original `mod_offhangar_legacy` foundation.
* **KorbenDallas, AnatoliKarpov, Brigadier**, and the entire **WoT Offline Center** community - for CBT testing, feedback, and support.
* **WoT 0.8.2 modding pioneers & BigWorld researchers** - creators of early offline hangars (`OffHangar` and others) who laid the groundwork for preserving classic versions of the game.
* **The original World of Tanks (2012) developers** - for the atmosphere, physics, and memories that inspired this project.
* **The Rust open-source ecosystem** (`egui`/`eframe`, `chacha20poly1305`, `blake3`, `lz4`) - powering the native battle server, launcher, and 3D Route Studio.

---

<sub>ReHangar X is a non-commercial fan project dedicated to preserving and reviving classic World of Tanks (0.8.2, 0.7.5). All rights to the original game and its assets belong to their respective owners.</sub>
