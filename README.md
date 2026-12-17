# Animus Pro - releases

**Animus Pro** is DJ software for Windows: four decks, stems, FX racks and Auto DJ. It is built around the Numark NS4FX, knows
Pioneer DJ's DDJ-400, DDJ-FLX4, DDJ-FLX10 and XDJ-RX3, and any other MIDI controller can be mapped. Some of them are still being
tested: the **[compatibility list](https://animusmusictech.com/compatibility.html)** says what works on each. A guide to all of it
is inside the app: HOW IT WORKS.

This repository holds its **releases** and nothing else: no source code, no music.

## Install

**Get the installer** from the **[latest release](https://github.com/Nafwise/Animus-Releases/releases/latest)** - or from
[the website](https://animusmusictech.com/pro.html#download) - and run it. It installs for you alone, with no
admin rights needed, in `%LOCALAPPDATA%\Programs\Animus Pro`. Your library and settings are kept apart from it, in
`%LOCALAPPDATA%\AnimusPro`, so reinstalling or updating never touches them.

**Check it's authentic.** In PowerShell, `(Get-FileHash "$env:USERPROFILE\Downloads\AnimusPro-Setup-<version>.exe").Hash | Set-Clipboard`
copies the installer's SHA-256 fingerprint. Paste it into [the check on the website](https://animusmusictech.com/pro.html#verify),
which says whether it is the real one (GitHub also shows each installer's fingerprint beside the file). Only download Animus from
here or from the website.

The installer is not signed with a code-signing certificate yet, so Windows SmartScreen may warn about it: **More info > Run anyway**.

**Animus Pro Lite** (from V0.2.024) is the same app without the stem separator - every deck, effect, controller and skin, and the
same track analysis - in a far smaller download: `AnimusProLite-Setup-<version>.exe`, in the same releases. It installs in
`%LOCALAPPDATA%\Programs\Animus Pro Lite`, keeps its library and settings in `%LOCALAPPDATA%\AnimusProLite`, updates itself from here
too (`manifest-lite.txt`), and sits beside Animus Pro without touching it - run one at a time.

## Updates

An installed Animus Pro updates itself from here. It checks for a newer release when it starts, offers it, downloads it in the
background and installs it when you close the app. Every update is signed, and the app checks each file against that signature
before it installs anything. The `.bin` files in a release are an update's pieces: you never need to download them yourself.

Now and then a release is a **new baseline** - V0.2.020 is one - and cannot arrive as an update: Animus says so in Settings >
UPDATES and links the release. Uninstall Animus Pro (Settings > Apps > Installed apps), then run the new installer. Your library
and settings are kept.

## Unlicensed software - please read

Animus Pro is **not open source and is not licensed**. No licence is granted to copy, modify, redistribute, sublicense or sell it.
The installer is offered as-is, for you to try on your own PC, with no warranty of any kind. Use it at your own risk.

See [NOTICE.md](NOTICE.md).

## Third-party software

Animus Pro is built with JUCE 9, under a JUCE Starter licence, and carries other people's open-source software - Python and the
packages of its audio and AI engine, NVIDIA's CUDA libraries, and more - each under its own licence. Every component and its
licence is listed in **[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)** - the newest release's; every install's folder has
its own version's copy. Animus Pro Lite's, without PyTorch or NVIDIA's libraries, are in
**[THIRD-PARTY-NOTICES-lite.txt](THIRD-PARTY-NOTICES-lite.txt)**. Those
licences' rights are yours in full, whatever NOTICE.md says about Animus Pro itself.
