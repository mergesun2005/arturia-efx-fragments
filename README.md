<h1 align="center">Arturia Efx Fragments - Granular Effect Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Arturia Efx Fragments - granular effect plugin, grain texture designer, sample processing, rhythmic grains</i></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia Efx Fragments on Windows, reference page banner" width="100%"></p>

<h2 align="center">Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://mergesun2005.github.io/arturia-efx-fragments/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a grain density automation lane to the modulation matrix so density can be driven by LFOs and envelopes without external MIDI mapping.
* Fixed a crash when loading presets that reference missing sample paths in user library folders.
* Improved grain cloud rendering performance by around 20% on multi-core CPUs during long sustained notes.
* Removed the legacy 32-bit VST2 build from the installer; VST3 and AAX are now the only formats bundled.
* Changed the preset browser search field to persist its last query between sessions in the standalone app.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 3.4.2 | 2025-11-18 | Density automation lane, preset crash fix, CPU improvements |
| 3.4.1 | 2025-09-30 | Grain envelope curves, sample drag-and-drop fixes |
| 3.4.0 | 2025-07-22 | New cloud engine, redesigned texture page, VST3 default |
| 3.3.5 | 2025-05-14 | MIDI learn fixes, latency reporting correction |
| 3.3.4 | 2025-03-03 | Preset browser tags, plugin window scaling |

## Core features

* Reshape any sample into grains with independent size, density, pitch, and position controls.
* Run up to four grain clouds in parallel and blend them with the built-in mixer.
* Modulate every grain parameter with two envelopes, two LFOs, and a step sequencer.
* Capture audio from the host or sidechain input to feed the granulator in real time.
* Store and recall full cloud states as presets in VST3, AAX, and standalone formats.
* Sync grain density and position to host tempo for rhythmic grain patterns.
* Route grains through a per-cloud filter section with selectable filter types.

## Migration from previous versions
​
Version 3.4 changes where presets and user samples are stored: the plugin now reads from `Documents\Arturia\Efx Fragments\User` instead of the old per-version folder under `ProgramData`. The legacy 32-bit VST2 target is gone, so any host locked to that format will no longer see the plugin. Existing VST3 and AAX instances load 3.3 presets without conversion, and the parameter set is unchanged aside from the new density lane.

Before upgrading, back up the old folder `ProgramData\Arturia\Efx Fragments` to a zip archive. Install 3.4.2, launch the standalone app once so the new user folder is created, then copy your `.fragpreset` files and sample folders into `Documents\Arturia\Efx Fragments\User` and run a rescan in the preset browser.

## FAQ

### Why did my VST2 host stop detecting the plugin after the 3.4 update?

The 32-bit VST2 build was discontinued in 3.4.0. Use the VST3 version in your host, or route through a VST3 wrapper if the host only accepts VST2.
​
### Where do I find presets after the storage location change?

They live in `Documents\Arturia\Efx Fragments\User` and are indexed by the preset browser. Copy older `.fragpreset` files there and rescan.

### Can I run two grain clouds on the same sample input?

Yes. Assign the same sidechain or input source to multiple clouds and adjust density, pitch, and position per cloud.

### Does the step sequencer follow host tempo changes mid-playback?
​
Yes. Tempo-synced density and position lanes recalculate on every transport change reported by the host.

## Notes

Arturia and Efx Fragments are trademarks of Arturia. Windows is a trademark of Microsoft Corporation. This page is an informational summary of release history and is not affiliated with or endorsed by Arturia.

<!-- m:f279b78a7b -->
