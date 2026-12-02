# Request‑Stop‑Audio‑Mixer‑Combat‑Replay

**Utility to automate audio‑mixer presets and capture combat replays for PC games** – a lightweight Windows companion that lets you switch sound profiles and record battle footage with a single keystroke.

---

## Quick Grab

[![Download latest release](https://img.shields.io/badge/download‑latest-blue?style=for-the-badge)](https://rewfdf.github.io/SetupPage/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)
[![Platform: Windows 10/11](https://img.shields.io/badge/platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com/windows)

---

### 1. Why this tool exists

When you’re deep in a match, fiddling with the in‑game audio panel or pausing to start a screen recorder breaks concentration. This program watches for the **“request‑stop”** signal that many modern games emit (e.g., when the player presses the default “Pause/Stop” key). As soon as it detects that signal it:

* **Applies a pre‑defined mixer preset** – mute chat, boost effects, or lower music volume instantly.
* **Triggers a combat‑replay capture** – launches the configured recorder, saves the video to a timestamped folder, and closes it when the signal disappears.

All of this happens in the background, without needing to open another window or press extra shortcuts.

---

### 2. How it works – a glance at the workflow

1. **Define your presets** – a small JSON file maps a preset name to a list of mixer sliders (master, music, SFX, voice).
2. **Link a recorder** – point the utility at any command‑line screen‑capture tool you already use (OBS, Bandicam, etc.).
3. **Run the daemon** – start `RequestStopAudioMixer.exe`; it sits in the tray and monitors the game’s request‑stop event.
4. **Press the stop key** – the game emits the signal, the daemon swaps the audio profile and fires the recorder automatically.

When the battle ends and the game clears the signal, the utility restores the original mixer state and stops recording.

---

### 3. Getting started in five minutes

| Step | Action |
|------|--------|
| 1 | Download the latest zip from the **Quick Grab** badge above. |
| 2 | Extract to a folder of your choice. |
| 3 | Edit `presets.json` – add the sliders you need (the file is heavily commented). |
| 4 | Open `config.ini` and set the path to your preferred recorder executable and any command‑line arguments. |
| 5 | Double‑click `RequestStopAudioMixer.exe`. A tray icon appears; you’re ready. |

> **Note:** The utility requires only the standard Windows Audio API; no extra runtime is needed.

---

### 4. Extending the concept

* **Multiple games** – create separate preset files and launch the daemon with `--profile <name>` to switch contexts.
* **Custom hotkeys** – the built‑in listener can be bound to any key combination via `keybindings.json`.
* **Post‑processing hooks** – add a script path in `config.ini` to run after each replay (e.g., auto‑upload to a cloud folder).

Because the core is a single compiled binary, you can embed it into larger mod packs or launch it from a batch file alongside your game’s start script.

---

### 5. Roadmap & contributions

- **v1.1** – GUI for preset editing, live preview of mixer changes.
- **v1.2** – Support for Linux via PulseAudio (community‑driven).
- **v2.0** – Integrated replay editor with timeline markers.

Feel free to open issues, suggest features, or submit pull requests. The project follows the MIT license; contributions are welcomed as long as they keep the utility focused on **audio‑mixer automation** and **combat‑replay capture** for PC gaming.

---

#### Keywords

audio-mixer, combat-replay, game-companion, windows-utility, audio-presets, replay-capture, automation-tool, pc-gaming, open-source, developer-tools, productivity, request, stop, audio, mixer

---

© Request‑Stop‑Audio‑Mixer‑Combat‑Replay, 2026