# Drago

A Windows desktop workspace for Clash of Clans automation, with a refined glass interface, light/dark/system appearance, army presets, deployment areas, emulator preview, and wall-planning tools.

**v1.0.0 is the first public preview, not a guarantee of stable or safe automation.**

[Download Drago.exe](https://github.com/dhyeymavani1002-pixel/Drago/releases/download/v1.0.0/Drago.exe) · [Release notes](https://github.com/dhyeymavani1002-pixel/Drago/releases/tag/v1.0.0) · [Setup guide](SETUP.md) · [Report a bug](https://github.com/dhyeymavani1002-pixel/Drago/issues)

## Important

- Gameplay automation violates Supercell's rules and can cause a permanent account ban. **No non-detection or ban-free guarantee is offered.**
- The developer reports using their own bot for about three months without a ban. This is personal, unverified experience and does not predict future results for any account.
- Some features may contain bugs. Fixes are intended for future updates; compatibility and safety are not guaranteed.
- The EXE is unsigned. Windows Application Control blocked it on the test PC, so packaged launch remains unverified there. The source desktop window and bundled-asset verification passed. Do not disable Windows security protections to run it.

[Supercell Terms](https://supercell.com/en/terms-of-service/) · [Safe & Fair Play](https://supercell.com/en/safe-and-fair-play/)

## Included

- Desktop window titled **Drago**, using Microsoft Edge WebView2.
- Native rounded corners on Windows 11 where supported by the window manager.
- Day, Night, and System appearance; responsive controls and reduced-motion support.
- Three army presets and a searchable catalogue with 126 unit icons.
- Troop rectangles and independent circle/oval areas for non-Lightning spell casts.
- Air Defense detection for Lightning targeting, emulator discovery, preview, diagnostics and logs.
- Wall scans, level limits, resource estimates, and experimental automatic upgrades.
- **78 recognition images bundled inside the EXE**, including Air Defense levels 1–17 and wall levels 1–20. No separate template-pack download is needed.

Templates are reference images. You must still set up the emulator and calibrate deployment coordinates and wall-reading regions. Matching depends on resolution, zoom, language and game updates. The included reference resolution is 1920×1080.

## Requirements

Windows 11 x64 recommended; Microsoft Edge WebView2 Runtime; an ADB-capable Android emulator such as BlueStacks or LDPlayer; Clash of Clans installed in the emulator. Python and Node.js are **not** required for the EXE.

The normal Google Play Games consumer app does not provide the ADB connection required here. The game, emulator, ADB and WebView2 runtime are not included.

## Known limitations

Wall/defense recognition and resource OCR may misread the screen. Wall confirmation images may not match every upgrade price. Configure and supervise automation carefully; no game update or layout is guaranteed to work. Account switching is a UI preview only. The public package starts with empty army presets and no personal coordinates. Nothing starts attacking automatically on launch.

## Data and updates

The release stores settings, presets, writable templates, screenshots and logs in `%LOCALAPPDATA%\Drago`. Updating the EXE preserves those files. Back up the folder before updates. The local service binds to loopback and rejects foreign browser origins in the desktop wrapper.

This repository hosts the desktop app release and documentation only. Website files are not included. The automation engine source is not published in this repository.

## Third-party material

Drago is unofficial and is not endorsed by Supercell or Apple. Game names and artwork belong to Supercell. Original third-party notices accompany the download. Supercell's Fan Content Policy excludes bot-related asset use; repository credits do not establish unrestricted rights to underlying artwork. See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
