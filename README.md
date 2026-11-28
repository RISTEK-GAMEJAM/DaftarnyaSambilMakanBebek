# Twin-Labyrinth: Gambit & Escape

Two Elves. Two labyrinths. One shared roll. Guide both Elves to their Exit Portals before the Snatchers drag them back to their lairs.

**Twin-Labyrinth: Gambit & Escape** is a 2D pixel-art adventure puzzle game built in **Godot Engine 4.7.2** for the **Pekan RISTEK 2026 Game Jam**.

---

## Download & Play
Download the latest builds from **[GitHub Releases](https://github.com/RISTEK-GAMEJAM/DaftarnyaSambilMakanBebek/releases/latest)**:
- **Windows (x86_64):** [twin-labyrinth-windows.zip](https://github.com/RISTEK-GAMEJAM/DaftarnyaSambilMakanBebek/releases/latest/download/twin-labyrinth-windows.zip)
- **macOS (Universal — Intel & Apple Silicon):** [twin-labyrinth-macos.zip](https://github.com/RISTEK-GAMEJAM/DaftarnyaSambilMakanBebek/releases/latest/download/twin-labyrinth-macos.zip) *(see [macOS Installation Guide](#install-instructions--macos-note) below)*
- **Linux (x86_64):** [twin-labyrinth-linux.zip](https://github.com/RISTEK-GAMEJAM/DaftarnyaSambilMakanBebek/releases/latest/download/twin-labyrinth-linux.zip)

---

## Features
- **Shared dice and shifting perspectives.** Roll two dice and decide how many steps to spend on Elf A before handing the rest to Elf B.
- **Cross-maze puzzles.** Step on a Pressure Plate to open its matching numbered gate in the other labyrinth. Both Elves must unseal each other's path before they can escape.
- **Fog of war and one-use Safe Spots.** Explore dark corridors with limited sight. Moon Rune Safe Spots shield you from the Snatcher, but fade into ordinary floor once you leave.
- **Game 24 duels.** If a Snatcher catches you, combine four cards using `+`, `-`, `×`, `:` to reach exactly `24` before time runs out (`60s` to `25s` by stage). Winning breaks you free and stuns the Snatcher; losing drags you closer to its lair.
- **Six playable stages.** Learn hands-on in the interactive Tutorial Stage, then conquer five increasingly challenging stages.
- **Bilingual support.** Play in English (`EN`) or Indonesian (`IND`).

## Controls
- **Roll Dice:** Click **Roll Dice** or press `Space`
- **Move (1 tile):** Click an adjacent tile, or press `WASD` / `Arrow Keys`
- **End Elf A's Turn Early:** Click **End Turn**
- **Options:** Click **Options** (press `Esc` to close)

---

## Credits

### Development Team — DaftarnyaSambilMakanBebek
- **Azkal Azkiya Arifi Putra** — Gameplay Mechanics, Assets
- **Hanif Awiyoso Mahendra** — Assets & UI, Animations, Gameplay Mechanics
- **Philo Pradipta Adhi Satriya** — Gameplay Mechanics, Assets

### Engine, Tools, Fonts & Audio
- **Engine & Art Tools:** Godot Engine 4.7.2, Aseprite *(all pixel art is handcrafted; no generative AI assets)*
- **Fonts:** Silkscreen & VT323 (Google Fonts, SIL OFL)
- **BGM:** *"Short Mystical Orchestral Loop"* by NR-Music (Pixabay)
- **SFX:** *"Jump Scare Sound 2"* by freesound_community (Pixabay)

---

## Compatibility & Additional Notes
- Tested on Apple Silicon Macs (Universal build).
- No administrator privileges (`sudo`) required.
- No changes to system-wide security settings required.
- The original downloaded app stays untouched.
- These commands only update the app's local signature and quarantine attribute—only run them if downloaded from our official itch.io page.

Enjoy the game, and good luck escaping the labyrinths!

---

## Install Instructions — macOS Note

Since this Game Jam build is not Apple-notarized, macOS may display a **"Twin-Labyrinth- Gambit & Escape is damaged and can't be opened"** warning. You can launch the game safely without changing system-wide security settings.

Alternatively, skip installation entirely and **play the Web version directly in your browser on itch.io!**

> **Note:** `"$HOME"` automatically points to your own Mac user folder, so these commands work on any Mac as long as the extracted app is placed inside your **Downloads** folder.

1. **Step 1 — Download and extract:**
   Download `twin-labyrinth-macos.zip`, extract the ZIP archive, and make sure `Twin-Labyrinth- Gambit & Escape.app` is inside your **Downloads** folder.
2. **Step 2 — Open Terminal:**
   Press `Command + Space`, type `Terminal`, and press `Enter`. Run the following commands one at a time. If any command returns an error, stop before continuing.
3. **Step 3 — Create a clean local copy:**
   ```bash
   cp -R "$HOME/Downloads/Twin-Labyrinth- Gambit & Escape.app" "$HOME/Downloads/TwinLabyrinth.app"
   ```
4. **Step 4 — Apply local ad-hoc code signing:**
   ```bash
   codesign --force --deep --sign - "$HOME/Downloads/TwinLabyrinth.app"
   ```
5. **Step 5 — Clear the browser quarantine flag:**
   ```bash
   xattr -cr "$HOME/Downloads/TwinLabyrinth.app"
   ```
6. **Step 6 — Launch the game:**
   ```bash
   "$HOME/Downloads/TwinLabyrinth.app/Contents/MacOS/Twin-Labyrinth- Gambit & Escape"
   ```

You're ready to play! For future launches, simply repeat **Step 6** (or open `TwinLabyrinth.app` from your Downloads folder) without repeating Steps 3–5.
