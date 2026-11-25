# Animus Pro - releases

**Animus Pro** is DJ software for Windows: four decks, stems, FX racks and Auto DJ, with the Numark NS4FX as its controller.

This repository holds its **releases** and nothing else: no source code, no music.

## Install

Download `AnimusPro-Setup-<version>.exe` from the newest release that has one, and run it. It installs for you alone, with no
admin rights needed, in `%LOCALAPPDATA%\Programs\Animus Pro`. Your library and settings are kept apart from it, in
`%LOCALAPPDATA%\AnimusPro`, so reinstalling or updating never touches them.

The installer is not signed with a code-signing certificate yet, so Windows SmartScreen may warn about it: **More info > Run anyway**.

## Updates

An installed Animus Pro updates itself from here. It checks for a newer release when it starts, offers it, downloads it in the
background and installs it when you close the app. Every update is signed, and the app checks each file against that signature
before it installs anything. The `.bin` files in a release are an update's pieces: you never need to download them yourself.

## Unlicensed software - please read

Animus Pro is **not open source and is not licensed**. No licence is granted to copy, modify, redistribute, sublicense or sell it.
The installer is offered as-is, for you to try on your own PC, with no warranty of any kind. Use it at your own risk.

See [NOTICE.md](NOTICE.md).

## Third-party software

Animus Pro is built with JUCE 9, under a JUCE Starter licence, and carries other people's open-source software - Python and the
packages of its audio and AI engine, NVIDIA's CUDA libraries, and more - each under its own licence. Every component and its
licence is listed in **[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)**, which is also in every install's folder. Those
licences' rights are yours in full, whatever NOTICE.md says about Animus Pro itself.
