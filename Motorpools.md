A **motorpool** is a strikeable vehicle park that renders a control point's undeployed reserve armor. It lets players attack enemy reserves before those units reach the front line.

Motorpools are opt-in. A control point renders one only when the campaign authors a `Fortification.Garage_A` static for it.

## Authoring a motorpool

Place a **Garage A** fortification static (`Fortification.Garage_A`) in the campaign `.miz` and set its coalition to the side that should own it (i.e. CJTF Blue or CJTF Red). Retribution assigns the location to the nearest control point when the campaign loads.

### Placement and orientation

Place the Garage A marker at the building location and orient it in the direction the garage faces. Reserve space **behind the garage**, opposite its heading, for the motorpool vehicles.

The first vehicle row begins approximately **45.72 m (150 ft) behind the Garage A marker**. Vehicles are spaced **12 m apart** across the row, perpendicular to the garage heading. Additional rows continue farther behind the garage.

Examples:

- Garage facing north: vehicles spawn south of the garage in east-west rows.
- Garage facing east: vehicles spawn west of the garage in north-south rows.
- Garage facing south: vehicles spawn north of the garage in west-east rows.
- Garage facing west: vehicles spawn east of the garage in south-north rows.

For intermediate headings, the parking area rotates with the garage: vehicles remain behind the building, and each row remains perpendicular to the garage heading.

<img width="1232" height="1650" alt="image" src="https://github.com/user-attachments/assets/2d5f24aa-4437-456f-b4d8-1f4e83283919" />


### Capture zone

A control point cannot be taken by ground assault while live motorpool units remain inside its capture zone. The gameplay threshold is **3,000 m**, approximately **2 nm** for mission-editor planning.

If an authored motorpool falls inside the capture zone, the UI warns at new-game generation and again when the save is loaded. Keep the Garage A and the complete motorpool site outside the capture zone. The warning **ONLY** checks the Garage A anchor, so authors should also manually ensure that the entire vehicle grid remains outside the capture zone.

## How a motorpool behaves

A motorpool generates no income and does not replace factories or ammunition depots. It only projects reserve armor that already exists at the control point. The motorpool is a live, per-turn view of the control point's reserve armor. It is not a separate stockpile.

* **Reserve projection.** It shows only the armor that is *not* deployed to the front that turn. If the control point has no connected enemy (nothing reaches the front), all of its armor is reserve.
* **1:1 grind.** Each motorpool vehicle destroyed decrements the control point's armor by one. The owner must repurchase it next turn.
* **No economy.** Motorpools produce no money.
* **No front-line shift.** Motorpool losses are tracked in their own loss category and never count toward the front-line battle result.
* **Passive units.** Parked vehicles hold fire (weapon-hold ROE), have no waypoints, and cannot be driven. They do not move or return fire, but they still register kills.
* **Spawn cap.** At most **10** vehicles render per control point per turn by default (setting: *Maximum motorpool vehicles per turn*, range 0 to 25). The cap is shared across every motorpool on that control point.
* **Shared pool.** If a control point has more than one motorpool, they all draw from the same reserve pool and split it round-robin.

## How flights interact

* **Strikeable.** Players can plan strike and BAI packages against a motorpool exactly like other theater objectives.
* **Auto-targeted.** The AI commander considers enemy motorpools for an escorted BAI package, with STRIKE offered as a fallback when BAI cannot form. Targets are considered only when motorpools are enabled, the spawn cap is above zero, and the owning control point actually has reserves.
* **Depot building is inert.** Bombing the Garage A building itself does nothing. It respawns every mission, produces no debrief loss, and never touches armor. Only the parked vehicles matter. The map always shows the depot as present, never "destroyed".
* **Debrief.** Motorpool kills appear in the post-mission debrief as a "Motorpool units lost" row, with per-type detail lines.
* **Map symbol.** A maintenance-facility installation symbol, distinct from armor groups.

## Settings

| Setting | Default | Effect |
|---|---|---|
| Spawn strikeable motorpool reserves | On | Render reserve armor as strikeable motorpools where the campaign authored them. |
| Maximum motorpool vehicles per turn | 10 (0 to 25) | Caps rendered reserve vehicles per control point per turn. |

## Limitations

* **Pretense unsupported.** Motorpools run in normal campaigns only. Pretense mode has no loss reconciliation for them.
* **Authored only.** A control point with no Garage A location renders no motorpool.
* **One reserve vehicle pool per control point.** Multiple motorpools on a control point share a single reserve pool.