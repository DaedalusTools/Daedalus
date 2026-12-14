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

## Download and install

Download the latest release from [Releases](https://github.com/DaedalusTools/Daedalus/releases).

- **Installer:** Run the Windows x64 setup file; administrator access is not required.
- **Portable:** Extract the complete ZIP to a writable folder and run `bin\daedalus.exe`.

Requires Windows 10 version 1809 or later and an OpenGL-capable graphics driver. Install Portal 2 separately. The installer will auto detect it, but the location can be configured in Daedalus settings. Builds are unsigned, so Windows may display a SmartScreen warning. Use `SHA256SUMS.txt` to check download integrity.

Daedalus depends on a local installation of [BEE2-items 4.46.1](https://github.com/BEEmod/BEE2.4/releases/tag/2.4.46.1). **IMPORTANT**: Download and install BEE2-items using the source code zip, not the bundled zip. If your installed BEE2-items copy contains bee_pack files, you **did not** install it correctly. Once installed, extract the zip to a saved location. The Daedalus installer will ask for the path to this location during setup.

## Report an issue

Please [open an issue](https://github.com/DaedalusTools/Daedalus/issues) using the issue template and include the Daedalus version, Windows version, steps to reproduce, and what you expected versus what happened. Screenshots are helpful.

<br>

*Daedalus is an independent application, not affiliated with Valve.*

*See [LICENSE.md](LICENSE.md) for the application terms and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for third-party notices.*
