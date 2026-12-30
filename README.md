# P4G Switch Mod Ports

A repository of Persona 4 Golden PC mods ported to Nintendo Switch (USA v1.0.2, Title ID `010062B01525C000`, `main` Build ID `66B2B6D53549A6364A43F69E282E3882F4D7028E`).

> [!WARNING]
> These Switch ports were created with the assistance of AI/LLM tools. While basic checks and conversions were performed, minor issues or untested edge cases may remain. Back up your saves before use.

Compatible with **GoldenRecomp** (`mods/`), **Atmosphère** (`atmosphere/exefs_patches/`), and Switch emulators that support `.pchtxt` ExeFS patches.

## Ported Mods

### P4 Opening Movie
- **Original Authors:** Tekka, Pixelguin, AnimatedSwine37
- **PC Source:** https://gamebanana.com/mods/50955
- **Type:** ExeFS patch (`.pchtxt`)
- **Download:** [`ExeFS/P4 Opening Movie/p4g-opening-movie-switch.zip`](ExeFS/P4%20Opening%20Movie/p4g-opening-movie-switch.zip)
- **What it does:** Replaces the *Shadow World* opening movie (`0x2B` / `P4CTOP3_E`) with *Pursuing My True Self* (`0x15` / `P4CTOP1`) from the original Persona 4.

### Constant Music Volume During Dialogue
- **Original Author:** INSBDominator
- **PC Source:** https://gamebanana.com/mods/758955
- **Type:** ExeFS patch (`.pchtxt`)
- **Download:** [`ExeFS/Constant Music Volume During Dialogue/p4g-no-music-ducking-switch.zip`](ExeFS/Constant%20Music%20Volume%20During%20Dialogue/p4g-no-music-ducking-switch.zip)
- **What it does:** Stops the game from lowering (ducking) background music volume during voiced dialogue.

