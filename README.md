<h1 align="center">Algoriddim Djay Pro AI Windows - Neural Mix Stem Mixing for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ea580c?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Algoriddim Djay Pro AI Windows - neural mix stem separation, multi-deck DJ mixing, beat-matched looping</i></p>

<p align="center"><img src="./assets/cover.png" alt="Algoriddim Djay Pro AI Windows on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Download for Windows 10/11</h2>

<p align="center">
  <a href="https://sdkbranchteam.github.io/algoriddim-djay-pro-ai-windows/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added on-the-fly vocal and drum isolation on loaded tracks in the Neural Mix panel without requiring pre-analysis.
* Fixed a bug where the beat grid drifted after switching between 44.1 kHz and 48 kHz audio interfaces mid-set.
* Improved loop roll and auto-loop responsiveness on controllers mapped through the MIDI Learn dialog.
* Removed the legacy iTunes XML library importer; existing collections migrate automatically to the local music library on first launch.
* Updated the bundled ASIO driver wrapper to reduce output latency on USB audio interfaces.

## Recent releases

| Version | Date | Highlights |
|---------|------|------------|
| 5.2.1 | 2026-02-18 | Live Neural Mix on load, smarter beat grid analysis, lower ASIO latency |
| 5.2.0 | 2026-01-27 | Redesigned Neural Mix panel, split-point editing, MIDI Learn fixes |
| 5.1.3 | 2025-12-09 | Loop roll stability, library scan speed, controller profile updates |
| 5.1.2 | 2025-11-04 | Fixed cue point import, FLAC decode fix, waveform zoom memory |
| 5.1.1 | 2025-10-15 | Hot cue sync accuracy, FX rack UI cleanup, crash on device hot-plug |

## Core features

* Real-time Neural Mix stem separation for vocals, drums, bass, and instruments on any loaded track.
* Multi-deck mixing with up to four decks and independent EQ, filter, and gain per deck.
* Beat-matched looping with auto-loop, loop roll, and manually set loop in and out points.
* Automatic beat grid detection and tempo sync across decks, with manual grid editing.
* MIDI Learn and built-in profiles for common DJ controllers and audio interfaces.
* Local music library with playlist management, smart playlists, and metadata editing.
* Effects rack with beat-synced delay, reverb, and filter effects per deck.
* Recording and export of mixes to WAV, AIFF, and MP3.

## Migration from previous versions

Version 5.2 removes the iTunes XML library importer and moves collection storage to a single local database file under `%APPDATA%\Algoriddim\djay\library`. Cue points, loops, and playlists from 5.1 collections import on first launch, but custom controller mappings saved as standalone `.djaymap` files must be re-added through the MIDI Learn dialog. Preferences from 5.1 are read once and converted; the old settings file is kept as `settings.bak` for reference.

To upgrade, close djay Pro AI, back up `%APPDATA%\Algoriddim\djay` including the `library` folder, then run the 5.2.1 installer over the existing installation. On first launch, confirm the collection import and re-import any `.djaymap` controller mappings you rely on.

## FAQ

### Does Neural Mix work on tracks that have not been analyzed yet?

Yes. Starting with 5.2.1, stems are separated from the live audio stream as soon as a track loads, so Neural Mix is usable before analysis completes.

### Where are playlists and cue points stored after the 5.2 upgrade?

Playlists, cue points, and loops live in the `library` folder inside `%APPDATA%\Algoriddim\djay`, and an imported copy of the 5.1 collection is kept alongside it.

### Can I use my old controller mappings from 5.1?

Mappings exported as `.djaymap` files need to be re-added through the MIDI Learn dialog. Built-in controller profiles are updated automatically by the installer.

### How do I roll back to 5.1 if something breaks?
​
Uninstall 5.2, restore the backed-up `%APPDATA%\Algoriddim\djay` folder, and reinstall the 5.1.3 installer. The old `settings.bak` file is restored during the downgrade.

## Notes

Algoriddim and djay are trademarks of Algoriddim GmbH. Windows is a trademark of Microsoft Corporation. This page describes the Windows release of Djay Pro AI; feature availability and behavior may differ on other platforms.

<!-- m:9c54951c67 -->

