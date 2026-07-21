# Motorpools

A motorpool is authored by placing a `Fortification.Garage_A` static in the campaign `.miz`.
Set its coalition to the side that should own it. Retribution assigns the Garage_A to the
nearest control point when the campaign loads.

## Placement

Place the Garage_A **outside the control point's capture zone**. The capture zone radius is
approximately **2 nm (3,000 m / 9,843 ft)**. Keep the entire motorpool footprint outside that radius; live parked
vehicles inside the zone can prevent the control point from being captured by ground assault.

The Garage_A is the motorpool's **anchor**. Its position is used exactly as authored: the
building is spawned on the marker, not offset away from it. Its heading determines the
orientation of the building and the vehicle area. Plan the vehicle area in the Garage_A's
local **+x/+y** direction, leaving clear terrain in front of that corner.

The vehicle grid starts **150 ft along each local +x and +y axis** from the Garage_A anchor
(about **212 ft diagonally**). This clearance is followed by the normal vehicle grid:

- **12 m** spacing between vehicles in both axes (individual spacing remains metres-only).
- **5 columns**, at 0, 12, 24, 36, and 48 m across the grid.
- Up to **10 vehicles** are rendered per control point per turn by default; the setting can
  be configured from 0 to 25 vehicles.

At the default maximum, the directional vehicle area reaches approximately **310 ft**
from the anchor along its longest axis (150 ft offset plus about 160 ft of grid reach). Allow
roughly **300 ft × 300 ft** for the complete motorpool site, including
building clearance and the vehicle area. Exact occupied space varies with the number of
vehicles rendered.

The heading rotates the complete layout clockwise around the Garage_A marker. At heading 0,
local +x/+y align with the map axes; other headings rotate the vehicle footprint with the
building. The diagram below intentionally uses feet only for site-planning measurements;
individual vehicle spacing remains documented in metres.

![Motorpool placement diagram](motorpool-layout.svg)

See the editable [motorpool placement diagram](motorpool-layout.svg).

## Planner behavior

Retribution's automatic and manual planners only create attack packages for a motorpool
when reserve vehicles will actually be rendered there. An empty motorpool is not a valid air
target and will not receive a BAI or strike package.