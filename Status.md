The game is brought up one stage at a time ([roadmap](https://github.com/adriadam10/twoxy/blob/main/docs/project/roadmap.md)):
the executable links, then the boot reaches the title screen, then the prologue and the first galaxy, then 60 fps
without artifacts.

## Now: the boot

| Stage | State |
|---|---|
| Translation of `main.dol` to C++ and a linked executable | Done |
| `OSInit`, disc file system (3940 files), video, ARAM, GX through Aurora | Done |
| Wii Remote (WPAD/KPAD) | Starts |
| First frame | Next |
| Title screen with picture and sound | Not yet |
| Sound (JAudio2) | Not yet |

Every function that would stop the game (a graphics call without an Aurora implementation, a hardware register without
a native) is listed from the DOL alone by `tools/symbols/census.py` and fixed in batches, rather than found one crash
at a time.

## Supported disc

The USA disc, `SB4E01` revision 0 (`main.dol` SHA-1 `7d79810889824edd01c4ff02624713060a69818c`). Other regions come
after the game runs.
