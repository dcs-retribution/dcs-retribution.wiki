# Plugin Options

Per-plugin configuration for the **LUA Plugins Options** settings tab. Only plugins that expose at least one option appear here. To enable or disable a plugin, see [Plugins](Plugins). For how the plugin system works (plugin.json, scripting, custom plugins), see [Lua Plugins](Lua-Plugins).

---

## Moose Autolase

MOOSE-based JTAC autolase plugin. Two JTAC units (Alpha and Bravo) can be configured independently with separate radio frequencies, smoke, and coverage radii.

| Option | Default |
| --- | --- |
| JTAC Alpha - Smoke On/Off | `True` |
| JTAC Alpha - UHF Frequency | `250` |
| JTAC Alpha - VHF Frequency | `123` |
| JTAC Alpha - Maximum Lasing Targets | `1` |
| JTAC Alpha - Notify Radius (NM) | `50` |
| JTAC Bravo - Smoke On/Off | `True` |
| JTAC Bravo - UHF Frequency | `251` |
| JTAC Bravo - VHF Frequency | `124` |
| JTAC Bravo - Maximum Lasing Targets | `1` |
| JTAC Bravo - Notify Radius (NM) | `50` |
| Danger Close Radius (NM) | `1.0` |
| Debug Mode | `False` |

**JTAC Alpha - Smoke On/Off** (mnemonic: `JtacAlphaSmoke`) — Whether the Alpha JTAC marks targets with smoke in addition to lasing them. Default: `True`.

**JTAC Alpha - UHF Frequency** (mnemonic: `JtacAlphaUHF`) — UHF radio frequency (MHz) for the Alpha JTAC's broadcasts. Default: `250`.

**JTAC Alpha - VHF Frequency** (mnemonic: `JtacAlphaVHF`) — VHF radio frequency (MHz) for the Alpha JTAC's broadcasts. Default: `123`.

**JTAC Alpha - Maximum Lasing Targets** (mnemonic: `JtacAlphaTargetsMax`) — Maximum number of simultaneous targets the Alpha JTAC will lase. Default: `1`.

**JTAC Alpha - Notify Radius (NM)** (mnemonic: `JtacAlphaRadiusNM`) — Radius within which pilots are notified of Alpha JTAC lasing events. Default: `50` NM.

**JTAC Bravo - Smoke On/Off** (mnemonic: `JtacBravoSmoke`) — Whether the Bravo JTAC marks targets with smoke in addition to lasing them. Default: `True`.

**JTAC Bravo - UHF Frequency** (mnemonic: `JtacBravoUHF`) — UHF radio frequency (MHz) for the Bravo JTAC's broadcasts. Default: `251`.

**JTAC Bravo - VHF Frequency** (mnemonic: `JtacBravoVHF`) — VHF radio frequency (MHz) for the Bravo JTAC's broadcasts. Default: `124`.

**JTAC Bravo - Maximum Lasing Targets** (mnemonic: `JtacBravoTargetsMax`) — Maximum number of simultaneous targets the Bravo JTAC will lase. Default: `1`.

**JTAC Bravo - Notify Radius (NM)** (mnemonic: `JtacBravoRadiusNM`) — Radius within which pilots are notified of Bravo JTAC lasing events. Default: `50` NM.

**Danger Close Radius (NM)** (mnemonic: `DangerCloseNM`) — Distance from friendly units within which the JTAC will not lase targets, to avoid fratricide. Default: `1.0` NM.

**Debug Mode** (mnemonic: `MooseAutolaseDebug`) — Enables verbose console output for troubleshooting the Autolase script. Default: `False`.

---

## Moose Soundhandler

Plays radio-call and combat sound effects in response to in-game events. Audio cues are bundled into the generated mission file.

| Option | Default |
| --- | --- |
| Play Sounds to Involved Group Only | `True` |
| Play SAM Sounds for Ship Surface to Air Missiles | `True` |
| Play Sounds for Own Jet Cannons | `True` |
| Debug Mode | `False` |

**Play Sounds to Involved Group Only** (mnemonic: `SoundToGroupOnly`) — When enabled, sound effects are transmitted only to the group directly involved in the event rather than all players. Default: `True`.

