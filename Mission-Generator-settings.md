# Mission Generator Settings

The **Mission Generator** tab controls how DCS Retribution builds and configures each generated mission file. It is divided into two sections: **Gameplay**, which governs in-mission behavior and player options, and **Performance**, which lets you tune how many units and effects are generated to match your hardware.

## Quick reference

| Setting | Default | Section |
| --- | --- | --- |
| Fast forward until | Player startup time | Gameplay |
| Resolve combat when fast forwarding by | Pause | Gameplay |
| Use supercarrier module | No | Gameplay |
| Use supercarrier deck-crew | Yes | Gameplay |
| Place portable TACAN beacons at blue airfields | No | Gameplay |
| Put objective markers on the map | Yes | Gameplay |
| Enable EPLRS | Yes | Gameplay |
| Generate dark kneeboard | No | Gameplay |
| Player flights ignore TOT and spawn immediately | Yes | Gameplay |
| Convert untasked OPFOR aircraft into client slots | No | Gameplay |
| Default start type for AI aircraft | Cold | Gameplay |
| Default start type for Player flights | Cold | Gameplay |
| Default laser code for Player flights | Allocate own (unique per flight) | Gameplay |
| Force air-starts for aircraft at Nevatim and Ramon Airbase inoperable parking slots | No | Gameplay |
| Switch altitude type of waypoints to AMSL above seas for helicopters | Yes | Gameplay |
| Limit AI radio callouts | Yes | Gameplay |
| Suppress AI radio callouts | No | Gameplay |
| Use AI combat landing waypoint task | No | Gameplay |
| Desired mission duration | 1 hour | Gameplay |
| Maximum frontline width (km) | 80 | Gameplay |
| Number of game masters | 1 | Gameplay |
| Number of tactical commands | 3 | Gameplay |
| Number of JTAC controllers | 3 | Gameplay |
| Number of observers | 0 | Gameplay |
| AI fixed-wing aircraft can use roadbases / bases with only ground spawns | No | Gameplay |
| Generate SCENERY REMOVE OBJECTS ZONE triggers at roadbase first waypoints | Yes | Gameplay |
| Spawn trucks at ground spawns in airbases instead of FARP statics | No | Gameplay |
| Spawn trucks at ground spawns in roadbases instead of FARP statics | No | Gameplay |
| Spawn ground power trucks at ground starts in airbases | Yes | Gameplay |
| Spawn ground power trucks at ground starts in roadbases | Yes | Gameplay |
| Remove ground spawn statics, including invisible FARPs, at airbases | Yes | Gameplay |
| AI flights have unlimited fuel | Yes | Gameplay |
| Dynamic slots | No | Gameplay |
| Allow dynamic slot hot start | Yes | Gameplay |
| Dynamic cargo | Yes | Gameplay |
| Player flights can spawn on the sixpack | Yes | Gameplay |
| Use DCS' automatic fog setting | Yes | Gameplay |
| Smoke visual effect on the front line | Yes | Performance |
| Smoke generator spacing (higher means less smoke) | 1600 | Performance |
| SAM starts in red alert mode | Yes | Performance |
| Artillery strikes | Yes | Performance |
| Generate fire tasks for missile sites | Yes | Performance |
| Moving ground units | Yes | Performance |
| Convoys drive the full distance between control points | Yes | Performance |
| Disable convoys | No | Performance |
| Disable shipping-convoys | No | Performance |
| Front line troops prefer roads | No | Performance |
| Maximum ground units deployed per frontline by faction | 60 | Performance |
| Generate infantry squads alongside vehicles | Yes | Performance |
| Generate carcasses for units destroyed in previous turns | Yes | Performance |
| Disable untasked OWNFOR aircraft at airfields | No | Performance |
| Disable untasked OPFOR aircraft at airfields | No | Performance |
| Culling of distant units enabled | No | Performance |
| Culling distance (km) | 100 | Performance |
| Do not cull threatening IADS | Yes | Performance |
| Do not cull carrier's surroundings | Yes | Performance |
| De-spawn AI in the air upon RTB | No | Performance |

---

## Gameplay

### Fast forward until

**Default:** Player startup time

Determines when fast forwarding stops before the mission is handed to the player. Available choices:

