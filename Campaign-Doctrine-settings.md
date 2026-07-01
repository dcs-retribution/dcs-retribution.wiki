# Campaign Doctrine Settings

The **Campaign Doctrine** tab controls how the auto-planner schedules support flights, how aggressive each side's AI behaves, helicopter altitudes, and the engagement and buffer distances used when generating packages. Changes take effect at the start of the next turn unless noted otherwise.

---

## Quick reference

| Setting | Default | Section |
|---|---|---|
| Desired BARCAP on-station time | 1 hour | General |
| Desired AWACS on-station time | 2 hours | General |
| Desired tanker on-station time | 1 hour | General |
| Auto-planner plans refueling flights for Strike packages | On | General |
| Auto-planner plans refueling flights for OCA packages | On | General |
| Auto-planner plans refueling flights for DEAD packages | On | General |
| Number of aircraft per recovery tanker | 4 | General |
| Minimum number of aircraft (at vulnerable airfields) for auto-planner to plan OCA packages against | 20 | General |
| OWNFOR auto-planner aggressiveness (%) | 20 | General |
| OPFOR auto-planner aggressiveness (%) | 20 | General |
| Helicopter combat altitude (feet AGL) | 200 | General |
| Helicopter cruise altitude (feet AGL) | 500 | General |
| Auto-swap ATFLIR to LITENING | On | General |
| Enable AI empty fuel tank jettison | Off | General |
| AI helicopters use vertical takeoff and landing | Off | General |
| Maximum randomized altitude offset (x1000 ft) for airplanes. | 2 | General |
| Player startup time | 10 minutes | General |
| Airbase threat range (NM) | 100 | Doctrine distances |
| Maxiumum threat range (NM) | 200 | Doctrine distances |
| CAS engagement range (NM) | 10 | Doctrine distances |
| Armed Recon engagement range (NM) | 5 | Doctrine distances |
| SEAD Sweep engagement range (NM) | 30 | Doctrine distances |
| SEAD Escort/Sweep threat buffer distance (NM) | 5 | Doctrine distances |
| TARCAP threat buffer distance (NM) | 20 | Doctrine distances |
| AEW&C threat buffer distance (NM) | 80 | Doctrine distances |
| Theater tanker threat buffer distance (NM) | 70 | Doctrine distances |
| Auto-planner maximum mission range for airplanes (NM) | 150 | Doctrine distances |
| Auto-planner maximum mission range for helicopters (NM) | 100 | Doctrine distances |

---

## General

### Desired BARCAP on-station time

**Default:** 1 hour

Implicitly determines the number of BARCAPs planned by taking the mission duration and dividing it by the desired on-station time. A shorter on-station time results in more BARCAP flights being planned to maintain continuous coverage; a longer time reduces the total number of sorties.

---

### Desired AWACS on-station time

**Default:** 2 hours

Implicitly determines the number of AWACS flights planned by taking the mission duration and dividing it by the desired on-station time. Because AWACS on-station time defaults to 2 hours (twice the BARCAP default), fewer AWACS sorties are typically planned per mission.

---

### Desired tanker on-station time

**Default:** 1 hour

Implicitly determines the number of Tanker flights planned by taking the mission duration and dividing it by the desired on-station time. Reducing this value schedules more tanker rotations; increasing it reduces the number of dedicated tanker sorties.

---

### Auto-planner plans refueling flights for Strike packages

**Default:** On

If enabled, the auto-planner will include tankers in Strike packages, provided the faction has access to them.

---

### Auto-planner plans refueling flights for OCA packages

**Default:** On

If enabled, the auto-planner will include tankers in OCA packages, provided the faction has access to them.

---

### Auto-planner plans refueling flights for DEAD packages

**Default:** On

If enabled, the auto-planner will include tankers in DEAD packages, provided the faction has access to them.

---

### Number of aircraft per recovery tanker

**Default:** 4

A higher number will force the auto-planner to generate fewer recovery tankers. Lowering this value increases the number of tanker slots scheduled relative to the number of aircraft that need refueling.

---

### Minimum number of aircraft (at vulnerable airfields) for auto-planner to plan OCA packages against

**Default:** 20

How many aircraft there has to be at an airfield for the auto-planner to plan an OCA strike against it. Raising this threshold focuses OCA strikes on high-value, densely-packed targets and reduces the number of OCA packages generated overall.

---

### OWNFOR auto-planner aggressiveness (%)

**Default:** 20

Ratio of the threat-radius that will be ignored by the OWNFOR AI auto-planner. At 0%, the entire threat-radius is respected and the auto-planner avoids flying near OPFOR air defences. At 100%, the auto-planner completely ignores OPFOR air defences when routing missions. See [Frontline Stances](Frontline-Strategies-Stances) for related stance controls.

---

### OPFOR auto-planner aggressiveness (%)

**Default:** 20

Ratio of the threat-radius that will be ignored by the OPFOR AI auto-planner. At 0%, the entire threat-radius is considered, making OPFOR cautious around OWNFOR air defences. At 100%, OPFOR planning completely ignores OWNFOR air defences. See [Frontline Stances](Frontline-Strategies-Stances) for related stance controls.

---

