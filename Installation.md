**THIS INFORMATION IS OUTDATED (for v1.1) AND WILL BE UPDATED BIT LATER**

# Requirements
- legal [Garry's Mod](http://store.steampowered.com/app/4000/) Game copy.
- [Wiremod](http://steamcommunity.com/sharedfiles/filedetails/?id=160250458) addon installed
- [Advdupe2](http://steamcommunity.com/sharedfiles/filedetails/?id=773402917) addon installed for spawn ready pc

## Minimum server e2 settings requirements
- Tick quota at least 15000 or higher.
- Soft quota 4000 or higher.

## Recommended e2 settings
- wire_expression2_unlimited 1

### Or even better:
- wire_expression2_quotatick 300000
- wire_expression2_quotasoft 300000
- wire_expression2_unlimited 0 (important! or this will not work)

For work faster (warning: it can make lags for your!).

# Installation

## With advdupe2
1. Download repo as zip https://github.com/AlexALX/wiremod_e2_os/archive/master.zip
2. Extract files somewhere.
3. Copy files from advdupe2 folder to "Steam\steamapps\common\GarrysMod\garrysmod\data\advdupe2".
4. Start the game.
5. Get advanced duplicator 2 tools in hand.
6. Open "alx_pc_v1_1.txt" file and place it somewhere.
7. Open "alx_hdd.txt" file and place it near PC.
8. Open "cd_drive.txt" file and place it somewhere.
9. Get Wiremod tab - Tools - Wiring tool.
10. Wire "HDD_X" input on HDD Controller to HDD output on spawned HDD/CD Drive device.
11. You are ready to startup your PC.

## Manual creation
1. Copy folder alx_pc from expression2 to "Steam\steamapps\common\GarrysMod\garrysmod\data\expression2".
2. Start the game.
3. Get Wiremod tab - Chips, Gates - Expression 2 Tool in hands.
4. Open folder "alx_pc" in e2 editor.
5. Place e2 chip somewhere with BIOS_Chipset.txt file.
6. Do same and spawn another chips with CPU.txt, GPU.txt, HDD_Controller.txt and HDD.txt.
7. Get Memory - DHDD tool and spawn 1 or more HDD Banks near HDD chip.
8. Spawn one more DHDD for BIOS ROM.
9. Spawn two wire buttons (power/reset) without TOGGLE checkbox.
10. Spawn EGP, Digital Screen.
11. Spawn two wire indicators (Visuals->Indicators->Indicator).
12. Spawn any prop as BIOS Speaker.
13. Spawn Wire Gate "To Character" (connect NullByte on BIOS to Out on this gate).
14. Connect everything between chips using Wiring tool, don't forget connect every chip to BIOS.
15. If everything connected correct - you can boot PC now.

Have fun. :)