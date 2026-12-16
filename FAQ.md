## The game

### Which disc works?

The USA disc, `SB4E01` revision 0. Other regions and revisions come after the game runs.

### Can you send me the game, its files or keys?

No. Dump your own disc; issues and discussions asking for the game are closed.

### Does it run yet?

Not to the first frame. [Status](Status) says how far it boots.

## The project

### Is this an emulator?

No. The PowerPC code is translated to C++ before it runs, and the Wii's system calls are replaced by native code.
There is no PowerPC interpreter or JIT, also not as a fallback, and graphics go through
[Aurora](https://github.com/encounter/aurora) at the GX API level instead of emulating the GPU.

### What is it built on?

[Wiicompiled](https://github.com/patchzyy/Wiicompiled), the Mario Kart Wii static recompilation, whose translator,
runtime and history it keeps (GPL-3.0). The function names come from the SMG2 decompilation's symbol map. Every source
is listed in [research.md](https://github.com/adriadam10/twoxy/blob/main/docs/project/research.md#sources).

### Online play?

No: nothing of Nintendo's online services (WiiConnect24, Nintendo Wi-Fi Connection) is part of this project.

### macOS? Windows?

Linux first; the runtime and Aurora support Windows and macOS, and they will be wired up once the game runs.

### How can I help?

Read [CONTRIBUTING.md](https://github.com/adriadam10/twoxy/blob/main/CONTRIBUTING.md). Bug reports with logs from
other hardware help as soon as the game boots.