| Choice | Behavior |
| --- | --- |
| No fast forward | Disables fast forward entirely; the mission starts immediately. |
| Player startup time | Fast forward until player startup time (default). |
| Player taxi time | Fast forward until player taxi time. |
| Player takeoff time | Fast forward until player takeoff time. |
| Player at IP | Fast forward until player aircraft reach their initial point. |
| First contact | Fast forward until first contact between blue and red units. |
| Manual | Manually control fast forward speed via the simulation speed controls (requires `--show-sim-speed-controls`). |

See also [Fast forward](Fast-forward) for a full explanation of the fast-forward system.

---

### Resolve combat when fast forwarding by

**Default:** Pause

Determines what happens when combat occurs during fast forward. Fast forwarding may stop before the condition set in **Fast forward until** when combat is encountered. Available choices:

| Choice | Behavior |
| --- | --- |
| Pause | Pause fast forward and generate the mission for the player to resolve. |
| Resolving combat (WIP) | Auto-resolve combat. This method is rudimentary and will result in large losses. |
| Skipping combat | Skip combat as if it did not occur. |

---

### Use supercarrier module

**Default:** No

When enabled, Retribution will use the DCS Supercarrier module for carrier operations. Requires the Supercarrier DLC.

---

### Use supercarrier deck-crew

**Default:** Yes

When enabled, deck crew are spawned on supercarrier decks. Only relevant when **Use supercarrier module** is also enabled.

---

### Place portable TACAN beacons at blue airfields

**Default:** No

Automatically places a portable TACAN beacon at blue-captured airfields that do not already have a built-in TACAN from the terrain data. An unused X-band channel is assigned to each beacon.

---

### Put objective markers on the map

**Default:** Yes

Places F10 map markers at mission objectives so players can identify targets during the mission.

---

### Enable EPLRS

**Default:** Yes

Enables the Enhanced Position Location and Reporting System (EPLRS) datalink for compatible units in the generated mission.

---

### Generate dark kneeboard

**Default:** No

Generates a dark-background kneeboard suited to night missions. Note that this will likely make the kneeboard on the pilot leg unreadable.

---

### Player flights ignore TOT and spawn immediately

**Default:** Yes

Always spawns player aircraft immediately at mission start, even if their scheduled start time is more than 10 minutes after the mission begins. This does not alter the timing of the mission — your TOT will not change. This option only allows the player to wait on the ground rather than missing their window. Should not be used if players have runway or in-air starts.

---

### Convert untasked OPFOR aircraft into client slots

**Default:** No

Converts OPFOR aircraft that have no assigned task into flyable client slots. Warning: enabling this will significantly reduce the number of targets available for OCA/Aircraft missions.

---

### Default start type for AI aircraft

**Default:** Cold

Sets the default start condition for AI-controlled aircraft. Available choices: **Cold**, **Warm**, **Runway**, **In Flight**.

Warning: options other than Cold will significantly reduce the number of targets available for OCA/Aircraft missions, and OCA/Aircraft flights will not be included in automatically planned OCA packages.

---

### Default start type for Player flights

**Default:** Cold

Sets the default start condition for flights containing Player or Client slots. Available choices: **Cold**, **Warm**, **Runway**, **In Flight**.

---

### Default laser code for Player flights

**Default:** Allocate own (unique per flight)

Controls the TGP and weapon laser code assigned to newly created player flights. Available choices:

| Choice | Behavior |
| --- | --- |
| Allocate own (unique per flight) | Assigns every newly created player flight a unique laser code for its TGP and laser-guided weapons. |
| Default (1688) | Leaves the code unset so bombs and the cockpit TGP fall back to the DCS default of 1688. |

This setting affects newly created flights only; existing flights are unchanged.

---

### Force air-starts for aircraft at Nevatim and Ramon Airbase inoperable parking slots

**Default:** No

Forces air-starts for all aircraft at Nevatim and Ramon Airbase, except parking slots known to work correctly as of DCS World 2.9.4.53990. Enable this if you experience spawning issues at those airbases.

---

### Switch altitude type of waypoints to AMSL above seas for helicopters

**Default:** Yes

Switches helicopter waypoint altitudes from AGL to AMSL when flying above bodies of water. AGL over the sea references the sea floor, which can cause issues for helicopters attempting to fly at altitudes below sea level.

