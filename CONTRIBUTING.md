# Contributing to Slime Dash

This game was built fast, so there is plenty of room to fix it or make it less janky. If you want to help out, here is how to do it without making everyone's life harder.

## Reporting bugs

Open a ticket in [GitHub Issues](https://github.com/vibe-with-wyn/slime-dash/issues), and search first to make sure someone else didn't already beat you to it.

Yes, the itch.io WebGL build currently has issues. You don't need to open another ticket telling me the browser version won't load.

For everything else, include:
- Your platform (Android version and device model, or browser and OS)
- Exact steps to trigger the bug
- What happened versus what should have happened
- A screenshot or console log if you have one

"It crashed" with zero context gives me nothing to work with.

## Suggesting features

If you want to pitch new levels, slime skins, or mechanics, post in [GitHub Discussions](https://github.com/vibe-with-wyn/slime-dash/discussions) before spending your weekend building something that clashes with the roadmap.

## Local setup

You will need:
- Unity 2021.3 LTS or newer (project targets C# 9.0 / .NET Framework 4.7.1)
- Android Build Support (API 24+ / Android 7.0) or WebGL Build Support, depending on what you are working on

Fork the repo, clone your fork, and open it in Unity. Don't commit stray `.meta` changes or random scene edits that have nothing to do with your fix.

## Pull requests

1. Create a branch from `main` with a name that describes the work, like `fix/spike-hitbox` or `feature/level-4`.
2. Keep each PR focused on one change. A giant PR that rewrites `GameManager` and renames half the scenes will sit in review forever.
3. Match the existing C# style and project layout (`GameManager`, `RespawnManager`, `SoundEffectController`, and friends).
4. Add or update NUnit tests for gameplay logic changes and make sure the existing tests still pass in Unity Test Runner.
5. Test your changes in landscape (`1920x1080`) on an Android device or in desktop and mobile browsers, especially if you changed touch controls, checkpoints, or mobile audio.
6. Update `README.md` if your change affects controls, requirements, or build settings.
7. Push your branch and open a PR explaining what changed and how you tested it.

## Third-party assets and licensing

Slime Dash is under the [MIT License](LICENSE). Do not commit paid Unity Asset Store packs, ripped sprites, or random audio files you pulled off the internet. Only submit original work or free assets with a compatible license, and include the attribution so the repo doesn't get taken down over a jumping slime.

## Basic decency

Keep issues and PR reviews focused on the code.
