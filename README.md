# Elinor Reloaded (M): releases

Installers for **Elinor Reloaded (M)**, M for modified: [Elinor reloaded](https://github.com/Slivo-fr/elinor-reloaded) 1.12.0, the EVE Online trading tool, with a sell-side tick, **Increment Guard (sell)**.

This repo holds only the installers. Elinor Reloaded (M) 1.13 and later read its latest release to show their Update button.

## Install

1. Download `ElinorReloadedM-Setup-x.y.z.exe` from the [latest release](https://github.com/CatsLiKeDogs/elinor-reloaded-m-releases/releases/latest).
2. Optional: check it against the SHA-256 in the release notes. In PowerShell: `Get-FileHash .\ElinorReloadedM-Setup-x.y.z.exe -Algorithm SHA256`, with the version you downloaded.
3. Run it. It installs for your Windows user only, with no admin needed, to `%LOCALAPPDATA%\Programs\Elinor Reloaded (M)`, and adds a Start menu entry.
   - The setup is not signed, so Windows may say "Windows protected your PC": click "More info", then "Run anyway".
   - If the original Elinor reloaded is on the PC, the setup copies its profiles and can remove it. Windows asks for admin for that part.
   - If Elinor is running, the setup offers to close it first.

## Updating

- From 1.13, Elinor asks this repo once a day, quietly. When a newer version is out, a small green **Update** button shows in its bottom bar. One click downloads it, checks its SHA-256, closes Elinor, updates it in place and opens it again. There are no pop-ups.
- On **1.12.0 (M)**: install 1.13 once by hand from the latest release. It updates in place and keeps your profiles and settings.

## What it adds to Elinor

- **Increment Guard (sell):** skips the increment fighters and bait sitting on or just over the best buy order, and copies one step under the next real seller. A short note under the prices says what it skipped and what the plain copy would have been. Off gives Elinor's own copy. Saved with each profile.
- **Big jump question:** with auto copy on, if the guarded price is more than 2x Elinor's plain copy, it asks which one to copy.
- It remembers your own Jita sell order. When yours is the cheapest, the note says so.
- The profit shown is worked out from the price actually copied.
- The Update button, and settings carried over to each new version.

## Uninstall

Windows Settings > Apps > Elinor Reloaded (M). You can keep your profiles.

## Licence

Elinor (c) 2012 Nicolas Fayolle ("Virppi Jouhinen"), BSD licence: see [LICENSE](LICENSE). Not made by or affiliated with CCP Games.