**Play SAM Sounds for Ship Surface to Air Missiles** (mnemonic: `ShipSamSounds`) — Whether ship-launched SAMs trigger the associated warning sound cues. Default: `True`.

**Play Sounds for Own Jet Cannons** (mnemonic: `PlayOwnShootingGuns`) — Whether cannon-fire from your own aircraft triggers a sound cue. Default: `True`.

**Debug Mode** (mnemonic: `SoundDebug`) — Enables verbose console output for troubleshooting the Soundhandler script. Default: `False`.

---

## Moose Airboss

MOOSE-based carrier air-traffic control (CASE I/II/III) with LSO and Marshal voice comms, configurable recovery windows, and optional rescue helo, recovery tanker, and AWACS.

| Option | Default |
| --- | --- |
| Enable Airboss for LHA | `True` |
| Enable Airboss Recovery Tanker | `False` |
| Enable Airboss AWACS | `False` |
| Enable Airboss Rescue Helo (Required for MSRS) | `True` |
| Rescue Helo Max Distance (nm) | `50` |
| Use UH-60L Mod for Rescue Helo | `False` |
| Rescue Duration (mins) | `3` |
| Rescue Zone Radius (nm) | `15` |
| Recovery Window Start Time (mins) | `30` |
| Recovery Window Length (mins) | `60` |
| Force Despawn AI Units after n minutes | `5` |

**Enable Airboss for LHA** (mnemonic: `enableForLHA`) — Activates the Airboss system for LHA-type carriers in addition to carriers. Default: `True`.

**Enable Airboss Recovery Tanker** (mnemonic: `enableTanker`) — Spawns a dedicated recovery tanker orbiting the carrier during recovery operations. Default: `False`.

**Enable Airboss AWACS** (mnemonic: `enableAWACS`) — Spawns an AWACS aircraft to support carrier operations. Default: `False`.

**Enable Airboss Rescue Helo (Required for MSRS)** (mnemonic: `enableRescueHelo`) — Spawns a rescue helicopter near the carrier. Required for the MOOSE Rescue Helo System (MSRS). Default: `True`.

**Rescue Helo Max Distance (nm)** (mnemonic: `rescueHeloDistance`) — Maximum distance (NM) from the carrier the rescue helo will patrol or respond. Default: `50` nm.

**Use UH-60L Mod for Rescue Helo** (mnemonic: `useUH60mod`) — Uses the UH-60L community mod as the rescue helicopter instead of the default. Default: `False`.

**Rescue Duration (mins)** (mnemonic: `rescueDuration`) — How long (minutes) the rescue helo spends on a rescue pick-up before returning. Default: `3` mins.

**Rescue Zone Radius (nm)** (mnemonic: `rescueZoneRadius`) — Radius of the rescue zone around the downed pilot within which the helo will search. Default: `15` nm.

**Recovery Window Start Time (mins)** (mnemonic: `windowStartOption`) — How many minutes into the mission the first carrier recovery window opens. Default: `30` mins.

**Recovery Window Length (mins)** (mnemonic: `windowLengthOption`) — Duration of each recovery window in minutes. Default: `60` mins.

**Force Despawn AI Units after n minutes** (mnemonic: `despawnMinutesAfterLanding`) — AI carrier aircraft are automatically despawned this many minutes after landing, freeing deck space. Default: `5` mins.

---

## Carsten's Arty Spotter

Lets players call in friendly artillery fire missions on map-marked positions, with control over timing, salvo size, dispersion, and spotting range.

| Option | Default |
| --- | --- |
| Time to impact of the rounds | `15` |
| Salvo quantity | `5` |
| Impact radius | `150` |
| Max spotting distance (in km) | `15` |

**Time to impact of the rounds** (mnemonic: `user_fireDelay`) — Seconds between the fire order and the first round impacting the target. Default: `15` s.

**Salvo quantity** (mnemonic: `user_quantity`) — Number of rounds fired per fire mission. Default: `5`.

**Impact radius** (mnemonic: `user_spread`) — Dispersion radius (metres) of the artillery rounds around the target point. Default: `150` m.

**Max spotting distance (in km)** (mnemonic: `user_spottingDistance`) — Maximum distance (km) from a spotter at which a target can be marked for an artillery mission. Default: `15` km.

---

## Mbot Call Artillery Script

Alternative artillery fire-support script that lets players direct land (and optionally ship) gunfire onto marked targets.

