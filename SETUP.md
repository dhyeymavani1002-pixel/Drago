# Set up Drago 1.0

## Download and launch

1. Read the account-risk and known-limitations notices in the README.
2. Download `Drago.exe` from the official GitHub release. The matching `SHA256SUMS.txt` is published alongside it.
3. Put the EXE in a folder you control, such as `Documents\Drago`. No administrator rights are requested by Drago.
4. Install [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) if it is missing.
5. Open `Drago.exe`. It opens a desktop window and prepares all bundled templates in `%LOCALAPPDATA%\Drago`.

The first release is unsigned. Application Control blocked the EXE on the developer's test PC; packaged launch has not been verified there. If your system blocks it, retain the error message and report it. Do not turn off Windows security protections. No signed installer is provided in this preview.

To compare a downloaded file's checksum in PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Drago.exe
```

## Connect the game

Start your Android emulator and enable its ADB connection. Set its display to 1920×1080 where possible to match the bundled UI references. Open Clash of Clans and keep its resolution and zoom consistent.

In Drago, use **Settings → Auto-detect & connect**. Select the correct emulator if multiple devices are found. Use **Emulator Preview → Capture** to confirm that Drago sees the expected screen. The standard Google Play Games consumer app does not expose the required ADB connection.

## Configure an army

Open **Army & Presets**. Choose the troops, spells, heroes and siege machine that are actually trained in the game, then enter the correct counts. There are three saved presets. Empty presets on a fresh installation are intentional: the download does not include the developer's personal army coordinates.

Open **Attack Setup** and pin the army-bar slots and deployment points for your screen. Review the setup checklist. Set a conservative attack limit and loot thresholds in Settings. Hero ability delay starts after troop, siege, hero and spell deployment finishes.

## Optional smart deployment

In Settings, open **Smart deployer · Mark areas**. Capture the battle screen, draw troop rectangles, move/rotate them and save. Use the preview to check the allowed points.

For smart spell deployment, draw a circle or oval for each non-Lightning spell cast. If you have seven spells and four are Lightning, configure three spell areas. Lightning is handled separately through detected Air Defenses. Check detection before enabling it; missed detections hold Lightning rather than proving that all defenses were found.

Randomized placement does not make automation undetectable and does not prevent bans.

## Optional wall automation

Set your village Town Hall and target wall level. Enter your actual maximum Gold and Elixir storage capacities, spending preference, per-wall price limit, and batch settings. Scan visible walls and inspect the marked candidates. Calibrate the selected-wall level and resource-price regions for your screen, plus any requested controls.

Leave automatic upgrades off until diagnostics and the preview are correct. Wall recognition, OCR and price-dependent confirmation are experimental. No universal wall layout or every upgrade price is guaranteed to work.

## Start and stop

Run **Settings → Run diagnostics**. Resolve missing setup, then try a short supervised session. If the screen is unexpected or a tap is wrong, press **Stop**. Closing the desktop window requests that the engine stop and shuts down its owned local server.

## Troubleshooting

- No device: start the emulator, enable ADB, rescan, and select the correct instance.
- Blank window: verify the WebView2 runtime is installed. The app requires its Chromium renderer.
- No targets found: check emulator resolution, zoom and game UI. Templates are included but may require recapture after game changes.
- Windows block: do not disable protection; report the full block message and Windows version.
- Wrong deployment: recalibrate the actual device screen and check the active preset and slot order.

Bug reports should include Drago version, emulator/version, screen resolution, reproduction steps, and a redacted log from `%LOCALAPPDATA%\Drago\launcher.log`. Never post passwords, verification codes, player tags or private account screenshots.

## Remove the preview

Close Drago and delete the EXE. Your settings remain in `%LOCALAPPDATA%\Drago`; remove that folder only if you deliberately want to delete your saved presets, templates, logs and captures.
