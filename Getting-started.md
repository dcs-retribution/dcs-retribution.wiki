# How to get DCS Retribution?
## Download:
It is **HIGHLY** recommended that you download an up-to-date preview build, unless the stable release build is very new. Downloading an out-of-date release build is one of the most common mistakes new users make. Out-of-date release builds will almost certainly not work with the latest version of DCS. Now that you've been warned, pick one of the two below.

1. [Stable release (WARNING: very likely to be outdated.)](https://github.com/dcs-retribution/dcs-retribution/releases)
2. [Preview builds (Recommended for most users. Yes, that means you.)](Preview-builds)

Stable releases get outdated very quickly. Unless the current release build is pretty new (i.e. there have been no DCS updates since it was released), you are better off using the alpha preview build, which are far more up to date. Retribution is under active development and there is typically at least one new alpha build a week. We suggest that users update regularly, particularly whenever support for new DCS updates are implemented. If you're not sure which build to use, ask on Discord (though most of the time, the recommendation will be the latest alpha). Click on the Preview Builds link above for instructions on how to download them.

---
## Installation:

1. Extract the zip file to any directory other than Program Files and Program Files (x86). C:\Users\<Username>\Saved Games\ is a recommended location (it would look like C:\Users\<Username>\Saved Games\dcs_retribution\ when you're done). This _will be_ the install directory. It should preferably be a directory that's accessible without requiring Administrator privileges. Otherwise, in the shortcut's compatibility tab, select "Run this program as an administrator".

2. Do NOT overwrite an old install with a new one. Delete the old version first before installing a new build.

3. Then launch `retribution_main.exe` to launch DCS Retribution.

First launch splash screen

<img width="1504" height="925" alt="splash" src="https://github.com/user-attachments/assets/42331733-1240-43b0-9312-f296756359fe" />

**Important Note before you launch DCS Retribution :**

DCS Retribution will modify the following file in your DCS installation: `<DCS Installation Directory>/Scripts/MissionScripting.lua`. This allows Retribution to record information about mission events. This will **not** prevent you from passing the integrity check to join multiplayer servers.

This file will be modified whenever DCS Retribution is opened and the original will be replaced when DCS Retribution is closed.

**You must always launch DCS Retribution before you launch DCS.**

If you don't, DCS will load the file before it is changed and DCS Retribution will not be able to retrieve mission progress.

If DCS performs an update after you have already launched Retribution, you should relaunch Retribution and DCS after the update is complete. This is because the update will have overwritten the MissionScripting.lua file that Retribution had modified.

Permanently modifying this file (e.g. editing it and setting it to read only) is not recommended as connecting to multiplayer servers with an unsanitised MissionScripting.lua is a potential security risk. This is why Retribution replaces the file with the original upon exit.

Experienced users can also disable the automatic modification of the `MissionScripting.lua`. This can be achieved by leaving the `DCS Installation Directory` preference empty.

**Warning**: If you leave the `DCS Installation Directory` empty, you have to manually edit the `MissionScripting.lua`. Otherwise DCS Retribution can not work properly. This is only recommended for expert users who understand and accept the security risk of doing so. We do not recommend leaving the file modified permanently. A description on how to manually edit the file can be found in the [Dedicated-Server-Guide](https://github.com/dcs-retribution/dcs-retribution/wiki/Dedicated-Server-Guide#modding-missionscriptinglua).

---
### Preferences

The **File → Preferences** window is where you set the paths and app-level options Retribution needs. On first launch you may be prompted for these automatically. Available settings:

- *DCS saved game directory* - your DCS Saved Games folder (where Retribution reads/writes its data)
- *DCS installation directory* - your DCS install (leave empty to skip automatic `MissionScripting.lua` modification, as noted above)
- *Theme (requires restart)* - UI theme selection
- *Prefer custom Liberation payloads* - use the bundled Liberation payloads in preference to your own
- *Server port (requires restart)* - the port Retribution's internal server listens on
- *Setup preferences on every start* - re-open this preferences prompt each time Retribution launches

---
# Start your first campaign

### New Game

In the top left corner, click on **File** --> **New Game** to start the new campaign wizard.

<img width="405" height="257" alt="new-game" src="https://github.com/user-attachments/assets/1aa1f40f-adf0-4a62-b686-a9e5e14ed4fd" />

---
### Introduction

Click on next to start campaign configuration

![New game wizard](https://user-images.githubusercontent.com/67376231/140951605-5f377f3f-055d-4636-91e5-f63daa6066aa.png)

---
### Theater configuration

Choose your campaign/map and start date. Be aware of campaigns listing heavy performance impact, as they may need more tweaking of [Performance Options](Performance-Options).

<img width="1554" height="869" alt="new-game-wizard" src="https://github.com/user-attachments/assets/2015fae7-7734-4f02-9e51-51a19595a11c" />

1. Choose your campaign (implies the DCS map)
2. Campaign author & remarks
3. Performance impact
4. Invert Map - Inverts the factions starting positions
5. Time period / starting date (start date will affect weapon availability if turned on via options at a later stage)

---
### Faction selection

You can use the default factions shown (what the author intended) or choose your Player Faction and Enemy Faction. Note that the list of available aircraft is what's available for the campaign designer and not necessarily what will be available in the campaign.

<img width="1554" height="942" alt="faction-selection" src="https://github.com/user-attachments/assets/443bd72e-b301-4549-af35-556e748755e3" />

---
### Generator options

Select any additional generation options you'd like to use.

<img width="1673" height="964" alt="generator-options" src="https://github.com/user-attachments/assets/7a486936-7be3-483f-9328-0888798d6bdd" />

Generator settings:
- *No Aircraft Carriers* - select if you don't want any CVNs in your campaign, even if the faction you selected has them available
- *No LHA* - select if you don't want any LHAs in your campaign, even if the faction you selected has them available
- *No Player Navy* - select whether you want combat ships in your campaign being generated or not
- *No Enemy Navy* - select whether you want enemy combat ships in your campaign being generated or not
- *Squadrons start at full capacity* - the campaign will start with all squadrons at full strength, given enough room at the airfield in question. Each squadron's capacity can be defined during Air Wing Configuration.
- *Player starting budget* - amount of money available at the beginning of the campaign to procure aircraft / ground units
- *Enemy starting budget* - the enemy's starting money for the same purpose

(The DCS Supercarrier option is not on this page — it is set on the **Campaign options** page next, and can also be changed later in the in-game settings.)

Mod settings:
* If you want any of these mods considered during your campaign generators, please select accordingly
* You are required to have the selected mods already installed and operational prior to DCS Retribution campaign generation. Retribution does not bundle these mods and will not download them for you.
* Even with a mod installed and selected here, its units only appear if the **factions** you chose actually include them — otherwise Retribution generates no missions using them.

---
### Campaign options


<img width="1673" height="964" alt="campaign-options" src="https://github.com/user-attachments/assets/e112c7c4-1c74-4c98-b03f-815a0a231296" />

Economy options:
- *Player income multiplier* - defines the multiplier of the player per-round income which depends on the type and number of [objectives](Custom-Campaigns#objective-locations) held
- *Enemy income multiplier* - defines the multiplier of the enemies per-round income which depends on the type and number of [objectives](Custom-Campaigns#objective-locations) held

Adjust difficulty and economy options as desired. A greater budget and income multiplier for the enemy will increase campaign difficulty. Note that more purchasing power can result in the campaign becoming busier as more units such as aircraft and vehicles appear during play. If this affects FPS, try reducing the income multipliers.

The player assists section enables automatic management of repairs and purchases so the player can focus on other aspects of the campaign. These options can be toggled later in the game settings. These options are described in detail in [Settings](Settings).

The DCS Supercarrier option also lives on this page (and can be changed later in the in-game settings). For a full run-down of all the settings possible here, see [Settings](Settings).

Also note, you can load previously saved settings configurations if you have exported them from other games.

---
### Conclusion

![image](https://user-images.githubusercontent.com/67376231/140957674-45cfd319-a2dc-4f96-b109-4bf6c0387b77.png)

---
### Air Wing Configuration aka Squadrons

<img width="1187" height="800" alt="air-wing-config" src="https://github.com/user-attachments/assets/cae6435f-6dbf-4099-b101-b52bac2e9e2b" />

The list of available squadrons is affected by the following factors:
* Campaign configuration, done by the campaign author
* Chosen faction
* Available squadrons (custom & auto generated)

See [Air wing configuration](Air-Wing-Configuration) for more details.

---

If you are happy with your choices, close the squadrons window and trigger the campaign generation.

<img width="1651" height="925" alt="campaign-created" src="https://github.com/user-attachments/assets/002efb04-a7be-4785-9bc2-e0fdfdd4f405" />

Voila! Your campaign has been generated! We recommend you save your game at this point.