### Helicopter combat altitude (feet AGL)

**Default:** 200 ft AGL

Altitude for helicopters in feet AGL while flying between combat waypoints. Combat waypoints include INGRESS, CAS, TGT, EGRESS, and SPLIT. In campaigns set in mountainous terrain, increasing this value helps prevent AI helicopters from flying into high ground.

---

### Helicopter cruise altitude (feet AGL)

**Default:** 500 ft AGL

Altitude for helicopters in feet AGL while flying between non-combat waypoints. This is higher than the combat altitude to balance concealment against terrain-collision risk. In mountainous campaigns, consider raising this value further.

---

### Auto-swap ATFLIR to LITENING

**Default:** On

Automatically swaps the ATFLIR pod to a LITENING pod for newly generated land-based F/A-18 flights without requiring a manual payload change. Takes effect after the current turn.

---

### Enable AI empty fuel tank jettison

**Default:** Off

When enabled, AI aircraft will jettison their external fuel tanks as soon as the tanks are empty. This can improve AI aircraft performance but may affect mission planning for missions where tanks serve as drop-tank range extenders throughout the flight.

---

### AI helicopters use vertical takeoff and landing

**Default:** Off

When enabled, AI helicopters use vertical takeoff and landing instead of combat (rolling) takeoff and landing. This can have an impact on how AI helicopters use FARP and airfield slots.

---

### Maximum randomized altitude offset (x1000 ft) for airplanes.

**Default:** 2

Creates a randomized altitude offset for airplanes, expressed in thousands of feet. A value of 2 means altitudes can be randomized by up to 2,000 ft from the planned altitude, providing minor variation between flights on the same route.

---

### Player startup time

**Default:** 10 minutes

The startup time allocated to player flights (AI flights receive 2 minutes). This controls how much earlier player aircraft are spawned relative to their takeoff time. Packages must be re-planned for changes to this setting to take effect.

---

## Doctrine distances

### Airbase threat range (NM)

**Default:** 100 NM

Defines the threat radius around each airbase. This range impacts both defensive (BARCAP) and offensive flight planning. It also has a performance impact: a lower threat range generally means fewer BARCAPs are planned, reducing mission complexity and unit count.

---

### Maxiumum threat range (NM)

**Default:** 200 NM

Provides an upper limit to threat-ranges to avoid partial nav-meshes, which leads to errors. Lower this setting further if the map's bounds are not fully covered by the nav-mesh. Note: the label is spelled as shown in the game interface.

---

### CAS engagement range (NM)

**Default:** 10 NM

Defines the engagement range used when planning Close Air Support missions. Aircraft will engage targets within this distance of the planned CAS waypoint.

---

### Armed Recon engagement range (NM)

**Default:** 5 NM

Defines the engagement range used when planning Armed Reconnaissance missions. Aircraft will engage targets of opportunity within this distance of the planned route.

---

### SEAD Sweep engagement range (NM)

**Default:** 30 NM

Defines the engagement range used when planning SEAD Sweep missions. A larger value allows SEAD Sweep aircraft to engage radar emitters farther from the planned route.

---

### SEAD Escort/Sweep threat buffer distance (NM)

**Default:** 5 NM

How close to known threats the SEAD Escort and SEAD Sweep engagement zone will extend. A larger buffer keeps the engagement zone farther from detected threat positions; a smaller buffer allows SEAD aircraft to operate closer to known emitters.

---

### TARCAP threat buffer distance (NM)

**Default:** 20 NM

How close to known threats the TARCAP racetrack will extend. Increasing this value pushes the TARCAP racetrack farther from threat zones, providing a larger safety margin at the cost of reduced proximity to the targets being protected.

---

### AEW&C threat buffer distance (NM)

**Default:** 80 NM

How far, at minimum, AEW&C racetracks will be planned from known threat zones. A higher value keeps AEW&C aircraft well away from threats; a lower value allows them to operate closer to the threat envelope, increasing coverage but raising risk.

---

### Theater tanker threat buffer distance (NM)

**Default:** 70 NM

How far, at minimum, theater tanker racetracks will be planned from known threat zones. This keeps tanker orbits safely outside engagement envelopes. Lowering the value moves tankers closer to the front, potentially shortening the distance strike packages must fly for refueling.

---

### Auto-planner maximum mission range for airplanes (NM)

**Default:** 150 NM

The maximum mission distance used by the auto-planner for fixed-wing aircraft. This setting is overridden when a larger range is defined in the aircraft's YAML specification. Increasing this value allows the auto-planner to assign longer-range missions; decreasing it restricts planning to closer targets.

---

### Auto-planner maximum mission range for helicopters (NM)

**Default:** 100 NM

The maximum mission distance used by the auto-planner for helicopters. This setting is overridden when a larger range is defined in the helicopter's YAML specification. Helicopters have a shorter default range than fixed-wing aircraft, reflecting their lower speed and fuel capacity.

---

## See also

- [Settings](Settings) — overview of all settings tabs
- [Mission Planning](Mission-planning) — doctrine distances directly shape auto-planner package routing and target selection
- [Frontline Stances](Frontline-Strategies-Stances) — aggressiveness settings interact with frontline stance choices