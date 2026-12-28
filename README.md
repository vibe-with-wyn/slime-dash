# Slime Dash


[![Download APK](https://img.shields.io/badge/Download-Android%20APK-green?style=for-the-badge&logo=android)](https://github.com/vibe-with-wyn/slime-dash/releases/latest)
[![Play on itch.io](https://img.shields.io/badge/Play-itch.io-red?style=for-the-badge&logo=itch.io)](https://vibe-with-wyn.itch.io/slime-dash)
[![Unity](https://img.shields.io/badge/Unity-2021+-blue?style=for-the-badge&logo=unity)](https://unity.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

A 2D mobile platformer where you play as a slime jumping over spikes, hoarding coins, and trying not to waste your 3 hearts. Built fast, expects you to hold your phone sideways, and probably has a few quirks left in it.

## Play now

### Android APK (recommended while WebGL is misbehaving)

[Download the latest release (v1.0.0)](https://github.com/vibe-with-wyn/slime-dash/releases/latest)

**Needs:** Android 7.0 (API 24) or newer, 150 MB free storage, a touchscreen, and landscape orientation.

1. Download `SlimeDash.apk` from [Releases](https://github.com/vibe-with-wyn/slime-dash/releases).
2. Turn on **Settings > Security > Install Unknown Apps** for your browser (yes, Android will act dramatic about it).
3. Tap the downloaded APK, hit **Install**, then **Open**.

### WebGL (browser)

[Play on itch.io](https://vibe-with-wyn.itch.io/slime-dash) (currently under repair; requires Chrome 90+, Firefox 88+, Edge 90+, or Safari 14+ with hardware acceleration and WebGL 2.0 / 1.0 fallback, 512 MB memory).

## How it works

You move left, you move right, you jump. Rotate your phone to landscape (1920x1080) unless you enjoy missing buttons.

- Level 1 teaches the basics; every stage after that unlocks when you reach the portal.
- Spikes and death zones cost a heart. You get 3 hearts, checkpoints for respawning, and a retry button when you run out.
- Coins and unlocked levels auto-save via `PlayerPrefs`, so closing the app will not wipe your progress.
- Includes idle, jump, die, and swallow animations, plus action/UI sound effects that unlock on first tap for mobile browsers.

## Technical details

| Spec | Value |
| :--- | :--- |
| Engine | Unity 2021+ (2021.3 LTS or newer) |
| Language | C# 9.0 (.NET Framework 4.7.1) |
| Platforms | Android, WebGL |
| APK size | ~51 MB |
| WebGL size | ~50 MB (Brotli compressed) |
| Min Android | 7.0 (API 24) |
| Resolution | 1920x1080 (Landscape) |
| Tests | NUnit (12+ unit tests) |

### Under the hood

- **Player controller:** Tag-based ground checks with overlap fallback, touch and keyboard input, `IsGrounded`/`IsJumping`/`IsMoving` animator states, and input locking during cutscenes or death.
- **GameManager (singleton):** Handles level unlocks, persistent coins, and scene-wide progress through `PlayerPrefs`.
- **Lives & RespawnManager:** 3 sprite hearts, checkpoint respawns, death animation sequence, and Game Over retry panel.
- **Audio:** `SoundEffectController` reads animator states for jump, movement loop, coin, and death SFX; `ButtonSelectSfx` handles UI clicks.

## Building from source

Install Unity 2021.3 LTS or newer with the WebGL and/or Android Build Support modules.

### WebGL build

1. Clone this repository and open it in Unity.
2. In **Edit > Project Settings > Player > WebGL**, set:
   - Company Name: `VibeWithWyn`
   - Product Name: `Slime Dash`
   - WebGL Memory Size: `512` MB
   - Compression Format: `Brotli`
   - Enable Decompression Fallback: checked
3. Go to **File > Build Profiles**, pick **Web**, and click **Build**.
4. Zip the output folder with `index.html` at the root and upload to itch.io, Netlify, or GitHub Pages.

### Android build

1. Switch platform to **Android** in Unity.
2. Set Bundle Identifier to `com.vibewithwyn.slimedash`, Minimum API Level to `24`, and Orientation to `Landscape`.
3. Click **Build** and save as `.apk`.

## Roadmap

Things planned whenever time allows: 10+ more levels, unlockable slime skins, global leaderboards, background music, localization, better mobile browser performance, cleaner animations, a tighter tutorial, and more SFX.

## Rapid development disclaimer

I built this quickly, so small bugs and rough edges are part of the deal. If something breaks, open a ticket on [GitHub Issues](https://github.com/vibe-with-wyn/slime-dash/issues), drop ideas in [GitHub Discussions](https://github.com/vibe-with-wyn/slime-dash/discussions), or leave a comment on [itch.io](https://vibe-with-wyn.itch.io/slime-dash).

## Contributing

Fork the repo, cut a branch (`git checkout -b feature/your-change`), commit, push, and open a Pull Request. Match the existing style, add tests if you add features, and actually test it before opening the PR.

## Credits & License

Built by Wendel ([vibe-with-wyn](https://github.com/vibe-with-wyn)) using Unity, C#, NUnit, and GitHub Copilot. Credit to all the creators of the free third-party game assets used in this project.

Released under the [MIT License](LICENSE). Third-party assets remain under their own licenses:
- TextMesh Pro (Unity Companion License, Unity Technologies)
- EmojiOne (see attribution file)
- Liberation Sans Font (SIL Open Font License 1.1)

If you survived the spikes, feel free to star the repo or rate it on [itch.io](https://vibe-with-wyn.itch.io/slime-dash).
