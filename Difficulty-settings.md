Settings › **Difficulty** — reached via the gear/settings icon in the top toolbar. Controls AI skill, economy, and what restrictions apply to generated missions.

## Quick reference

| Setting | Default | Section |
| --- | --- | --- |
| Player coalition skill | High | AI Difficulty |
| Enemy coalition skill | High | AI Difficulty |
| Enemy AA and vehicles skill | High | AI Difficulty |
| Player income multiplier | 1.0 | AI Difficulty |
| Enemy income multiplier | 1.0 | AI Difficulty |
| Player pilots cannot be killed | On | AI Difficulty |
| Manpads on frontlines | On | Mission Difficulty |
| Night/day mission options | Generate night and day missions | Mission Difficulty |
| In game labels | Full | Mission Restrictions |
| Map visibility options | All | Mission Restrictions |
| Allow external views | On | Mission Restrictions |
| Easy Communication | (player preference) | Mission Restrictions |
| Battle damage assessment | (player preference) | Mission Restrictions |

## AI Difficulty

**Player coalition skill** — Sets the DCS AI skill level for all player-coalition aircraft. A lower skill level makes friendly AI less effective in combat; a higher level makes them more capable.
Default: `High`. Choices: Average / Good / High / Excellent.

**Enemy coalition skill** — Sets the DCS AI skill level for all enemy (OPFOR) aircraft. Increasing this makes enemy pilots more aggressive and accurate.
Default: `High`. Choices: Average / Good / High / Excellent.

**Enemy AA and vehicles skill** — Sets the DCS AI skill level for enemy anti-aircraft units and ground vehicles. Higher values make enemy SAMs and AAA more lethal and reactive.
Default: `High`. Choices: Average / Good / High / Excellent.

**Player income multiplier** — Scales the budget income received by the player coalition each turn. Values below 1.0 restrict purchasing power; values above 1.0 accelerate expansion.
Default: `1.0`. Range: 0.0–5.0 (step 0.1).

**Enemy income multiplier** — Scales the budget income received by the enemy coalition each turn. Raise this to create a more resource-rich opponent, or lower it to handicap the enemy.
Default: `1.0`. Range: 0.0–5.0 (step 0.1).

**Player pilots cannot be killed** — Aircraft are vulnerable, but the player's pilot will be returned to the squadron at the end of the mission.
Default: `On`. When disabled, player pilots can be permanently lost just like AI pilots.

## Mission Difficulty

**Manpads on frontlines** — When enabled, man-portable air-defence systems (MANPADS) are placed along active front lines, adding a low-altitude threat to all aircraft operating near the front.
Default: `On`.

**Night/day mission options** — Controls whether Retribution generates daytime missions, night missions, or a mix of both.
Default: `Generate night and day missions`. Choices: Generate night and day missions / Only generate day missions / Only generate night missions.

## Mission Restrictions

**In game labels** — Controls the DCS in-game label display that identifies aircraft and units on screen. Reducing or disabling labels increases realism and makes threat identification more demanding.
Default: `Full`. Choices: Full / Abbreviated / Dot Only / Neutral Dot / Off.

**Map visibility options** — Controls which coalition's units are visible on the DCS F10 map. Restricting visibility raises the fog-of-war challenge for all players.
Default: `All`. Choices: All / Fog of war / Allies only / Own aircraft only / Map only.

**Allow external views** — When enabled, players may use DCS external camera views (F2/F4/etc.) during a mission. Disabling this enforces a cockpit-only perspective.
Default: `On`. Note: if you disable external views and still want spectators, use the **Number of observers** setting on the Mission Generator page to generate observer slots instead.

**Easy Communication** — Controls whether simplified radio communication menus are available to players. Leaving this at player preference lets each client set their own option in DCS; enforcing a value applies it to everyone in the mission.
Default: `(player preference)`. Choices: Player preference / Enforced on / Enforced off.

**Battle damage assessment** — Controls whether the battle damage assessment (BDA) feedback feature is available to players. Leaving this at player preference lets each client choose; enforcing a value applies it globally.
Default: `(player preference)`. Choices: Player preference / Enforced on / Enforced off.

---
See also: [Settings](Settings) · [Getting Started](Getting-started)