---

### Limit AI radio callouts

**Default:** Yes

Suppresses target-detection radio callouts by AI aircraft, reducing radio chatter. AWACS flights are not affected.

---

### Suppress AI radio callouts

**Default:** No

Keeps AI aircraft completely silent at all times for flights with human pilots. AWACS flights are not affected. Enable this if you want a cleaner radio environment; note that this is stricter than **Limit AI radio callouts**.

---

### Use AI combat landing waypoint task

**Default:** No

Turns the combat landing flag on in the AI landing waypoint task. Affects how AI aircraft approach and land at the conclusion of their mission.

---

### Desired mission duration

**Default:** 1 hour

Sets the target duration for generated missions. The mission planner uses this value when scheduling flights and calculating the number of support aircraft (AWACS, tankers, BARCAP) required.

This value only bounds AI *planning* — neither side (nor your own flights, if you let the AI plan them) schedules anything past it. You can still fly a mission longer than this, but expect it to feel empty toward the end: enemy CAPs may no longer be on station and overall activity drops off. You can also end a mission at any time, with the caveat that AI flights which hadn't finished their tasks won't have completed them.

---

### Maximum frontline width (km)

**Default:** 80

Sets the maximum width in kilometers of the front line area used when placing ground units and planning front-line combat.

---

### Number of game masters

**Default:** 1

The number of game master slots generated for each side. Game masters can see, control, and direct all units in the mission.

---

### Number of tactical commands

**Default:** 3

The number of tactical commander slots generated for each side. Tactical commanders can control and direct friendly units.

---

### Number of JTAC controllers

**Default:** 3

The number of JTAC controller slots generated for each side. JTAC operators can only control friendly units.

---

### Number of observers

**Default:** 0

The number of observer slots generated for each side. Use this to allow spectators when the **Allow external views** option is disabled.

---

### AI fixed-wing aircraft can use roadbases / bases with only ground spawns

**Default:** No

When enabled, AI can operate from roadbases or airbases that only have ground spawns available. Due to a DCS limitation, AI will always use air-starts from these bases.

---

### Generate SCENERY REMOVE OBJECTS ZONE triggers at roadbase first waypoints

**Default:** Yes

Generates DCS trigger zones at roadbase first waypoints that remove scenery objects such as light posts and other obstacles from the runway. Note that this may not function in DCS multiplayer.

---

### Spawn trucks at ground spawns in airbases instead of FARP statics

**Default:** No

Replaces FARP static objects at ground spawn points in airbases with trucks. This may have a negative performance impact.

---

### Spawn trucks at ground spawns in roadbases instead of FARP statics

**Default:** No

Replaces FARP static objects at ground spawn points in roadbases with trucks. This may have a negative performance impact.

---

### Spawn ground power trucks at ground starts in airbases

**Default:** Yes

Spawns ground power unit trucks at cold-start positions in airbases. These are needed to cold-start certain aircraft types. May have a marginal performance impact.

---

### Spawn ground power trucks at ground starts in roadbases

**Default:** Yes

Spawns ground power unit trucks at cold-start positions in roadbases. These are needed to cold-start certain aircraft types. May have a marginal performance impact.

---

### Remove ground spawn statics, including invisible FARPs, at airbases

**Default:** Yes

Removes ammo/fuel statics and invisible FARPs that are unnecessary when additional spawn points are created for players at airbases. Disabling them may provide a marginal performance benefit.

---

### AI flights have unlimited fuel

**Default:** Yes

AI aircraft have unlimited fuel applied at the start of their flight, removed at the join or racetrack start, and reapplied at the split or racetrack end for applicable flights.

---

### Dynamic slots

**Default:** No

Enables dynamic slot spawning. Note that losses from dynamic slots will not be registered in the campaign.

---

### Allow dynamic slot hot start

**Default:** Yes

Enables hot (warm) starts for dynamic slots. Only relevant when **Dynamic slots** is enabled.

---

### Dynamic cargo

**Default:** Yes

Enables dynamic cargo loading and unloading for airfields, ships, FARPs, and warehouses.

---

### Player flights can spawn on the sixpack

**Default:** Yes

Allows player aircraft to be spawned in the carrier sixpack area when operating from a carrier.

---

### Use DCS' automatic fog setting

**Default:** Yes

