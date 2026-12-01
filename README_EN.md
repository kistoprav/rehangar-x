<p align="center">
  <img width="2064" height="512" alt="ReHangar X — The classic they can't take away" src="docs/media/banner_rehangar_x_en.png" />
</p>

<p align="right"><a href="README.md">Русская версия →</a></p>

## "The classic they can't take away"

Tired of one-sided 3-minute stomps in modern tank games? Burned out by bloated mechanics and endless gimmicky vehicles that make you want to uninstall? If you miss the era when tanks felt genuinely responsive, matches had room to breathe, and landing a lucky artillery shell gave you a story for the rest of the night — **ReHangar X** brings back **World of Tanks 0.8.2** with thoughtful upgrades that keep the soul of 2012 intact.

---

## What's inside

* **Authentic 0.8.2 physics:** no awkward flips over every pebble — just crisp hill jumps, bold drifts, and heavy rams that let you pull off real plays.
* **Fully offline hangar, Zero-to-Tier-X progression & fair economy:** zero server dependency. First launch drops you straight into **Career Mode from Tier I** with starter tanks, crew training, equipment, camo, in-game gold rewards for Mastery badges, medals, and tier milestones, plus a built-in Credits-to-Gold exchange right in the hangar. Want to freely try every vehicle? Switch anytime to an isolated **Sandbox Mode** that never touches your main Career stats or wallet.
* **Smart, aggressive bots:** they don't drive on rails. Expect sidescraping around corners, baiting shots, punishing long reloads, circling slow heavies, and backing up teammates. Battle logic and AI run on a dedicated local Rust server, so even chaotic 15v15 clashes with dynamic night lighting stay smooth.
* **Two modes in one client** (switchable in one click inside the launcher):
  * **Classic 0.8.2:** `253` classic vehicles (6 nations), `33` maps, and `6` hangars — faithfully matching December 2012.
  * **Extended Battles:** `372` vehicles (7 nations, adding iconic machines from later updates up through the Japanese line and Waffenträger auf E 100), `45` battle maps, and `17` hangars.
* **Battle modes:** Standard Battle, Encounter, Assault, and Free-For-All Deathmatch (Tier VIII+, no SPG).
* **Night battles with working headlights and dynamic lighting:** every tank lights the road ahead with its headlights, while gun flashes, explosions, and splashes cast real light across the terrain *(available in Night Mode)*.
* **True 2012 atmosphere:** preserved classic UI, original soundscape, and custom Siberian night hangars.
* **Native launcher & 3D Route Studio:** `ReHangarLauncher.exe` handles switching between Classic and Extended modes (with automatic expansion pack detection & one-click download), built-in GitHub update checks, hangar and time-of-day selection, graphics/FPS tuning, replay playback, and file integrity checks. `ReHangarStudio.exe` lets you edit bot routes, place TD ambush spots, and inspect AI decisions live in battle.

---

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/screen_hangar_siberian.jpg" alt="Siberian Night Hangar" /><br />
      <sub>Custom "Siberian Night" hangar</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/media/screen_hangar_courtyard.jpg" alt="Siberian Courtyard Hangar" /><br />
      <sub>"Siberian Courtyard" hangar with classic 0.8.2 UI</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/screen_launcher_en.jpg" alt="ReHangar X Launcher" /><br />
      <sub>Native launcher: mode switching, hangars, and settings</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/media/screen_studio_tab.jpg" alt="3D Route Studio" /><br />
      <sub>3D Route Studio for bot paths and live battle inspection</sub>
    </td>
  </tr>
</table>

---

## Installation

1. **Get the clean base client:** [Download clean WoT 0.8.2 client](https://public-repo.com/wot/World-of-tanks-pre1.0/0.8.02/RU/World_of_Tanks_0.08.02.00.00_RU_0349_SD.7z) and extract it to a folder of your choice.
2. **Install ReHangar X:** grab `ReHangarX_v1.0.zip` from [Releases](../../releases/latest) and extract it into the client root folder, overwriting files when prompted.
3. **Launch and play:** run `ReHangarLauncher.exe` and hit **PLAY** (**Classic 0.8.2** works right out of the box). To unlock all 372 tanks, 45 maps, and 17 hangars in **Extended Battles**, simply click it in the launcher — `ReHangarLauncher.exe` will offer to download and install the Expansion Pack automatically, or you can extract `ReHangarX_Expansion_Part*.zip` into the client root manually.

---

## FAQ

**Do I need an internet connection to play?**
No. The hangar, economy, crew progression, bots, and local battle server all run locally on your PC. You only need a connection to download releases, the optional Extended Battles expansion, or check for updates.

**Where are my profile, saves, and replays stored?**
All player progress, settings, and replays live inside the game folder under `res_mods/0.8.2/scripts/client/gui/mods/rehangar/rehx/` (`profiles/`, `replays/`, and `config.json`). Built-in launcher updates never overwrite your saves or settings. Copying that folder backs up or transfers everything.

**Where can I get builds, updates, and news?**
All official builds, expansion packs, `SHA256SUMS.txt` checksums, and VirusTotal scan links are published in [Releases](../../releases/latest). Follow development updates and community polls on Telegram: [**@rehangar_x**](https://t.me/rehangar_x).

---

## Credits & Acknowledgements

Huge thanks to everyone who helped make **ReHangar X** possible:

* **My Telegram channel community** — for your patience, encouragement, testing, and endless great ideas.
* **fr3asikx** — creator of [`WoT-0.8.2-offline-Battles`](https://github.com/fr3asikx/WoT-0.8.2-offline-Battles), for early collaboration and consultations.
* **pengw0048** — author of `wot-offline-battles`, for research and consultations on bot physics and navigation.
* **Sudo (`sudo ./god`) & Arrofur** — developers of *OFFHANGAR 2.0*, for inspiring the bot system.
* **FireToG** — developer of the 0.9.1 offline mod and CBT tester.
* **SigmaTel71, DrWeb7_1, goofy67** — creators of the original `mod_offhangar_legacy` foundation.
* **KorbenDallas, AnatoliKarpov, Brigadier**, and the entire **WoT Offline Center** community — for CBT testing, feedback, and support.
* **WoT 0.8.2 modding pioneers & BigWorld researchers** — creators of early offline hangars (`OffHangar` and others) who laid the groundwork for preserving classic versions of the game.
* **The original World of Tanks (2012) developers** — for the atmosphere, physics, and memories that inspired this project.
* **The Rust open-source ecosystem** (`egui`/`eframe`, `chacha20poly1305`, `blake3`, `lz4`) — powering the native battle server, launcher, and 3D Route Studio.

---

<sub>ReHangar X is a non-commercial fan project dedicated to preserving classic World of Tanks 0.8.2. All rights to the original game and its assets belong to their respective owners.</sub>
