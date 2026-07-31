Running a Retribution mission with the dedicated server, even for single-player, can significantly improve frame rates, but may cause AI wingmen to behave strangely during taxi. While we have previously suggested running a server on the same machine as the client even for singleplayer as a way to improve performance, this no longer provides significant performance improvements since we now have a multi-threaded singleplayer client.

## How performance degradation manifests differently on a server

In singleplayer, the bottleneck is almost always the CPU, and performance issues manifest as low framerate or stuttering. On a server, performance issues do not manifest as low framerate because CPU cycles on the server are decoupled from framerate on the client. What you will see instead is aircraft flying backwards or warping/skipping around when the server is not able to keep up with the load.

## Dedicated Server set up without DCS server files

Create a small `.bat` file to launch DCS in dedicated-server mode:

1. Create a text file and name it something like `DCS server start.bat` — make sure the extension is `.bat`, not `.txt`.
2. Open it and paste this line (no quotes): `DCS.exe --server --norender -w DCS.server1` and save.
3. Move the file into your DCS `bin` directory, e.g. `X:\DCS World\bin`, and follow the instructions below.

To start the server, simply double-click the `.bat` file, which opens an instance of DCS that stays on the "DCS" splash screen — this is normal.

To manage your server, go to `X:\DCS World\WebGUI` and open `index.html`, which opens the WebUI server manager in your default browser.

*(On older installs the path may read `DCS World OpenBeta` instead of `DCS World`; OpenBeta has since been unified with the stable branch.)*


## Preparing the server

### Creating Missions folder

Check if C:\Users\<username>\Saved Games\DCS.server\Missions\ exists.

If the Missions folder is not present, create it manually.

### Modding `MissionScripting.lua`

Any DCS instance running dcs-retribution, be it a standalone installation or a dedicated server, must have a modified `MissionScripting.lua` in order for the LUA script to have access to the `os`, `io` and `lfs` packages.

When running on a standalone installation, usually (that is, if everything works as planned) the dcs-retribution program itself will replace the original `MissionScripting.lua` file with an edited version.

Of course, this is not possible when DCS run on a different machine, as a dedicated server.


In this case, you need to edit the file yourself.
The easiest way to do it is to replace the original file (`<dcs installation>\Scripts\MissionScripting.lua`) with the file in dcs-retribution distribution (`<dcs-retribution installation>\resources\scripts\MissionScripting.lua`).


Sometimes, you'll have an already modded file because you're using scripts that need access to specific packages.
That's alright, as long as the `os`, `io` and `lfs` packages are accessible.

To ensure this, simply be certain that these particular lines are commented out :

__Original:__

```lua
        sanitizeModule('os')
        sanitizeModule('io')
        sanitizeModule('lfs')
```

__Commented out:__

```lua
        --sanitizeModule('os')
        --sanitizeModule('io')
        --sanitizeModule('lfs')
```

*Be advised, as soon as you use the dcs-updater to install a new version of DCS, this file will be restored and you'll have to mod it again !*

### The specific case of *slmod*

If you're using [slmod](https://github.com/mrSkortch/DCS-SLmod), you have to be extra careful.

It also ships its own version of the `MissionScripting.lua` file (bundled in the slmod repo under `Scripts/net/Slmodv7_x/Original Files/`) which is used to replace DCS', and if you want the dcs-retribution script to work properly you have to edit it, too.
Go and edit this file : `<saved games>\dcs\Scripts\net\Slmodv7_x\SlmodMissionScripting.lua`, where `Slmodv7_x` is the version directory matching your installed slmod (e.g. `Slmodv7_6`). Check your install for the exact version folder name.

Make sure to comment the lines mentionned in the previous section.

You should also make the modification to the original file in DCS folder (see previous section), and the caveat about updating applies to *slmod* too.

### Environment variables

The dcs-retribution script will try and write the `state.json` file at the following locations, in order, using the first one that works :

- `%RETRIBUTION_EXPORT_DIR%` (an environment variable)
- the dcs-retribution install folder, stored in the mission (probably not the same on the server and on the computer that generated the mission)
- the system's temporary folder (as defined in the `%TEMP%` environment variable)
- the working directory — the `Missions\` subfolder of the DCS Saved Games write directory (`lfs.writedir()`)

This will be stated in the DCS log file (accessible in `<saved games>\dcs\logs\dcs.log`) like this :
```
INFO    SCRIPTING: DCSRetribution: The state.json file will be created in the DCS Retribution install folder : (D:\dev\_VEAF\dcs_retribution\state.json)
```

You can (and should) set the `%RETRIBUTION_EXPORT_DIR%` environment variable on your server. Please note that you'll have to restart DCS, and maybe even your server, depending on your configuration, before it's taken into account.

The script also honours `%RETRIBUTION_EXPORT_STAMPED_STATE%`: when set, it writes timestamped state files (rather than overwriting a single `state.json`), which can be useful for debugging or keeping a history of a mission's state exports.

### Other relevant settings

- **Server port:** Retribution's internal server listens on port **16880** by default. You can change it under **File → Preferences** (a restart is required for the new port to take effect).
- **Supercarrier deck-crew:** the **"Use supercarrier deck-crew"** option (Mission Generator settings, on by default) controls whether supercarrier deck crew are generated. Keep it in mind if you run carrier operations on a dedicated server.

## Preparing the mission

After installing dcs-retribution on a computer (let's call it the mission computer), configure it the way you like (including plugins, if you want), and start a new campaign.

At one point, you'll want to *fly* a mission. When you press the *Take off* button in dcs-retribution, it'll generate a mission : `<saved games>\dcs\missions\retribution_nextturn.miz`.

Now, you can simply copy the mission file to your server and run it.

**Note: It was previously the case that multiplayer .miz turns had to be opened and saved in the mission editor prior to use. This is NO longer required.**

## Getting the result of the mission

During the mission (at runtime, as we developers like to say), the state of the mission (destroyed units, captured bases) is written in the `state.json` file.

It should be updated whenever a destruction or capture event occurs. But sometimes this doesn't work, so you have to be careful.

When the mission is over, double-check that the `state.json` file is updated : check the file date, and if you dare, check its content.

If in doubt, end the mission on the server (running another mission is enough ; I keep one "empty" mission on each theater, it's very quick to run).

Then download the `state.json` file on the mission computer, and enter it in dcs-retribution, using the "Manually Submit [Advanced users]" button :

<img width="679" height="602" alt="Screenshot 2026-07-01 223824" src="https://github.com/user-attachments/assets/e563b0a2-a1b2-41f4-936d-abfa32a2b79b" />

If the "Waiting for mission completion" window is not visible anymore (you may have closed it, or the program), click the "Take off" button again to bring it back. **Note:** clicking "Take off" regenerates the mission and opens a fresh waiting window — it does not merely re-open the previous one. Since you are submitting an existing `state.json` from the server rather than flying the regenerated mission, just use the new waiting window's "Manually Submit [Advanced users]" button to load your downloaded state file.