Lets DCS control fog generation automatically rather than using a fixed mission-defined fog setting.

---

## Performance

For an explanation of culling and the performance tradeoffs, see [Performance Options](Performance-Options).

### Smoke visual effect on the front line

**Default:** Yes

Generates smoke effects along the front line to visually mark the combat zone. Disabling this reduces the number of objects in the mission and may improve frame rates.

---

### Smoke generator spacing (higher means less smoke)

**Default:** 1600

Controls the spacing in meters between smoke generator objects placed along the front line. A higher value means fewer smoke generators and less visual density, which improves performance.

---

### SAM starts in red alert mode

**Default:** Yes

SAM sites begin the mission in red alert (radar on, weapons ready). Disabling this gives players more time to suppress air defenses before they become active.

---

### Artillery strikes

**Default:** Yes

Generates artillery units on the front line that fire at enemy positions during the mission. Disabling this can improve performance by reducing the number of active ground units.

---

### Generate fire tasks for missile sites

**Default:** Yes

If enabled, missile sites such as V2s and Scuds will fire on random targets at the start of the mission.

---

### Moving ground units

**Default:** Yes

Allows ground units to move during the mission. Disabling this keeps all ground units stationary, which reduces CPU load.

---

### Convoys drive the full distance between control points

**Default:** Yes

When enabled, convoys travel the complete route between control points during the mission. Disabling this shortens convoy routes and reduces the number of active vehicle units.

---

### Disable convoys

**Default:** No

Disables all land convoy generation. Use this if convoy traffic is causing performance issues.

---

### Disable shipping-convoys

**Default:** No

Disables naval convoy generation. Use this if sea convoy traffic is causing performance issues.

---

### Front line troops prefer roads

**Default:** No

When enabled, front-line ground units will use road networks rather than moving cross-country. This changes pathing behavior and may affect how quickly units advance.

---

### Maximum ground units deployed per frontline by faction

**Default:** 60

Caps the number of ground units each faction may deploy per front-line segment. Lowering this value reduces the total number of active ground units in the mission and can improve performance significantly.

---

### Generate infantry squads alongside vehicles

**Default:** Yes

Spawns infantry squads alongside vehicle units on the front line. Disabling this reduces the unit count at the cost of tactical realism.

---

### Generate carcasses for units destroyed in previous turns

**Default:** Yes

Places destroyed vehicle carcass objects in the mission to represent units lost in prior turns. Disabling this reduces the number of static objects in the mission.

---

### Disable untasked OWNFOR aircraft at airfields

**Default:** No

Removes friendly aircraft at airfields that have not been assigned a task from the generated mission. This reduces the number of AI-controlled units and can improve performance.

---

### Disable untasked OPFOR aircraft at airfields

**Default:** No

Removes enemy aircraft at airfields that have not been assigned a task from the generated mission. This reduces the number of AI-controlled units and can improve performance.

---

### Culling of distant units enabled

**Default:** No

When enabled, units beyond the culling distance from active players are removed from the generated mission. This can substantially improve performance on maps with large frontlines. For a full explanation of culling behavior and tradeoffs, see [Performance Options](Performance-Options).

---

### Culling distance (km)

**Default:** 100

The radius in kilometers around active players within which units are retained when culling is enabled. Units beyond this distance are excluded from the mission. Only relevant when **Culling of distant units enabled** is on.

---

### Do not cull threatening IADS

**Default:** Yes

Prevents IADS (Integrated Air Defense System) units that pose a threat to player flights from being culled, even if they fall outside the culling distance. This ensures that relevant air defense threats are always present in the mission.

---

### Do not cull carrier's surroundings

**Default:** Yes

Prevents units in the vicinity of carriers from being culled, even if they fall outside the culling distance. This ensures carrier escort and nearby air defense units are always present.

---

### De-spawn AI in the air upon RTB

**Default:** No

If enabled, AI flights will de-spawn over their base when returning to base, provided their start type was manually set to **In Flight**. This prevents AI aircraft from cluttering the airfield pattern.

---

## See also

- [Settings](Settings) — overview of all settings pages
- [Performance Options](Performance-Options) — conceptual guide to culling, unit counts, and performance tradeoffs
- [Fast forward](Fast-forward) — how the fast-forward simulation system works