| Option | Default |
| --- | --- |
| Enable ship artillery | `True` |

**Enable ship artillery** (mnemonic: `shipArtilleryEnable`) — When enabled, naval vessels with gun armament participate in artillery fire missions called through this script. Default: `True`.

---

## BigEye EWR

Early-warning radar that broadcasts prioritised text threat reports to pilots, tuned per coalition by available sensors (datalink, RWR, IRST). Supports NCTR and NATO-name reporting. An alternative to the EWRS script.

| Option | Default |
| --- | --- |
| Time to display messages (Secs) | `10` |
| High Priority Reports Frequency (Secs, No less than Time to display | `15` |
| Default Priority Report Frequency (Secs) | `30` |
| Low Priority Report Frequency (Secs) | `60` |
| GCI Report Frequency (Secs) | `5` |
| Enable Reports | `True` |
| Maximum Reported Units | `5` |
| Enable NCTR (For post 2000) | `True` |
| BLUE Has Datalink | `False` |
| BLUE Has RWR | `True` |
| BLUE Has IRST | `False` |
| RED Has Datalink | `False` |
| RED Has RWR | `True` |
| RED Has IRST | `False` |
| Report using NATO Names | `True` |

**Time to display messages (Secs)** (mnemonic: `displayMessageTime`) — How long (seconds) each EWR text message remains on screen. Default: `10` s.

**High Priority Reports Frequency (Secs, No less than Time to display** (mnemonic: `highReportFrequencyPreference`) — Minimum interval (seconds) between high-priority contact broadcasts. Must not be less than the display time. Default: `15` s.

**Default Priority Report Frequency (Secs)** (mnemonic: `defaultReportFrequencyPreference`) — Minimum interval (seconds) between standard-priority contact broadcasts. Default: `30` s.

**Low Priority Report Frequency (Secs)** (mnemonic: `lowReportFrequencyPreference`) — Minimum interval (seconds) between low-priority contact broadcasts. Default: `60` s.

**GCI Report Frequency (Secs)** (mnemonic: `gciReportFrequency`) — How often (seconds) GCI summary reports are broadcast. Default: `5` s.

**Enable Reports** (mnemonic: `defaultEnableReportPreference`) — Master switch for all EWR text broadcasts. Default: `True`.

**Maximum Reported Units** (mnemonic: `maxReportUnits`) — Maximum number of distinct contacts included in a single report message. Default: `5`.

**Enable NCTR (For post 2000)** (mnemonic: `isAvailableNCTR`) — Enables Non-Cooperative Target Recognition so EWR can identify aircraft types (intended for post-2000 scenarios). Default: `True`.

**BLUE Has Datalink** (mnemonic: `blueHasDLINK`) — Whether the blue coalition benefits from datalink sensor fusion in contact detection and reporting. Default: `False`.

**BLUE Has RWR** (mnemonic: `blueHasRWR`) — Whether blue coalition pilots receive RWR cues that feed into EWR reports. Default: `True`.

**BLUE Has IRST** (mnemonic: `blueHasIRST`) — Whether the blue coalition has access to Infrared Search and Track for passive contact detection. Default: `False`.

**RED Has Datalink** (mnemonic: `redHasDLINK`) — Whether the red coalition benefits from datalink sensor fusion in contact detection and reporting. Default: `False`.

**RED Has RWR** (mnemonic: `redHasRWR`) — Whether red coalition pilots receive RWR cues that feed into EWR reports. Default: `True`.

**RED Has IRST** (mnemonic: `redHasIRST`) — Whether the red coalition has access to Infrared Search and Track for passive contact detection. Default: `False`.

**Report using NATO Names** (mnemonic: `reportUnitNameNATO`) — When enabled, aircraft are reported by NATO reporting name (e.g. "Flanker") rather than by DCS internal type designation. Default: `True`.

---

## CTLD

Complete Troops and Logistics Deployment. Options tailor the CTLD script's behaviour within Retribution-generated missions, including JTAC autolase, smoke, sling loading, and airlift crates.

| Option | Default |
| --- | --- |
| Tailor CTLD for the Retribution specific missions | `True` |
| Create logistic unit in each pickup zone | `True` |
| CTLD Use smoke in zones | `True` |
| Automatically spawn crates for airlift | `False` |
| Use real sling loading | `False` |
| JTAC Autolase | `True` |
| JTAC Use smoke | `True` |
| JTAC Use FC3 laser code (1113) | `False` |
| CTLD Debug | `False` |

**Tailor CTLD for the Retribution specific missions** (mnemonic: `tailorctld`) — Applies Retribution-specific adjustments to CTLD behaviour. Disable this to use CTLD in its default mode, which allows all standard CTLD features including custom crates and zones defined in the Mission Editor. Default: `True`.

**Create logistic unit in each pickup zone** (mnemonic: `logisticunit`) — Spawns a logistic unit at each defined pickup zone so troops and cargo can be loaded. Default: `True`.

**CTLD Use smoke in zones** (mnemonic: `smoke`) — Places smoke markers inside CTLD pickup and drop-off zones to aid visual identification. Default: `True`.

**Automatically spawn crates for airlift** (mnemonic: `airliftcrates`) — Pre-spawns cargo crates at airlift zones at mission start rather than requiring a logistics unit to be called. Default: `False`.

**Use real sling loading** (mnemonic: `slingload`) — Enables realistic sling-load physics for helicopter cargo transport instead of the simplified cargo system. Default: `False`.

**JTAC Autolase** (mnemonic: `autolase`) — Activates the CTLD JTAC drone that automatically lases enemy targets at the front line. Default: `True`.

**JTAC Use smoke** (mnemonic: `jtacsmoke`) — Whether the CTLD JTAC also marks lased targets with smoke. Default: `True`.

**JTAC Use FC3 laser code (1113)** (mnemonic: `fc3LaserCode`) — Forces the JTAC laser code to 1113 for compatibility with FC3 aircraft that cannot tune their own laser code. Default: `False`.

**CTLD Debug** (mnemonic: `debug`) — Enables verbose CTLD debug output in the DCS scripting console. Default: `False`.

---

## DCS Dismounts (FPS-killer)

Makes infantry dismount from vehicles during combat. Source packs for the dismounted soldiers can be selected below. Note that large unit counts can significantly reduce framerate.

| Option | Default |
| --- | --- |
| Use WWII Assets | `False` |
| Use FrenchPack | `False` |
| Use Georgian soldiers | `False` |
| Disable manpads | `False` |

**Use WWII Assets** (mnemonic: `WWIIAssets`) — Uses infantry models from the WWII Assets Pack as dismounted soldiers. Default: `False`.

**Use FrenchPack** (mnemonic: `FrenchPack`) — Uses infantry models from the FrenchPack mod as dismounted soldiers. Default: `False`.

**Use Georgian soldiers** (mnemonic: `GorgeousGeorgians`) — Uses Georgian soldier models as dismounted infantry. Default: `False`.

**Disable manpads** (mnemonic: `NoManpads`) — Prevents dismounted soldiers from carrying or using MANPAD shoulder-launched SAMs. Default: `False`.

---

## EW Jammer Scipt 2.0

Electronic-warfare jamming for AI and player aircraft. Controls whether an ECM pod is required, enables AI jamming, and scales offensive, defensive, and missile-specific jamming effectiveness.

| Option | Default |
| --- | --- |
| Require ECM pod | `True` |
| Enable AI Jammers | `False` |
| Offensive Jammer Strength Multipler | `1.0` |
| Defensive Jammer Strength Multipler | `1.0` |
| Missile Specific Jamming Multipler | `0.6` |
| DEBUG | `False` |
| DEBUG - Offensive | `False` |
| DEBUG - Defensive | `False` |
| DEBUG - Advanced (Radar Lists) | `False` |

**Require ECM pod** (mnemonic: `ecm_required`) — When enabled, jamming only activates if the aircraft is carrying a dedicated ECM pod. Default: `True`.

**Enable AI Jammers** (mnemonic: `ai_jammer_enabled`) — Allows AI-controlled aircraft to use the jamming system. Default: `False`.

**Offensive Jammer Strength Multipler** (mnemonic: `OFFENSIVE_POWER`) — Scales the effectiveness of offensive jamming (degrading enemy radar tracking). Default: `1.0`.

**Defensive Jammer Strength Multipler** (mnemonic: `DEFENSIVE_POWER`) — Scales the effectiveness of defensive jamming (protecting the jamming aircraft from radar-guided missiles). Default: `1.0`.

**Missile Specific Jamming Multipler** (mnemonic: `MISSILE_JAM_SCALE`) — Scales how much jamming degrades the guidance of active radar-homing missiles specifically. Default: `0.6`.

**DEBUG** (mnemonic: `DEBUG`) — Enables general debug output for the EW jammer script. Default: `False`.

**DEBUG - Offensive** (mnemonic: `DEBUG_OFFENSIVE`) — Enables debug output specifically for offensive jamming calculations. Default: `False`.

**DEBUG - Defensive** (mnemonic: `DEBUG_DEFENSIVE`) — Enables debug output specifically for defensive jamming calculations. Default: `False`.

**DEBUG - Advanced (Radar Lists)** (mnemonic: `DEBUG_ADVANCED`) — Enables verbose output including radar type lists used during jamming resolution. Default: `False`.

---

## LotATC Export

Exports threat-circle drawings in LotATC-compatible format for GCI clients. Circles reflect the current campaign state and are loaded automatically when a GCI client connects.

| Option | Default |
| --- | --- |
| Export RED AA | `True` |
| Export BLUE AA | `False` |
| Export AA Symbols | `True` |

**Export RED AA** (mnemonic: `exportRedAA`) — Exports threat circles for red-coalition air-defence sites. These are auto-loaded when a blue GCI client connects to LotATC. Default: `True`.

**Export BLUE AA** (mnemonic: `exportBlueAA`) — Exports threat circles for blue-coalition air-defence sites. These are auto-loaded when a red GCI client connects to LotATC. Default: `False`.

**Export AA Symbols** (mnemonic: `exportSymbols`) — Adds a classification symbol at the centre of each exported AA threat site in addition to the threat-circle drawing. Default: `True`.

---

## Skynet IADS

Integrated Air Defence System script. Skynet links SAM sites, EWRs, and command nodes into a coordinated network that can cue, hand off, and relocate. Options control which coalitions run a Skynet IADS, radio-menu visibility, mobile SAM behaviours, and per-system Go-Live Range tuning.

> **Warning:** Skynet IADS is not recommended for singleplayer or small multiplayer groups. The DCS AI cannot effectively handle the IADS network.

| Option | Default |
| --- | --- |
| create IADS for RED coalition | `True` |
| create IADS for BLUE coalition | `True` |
| Include RED IADS in radio menu | `True` |
| Include BLUE IADS in radio menu | `True` |
| Generate debug information for RED IADS | `False` |
| Generate debug information for BLUE IADS | `False` |
| Enable Mobile SAMs SHORAD (SA-8/9/13/15/19) | `False` |
| Maximum emission time (s) for Mobile SHORAD | `30` |
| Minimum scoot distance (m) for Mobile SHORAD | `300` |
| Maximum scoot distance (m) for Mobile SHORAD | `500` |
| Exclude SA-15 | `False` |
| Enable Mobile SAMs MERAD (SA-6/11/17) | `False` |
| Maximum emission time (s) for Mobile MERAD | `120` |
| Minimum scoot distance (m) for Mobile MERAD | `500` |
| Maximum scoot distance (m) for Mobile MERAD | `3000` |
| Adjust default SAMs GoLiveRange | `False` |
| SA-5 GoLiveRange (% max interceptor range) | `100` |
| SA-10 GoLiveRange (% max interceptor range) | `100` |
| SA-17 GoLiveRange (% max interceptor range) | `100` |
| SA-20 GoLiveRange (% max interceptor range) | `100` |
| SA-23 GoLiveRange (% max interceptor range) | `100` |

**create IADS for RED coalition** (mnemonic: `createRedIADS`) — Activates the Skynet IADS network for the red coalition. Default: `True`.

**create IADS for BLUE coalition** (mnemonic: `createBlueIADS`) — Activates the Skynet IADS network for the blue coalition. Default: `True`.

**Include RED IADS in radio menu** (mnemonic: `includeRedInRadio`) — Makes the red IADS status and control options accessible through the in-cockpit radio menu. Default: `True`.

**Include BLUE IADS in radio menu** (mnemonic: `includeBlueInRadio`) — Makes the blue IADS status and control options accessible through the in-cockpit radio menu. Default: `True`.

**Generate debug information for RED IADS** (mnemonic: `debugRED`) — Outputs Skynet debug messages for the red coalition network to the DCS scripting log. Default: `False`.

**Generate debug information for BLUE IADS** (mnemonic: `debugBLUE`) — Outputs Skynet debug messages for the blue coalition network to the DCS scripting log. Default: `False`.

**Enable Mobile SAMs SHORAD (SA-8/9/13/15/19)** (mnemonic: `actMobile`) — Enables shoot-and-scoot behaviour for short-range mobile SAM systems: after firing, the unit moves to a new position to avoid counter-battery fire. Default: `False`.

**Maximum emission time (s) for Mobile SHORAD** (mnemonic: `actMobileMaxEmissionTime`) — Maximum time (seconds) a mobile SHORAD system will remain emitting (radar active) before it scoots. Default: `30` s.

**Minimum scoot distance (m) for Mobile SHORAD** (mnemonic: `actMobileMinimumScootDistance`) — Minimum distance (metres) a mobile SHORAD unit will move when scooting. Default: `300` m.

**Maximum scoot distance (m) for Mobile SHORAD** (mnemonic: `actMobileMaximumScootDistance`) — Maximum distance (metres) a mobile SHORAD unit will move when scooting. Default: `500` m.

**Exclude SA-15** (mnemonic: `actMobile_exclude_SA15`) — Removes the SA-15 (Tor) from the mobile SHORAD behaviour even when SHORAD mobility is enabled. Default: `False`.

**Enable Mobile SAMs MERAD (SA-6/11/17)** (mnemonic: `actMobile_merad`) — Enables shoot-and-scoot behaviour for medium-range mobile SAM systems (SA-6 Gainful, SA-11 Buk, SA-17 Buk-M2). Default: `False`.

**Maximum emission time (s) for Mobile MERAD** (mnemonic: `actMobileMaxEmissionTime_merad`) — Maximum time (seconds) a mobile MERAD system will remain emitting before it scoots. Default: `120` s.

**Minimum scoot distance (m) for Mobile MERAD** (mnemonic: `actMobileMinimumScootDistance_merad`) — Minimum distance (metres) a mobile MERAD unit will move when scooting. Default: `500` m.

**Maximum scoot distance (m) for Mobile MERAD** (mnemonic: `actMobileMaximumScootDistance_merad`) — Maximum distance (metres) a mobile MERAD unit will move when scooting. Default: `3000` m.

**Adjust default SAMs GoLiveRange** (mnemonic: `adjustGoLiveRange`) — Master switch enabling the per-system Go-Live Range overrides below. When disabled, Skynet uses its built-in defaults. Default: `False`.

**SA-5 GoLiveRange (% max interceptor range)** (mnemonic: `adjustGoLiveRange_SA5`) — Sets at what percentage of the SA-5's maximum interceptor range Skynet will command the system to go live (begin active radar emission). Default: `100`%.

**SA-10 GoLiveRange (% max interceptor range)** (mnemonic: `adjustGoLiveRange_SA10`) — Sets at what percentage of the SA-10's maximum interceptor range Skynet will command the system to go live. Default: `100`%.

**SA-17 GoLiveRange (% max interceptor range)** (mnemonic: `adjustGoLiveRange_SA17`) — Sets at what percentage of the SA-17's maximum interceptor range Skynet will command the system to go live. Default: `100`%.

**SA-20 GoLiveRange (% max interceptor range)** (mnemonic: `adjustGoLiveRange_SA20`) — Sets at what percentage of the SA-20's maximum interceptor range Skynet will command the system to go live. Default: `100`%.

**SA-23 GoLiveRange (% max interceptor range)** (mnemonic: `adjustGoLiveRange_SA23`) — Sets at what percentage of the SA-23's maximum interceptor range Skynet will command the system to go live. Default: `100`%.

---

## Splash Damage 3.4.2

Enhanced weapon damage and explosion model. Supersedes Splash Damage 2.x. Adds wave explosions, dynamic blast radii, a damage model affecting movement and firing capability, cluster munition effects, ordnance protection, and a critical-component damage system.

| Option | Default |
| --- | --- |
| Enable game messages | `False` |
| Enable Debug Messages | `False` |
| Enable Weapon Missing Messages | `False` |
| Enable F10 Radio Menu | `False` |
| Enable Wave Explosions | `True` |
| Enable Larger Explosions | `True` |
| Enable Dynamic Blast Radius | `True` |
| Dynamic Blast Radius Multiplier | `200` |
| Enable Damage Model | `True` |
| Static Objects Damage Boost | `2000` |
| Overall Scaling Multiplier | `3` |
| Health Value Units Movements are Disabled (%) | `30` |
| Health Value Units Weapons are Disabled (%) | `40` |
| Health Value Infantry Can't Fire (%) | `60` |
| Enable Cluster Munition Effects | `False` |
| Cluster Munitions Bomblets Count Reduction Modifier | `True` |
| Global Bomblet Explosive Modifier | `1` |
| Rockets damage multiplier (%) | `130` |
| Enable Ship Radar Damage by Anti-Radiation Missiles | `False` |
| OCA Aircraft Damage Boost for Wave Explosions | `3000` |
| Enable Ordnance Protection | `True` |
| Ordnance Protection Radius (m) | `800` |
| Detect Ordnance Destroyed by Large Explosions | `True` |
| Snap Explosion to Ground if Destroyed by Large Explosion | `False` |
| Maximum Height to Snap Explosions to Ground | `80` |
| Enable Detection of Recent Large Explosion | `True` |
| Range of Recent Large Explosion Detection (m) | `100` |
| Time to Detect Recent Large Explosions (sec) | `4` |
| Ground Unit Ordnance Explosion Damage Multiplier | `1` |
| Ground Unit Ordnance Explosion Blast Wave Multiplier | `4` |
| Critical Component Damage (Single Hit Failure) | `False` |
| Chance of Critical Component Damage (%) | `0.01` |
| Critical Component Explosive Power | `50` |

**Enable game messages** (mnemonic: `game_messages`) — Displays in-game messages when Splash Damage processes weapon events. Default: `False`.

**Enable Debug Messages** (mnemonic: `debug`) — Outputs verbose debug information from the Splash Damage script to the DCS console. Default: `False`.

**Enable Weapon Missing Messages** (mnemonic: `weapon_missing_message`) — Shows a message when a weapon type is not found in the Splash Damage database. Default: `False`.

**Enable F10 Radio Menu** (mnemonic: `enable_radio_menu`) — Adds a Splash Damage control entry to the F10 radio menu for in-mission configuration. Default: `False`.

**Enable Wave Explosions** (mnemonic: `wave_explosions`) — Activates the blast-wave effect that radiates damage outward from explosion epicentres. Default: `True`.

**Enable Larger Explosions** (mnemonic: `larger_explosions`) — Scales up the visual explosion radius beyond DCS defaults for a more realistic detonation appearance. Default: `True`.

**Enable Dynamic Blast Radius** (mnemonic: `use_dynamic_blast_radius`) — Calculates each weapon's effective blast radius dynamically from its warhead yield rather than using a fixed table value. Default: `True`.

**Dynamic Blast Radius Multiplier** (mnemonic: `dynamic_blast_radius_modifier`) — Scaling factor applied to the dynamically calculated blast radius. Higher values increase the effective damage footprint. Default: `200`.

**Enable Damage Model** (mnemonic: `damage_model`) — Activates the Splash Damage degraded-state model: units below certain health thresholds lose mobility or weapons capability before being destroyed. Default: `True`.

**Static Objects Damage Boost** (mnemonic: `static_damage_boost`) — Multiplier applied to damage against static objects (buildings, statics) to compensate for DCS's high object health pools. Default: `2000`.

**Overall Scaling Multiplier** (mnemonic: `overall_scaling`) — Global multiplier applied to all Splash Damage calculations. Increase to amplify all effects; decrease to reduce them. Default: `3`.

**Health Value Units Movements are Disabled (%)** (mnemonic: `unit_disabled_health`) — Health percentage below which a ground unit loses the ability to move but can still fire. Default: `30`%.

**Health Value Units Weapons are Disabled (%)** (mnemonic: `unit_cant_fire_health`) — Health percentage below which a ground unit can no longer fire its weapons but has not yet been destroyed. Default: `40`%.

**Health Value Infantry Can't Fire (%)** (mnemonic: `infantry_cant_fire_health`) — Health percentage below which infantry units are suppressed and unable to fire. Default: `60`%.

**Enable Cluster Munition Effects** (mnemonic: `cluster_enabled`) — Activates Splash Damage processing for cluster munition sub-munitions (bomblets). Default: `False`.

**Cluster Munitions Bomblets Count Reduction Modifier** (mnemonic: `cluster_bomblet_reduction_modifier`) — Reduces the number of simulated bomblets to manage performance impact. Default: `True`.

**Global Bomblet Explosive Modifier** (mnemonic: `cluster_bomblet_damage_modifier`) — Scales the explosive yield of each individual cluster bomblet. Default: `1`.

**Rockets damage multiplier (%)** (mnemonic: `rocket_multiplier`) — Percentage multiplier applied to rocket warhead damage. Default: `130`%.

**Enable Ship Radar Damage by Anti-Radiation Missiles** (mnemonic: `shipRadarDamageEnable`) — Allows anti-radiation missiles to damage or destroy ship radar systems. Default: `False`.

**OCA Aircraft Damage Boost for Wave Explosions** (mnemonic: `oca_aircraft_damage_boost`) — Multiplier applied to wave-explosion damage against aircraft parked on the ground (OCA targets). Default: `3000`.

**Enable Ordnance Protection** (mnemonic: `ordnance_protection`) — Prevents secondary detonation of ordnance (bombs, missiles) sitting on the ground within the protection radius from being set off by nearby explosions. Default: `True`.

**Ordnance Protection Radius (m)** (mnemonic: `ordnance_protection_radius`) — Radius (metres) within which ground ordnance is protected from sympathetic detonation. Default: `800` m.

**Detect Ordnance Destroyed by Large Explosions** (mnemonic: `detect_ordnance_destruction`) — Enables detection logic to identify when ordnance is destroyed (not detonated) by a large nearby explosion. Default: `True`.

**Snap Explosion to Ground if Destroyed by Large Explosion** (mnemonic: `snap_to_ground_if_destroyed_by_large_explosion`) — When ordnance is destroyed by a large explosion, moves the resulting detonation point to ground level. Default: `False`.

**Maximum Height to Snap Explosions to Ground** (mnemonic: `max_snapped_height`) — Maximum altitude (metres AGL) from which an explosion will be snapped to ground level when snapping is enabled. Default: `80` m.

**Enable Detection of Recent Large Explosion** (mnemonic: `recent_large_explosion_snap`) — Enables a time-window check so that ordnance destroyed shortly after a nearby large explosion is handled as a secondary effect of that explosion. Default: `True`.

**Range of Recent Large Explosion Detection (m)** (mnemonic: `recent_large_explosion_range`) — Radius (metres) within which a prior large explosion is considered a potential cause of ordnance destruction. Default: `100` m.

**Time to Detect Recent Large Explosions (sec)** (mnemonic: `recent_large_explosion_time`) — Time window (seconds) during which a preceding large explosion is considered a potential cause of subsequent ordnance destruction. Default: `4` s.

**Ground Unit Ordnance Explosion Damage Multiplier** (mnemonic: `groundunitordnance_damage_modifier`) — Scales direct damage to ground units from ordnance explosions. Default: `1`.

**Ground Unit Ordnance Explosion Blast Wave Multiplier** (mnemonic: `groundunitordnance_blastwave_modifier`) — Scales the blast-wave damage component of ordnance explosions against ground units. Default: `4`.

**Critical Component Damage (Single Hit Failure)** (mnemonic: `CriticalComponent`) — Enables the chance that a single hit destroys a critical component (engine, fuel, ammo) and causes immediate mission kill. Default: `False`.

**Chance of Critical Component Damage (%)** (mnemonic: `CriticalComponent_Chance`) — Probability (as a fraction, e.g. `0.01` = 1%) that any hit triggers a critical component failure when the critical damage system is enabled. Default: `0.01`.

**Critical Component Explosive Power** (mnemonic: `CriticalComponent_Explosion_Power`) — Explosive yield of the secondary detonation triggered by a critical component failure. Default: `50`.

---

See also: [Plugins](Plugins) — enable/disable plugins | [Adding Lua Plugins](Addng-Lua-Plugins) — plugin system internals, plugin.json reference, and third-party plugins.