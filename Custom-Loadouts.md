###  Custom loadouts

**Note:** If you do not create a loadout for a specific mission type, that is fine. Retribution will simply revert to using the included defaults.

All DCS loadouts are selectable from the flight edit UI.

To create custom default loadouts, create a loadout for the aircraft in the DCS mission editor. Name the loadout `Retribution <mission type>`, where `<mission type>` is the exact name of the mission type shown in the UI. For example, "Retribution OCA/Aircraft".

The mission-type names you can use are the Retribution flight types, including:

`BARCAP`, `TARCAP`, `CAS`, `BAI`, `Strike`, `Anti-ship`, `SEAD`, `SEAD Escort`, `DEAD`, `Escort`, `Fighter sweep`, `Intercept`, `OCA/Runway`, `OCA/Aircraft`, `Armed Recon`, `AEW&C`, `Refueling`.

### You don't need a loadout for every mission type

Retribution searches a fallback chain, so a loadout for a related mission type is reused when a specific one isn't defined. For example: `SEAD Escort` falls back to `SEAD`; `Escort` and `Fighter sweep` fall back to `TARCAP`; `Intercept` falls back to `BARCAP`; `OCA/Aircraft` falls back to `BAI`, which in turn falls back to `CAS`; `DEAD` also falls back to `BAI`; and `OCA/Runway` falls back to `Strike`. Defining loadouts for the "base" types (BARCAP, CAS, SEAD, Strike, …) therefore covers many mission types automatically.

### The "Liberation" prefix

Retribution also accepts loadouts named `Liberation <mission type>` (for users migrating from DCS Liberation). Both prefixes are searched; which one takes priority is controlled by the **"Prefer custom Liberation payloads"** option in File → Preferences. With that option off (the default) `Retribution <type>` is searched first; with it on, `Liberation <type>` is searched first.

### Where DCS stores loadouts

Custom loadouts you create in the mission editor are saved by DCS under `Saved Games\DCS\MissionEditor\UnitPayloads\` (one `.lua` file per aircraft).