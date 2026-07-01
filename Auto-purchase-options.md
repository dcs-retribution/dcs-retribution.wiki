Auto-purchase options are available for players. There are three aspects which can each be enabled individually:

* Runway repair
* Front line reinforcement
* Aircraft reinforcement

Each of these can be enabled during campaign creation and toggled later under **Campaign Management → HQ Automation** in the settings menu (Preferences).

Each of these behaviors are the same as opfor uses.

These behaviors are toggled in [Campaign Management settings › HQ Automation](Campaign-Management-settings#hq-automation).

## Automatic runway repair

If enabled, damaged runways will automatically begin repairs if they are affordable.

Runway repairs will take precedence over front line and air unit reinforcement.

## Front line reinforcement

After runway repairs, part of the remaining budget goes to front-line units. The split between ground units and aircraft is not fixed — it is balanced each turn from your current air-vs-ground investment against the **AI ground unit procurement budget ratio** setting (default 50%).

Reinforcements go first to control points with active front lines that are below their reserve target. That target is the control point's unit-count limit times the **front-line reserves factor** (default 130%); the limit itself scales with nearby ammo depots. Once active front lines are staffed, any remaining budget buys reserves at other owned control points that are below the **reserves procurement target** (default 10 units), iterating owned points in a fixed order — not at random.

## Aircraft reinforcement

Any remaining budget will be used to purchase aircraft.

Aircraft will be purchased to fulfill any missions that could not be planned due to lack of aircraft. This occurs in the order specified by the mission planner. The best aircraft for the job will be purchased. The preferences for each task type are defined in the aircraft yaml file of each airframe:
https://github.com/dcs-retribution/dcs-retribution/tree/dev/resources/units/aircraft.

When attempting to fulfill an order for a mission, the purchase will be attempted at the airfield in range of the target, with parking available, closest to the mission target. Airbases outside the enemy's threat zone will be preferred. This will result in more regular, safer, albeit longer flight plans.

Aircraft are chosen deterministically. For each unfilled mission, Retribution ranks all capable airframes by the task-score weights defined in their aircraft YAML files, then picks the best available squadron by primary-task match, distance to the target, and configured priority. There is no random selection.

If no capable aircraft in range can be purchased, the remaining budget will roll over to the next turn.

## Configuring the AI

All of these thresholds are adjustable under **Campaign Management → HQ Automation**, with separate OWNFOR and OPFOR values:

* **AI ground unit procurement budget ratio (%)** — governs the ground-unit vs aircraft budget split.
* **AI ground unit front-line reserves factor (%)** — multiplies each front-line control point's unit-count limit to set its reserve target.
* **AI ground unit reserves procurement target** — how many reserve units to buy at other owned control points.

The same section also holds **Automatically manage front line stances** (default on), which lets the AI commander choose each front line's stance instead of using a fixed default.