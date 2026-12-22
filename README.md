# PolyBuilder engine

The program that does the work for **PolyBuilder for Blender** (smart quad remesh, UV unwrap, texture baking, assisted
retopology): the same engine as in the ordinary add-on and in the PolyBuilder application, for the light copy of the
add-on, which has no program in its zip. This repository holds **built programs only**, in [Releases](../../releases).

**The engine is closed source.** Its source code is not here and is not published. The add-on's Python scripts are open
(GPL-3.0-or-later) and readable in the add-on itself.

## Do I need to download it by hand?

Usually no. The add-on shows what it is about to download, from where and how big it is, and downloads it when you press
**Download the engine**. Nothing is downloaded before that. For a computer without internet, take the zip for your system
from Releases and press **I have the file...** in the add-on.

The add-on accepts one exact file for each system: its size and SHA-256 are written into the add-on, and anything else is
refused.

## Files

| File | System | Signature |
|---|---|---|
| `PolyBuilder-engine_<version>_windows-x64.zip` | Windows 10 / 11, 64-bit, a processor with AVX2 | **not signed** - Windows may warn about an unknown publisher |
| `PolyBuilder-engine_<version>_macos-arm64.zip` | macOS 26 or newer, Apple silicon | signed with an Apple Developer ID and notarised by Apple |
| `PolyBuilder-engine_<version>_linux-x64.zip` | 64-bit Linux, glibc 2.38 or newer, AVX2, `libgomp1` | not signed (Linux has no common way to) |
| `SHA256SUMS` | the checksums of the three | |

Check a download yourself: `sha256sum -c SHA256SUMS` (Linux), `shasum -a 256 <file>` (macOS), `certutil -hashfile <file>
SHA256` (Windows).

In each zip: the program, the Smart Mesh model (`ai/remesh/topology_net.pbtn`), the licences, and the system
libraries it needs: Microsoft's Visual C++ runtime on Windows (four DLLs), `libomp.dylib` from LLVM on macOS.

## What it does on your computer

- **Runs** only when the add-on starts it, as an ordinary program without administrator rights. It installs no service and
  does not start with the system.
- **Reads** the model (and, for a bake, the textures) the add-on wrote into the run's work folder, and its own Smart Mesh model.
- **Writes** its result, a report and a log into that same work folder: a folder of the add-on's own in the system's
  temporary folder, or in the one you name in the add-on's preferences. The newest twenty runs are kept.
- **Network: not used by the add-on.** The engine opens no connection for anything the add-on asks of it. It is the
  application's engine too, so the program also holds the application's own functions (its local page, plugins, AI
  services), which do use the network; the add-on never starts them. The add-on (not the engine) downloads this file when
  you ask for it, and sends an error report only if you allowed that.
- **Uses** the processor and, for a bake, the graphics card through its driver.

## Licence

Free to use, for commercial work too. Not to be sold, put into another product or reverse-engineered: [LICENSE.txt](LICENSE.txt).
Other people's software in it: [THIRD_PARTY.txt](THIRD_PARTY.txt).

Questions and problems: https://viktorkhasenko.itch.io/polybuilder
