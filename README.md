# P4G Switch Mod Ports

A repository of Persona 4 Golden PC mods ported to Nintendo Switch (USA v1.0.2, Title ID `010062B01525C000`, `main` Build ID `66B2B6D53549A6364A43F69E282E3882F4D7028E`).

Compatible with **GoldenRecomp** (`mods/`), **Atmosphère** (`atmosphere/exefs_patches/`), and Switch emulators that support `.pchtxt` ExeFS patches.

## Ported Mods

### P4 Opening Movie
- **Original Authors:** Tekka, Pixelguin, AnimatedSwine37
- **PC Source:** https://gamebanana.com/mods/50955
- **Type:** ExeFS patch (`.pchtxt`)
- **Download:** [`ExeFS/P4 Opening Movie/p4g-opening-movie-switch.zip`](ExeFS/P4%20Opening%20Movie/p4g-opening-movie-switch.zip)
- **What it does:** Replaces the *Shadow World* opening movie (`0x2B` / `P4CTOP3_E`) with *Pursuing My True Self* (`0x15` / `P4CTOP1`) from the original Persona 4.

## Patch Details (`P4 Opening Movie`)

- Build ID: `66B2B6D53549A6364A43F69E282E3882F4D7028E`
- Offset (`@flag offset_shift 0x100`): `0x00262270`
- Original: `61058052` (`mov w1, #0x2b`)
- Patched: `A1028052` (`mov w1, #0x15`)
