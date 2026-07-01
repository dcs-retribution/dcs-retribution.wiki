# Base Capture

Retribution follows standard DCS base capture mechanics. It requires:
1. A friendly ground unit within the base radius
2. No enemy ground units within the base radius.

You can check the status of the base by looking at the F10 map and clicking on that air base.

Note that only Airfields and FOBs can be captured. Carriers, LHAs, and off-map spawns are never capturable.

## Unit retreat behavior

When a base is captured any units deployed there will attempt to retreat to a friendly base rather than be captured.

Aircraft will retreat to a friendly control point capable of operating that aircraft, with available parking spaces, within range. The retreat range is not a fixed distance — it scales with the aircraft type's maximum mission range (doubled, since the retreat is a one-way flight), so a short-range type may only reach ~100nm while a long-range type may reach 400nm or more. Base-type compatibility matters too: only carrier-capable aircraft can retreat to a carrier, and LHAs use a separate capability (shared with helicopters), so an aircraft that can use a carrier is not necessarily able to use an LHA and vice versa. If no eligible base has enough parking room, the game retreats units to whichever base minimizes losses rather than simply failing to retreat.

Ground units will retreat to a connected friendly control point.

For both air and ground units, any unit that is not able to retreat will be captured and sold.