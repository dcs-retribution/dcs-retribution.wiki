# Stances

Frontline ground unit stances control how your deployed ground forces behave — how far and how aggressively they advance, or whether they dig in or fall back. You set a stance per connected enemy control point from the **Ground Forces HQ** tab of a control point's menu.

> **Automating stances:** the **"Automatically manage front line stances"** setting (Campaign Management → HQ Automation, on by default) hands stance selection to the AI, which picks them from the same ground-force-balance thresholds described under [AI stance selection](#ai-stance-selection) below. Turn it off if you want full manual control of your stances.

## DEFENSIVE
* Units will adopt defensive stance with medium group of units
* ### All units:
  * Hold position and defend

## AMBUSH
* A defensive stance that behaves like 'DEFENSIVE' but deploys **smaller groups of units** (group-size pool `[1, 1, 2, 2, 2, 2, 4]`, versus DEFENSIVE's `[2, 4, 6]`). Tasking is otherwise identical to DEFENSIVE — units hold position and defend.
* Note: the special "ATGM & infantry positioned forward on the frontline" behaviour implied by the stance name is **not implemented**; the only functional difference from DEFENSIVE is the smaller group sizes.
* ### All units:
  * Hold position and defend

## AGGRESSIVE
* Units will attempt to make progress with medium sized group of units
* ### Tanks and IFVs:
  * Close distance to nearest group and attack.
  * Attempt to move forward up to 16 KM
    * If Enemy Base is less than 16 KM, tanks and IFVs will attack the base.

## RETREAT
* Units will retreat
* ### All units:
  * Immediately retreat up to 20 KM
    * If friendly base is within 20 KM, regroup there and defend.

## BREAKTHROUGH
* Units will attempt a breakthrough, rushing forward very aggressively with big group of armored units, and even less armored units will move aggressively
* ### Tanks and IFVs
  * Move forward up to 35 KM
  * If Base is close enough, tanks and IFVs will attack the base.
  * Focuses on advancement over kills
## ELIMINATION
* Units will progress aggresively toward enemy units, attempting to eliminate the enemy force
  * ### Tanks and IFVs
    * Close distance and attack the three nearest enemy groups
    * After engaging their targets, if the enemy base is within 16 KM, tanks and IFVs advance to attack it (otherwise no further forward move is added).
    * Focuses on kills before advancement.

## Support units (APCs, ATGMs, Artillery):
These units never lead an advance, but they are not static either — RETREAT is the only stance that moves them *backward*.
* ### APCs and ATGM:
  * Will never move too far forward, but will follow along behind any offensive stance (AGGRESSIVE, BREAKTHROUGH, ELIMINATION), advancing up to 16 KM toward the enemy base. In DEFENSIVE, AMBUSH, and RETREAT they hold with the main force.

* ### Artillery
  * Will always fire at a group within range, and fallback when damaged except when retreating.

## AI stance selection:
The AI does not roll random percentages. Each turn its planner picks a stance deterministically from the **ground force balance** at the frontline — the ratio of the AI's deployable front-line units to the opposing side's (`balance = friendly / enemy`). The most aggressive stance whose threshold the balance meets is chosen:

| Ground force balance | Stance chosen |
| --- | --- |
| ≥ 2.0 | BREAKTHROUGH |
| ≥ 1.5 | ELIMINATION |
| ≥ 0.8 | AGGRESSIVE |
| ≥ 0.5 | DEFENSIVE |
| below 0.5 | RETREAT (always available as the fallback) |

If the enemy side has no deployable units, the balance is treated as infinite (BREAKTHROUGH).

**AMBUSH is never selected by the AI** — it is a player-only stance.