# Settings

The Settings dialog lets you configure every aspect of a DCS Retribution campaign — from difficulty and doctrine to mission generation, plugins, and sandbox cheats. Open it by clicking the **gear (Settings) icon** in the top toolbar while a campaign is loaded. All changes take effect for the current campaign immediately.

## Settings categories

| Category | Description |
|---|---|
| [Difficulty](Difficulty-settings) | Controls how hard the AI fights and how forgiving the campaign rules are. |
| [Campaign Management](Campaign-Management-settings) | Options governing campaign pacing, budget, and map-level behavior. |
| [Campaign Doctrine](Campaign-Doctrine-settings) | Fine-tunes the tactical doctrine both sides use when planning missions. |
| [Pretense](Pretense-settings) | Settings for Pretense-mode campaigns and server integration. |
| [Mission Generator](Mission-Generator-settings) | Controls how individual DCS missions are built — packages, timing, and realism options. |
| [LUA Plugins](Plugins) | Enable or disable LUA script plugins that extend mission functionality. |
| [LUA Plugins Options](Plugin-Options) | Per-plugin configuration options for the enabled LUA plugins. |

## Saving and loading settings

The Settings dialog provides **Save Settings** and **Load Settings** buttons below the category list.

- **Save Settings** — opens a file dialog and exports the current campaign settings to a `.zip` archive of your choosing. The archive contains a JSON file with all settings values, making it easy to back up or share a configuration.
- **Load Settings** — opens a file dialog and imports a previously saved `.zip`, overwriting the current campaign settings with those stored in the archive. The UI updates immediately to reflect the loaded values.
- **Default settings on startup** — when DCS Retribution starts a new campaign it looks for a file named `Default.zip` in the settings directory. If the file exists, its contents are loaded as the starting configuration for the new campaign. If `Default.zip` does not exist, the application creates one from the built-in defaults, so the file will be present for future campaigns.

You can customise the defaults applied to every new campaign by saving your preferred settings as `Default.zip` in the settings directory.

## Cheat Menu

The **Cheat Menu** category is a debug and sandbox aid. It is not intended for normal play; it exists so campaign authors and testers can inspect or override game state without having to play through missions.

### Cheat toggles

| Toggle | Effect when enabled |
|---|---|
| **Enable Frontline Cheats** | Adds controls to the map that let you drag frontlines manually, bypassing the normal ground-combat resolution. |
| **Enable Base Capture Cheat** | Allows you to capture or release any base on the map instantly without fighting for it. |
| **Enable Runway State Cheat** | Lets you set the operational state of any runway directly, overriding damage and repair logic. |
| **Enable Instant Squadron Transfer Cheat** | Removes the travel time from squadron transfers, moving aircraft between bases immediately. |
| **Enable Air Wing adjustments** | Unlocks additional controls in the Air Wing management UI to adjust squadron composition beyond the normal limits. |
| **Enable OPFOR Buy/Sell actions Cheat** | Exposes the OPFOR purchase and sale actions in the UI so you can manually trigger or inspect enemy procurement decisions. |

### Money Cheat

The **Money Cheat** group adds instant budget buttons for the player (blue) side. Positive buttons add funds; negative buttons subtract them.

| Button | Effect |
|---|---|
| Cheat +25M | Add 25 million to blue budget |
| Cheat +50M | Add 50 million |
| Cheat +100M | Add 100 million |
| Cheat +200M | Add 200 million |
| Cheat +500M | Add 500 million |
| Cheat +1000M | Add 1 000 million |
| Cheat -25M | Subtract 25 million |
| Cheat -50M | Subtract 50 million |
| Cheat -100M | Subtract 100 million |
| Cheat -200M | Subtract 200 million |

Money cheat buttons are disabled when no campaign is loaded.

## Advanced (file-based) configuration

Some options are not exposed in the Settings dialog and must be edited in configuration files directly. See [Advanced configuration](Advanced-configuration) for details.