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

### 'Damn that's crazy bro but did I ask' Title Screen
- **Original Author:** SimonFoxcoon
- **PC Source:** https://gamebanana.com/mods/9650
- **Vita Port:** https://github.com/ARandomGuy231/p4gvitamodports
- **Type:** RomFS / `data_e.cpk` overlay (`data_e/title/title.bin`)
- **Download:** [`Textures/'Damn that's crazy bro but did I ask' Title Screen/p4g-did-i-ask-title-switch.zip`](Textures/'Damn%20that's%20crazy%20bro%20but%20did%20I%20ask'%20Title%20Screen/p4g-did-i-ask-title-switch.zip)
- **What it does:** Replaces *Press Any Button* / *Persona 4 Golden* title text with *Damn that's crazy bro* and the P4G logo with *But Did I ask?* (re-encoded from Vita 4bpp/8bpp swizzled TMX to Switch 32-bit RGBA TMX).

## Patch Details (`P4 Opening Movie`)

- Build ID: `66B2B6D53549A6364A43F69E282E3882F4D7028E`
- Offset (`@flag offset_shift 0x100`): `0x00262270`
- Original: `61058052` (`mov w1, #0x2b`)
- Patched: `A1028052` (`mov w1, #0x15`)
