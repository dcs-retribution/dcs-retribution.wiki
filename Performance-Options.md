Below are some of the settings that you can try adjusting to optimize the performance of your Retribution campaign.

Given the wide amount of differences between systems, it will take some trial and error for you to find the settings that work for your campaign. Don't be afraid to test out different settings to see how they impact your game!

# The Number One FPS killer - Unit Count

If you are having performance issues, the best way to resolve them is to reduce unit count, whether that is by reducing the number of squadrons, the number of aircraft in squadrons, or reducing the max number of frontline units (adjustable in the settings). While distant unit culling can be helpful on the old-style "full map" campaigns, it does not have much of an impact on newer campaigns.

# Distant Unit Culling

Enabling "Culling of distant units" in the [Mission Generator settings](Mission-Generator-settings#performance) can improve performance by removing some distant units from the generated mission. One could potentially turn on culling for the first turn (where performance will likely be the worst) and then reduce the distance or disable it entirely for subsequent turns. The biggest impact will be seen on the old "full map" campaigns. On the newer and smaller campaigns, culling will have less of an impact and you will likely get a bigger performance boost by simply reducing overall unit account as described above.

Distant unit culling removes all ground units (including buildings) that are beyond the set range from any culling exclusion zone. These culling exclusion zones are placed:

* At the front line and its attached airfields, if a front line exists.
* At the closest two opposing airfields, if no front line exists.
* At mission targets, except for BARCAP, transport, AEW&C, refueling, and recovery-tanker packages (these five flight types do not create culling exclusion zones).

Culling exclusion zones can be displayed on the map using the "Culling exclusion zones" option in the **Layers Control** in the top-left corner of the map in the Retribution UI. If set too large, culling will have little effect. If set too small, the game experience will suffer as many SAMs will likely be culled.

**Air units are never culled.** Restricting departure airfields for air units does little to limit unit counts, so does not help performance. Instead, the income scale modifiers can be used to limit the amount of aircraft the AI is able to purchase. Using proper squadron size limits can also help limit aircraft numbers.

# Budget

The starting budget and income multiplier not only affects the difficulty of your campaign but it can have a dramatic impact on performance in your campaign. If you are finding that the default values are causing too much of a burden on your campaign, try adjusting them down. If you already see a negative performance impact in your first turn flying a mission, try lowering the starting budget and re-generating the campaign. As a rough guide, keep the maximum aircraft under 150 per side.

The starting budget and income multiplier is set during the initial campaign generation. During the campaign, you can still adjust both your and the enemy's income multiplier in the [Difficulty settings menu](Difficulty-settings#ai-difficulty).


# Miscellaneous Performance Options

In addition to unit culling and budget management, the mission generator page in the settings menu gives you a few more options.

The individual Performance settings are defined in [Mission Generator settings › Performance](Mission-Generator-settings#performance).

DCS ground vehicle pathfinding AI is CPU heavy, especially when traversing long distances or when having to avoid obstacles and buildings, so campaigns with a lot of ground vehicles between control points are particularly affected.

# Skynet IADS Script

Using Skynet can help improve performance as it manages most of the SAMs in the campaign and keeps them shut off until an enemy unit is within a pre-determined firing range. The trade-off is that, because Skynet-managed SAMs stay dark until they choose to engage, AI SEAD flights may be unable to prosecute their assigned SAM targets and will very likely end up returning to base without attacking their target. Note that the Skynet IADS plugin is **enabled by default**; if you do not want it, you must turn it off in the plugin settings. Skynet is not required to get playable framerates in most campaigns, so weigh the pros and cons before relying on it for singleplayer.

# Tacview

Using Tacview can lead to significant framerate drops as every aircraft, ground unit, missile, and bomb is being tracked. Consider turning Tacview off when running Retribution missions.

# Use a Dedicated Server

While setting up a dedicated server on your local machine helped improve their performance in the past, this is no longer helpful nowadays that the DCS client has multi-threading. We do not recommend doing so as it will have no benefit at best and potentially worsen performance. Most Retribution campaigns are designed to run fine without requiring a dedicated server. However, using an external dedicated server can still be helpful for those who wish to run Retribution campaigns in multiplayer. Refer to the [Dedicated Server Guide wiki page](Dedicated-Server-Guide) for more information on how to set a server up.