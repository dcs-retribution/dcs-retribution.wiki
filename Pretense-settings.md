Settings › **Pretense** — reached via the gear/settings icon in the top toolbar. This tab configures options for the Pretense generator mode. See [Pretense generator](Pretense-generator) for an overview of what Pretense is and how it works.

## Quick reference

| Setting | Default |
| --- | --- |
| Max distance from front (km) | 130 |
| Controllable carrier | On |
| Carriers steam into wind | On |
| Navmesh to use for Pretense carrier zones | Blue navmesh |
| Extra friendly zone connections | 2 |
| Number of cargo planes per side | 2 |
| Number of AI SEAD flights per control point / zone | 1 |
| Number of AI CAS flights per control point / zone | 1 |
| Number of AI BAI flights per control point / zone | 1 |
| Number of AI Strike flights per control point / zone | 1 |
| Number of AI BARCAP flights per control point / zone | 1 |
| Number of AI aircraft per flight | 2 |
| Number of player flights per aircraft type at each base | 1 |
| Number of AI cargo planes per side | 2 |

## General

**Max distance from front (km)** — Zones farther away than this from the front line are switched into low activity state, but will still be there as functional parts of the economy. Use this to adjust performance.
Default: `130`. Range: 10–10000.

**Controllable carrier** — This can be used to enable or disable the native carrier support in Pretense. The Pretense carrier can be controlled through the communication menu (if the Pretense character has enough rank/CMD points) and the player can call in AI aerial and cruise missile missions using it. The controllable carriers in Pretense do not build and deploy AI missions autonomously, so if you prefer to have both sides deploy carrier aviation autonomously, you might want to disable this option. When this option is disabled, moving the carrier can only be done with the Retribution interface.
Default: `On`.

**Carriers steam into wind** — This setting controls whether carriers and their escorts will steam into wind. Disable to to ensure that the carriers stay within the carrier zone in Pretense, but note that doing so might limit carrier operations, takeoff weights and landings.
Default: `On`.

**Navmesh to use for Pretense carrier zones** — Use the Retribution map interface options to compare the blue navmesh and the red navmesh. You can select which navmesh to use when generating the zones in which the controllable carrier(s) move and operate.
Default: `Blue navmesh`. Choices: Blue navmesh / Red navmesh.

**Extra friendly zone connections** — Add connections from each zone to this many closest friendly zones, which don't have an existing supply route defined in the campaign.
Default: `2`. Range: 0–10.

**Number of cargo planes per side** — Sets how many cargo transport aircraft are generated per side for logistics operations in Pretense.
Default: `2`. Range: 1–100.

**Number of AI SEAD flights per control point / zone** — Sets how many AI Suppression of Enemy Air Defences (SEAD) flights are generated per control point or zone.
Default: `1`. Range: 1–10.

**Number of AI CAS flights per control point / zone** — Sets how many AI Close Air Support (CAS) flights are generated per control point or zone.
Default: `1`. Range: 1–10.

**Number of AI BAI flights per control point / zone** — Sets how many AI Battlefield Air Interdiction (BAI) flights are generated per control point or zone.
Default: `1`. Range: 1–10.

**Number of AI Strike flights per control point / zone** — Sets how many AI Strike flights are generated per control point or zone.
Default: `1`. Range: 1–10.

**Number of AI BARCAP flights per control point / zone** — Sets how many AI Barrier Combat Air Patrol (BARCAP) flights are generated per control point or zone.
Default: `1`. Range: 1–10.

**Number of AI aircraft per flight** — Sets the number of AI aircraft in each generated flight. Higher values produce larger formations but consume more airframe slots.
Default: `2`. Range: 1–4.

**Number of player flights per aircraft type at each base** — Sets how many player-flyable flights of each aircraft type are generated at each base.
Default: `1`. Range: 1–10.

**Number of AI cargo planes per side** — Sets how many AI-controlled cargo transport aircraft are generated per side. Unlike the cargo planes per side setting above, these are AI-flown rather than player-available.
Default: `2`. Range: 1–20.

---
See also: [Settings](Settings) · [Pretense generator](Pretense-generator) · [Mission Generator settings](Mission-Generator-settings)