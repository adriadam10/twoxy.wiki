## What you need

- Your own dump of the USA disc (`SB4E01`, revision 0), extracted to a folder with `sys/main.dol` and `files/`: with
  [Dolphin](https://dolphin-emu.org) (right click → Properties → Filesystem → Extract Entire Disc) or with
  `dtk disc extract` from [decomp-toolkit](https://github.com/encounter/decomp-toolkit).
- Linux (Windows and macOS are not wired up yet): .NET 8 SDK 8.0.4xx or newer, CMake ≥ 3.25, Ninja, Clang, lld,
  ccache, and the Vulkan, SDL and Wayland/X11 development packages Aurora needs.
- About 2 GiB of RAM per parallel compile of the translated code (`--translated-jobs`, 2 by default).

## Building

```sh
git clone --recursive https://github.com/adriadam10/twoxy && cd twoxy
ln -s /path/to/SB4E01 game          # the extracted disc; the build reads game/sys/main.dol
tools/build/build.sh                # translate, then compile: build/smg2/native/WiiCompiled
```

`tools/build/build.sh --skip-translate` recompiles without translating again (after a change to the runtime only).

## Running

In `build/smg2/native`, create an empty `portable.txt` (settings and logs then stay in `UserData/` next to the
executable) and point `UserData/Config.toml` at the disc:

```toml
[paths]
dvd_root = "/path/to/SB4E01"
```

Then run `./WiiCompiled`. The log is `UserData/Logs/console.log`; a crash writes its own folder there. `--headless`
runs without a window.