### 'Damn that's crazy bro but did I ask' Title Screen
- **Original Author:** SimonFoxcoon
- **PC Source:** https://gamebanana.com/mods/9650
- **Vita Port:** https://github.com/ARandomGuy231/p4gvitamodports
- **Type:** RomFS / `data_e.cpk` overlay (`data_e/title/title.bin`)
- **Download:** [`Textures/'Damn that's crazy bro but did I ask' Title Screen/p4g-did-i-ask-title-switch.zip`](Textures/'Damn%20that's%20crazy%20bro%20but%20did%20I%20ask'%20Title%20Screen/p4g-did-i-ask-title-switch.zip)
- **What it does:** Replaces *Press Any Button* / *Persona 4 Golden* title text with *Damn that's crazy bro* and the P4G logo with *But Did I ask?* (re-encoded from Vita 4bpp/8bpp swizzled TMX to Switch 32-bit RGBA TMX).

### P4 The Animation Portraits
- **Original Author:** hellkrai (64-bit update from GameBanana 542158)
- **PC Source:** https://gamebanana.com/mods/542158
- **Type:** RomFS / `data_e.cpk` overlay (`battle/panel/btlpanel.bin`, `battle/panel/btlpnlop.bin`, `camp/party/party.bin`)
- **Download:** [`Textures/P4 Animation Portraits/p4g-p4a-portraits-hd-switch.zip`](Textures/P4%20Animation%20Portraits/p4g-p4a-portraits-hd-switch.zip)
- **What it does:** Replaces the party member battle and camp portraits with HD artwork from *Persona 4 The Animation* (native PC 64-bit `.spr` files packed into Switch archives).

### Colorful Skills+ (P4G Style)
- **Original Authors:** Pixelguin, rudiger_gb
- **PC Source:** https://gamebanana.com/mods/55650
- **Type:** `data_e.cpk` `init_free.bin` overlay (`data_e/init_free/init/camp.arc`)
- **Download:** [`UI/Colorful Skills+/p4g-colorful-skills-p4g-switch.zip`](UI/Colorful%20Skills+/p4g-colorful-skills-p4g-switch.zip)
- **What it does:** Colors the Persona skill and inventory item icons (P4G Style v4.0.1) using the exact-size PC 64-bit `c_main01x2.spr` inside Switch `init/camp.arc` without replacing the full `init_free.bin`.

### Detailed Descriptions
- **Original Author:** rudiger_gb
- **PC Source:** https://gamebanana.com/mods/447992
- **Type:** `data_e.cpk` overlay (`data_e/init.bin`)
- **Download:** [`UI/Detailed Descriptions/p4g-detailed-descriptions-switch.zip`](UI/Detailed%20Descriptions/p4g-detailed-descriptions-switch.zip)
- **What it does:** Replaces vague/inaccurate skill, item, skill card, quest, and Social Link descriptions with clear, accurate ones (6 `.bmd` files packed into Switch `data_e/init.bin`).

### Ultimate Cheat Sheet
- **Includes (PC 64-bit):**
  - Social Link Cheat Sheet 64 (v1.0.1): https://gamebanana.com/mods/427555
  - Classroom Cheat Sheet 64 (v1.0.2): https://gamebanana.com/mods/427649
  - Cooking Cheat Sheet 64 (v1.0.1): https://gamebanana.com/mods/427658
- **Type:** `data_e.cpk` overlay (`data_e/...`, 174 files, zero overlaps)
- **Download:** [`UI/Ultimate Cheat Sheet/p4g-ultimate-cheat-sheet-switch.zip`](UI/Ultimate%20Cheat%20Sheet/p4g-ultimate-cheat-sheet-switch.zip)
- **What it does:** Combines inline hints for Social Link dialogue choices, classroom/exam answers, and cooking choices into a single pack.

### Igor Blinks
- **Original Author:** rudiger_gb
- **PC Source (64-bit):** https://gamebanana.com/mods/465344 (updated from https://gamebanana.com/mods/250286)
- **Type:** `data.cpk` overlay (`data/model/npc2/n4951_0.AMD`)
- **Download:** [`Models/Igor Blinks/p4g-igor-blinks-switch.zip`](Models/Igor%20Blinks/p4g-igor-blinks-switch.zip)
- **What it does:** Makes Igor's Velvet Room model blink like everyone else's.

### Keep Inventory in NG+
- **PC Source:** https://gamebanana.com/mods/702870
- **Type:** ExeFS patch (`.pchtxt`) + `data.cpk` overlay (`data/scheduler/scheduler_03.bf`, `scheduler_04.bf`)
- **Download:** [`QoL/Keep Inventory in NG+/p4g-keep-inventory-ngplus-switch.zip`](QoL/Keep%20Inventory%20in%20NG+/p4g-keep-inventory-ngplus-switch.zip)
- **What it does:** Prevents your inventory from being cleared when creating a NG+ save file by skipping the `SetItemNum(i, 0)` loop (`0..0x9FF`) inside the NG+ clear-data transition (`0x2B19A0`), paired with the NG+ scheduler scripts. Must be enabled before beating the game to preserve items.

### Rise Persona Stat Fix
- **PC Source:** https://gamebanana.com/mods/695493
- **Type:** `data_e.cpk` `init_free.bin` overlay (`data_e/init_free/battle/PERSONA.TBL`)
- **Download:** [`QoL/Rise Persona Stat Fix/p4g-rise-stat-fix-switch.zip`](QoL/Rise%20Persona%20Stat%20Fix/p4g-rise-stat-fix-switch.zip)
- **What it does:** Fixes Rise's evolved Persona stats resetting to 2 after maxing her Social Link (exact `41,504` B `PERSONA.TBL` match).

### Restored Aika Bait Events
- **PC Source:** https://gamebanana.com/mods/688013
- **Type:** `data_e.cpk` overlay (`data_e/event_data/script/E860_065A.bf`)
- **Download:** [`QoL/Restored Aika Bait Events/p4g-aika-bait-events-switch.zip`](QoL/Restored%20Aika%20Bait%20Events/p4g-aika-bait-events-switch.zip)
- **What it does:** Restores Aiya's unused/cut daughter delivery bait events.

### Party AI Fixes
- **PC Source:** https://gamebanana.com/mods/536102
- **Type:** `data_e.cpk` `init_free.bin` overlay (`data_e/init_free/battle/AICALC.TBL`)
- **Download:** [`QoL/Party AI Fixes/p4g-party-ai-fixes-switch.zip`](QoL/Party%20AI%20Fixes/p4g-party-ai-fixes-switch.zip)
- **What it does:** Replaces the embedded `friend.bf` AI script (`seg[9]`) inside Switch `battle/AICALC.TBL` to remove RNG checks and improve AI party member tactics (inspired by P3FES).

### Final Boss Skill Bugfix
- **PC Source:** https://gamebanana.com/mods/596563
- **Type:** `data_e.cpk` `init_free.bin` overlay (`data_e/init_free/battle/SKILL.TBL`)
- **Download:** [`QoL/Final Boss Skill Bugfix/p4g-final-boss-skill-fix-switch.zip`](QoL/Final%20Boss%20Skill%20Bugfix/p4g-final-boss-skill-fix-switch.zip)
- **What it does:** Fixes the final boss's *Fury of Yasogami* skill bug (exact `22,048` B `SKILL.TBL` match).

### "Welcome Home" fix
- **PC Source:** https://gamebanana.com/mods/528490
- **Type:** `data.cpk` overlay (`data/field/pack/fd007_002.arc`)
- **Download:** [`QoL/Welcome Home fix/p4g-welcome-home-fix-switch.zip`](QoL/Welcome%20Home%20fix/p4g-welcome-home-fix-switch.zip)
- **What it does:** Matches Dojima residence "welcome home" text boxes to their voice lines (`f007.bf` packed into `fd007_002.arc`).

### Better Expressions for Battle Prompts
- **PC Source:** https://gamebanana.com/mods/627177
- **Type:** `data.cpk` overlay (`data/tex2/battle/cutin/syoudaku/...`, 24 `.dds` files)
- **Download:** [`Textures/Better Expressions for Battle Prompts/p4g-better-battle-prompts-switch.zip`](Textures/Better%20Expressions%20for%20Battle%20Prompts/p4g-better-battle-prompts-switch.zip)
- **What it does:** Replaces the All-Out Attack and follow-up attack prompt bustups with more expressive portraits.

### P5 Like Fast Forward
- **PC Source:** https://gamebanana.com/mods/684288
- **Type:** ExeFS patch (`.pchtxt`)
- **Download:** [`ExeFS/P5 Like Fast Forward/p4g-p5-fast-forward-switch.zip`](ExeFS/P5%20Like%20Fast%20Forward/p4g-p5-fast-forward-switch.zip)
- **What it does:** Keeps background music playing during cutscene fast-forward (`0x141F48` -> `nop`) and silences the VHS fast-forward sound effect (`0x141F50` -> `nop`).


