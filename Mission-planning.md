**Note**: The auto-planner follows priorities for the best aircraft for the job when it can, but that guide may be useful to players planning their own AI missions.

Each air mission is defined by a "package". A package is a group of one or more flights all working toward the same goal. The flights of the package can perform different tasks, at different times, and depart from different airports. For example, a strike mission attacking a factory will include a strike flight whose task is to attack the factory, but it can also include a SEAD flight to suppress any SAMs the package encounters, and an escort flight to protect the package from enemy aircraft.

All of the planned ("fragged") packages of a coalition for the turn comprise the coalition's Air Tasking Order (ATO).

## Mission timing

Each package has an assigned time-over-target (TOT). The event corresponding to the TOT varies based on the flight. For strike and DEAD flights it represents the desired time for the weapon to hit the target (the AI cannot be given such precise attack commands, however), whereas for CAP it defines the start time of their patrol.

Other mission waypoints, takeoff times, and mission start times will be planned based on the mission's TOT. Travel times to the target will be estimated, as will startup times and taxi times.

Flights will have their takeoff delayed long enough that all flights can arrive at their target at the assigned time. Behavior for delayed flights varies based on the number of players in the flight, the origin point, and the player's settings:

* AI flights from the shore will be spawned uncontrolled (the plane will be parked, but no pilot will be in it) until their mission start time. This is to provide targets for airfield strikes and for ambience.
* AI flights from the boat will be activated late (the plane will not be spawned) until their mission start time. This is to decrease congestion on the flight deck.
* Cold start player flights from the shore will be spawned uncontrolled. The player will not be able to enter the cockpit until the mission start time. This is to prevent AI wingmen from starting their engines prematurely and wasting too much fuel before a long delayed flight. Note that AI wingmen wasting fuel is less of a concern if you have unlimited fuel turned on.
* All other shore player flight start types will spawn immediately. Use delayed runway and air starts with caution, as there is no way to prevent the player from being spawned into the path of another flight.
* Player flights from the boat will spawn immediately (https://github.com/dcs-retribution/dcs-retribution/issues/375).

To prevent player flights from being delayed, use the "Player flights ignore TOT and spawn immediately" option on the Mission Generator settings page. This is mostly useful for multiplayer squadrons where player want to go through pre-flight checks together. **This does not alter your mission time. It only lets you sit in a cockpit while you wait.** This means that it's not a way to "speed up" when you can take off. You are merely changing how you wait. If you want to generate the mission at your actual start time, use the [Fast Forward option](https://github.com/dcs-retribution/dcs-retribution/wiki/Fast-forward).

When planning a mission, if you do not care specifically when the package reaches the target but instead want to plan the mission to begin as soon as possible, tick the "ASAP" checkbox in the package dialog.

**Flying to the plan.** However you spawn in, keeping the mission's timing is up to you, and timing matters. If you spawn early, use the extra time to set up and look around before rolling for takeoff — and expect to orbit the HOLD waypoint longer to meet your published departure time. If you take off late or get delayed, you may need to speed up or skip the hold to catch your timings back up.

## Rendezvous planning

Some task types will rendezvous with the rest of the package before proceeding to the mission area. This is typically the case for strike/DEAD flights and their escorts. For these task types, additional waypoints will be added to the flight plan:

A hold point will be added after the ascent point. Climb to altitude and orbit until the assigned departure time. Flights are planned with an assumed five minutes of hold time to allow for last minute preparations and to accommodate unexpected delays before takeoff.

A join point is added after the hold point. At this point the flights will rendezvous with the rest of the package and head toward their target. The TOT of this waypoint is set the same for each flight.

A split point is added after the egress point. This is where flights will split off from each other to head to RTB.

### Standard flight-plan waypoints

A typical package flight plan runs through the following named waypoints, in order:

- **HOLD** — orbit here until the whole package is assembled. The kneeboard flight plan publishes the *departure time*: when to leave HOLD and head for JOIN.
- **JOIN** — the package coalesces into formation and pushes toward the ingress point.
- **INGRESS** — the final push-off point toward the target.
- **TARGET** — the package objective.
- **EGRESS** — the exit leg after the target.
- **SPLIT** — where flights break off from each other to RTB.

On the campaign map, each waypoint shows as a pin with the altitude and time the flight is expected to hit it. This same route, with its waypoint times, is available on the kneeboard inside the DCS cockpit.

## Flight Planner Automation

When the auto-planner builds packages, flight size is randomized for BARCAP, CAS, OCA and Anti-ship flights. The relative odds of a 2-, 3-, or 4-ship are set by three weight factors under **Campaign Management → Flight Planner Automation**: the chance of an *i*-ship flight is `WF_i / (WF2 + WF3 + WF4)`. Set a weight to 0 to disable that flight size.

**Primary task distance weight (NM)** controls squadron selection: a smaller value makes the planner ignore squadrons whose primary task matches the mission but which are stationed too far from the target, trading task-fit for proximity. The distances the auto-planner uses are configurable in [Campaign Doctrine settings › Doctrine distances](Campaign-Doctrine-settings#doctrine-distances).

## Unlimited fuel
Turning on unlimited fuel does not mean AI aircraft will never run out of fuel, because that will make a2A refueling flights pointless. Rather, AI aircraft will have "unlimited fuel" (i.e. their fuel levels cannot drop below 40%) from start up all the way till they reach the Join waypoint. After which, they will be switched back to limited fuel all the way till they reach their Split waypoint, where unlimited fuel is turned on once more.

For CAP flights (BARCAP/TARCAP) the boundary is different: unlimited fuel is turned off at the **racetrack start** waypoint and turned back on at the **racetrack end** waypoint, rather than at Join/Split.

The intent is to prevent AI aircraft from RTBing due to low fuel before they reach their ingress waypoint and complete their mission. However, AI aircraft may still seek out and land at neutral airfields while RTBing if they judge fuel levels to be too low to reach their home airfield. Unlimited fuel is turned on once again at Split so as to prevent AI aircraft from running out of fuel and falling out of the sky while waiting for landing clearance, as DCS's ATC does not have any way to prioritise landing clearance for aircraft on minimal fuel.

## Task types

Below is a list of all the currently available task types for flights.

### Air Assault
An Air Assault mission is a special helo mission which can be planned against enemy control points to insert troops and capture the point. The flights will fly to the pickup point to load troops and continue to the drop off location where they will insert the units. The units will then head to the center of the zone created by the Assault Waypoint. It is important that the drop off waypoint is within the boundary of this assault waypoint zone. Otherwise the troops will not head to the target zone. When this mission is tasked from a carrier then there will be no pick up needed as the troops can be loaded directly from the deck of the carrier.

This mission type is only available when the CTLD plugin is enabled as it is required for the troop loading and extracting.

### Airlift (Transport)
An Airlift is a transport mission for a unit transfer and can be created from the Unit transfer dialog. It will also be automatically created for transfers if there is no other transport route (convoy, ship) available. To enforce an airlift the user has to choose Airlift as the requested transport type within the unit transfer dialog.

When the CTLD plugin is enabled Retribution will automatically create the necessary pickup and drop off zones as well as a special logisitc unit which allows to spawn crates which can then be sling loaded. It is important to check the actual position of the Pickup and Drop off Waypoint as the CTLD zones will be placed at these locations. These zones will only be generated for player flights. The AI will not use the CTLD specific logic.

### Anti-ship

An anti-ship mission can be planned against enemy ships. The flight will rendezvous with the rest of its package and proceed to its ingress point, where it will fire its weapons at the enemy naval group. AI flights targeting a group of ships may split their weapons across multiple ships. After firing, the flight will RTB.

Many ships have significant point defenses. Large numbers of anti-ship weapons are usually needed to overwhelm the defenses.

### BAI

A Battlefield Air Interdiction (BAI) mission can be planned at enemy objective areas with ground vehicles. Its purpose is similar to CAS, but instead of supporting friendly troops it eliminates a specific stationary enemy armour group.

**Convoy Interdiction:** Convoy interdiction is a subset of BAI. An interdiction tasking can be created by selecting the CP that a convoy originates from, looking at the Departing Convoys tab, and clicking on the Attack button. From there, create a flight package as you would normally.

### BARCAP

A BARCAP mission can be planned at any friendly objective area. Its purpose is to prevent enemy aircraft from entering the area. The flight will arrive at the target area at the package's TOT and begin a race-track pattern patrol and remain for a predefined amount of time (60 minutes by default, set by "Desired BARCAP on-station time" on the Campaign Doctrine settings page). The race-track will be oriented toward the nearest enemy airbase.

**NOTE:** You might see some BARCAP flights that look like their waypoints are too far away from their objective but they will still be covered within their engagement zone. To confirm they are still in range, select the flight on the map — its commit boundary is drawn automatically whenever a flight with a patrol flight plan is selected.

### CAS

A CAS mission can be planned at a front line by right clicking on it on the map. Its purpose is to provide support to ground forces. The flight will arrive at the target area at the package's TOT and begin searching for targets within a predefined range of the center of the front line. The flight will search for targets until it is either bingo or winchester. Note that AI-controlled flights will not actively search for enemy targets and will only engage what happens to enter their visual range. This is a DCS limitation. Therefore, AI CAS flights may not engage every single target on the frontline, particularly during poor weather conditions.

### Armed Recon

Armed Recon can be planned over any objective or enemy target, and tasked aircraft will engage any ground targets they encounter within a small defined radius. It is very useful for mopping up stragglers after your DEAD or BAI aircraft have hit their targets. If no targets are found, the flight will RTB. Like CAS, the effectiveness of this mission type when flown by the AI is affected by weather conditions.

### DEAD

A DEAD mission can be planned against enemy air defenses. Its purpose is to destroy enemy air defenses. The flight will rendezvous with the rest of its package and aim to have weapons on the target at the package's TOT. After releasing its weapons, the flight will RTB.

DEAD missions are typically planned in coordination with a SEAD flight when then the target is a radar SAM. The SEAD flight will suppress the target with decoys or ARMs while the DEAD flight ensures the kill with bombs and ATGMs.

### Escort

An escort mission protects any other flights that are requesting an escort. Most mission types (CAP types are the exception) will request escorts for their mission. An escort will join up with the escorted flight and defend them from aerial threats.

### Fighter sweep

A fighter sweep mission can be planned against an enemy objective. Its purpose is to clear the target area of enemy fighters five minutes before the rest of the package arrives. The flight will move to a point near the package's join point and then proceed to engage enemy fighters on its way to the target area. The flight will RTB when it is bingo, winchester, or reaches the target area without encountering any fighters.

### OCA/Aircraft

An OCA/Aircraft mission can be planned against an enemy airfield. Its purpose is to destroy aircraft on the ground. The flight will rendezvous with the rest of its package and proceed to its ingress point, where it will begin to search for and attack grounded aircraft at the target airfield.

### OCA/Runway

An OCA/Runway mission can be planned against an enemy airfield. Its purpose is to damage the runway to prevent the enemy from using the airbase to launch future missions. The flight will rendezvous with the rest of its package and proceed to its ingress point before lining up with and bombing the runway. If the runway is sufficiently damaged in a single turn it will be destroyed.

The amount of damage required to destroy a runway is defined by DCS. A single 2000 lb bomb (of any sort, it does not need to be a penetrator) is enough to kill a runway. Dedicated anti-runway munitions like BLU-107s will always work as long as at least a single one hits. If you use lower yield bombs, more than one may be required. A successfully destroyed runway will show up in the DCS debrief as a "dead" event with initiator "0".

An airfield with a destroyed runway will not be usable for missions and aircraft cannot be purchased or sold until the runway is repaired. If an airfield has multiple runways, it is only necessary to destroy one of them. Repairing the runway takes four turns and costs $100M. The AI will attempt to repair the runway whenever they can afford to do so. If the runway is damaged again before repair is complete the repair progress will stop and need to be purchased again.

### SEAD

A SEAD mission suppresses the package target. This can be accomplished with decoys or ARMs.

In contrast to DEAD, its goal is not to score a kill. SEAD flights employing HARMs might kill a radar, but that isn't required for mission success. The objective for the SEAD flight is to keep the target's radar off (or occupied, as is the case with decoys) so the DEAD flight can score the kill.

The flight will rendezvous with the rest of its package and fire its weapons (or decoys) at the package target once it reaches its IP. After releasing its weapons the flight will RTB.

SEAD flights will be planned to accompany DEAD packages. When the SEAD flight uses HARMs it is quite likely that they will destroy the emitters (when not using Skynet), but they will never kill launchers/TELs without their own radar. DEAD will often carry missiles or bombs rather than ARMs or decoys so they can destroy the non-emitting parts of the SAM as well.

**Note:** SEAD flights have a ToT 1 minute ahead of the rest of the package. If you wish to use TALDs, you should manually increase the time gap between the SEAD and DEAD flight to 3 minutes.

A player performing this mission is expected to fire HARMs in PB mode so that the weapon's TOT roughly aligns with the package's TOT, even if the emitter is off. It is best to fire HARMs one by one, staggered by a minute or so to keep the site suppressed for as long as possible, always trying to keep one HARM in flight near the target. When using decoys rather than ARMs the principle is the same, but you'll just have to guess at the decoy's TOT.

### SEAD Escort

A SEAD escort mission protects any other flights that are requesting an escort from enemy air defences. Flight plans that pass within the range of enemy air defences will request a SEAD escort. A SEAD escort will fly the same flight plan to the rest of the package, escorting the main flight of the package while engaging detected air defences.

### SEAD Sweep

A SEAD sweep will fly a flight plan similar to the rest of the package while engaging any air defences (SAMs or AAA) near the flight path and will then RTB.

This differs from SEAD by engaging *any* air defences threatening the package between the join and split points rather than only the package's target.

A player performing this mission is expected to fly the route while searching for air defence threats (using TOO mode for the Hornet, HTS for the Viper, etc) and engage any emitter that begins to threaten the package.

### Strike

A strike mission can be planned against enemy ground targets. The flight will rendezvous with the rest of its package and release its weapons on the predefined location. Some bombers will carpet bomb an area in a single pass, but most will aim at multiple targets. After releasing its weapons, the flight will RTB.

Note that strike packages are assigned coordinates to attack, not units. If the target moves the flight will not hit its target. Therefore, this mission type is best used against static targets such as buildings. It can be used against ground units (though likely with non-optimal effect) in poor weather where visibility would prevent visual target acquisition.

### TARCAP

A TARCAP can be assigned to any enemy objective area. TARCAP flights behave similarly to BARCAP except that it will only remain at the target area for as long as the members of the package that are requesting an escort plan to be there. If there are no other package members, the flight will patrol for a predefined amount of time (60 minutes by default, using the same "Desired BARCAP on-station time" setting as BARCAP). TARCAP will arrive on station 2 minutes ahead of the join time of the rest of the package to ensure coverage has been established by the time the package arrives. This means that TARCAPs are not a good choice for targets that are near enemy SAMs.

### Refueling (package)

A package refueling tanker is assigned to a specific package to provide air-to-air refueling for that package's flights. The auto-planner can add these automatically to Strike, OCA and DEAD packages — each governed by its own toggle on the Mission Generator settings page ("Auto-planner plans refueling flights for Strike / OCA / DEAD packages"). This is distinct from the theater tanker, which orbits for general use rather than being tied to a package.

### Recovery Tanker

A recovery tanker is a carrier-based tanker flight that orbits near the carrier to support aircraft recovering aboard. It is planned as its own flight type within a package and is distinct from the theater tanker.

## Editing packages and flights

### Editing a route on the map

You can reshape a flight's route directly on the campaign map by clicking and dragging its waypoint pins — not just player flights, but *any* flight, friendly or AI. Retribution automatically recalculates each waypoint's timing to still meet the flight's fragged TOT. Because you can zoom the map in far enough to read the terrain, this is useful for routing flights through valleys and behind ridgelines to mask them from SAMs, enemy radars, and AAA.

### Auto-Create package

The package planning dialog has an **Auto-Create** button that builds a complete package for a selected target in one click — the primary flight plus supporting flights (escorts, SEAD, etc.) — using the same logic as the auto-planner.

### Planning as OPFOR

You can view and edit the OPFOR Air Tasking Order and plan missions as OPFOR, in addition to configuring OPFOR squadrons (liveries, mission types). This is useful for setting up specific enemy behavior or for host-controlled multiplayer scenarios.

### Editing a flight

The flight edit dialog exposes several per-flight options:

* **Callsign** — set a specific callsign for a flight. Aircraft-specific callsigns (from the aircraft's DCS type) are used in addition to the faction callsign lists.
* **Fuel** — set a custom fuel load for the flight, overriding the aircraft default.
* **Livery** — override the squadron livery for an individual flight, or per individual pilot/slot, separately from the squadron-level livery.
* **Datalink** — for aircraft that support datalink (e.g. the F-16C with Link 16), Retribution automatically assigns a unique datalink identifier and configures the network. Basic datalink properties (VCL, VCN, network ID) can be edited here.

### Waypoints

In the flight's waypoints tab you can:

* Insert custom **NAV** waypoints into a flight plan without degrading it to a fully custom flight plan.
* Delete **REFUEL**, **NAV** and **DIVERT** waypoints without degrading the plan. You are warned before any edit that would degrade the plan to a custom one.
* **Rename** individual waypoints.