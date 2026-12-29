<img alt="Daedalus logo" src="https://github.com/user-attachments/assets/12ef70e9-2b3b-49ae-a74a-87d16bcbb3b4#gh-dark-mode-only" width="50%">
<img alt="Daedalus logo" src="https://github.com/user-attachments/assets/f6ebc170-5ced-4805-8550-7ec78ff2afd9#gh-light-mode-only" width="50%">

---
Daedalus is an editor for creating Portal 2 test chambers that builds on the original Portal 2 Puzzle Maker (PETI) to provide enhanced features.

<img width="2557" height="1348" alt="image" src="./README_showcase.gif" />

## What makes it different

- Runs as a standalone application that does not require Portal 2 to be running.
- Optional direct integration in Portal 2 using d3d9 hooks to replace the stock puzzlmaker. (NVIDIA GPU required)
- Scrollable palette with support for an unlimited number of custom items, beyond the original 32 limit.
- Scriptable item package system implemented in AngelScript.
- Ports of many items from [BEE2](https://github.com/BEEmod/BEE2.4).
- A resizable grid which allows creating detailed test chamber geometry at 128, 64, or 32 unit scales.
- Grid tile textures that can be subdivided and merged to create 32^2, 64^2, 128^2, and 64x128 sized tiles in any placement.
- Arbitrary antline position adjustment.
- Customizable color themes for UI.
- A plethora of bug fixes for issues in PETI.
- Discord integration.
- So much more!

## Requirements and Prerequisites

Prior to download and installation, please ensure you meet the following system requirements:
- Windows 10 version 1809 or later.
- An OpenGL-capable graphics driver with sRGB frame buffer support (most up-to-date drivers support this).
- *[NVIDIA GPU]. This is not required to run Daedalus in standalone mode. The puzzlemaker mode direct integration in Portal 2 currently requires this. Daedalus can still launch maps in Portal 2 in standalone mode.*

Daedalus requires the following items to be installed:
- [Portal 2](https://store.steampowered.com/app/620/Portal_2/). The Daedalus installer will auto detect it, but the location can be configured in Daedalus settings.
- [BEE2-items 4.46.0](https://github.com/BEEmod/BEE2-items/archive/refs/tags/v4.46.0.zip). Download and install the BEE2-items source code zip, not packages.zip (the left link is correct). Once downloaded, extract to a dedicated folder (not the Daedalus install folder). The Daedalus installer will request the path during setup.

**IMPORTANT**: If your BEE2-items copy contains bee_pack files, you **did not** download the correct artifact.

## Download and install

Download the latest release from [Releases](https://github.com/DaedalusTools/Daedalus/releases).

- **Installer:** Run the Windows x64 setup file; administrator access is not required.
- **Portable:** Extract the complete ZIP to a writable folder and run `bin\daedalus.exe`. In Edit->Settings->Item Packages add the path to your BEE2-items and restart Daedalus.

Builds are unsigned, so Windows may display a SmartScreen warning. Use `SHA256SUMS.txt` to check download integrity.

## Updates

Daedalus detects new versions available for download and applies updates automatically when approved.

## FAQ

See the page on the [wiki](https://github.com/DaedalusTools/Daedalus/wiki/FAQ).

## Report an issue

Please [open an issue](https://github.com/DaedalusTools/Daedalus/issues) using the issue template and include the Daedalus version, Windows version, steps to reproduce, and what you expected versus what happened. Screenshots are helpful.

<br>

*Daedalus is an independent application, not affiliated with Valve.*

*See [LICENSE.md](LICENSE.md) for the application terms and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for third-party notices.*
