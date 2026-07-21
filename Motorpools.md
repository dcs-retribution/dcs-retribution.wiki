A **motorpool** is a strikeable vehicle park that renders a control point's not-yet-deployed reserve armor. It lets players strike an enemy's armor reserves by bombing the depot instead of only meeting them at the front line.

*How a control point's reserve armor flows to the front and to its motorpool.*

Motorpools are opt-in. A control point renders one only if the campaign authors it. With none authored, nothing changes.

## Authoring a motorpool

Place a **Garage A** fortification static (`Fortification.Garage_A`) in the campaign `.miz`, on the side (`Combined Joint Task Forces Blue` or `Combined Joint Task Forces Red`) that should own it.
The **Garage A** should be located **outside a 2nm radius from the control point.** See [Capture zone](#capture-zone) below.

* Retribution assigns the static to the **nearest control point** at load and stores it as a preset location.
* At new-game generation each authored location becomes a motorpool objective, gated on the **Spawn strikeable motorpool reserves** setting (on by default).
* Each motorpool gets a codename like any other theater ground objective.
* The static's heading sets the orientation of the parked-vehicle grid and the depot building.

## Physical Layout

Leave clear space around the Garage A, especially along the local +x/+y and −x/−y diagonals (≈50 m+ each way), so parked vehicles and the depot don't collide with each other or neighboring spawns; and keep the whole thing outside the 3,000 m capture radius.

<img width="900" height="620" alt="motorpool-layout" src="https://github.com/user-attachments/assets/ba1ebc97-af00-4607-8955-e494b58f0de1" />

### Origin and orientation

The Garage_A is the motorpool's **anchor**. Its position is used exactly as authored: the
building is spawned on the marker, not offset away from it. Its heading determines the
orientation of the building and the vehicle area. Plan the vehicle area in the Garage_A's
local **+x/+y** direction, leaving clear terrain in front of that corner.

### Parked-vehicle grid

From `motorpoolpopulator.py`:

• Spacing: 12 m between vehicles (`_SPACING_M = 12.0`), same in both axes.
• Width: 5 columns (`_COLUMNS = 5`) — fixed, regardless of vehicle count.
• Filled row-by-row: slot `index` → column = `index % 5`, row = `index // 5`, with `dx = col×12`, `dy = row×12` (both positive). Slot 0 sits exactly on the origin.
• So the grid grows in local +x / +y from the Garage A. Columns sit at 0, 12, 24, 36, 48 m.

### Overall footprint

At the default maximum, the directional vehicle area reaches approximately **310 ft**
from the anchor along its longest axis (150 ft offset plus about 160 ft of grid reach). Allow
roughly **300 ft × 300 ft** for the complete motorpool site, including
building clearance and the vehicle area. Exact occupied space varies with the number of
vehicles rendered.

## How a motorpool behaves

A motorpool generates no income and does not replace factories or ammunition depots. It only projects reserve armor that already exists at the control point. The motorpool is a live, per-turn view of the control point's reserve armor. It is not a separate stockpile.

* **Reserve projection.** It shows only the armor that is *not* deployed to the front that turn. If the control point has no connected enemy (nothing reaches the front), all of its armor is reserve.
* **1:1 grind.** Each motorpool vehicle destroyed decrements the control point's armor by one. The owner must repurchase it next turn.
* **No economy.** Motorpools produce no money.
* **No front-line shift.** Motorpool losses are tracked in their own loss category and never count toward the front-line battle result.
* **Passive units.** Parked vehicles hold fire (weapon-hold ROE), have no waypoints, and cannot be driven. They do not move or return fire, but they still register kills.
* **Spawn cap.** At most **10** vehicles render per control point per turn by default (setting: *Maximum motorpool vehicles per turn*, range 0 to 25). The cap is shared across every motorpool on that control point.
* **Shared pool.** If a control point has more than one motorpool, they all draw from the same reserve pool and split it round-robin.

### Capture zone

A control point cannot be taken by ground assault while live motorpool units sit inside its capture radius (currently 3000m). If an authored motorpool falls inside the a 2nm radius (to make it easy for campaign measurements in the mission editor), the UI warns at new-game generation and again when the save is loaded. Keep Garage A statics clear of the capture radius.

## How flights interact

* **Strikeable.** Players can plan strike and BAI packages against a motorpool exactly like other theater objectives.
* **Auto-targeted.** The AI commander plans strike and BAI packages (with escorts) against enemy motorpools that hold reserve armor. Targets are considered only when motorpools are enabled, the spawn cap is above zero, and the owning control point actually has reserves.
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