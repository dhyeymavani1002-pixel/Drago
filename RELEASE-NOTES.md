## Overlay hotfix — 6 December 2026

Replaced Drago.exe to fix the 'overlay.py not found' error for Pin slots, deploy points, rage points and hero ability points. The packaged app now launches its bundled overlay directly. All 116 backend tests pass; overlay dependencies and 224 bundled assets were verified. Packaged execution remains unverified on the test PC because Windows Application Control blocks this unsigned EXE. Download the EXE and SHA256SUMS.txt again; existing user settings are preserved.

# Drago 1.0.0 — First public preview

A new Windows desktop home for Drago, with the glass interface, new dragon icon, Day/Night/System appearance, and the current recognition library included.

## Download

`Drago.exe` is the portable, single-file Windows x64 app. No Python or Node.js setup is needed. Microsoft Edge WebView2 and a compatible ADB-enabled emulator are required.

All **78 recognition images** are inside the EXE: **17 Air Defense levels**, **20 wall levels**, and the available gameplay control/reference images. No separate template pack is required. Screen-coordinate and OCR-region calibration are still necessary for each user's emulator.

The package uses clean first-run settings and three empty army presets. Personal game screenshots, histories, saved pins and account-specific settings are excluded. Settings are stored under `%LOCALAPPDATA%\Drago`.

## Verification and important limitations

- The source desktop window opened with the WebView2 renderer and Windows rounded-corner support.
- All 224 manifest-listed assets were verified directly inside the EXE; clean defaults and empty calibration data were checked.
- The EXE is **unsigned**. Windows Application Control blocked packaged execution on the test PC. Packaged launch is therefore **not yet verified** there. Do not disable security protections to run it.
- UI and automation regression checks use simulated responses. No real attack cycle was used as release acceptance.
- Wall scanning, OCR, upgrade confirmation, defense recognition, and smart placement remain experimental. Confirmation templates may not match every displayed wall price. Account switching is a preview only.
- Some features may contain bugs. The developer intends to fix bugs in later updates; compatibility and timing of fixes are not guaranteed.

## Account-risk warning

Gameplay automation violates Supercell's rules and can lead to suspension or permanent account bans. There is **no guarantee** that Drago is undetectable or that an account will avoid a ban.

The developer reports using their own bot for about three months without a ban and intends to continue using and improving it. This personal report is not independently verified and does not establish safety for any future use.

Read the setup guide and third-party notices. Do not use Drago if you are uncomfortable with the risks to your account, progress or resources.

[Setup guide](https://github.com/dhyeymavani1002-pixel/Drago/blob/main/SETUP.md) · [Report a bug](https://github.com/dhyeymavani1002-pixel/Drago/issues) · [Supercell Terms](https://supercell.com/en/terms-of-service/) · [Safe & Fair Play](https://supercell.com/en/safe-and-fair-play/)
