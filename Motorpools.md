A **motorpool** is a strikeable vehicle park that renders a control point's undeployed reserve armor. It lets players attack enemy reserves before those units reach the front line.

Motorpools are opt-in. A control point renders one only when the campaign authors a `Fortification.Garage_A` static for it.

## Authoring a motorpool

Place a **Garage A** fortification static (`Fortification.Garage_A`) in the campaign `.miz` and set its coalition to the side that should own it (i.e. CJTF Blue or CJTF Red). Retribution assigns the location to the nearest control point when the campaign loads.

### Placement and orientation

The authored Garage A is the motorpool's anchor:

- Place the static where you want the building to stand. The building is rendered at that exact marker; it is not moved to another corner of the site.
- Use the static's heading to choose the direction of the motorpool. The reserve-vehicle area follows the Garage A heading.
- Plan clear terrain in the Garage A's local **+x/+y** direction. This is the side where the vehicle grid is built.
- The first vehicle position is **150 ft along each local axis** from the Garage A marker, approximately 212 ft diagonally from the building.
- The grid has **5 columns**. Vehicle spacing is **12 m** in both axes; columns therefore span 0, 12, 24, 36, and 48 m within the grid. Individual vehicle spacing remains in metres.
- At the default cap, allow approximately **300 ft × 300 ft** for the complete motorpool site. The default rendered layout reaches roughly **310 ft** from the Garage A anchor along its longest grid axis. Exact occupied space depends on the number of reserve vehicles rendered.

The layout rotates with the building. A heading of 0° points the local grid axes along the map axes; 90°, 180°, and 270° rotate the same layout clockwise. Any intermediate heading works the same way. The diagram shows the four cardinal cases.

<img width="600" height="790" alt="motorpool-layout" src="https://github.com/user-attachments/assets/37ef5503-b169-4ddd-babc-cc6abed1421e" />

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