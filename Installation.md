# Installation

This page describes how to install ALX PC and its required files.

## Requirements
* [Garry's Mod](https://store.steampowered.com/app/4000/Garrys_Mod/) game
* [Wiremod](https://steamcommunity.com/sharedfiles/filedetails/?id=160250458)
* [Advanced Duplicator 2](https://steamcommunity.com/workshop/filedetails/?id=773402917)

## Recommended Settings
The following settings are recommended for running ALX PC. These values can be increased if needed.
These settings are not required for installation, but can improve performance or enable additional features.

### Entity limits in multiplayer
* `sbox_maxwire_plugs 50`
* `sbox_maxwire_sockets 50`

### Expression2 settings
Unlimited quota:
* `wire_expression2_unlimited 1`

Or, alternatively, use higher quota limits:
* `wire_expression2_quotatick 300000`
* `wire_expression2_quotasoft 300000`
* `wire_expression2_unlimited 0`

**Important:** `wire_expression2_unlimited` must be set to `0` when using quota limits.

### Expression2 Extensions
Enable HTTP to load files from the web:
* `wire_expression2_extension_enable http`

Enable Remote Upload to allow running ALX OS E2 executables (e2r, e2p, e2z) on the Remote Executor:
* `wire_expression2_extension_enable remoteupload`

The following extensions are also recommended if they are not already enabled:
* `wire_expression2_extension_enable propcore` – better CD drive handlers
* `wire_expression2_extension_enable file` – load files from `garrysmod/data/e2files`
* `wire_expression2_extension_enable sound` – ability to play sounds

### Additional useful convars
* `wire_expression2_file_max_size 5000` – change the max file size to 5MB that you can open using file commands (standalone readers, file upload to HDD).

### MIDI Player
If you want to use the MIDI player, the following settings are recommended for better playback:
* `wire_expression2_maxsounds 128`
* `wire_expression2_sound_burst_max 64`
* `wire_expression2_sound_burst_rate 0`

After changing Expression2 settings, run `wire_expression2_reload` or reload the map.

## Installation Methods
ALX PC can be installed in several ways.

### Workshop (Recommended)
The easiest way to install ALX PC is through the Steam Workshop.

1. Subscribe to the [ALX PC Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2075107429) item.
2. Make sure all required dependencies are installed: [Wiremod](https://steamcommunity.com/workshop/filedetails/?id=160250458) and [Advanced Duplicator 2](https://steamcommunity.com/workshop/filedetails/?id=773402917).
3. Start or restart Garry's Mod.

### Manual Installation
The GitHub repository contains the ALX PC files in several directories because Garry's Mod stores different types of files in different locations.

**Do not copy the entire repository into a single Garry's Mod directory.** 
The contents of several repository directories must be copied to their corresponding Garry's Mod locations.

1. [Download the repository as ZIP](https://github.com/AlexALX/wiremod_e2_os/archive/refs/heads/master.zip) or clone it.
2. Copy the following directories to `garrysmod/data/`:
`advdupe2 expression2 gpuchip spuchip starfall`
3. Copy the sound files from `workshop/sound/generaluser-gs` to `garrysmod/sound/` (create the directory if it does not exist).
4. After copying all required files, restart Garry's Mod.

## Next Step
ALX PC is not provided as a single pre-built computer.

After installation, the individual ALX PC components need to be spawned from Advanced Duplicator 2 and assembled into a working computer.

Continue with [Assembling ALX PC](Assembling-ALX-PC).
