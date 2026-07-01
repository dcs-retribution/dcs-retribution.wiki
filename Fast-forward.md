# Using Fast Forward

The fast-forward stop condition and combat-resolution method are set in [Mission Generator settings › Gameplay](Mission-Generator-settings#gameplay).

Fast forward is a useful feature that moves clock ahead so players don't have to wait until take-off time. It's also very handy if you want to get the bulk of your own side's AI aircraft airborne and on the way to their targets when you spawn in. You feel like you're slotting in to a conflict already in progress, rather than every single jet starting up and taxiing at the same time you do.

Fast forward (FF) happens when you push the take-off button. You can see the effects of FF when you look at mission time in the `Turn` section of the main GUI. Map view will also show friendly flights. You cannot change any settings after `Take off` has been pushed. If you want to make changes, you must reload game state.

## Turning Fast forward on

Fast forward is configured in Settings → Mission Generator → Gameplay via the **`Fast forward until`** dropdown. Pick the condition at which FF should stop. The default is **Player startup time**. Select **No fast forward** to disable the feature entirely.

The available stop conditions are:

* **No fast forward** — disables fast forward
* **Player startup time** *(default)* — fast forward until your flight's startup time
* **Player taxi time** — fast forward until your flight's taxi time
* **Player takeoff time** — fast forward until your flight's takeoff time
* **Player at IP** — fast forward until your flight reaches its ingress point
* **First contact** — fast forward until first contact between blue and red units
* **Manual** — manually control fast forward (requires launching with `--show-sim-speed-controls`)

Choosing **Player startup**, **taxi**, or **takeoff** lets you spawn in and start up, taxi, or take off yourself once FF reaches that point in your flight's schedule.

We recommend trialing a +15 min past ASAP TOT offset on your player flight. On larger maps, you can sometimes push it out as far as +20 min.

## Resolving combat during fast forward

It is possible that combat occurs during fast forward before your chosen stop condition is reached. What happens then is controlled by the **`Resolve combat when fast forwarding by`** dropdown (Settings → Mission Generator → Gameplay). The default is **Pause**.

* **Pause** — pause fast forward and generate the mission. Fast forwarding may stop before the condition set in `Fast forward until`.
* **Resolving combat (WIP)** — auto-resolve combat. This method is very rudimentary and will result in large losses.
* **Skipping combat** — skip combat as if it did not occur, allowing FF to continue toward your chosen stop condition.