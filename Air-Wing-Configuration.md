Now that we have a good basic understanding of what DCS Retribution is, thanks to the [Getting started guide](Getting-started) and we covered the basic [UI elements](Tutorial-UI), let's start a campaign.

An important, if not the most important aspect of a campaign, is the _air wing configuration_

For the example of this tutorial, a custom campaign has been picked by the author to illustrate the different building blocks and how they depend on each other.


Select a campaign / theater

![image](https://user-images.githubusercontent.com/67376231/141736998-d180de8a-5c90-445e-bb3d-0a5054195bdc.png)

As shown on the screenshot, the campaign author set a few defaults:

- _default factions_
  - Player: [US Navy 1985](#US-Navy-1985)
  - Enemy: [Syria 1982](#Syria-1982)
- _recommended start date_ - in this case it's May 12th 1986

For better illustration, the corresponding files will be shown as well
- [Campaign configuration](#Campaign-configuration) — campaigns live in the [`resources/campaigns`](https://github.com/dcs-retribution/dcs-retribution/tree/main/resources/campaigns) folder
- [Faction configuration](#Faction-configuration) — see the shipped [`usn_1985.json`](https://github.com/dcs-retribution/dcs-retribution/blob/main/resources/factions/usn_1985.json) and [`syria_1982.json`](https://github.com/dcs-retribution/dcs-retribution/blob/main/resources/factions/syria_1982.json) files
- [Squadron example](#Squadron-example) — squadrons live in the [`resources/squadrons`](https://github.com/dcs-retribution/dcs-retribution/tree/main/resources/squadrons) folder (one subfolder per aircraft)

---
As shown in the campaign example below, the author designed it around a specific map/region/timeline and factions, to create the desired scenario.

Players have full freedom, changing those, but will have to handle the consequences of their choices.

Default factions define the general availability of **aircraft** for a campaign. However, the final list of aircraft shown in the _Air Wing Configuration_ dialogue depends on a few things.

1. Is the aircraft part of the faction?
2. Is the aircraft capable of doing the required tasks/mission types?
3. Does a preset squadron exist? if not, one will be auto-generated
4. How does the campaign setup look like, in terms of starting squadron slots and their defined tasks/mission types?


![Air Wing Configuration](https://user-images.githubusercontent.com/67376231/141738419-104040a0-4a2a-4e93-83aa-4a2de7b93918.png)

As you will see on the screenshot above, the faction "US Navy 1985" has more aircraft _available_ in the [faction](#Faction-configuration), than shown in the _Air Wing Configuration_ dialogue.

Why is that so???

Well - let's look at it step by step:

First of all, let's look at the [campaign configuration](Turn-Zero#Campaign-configuration)

![image](https://user-images.githubusercontent.com/67376231/141750048-6987efbc-c50f-4fd9-b3f6-d16c0c030ecd.png)


The players owned control points, at the start of the campaign are:

- the carrier group defined as **Naval-1**
- the airfield **Gazipasa**
- the FOB **Bozdogan**
- the FOB **Latchi**

Every of those control points consists of mission profiles aka _squadron slots_ that need to be filled by the best suited air frame for that task.

So at **Naval-1** we would like to cover the following mission types:

- 2x BARCAP
- 1x SEAD
- 1x Strike
- 1x AEW&C
- 1x Refueling
- 1x Anti-ship

As you can see below, the campaign author, had a very specific set of _aircraft_ & _squadrons_ in mind.

If you look closely at the _Air Wing Configuration_ screenshot above, you will notice that two aircraft that are technically available to the chosen player faction, are missing:

- F-14A Tomcat (Block 135-GR Late)
- F-4E Phantom II
---
Why, you keep asking?

Well for **Naval-1** ...

the BARCAP slots already have preferred aircraft defined, either via:
- the aircraft name itself, or
- the squadron name, implicitly matching the aircraft

VF-101 and VF-102 are both F-14B squadrons (see the [squadron example](#Squadron-example)), so the planner already got enough input to make a choice -> F-14B

See [squadron example](#Squadron-example) for more details.

That rules out the F14-A and since the F-4E Phantom II is not CVN compatible, it's out as well.

All other mission types have specific _aircraft_ or _squadrons_ defined, like

- SEAD -> A-4E Skyhawk
- STRIKE -> A-4E Skyhawk

As you can see below, if an aircraft, but no squadron is defined, the planner will look for a suitable preset squadron and use that. If none can be found, it will create a generic one.

Example for a generic squadron can be seen later in the article, for the E-2D doing AEW&C. The naming will look something like this _Squadron 001_ and a random nickname.

![image](https://user-images.githubusercontent.com/67376231/141747264-0ed20fcd-583d-4493-b59d-400fe86f4c69.png)


#### Naval-1
```
Naval-1:
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - VF-101
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - VF-102
    - primary: SEAD
      secondary: air-to-ground
      aircraft:
        - A-4E Skyhawk
    - primary: Strike
      secondary: air-to-ground
      aircraft:
        - A-4E Skyhawk
    - primary: AEW&C
      aircraft:
        - VAW-125
    - primary: Refueling
      aircraft:
        - VS-35 (Tanker)
    - primary: Anti-ship
      secondary: air-to-ground
      aircraft:
        - VS-35
```
![image](https://user-images.githubusercontent.com/67376231/141743214-2f29e29b-0546-4522-bda5-eec93b64a986.png)


Let's have a look now on an airfield like Gazipasa, which is also part of the players starting control points.

Same pattern as above with the carrier group.

At **Gazipasa** we would like to cover the following mission types:

- 1x AEW&C
- 1x Refueling
- 1x Transport

That automatically rules out the placement of any combat focused aircraft/squadron.

The example below also shows, that even if an aircraft is defined, that is not available to the chosen faction, the planner will look for the best suiting air frame and place it.

---
#### Gazipasa
```
# Gazipasa
  41:
    - primary: AEW&C
      aircraft:
        - E-3A
    - primary: Refueling
      aircraft:
        - KC-135 Stratotanker
    - primary: Transport
      aircraft:
        - C-130
```

US Navy 1985 does not have an E-3A available, but it got another aircraft that can do AEW&C - so that's why the E-2D will be picked.

![image](https://user-images.githubusercontent.com/67376231/141742954-b87b1c17-07b6-479d-ad4a-2ee5d3d62e1a.png)


Same for Refueling - KC-135 is not available, but the S-3B Viking (Tanker) can fill that role.

![image](https://user-images.githubusercontent.com/67376231/141742871-db39eef9-b5a8-42b6-83de-47e95c8c66b3.png)


And for the transport task, no C-130 is available, but the HSM-40

![image](https://user-images.githubusercontent.com/67376231/141743663-8b2b332f-fa47-49e7-93ff-5477f8c20e86.png)


The same patterns apply to the last two player owned control points, **FOB Bozdogan** & **FOB Latchi**

#### FOB Bozdogan
```
  # FOB Bozdogan
  FOB Bozdogan:
    - primary: Transport
      aircraft:
        - HSM-40
        - UH-1H Iroquois
```

#### FOB Latchi
```
  # FOB Latchi
  FOB Latchi:
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - AH-1W SuperCobra
    - primary: Transport
      secondary: air-to-ground
      aircraft:
        - UH-1H Iroquois
```

Since both FOBs have Heliports, even w/o the definition of a specific aircraft, the planner would only have rotor-wing aircraft available to fill the set mission types.

UH-1H Iroquois
![image](https://user-images.githubusercontent.com/67376231/141744056-fe2cb453-aeb3-4060-b07f-7a70ed79ec9d.png)


AH-1W SuperCobra
![image](https://user-images.githubusercontent.com/67376231/141744110-91f7bc0c-181e-44b6-9229-697212b42e3e.png)

---
## Faction configuration

Faction files live in the [`resources/factions`](https://github.com/dcs-retribution/dcs-retribution/tree/main/resources/factions) folder. The loader accepts `.json`, `.yaml`, and `.yml` — both formats parse to the same structure. The annotated reference below is written as YAML so each key can be commented; the shipped files happen to be JSON ([`usn_1985.json`](https://github.com/dcs-retribution/dcs-retribution/blob/main/resources/factions/usn_1985.json), [`syria_1982.json`](https://github.com/dcs-retribution/dcs-retribution/blob/main/resources/factions/syria_1982.json)).

### US Navy 1985
_Annotated reference — every key the loader reads._

```yaml
---
# === REQUIRED ===
country: USA                       # DCS/pydcs country id
name: US Navy 1985                 # display name (must be non-empty)

# === OPTIONAL — metadata ===
authors: HerrTom                   # default: ""
description: <p>Highway to the Danger Zone! For Tomcat lovers.</p>  # default: ""
locales:                           # default: none. Faker locales for random pilot names.
  - en_US

# === OPTIONAL — aircraft (note the plural key `aircrafts`) ===
aircrafts:                         # default: []. Combat-role aircraft.
  - F-14B Tomcat
  - A-4E Skyhawk
awacs:                             # default: []
  - E-2C Hawkeye
tankers:                           # default: []
  - S-3B Tanker

# === OPTIONAL — ground forces ===
frontline_units:                   # default: []. Tanks, IFVs, etc.
  - M60A3 "Patton"
artillery_units:                   # default: []
  - M109A6 Paladin
infantry_units:                    # default: []
  - Infantry M4
logistics_units:                   # default: []
  - Truck M818 6x6
air_defense_units:                 # default: []. SAMs + EWRs (replaces old air_defenses/ewrs).
  - M48 Chaparral
missiles:                          # default: []. Surface-to-surface missile launchers.
  - SSM SS-1C Scud-B

# === OPTIONAL — naval ===
naval_units:                       # default: []. All ships, carriers included
  - CVN-74 John C. Stennis         #   (replaces old aircraft_carrier/helicopter_carrier/destroyers/cruisers).
  - FFG Oliver Hazard Perry
carriers:                          # default: {}. New per-class hull naming: ship type -> hull names.
  CVN-74 John C. Stennis:
    - CVN-74 John C. Stennis
carrier_names:                     # default: []. Legacy fallback hull names applied to any
  - CVN-72 Abraham Lincoln         #   carrier-class ship not covered by `carriers`.
helicopter_carrier_names:          # default: []. Legacy fallback for LHA-class ships.
  - LHA-1 Tarawa

# === OPTIONAL — JTAC ===
has_jtac: false                    # default: false
jtac_unit: MQ-9 Reaper             # default: none. Only used when has_jtac is true.

# === OPTIONAL — behaviour / era ===
doctrine: coldwar                  # default: modern. One of: modern | coldwar | ww2.
building_set: default              # default: default. One of: default | ww2free | ww2ally | ww2germany.
unrestricted_satnav: false         # default: false. Mission-wide; if either side sets it, both get it.
weapons_introduction_year_overrides:   # default: {}. weapon group -> introduction year.
  AGM-88C: 1986

# === OPTIONAL — presets & liveries ===
preset_groups:                     # default: []. Names of registered ForceGroup presets.
  - Hawk
requirements:                      # default: {}. mod/asset name -> description (warns in the new-game wizard).
  A-4E Skyhawk: A-4E community mod
liveries_overrides:                # default: {}. aircraft -> livery list (lowercased on load).
  F/A-18C Hornet (Lot 20):
    - VFA-113
liveries_overrides_ground_forces: {}    # default: {}. ground vehicle type -> livery list.
```

### Syria 1982
_A complete, current-schema faction using only the keys it needs._

This is the shipped [`syria_1982.json`](https://github.com/dcs-retribution/dcs-retribution/blob/main/resources/factions/syria_1982.json) verbatim — a real, current-schema faction using only the keys it needs. SAM sites and EWRs are listed as `preset_groups` and `air_defense_units`; there is no separate `air_defenses`, `ewrs`, or `*_generators` key any more.

```json
{
  "country": "Syria",
  "name": "Syria 1982",
  "authors": "Khopa",
  "description": "<p>Syria and Arab armies in the 1982 invasion of Lebanon</p>",
  "aircrafts": [
    "Mi-8MTV2 Hip",
    "MiG-19P Farmer-B",
    "MiG-21bis Fishbed-N",
    "MiG-23MLD Flogger-K",
    "MiG-25PD Foxbat-E",
    "Su-17M4 Fitter-K"
  ],
  "awacs": [
    "A-50"
  ],
  "tankers": [
    "IL-78M"
  ],
  "frontline_units": [
    "BMP-1",
    "MT-LB",
    "PT-76",
    "S-60 57mm",
    "T-55A",
    "T-72B with Kontakt-1 ERA",
    "ZSU-57-2 'Sparka'",
    "ZU-23 on Ural-375"
  ],
  "artillery_units": [
    "BM-21 Grad"
  ],
  "logistics_units": [
    "LUV UAZ-469 Jeep",
    "Truck Ural-375"
  ],
  "infantry_units": [
    "Infantry AK-74 Rus",
    "Paratrooper AKS",
    "Paratrooper RPG-16"
  ],
  "preset_groups": [
    "SA-2/S-75",
    "SA-2/S-75 V-759/5V23",
    "SA-3/S-125",
    "SA-3/S-125 V-601P/5V27",
    "SA-6",
    "Cold-War-Flak",
    "KS-19/SON-9"
  ],
  "naval_units": [
    "Corvette 1124.4 Grish"
  ],
  "air_defense_units": [
    "SAM P19 \"Flat Face\" SR (SA-2/3)",
    "EWR 1L13",
    "SAM SA-5 S-200 ST-68U \"Tin Shield\" SR",
    "SAM SA-8 Osa \"Gecko\" TEL",
    "SA-9 Strela",
    "SA-13 Gopher (9K35 Strela-10M3)",
    "ZSU-57-2 'Sparka'",
    "AAA ZU-23 Closed Emplacement",
    "ZU-23 on Ural-375",
    "ZSU-23-4 Shilka"
  ],
  "missiles": [
    "SSM SS-1C Scud-B"
  ],
  "helicopter_carrier_names": [],
  "requirements": {},
  "carrier_names": []
}
```

---
## Squadron example

Squadron definitions live in the [`resources/squadrons`](https://github.com/dcs-retribution/dcs-retribution/tree/main/resources/squadrons) folder, one subfolder per aircraft. Each file is a YAML document. The example below lists **every** key the loader reads, with optional keys labelled and their defaults noted.

```yaml
---
# === REQUIRED ===
name: VF-101                       # squadron display name
aircraft: F-14B Tomcat             # DCS aircraft type (must match an AircraftType name)
country: USA                       # DCS country name
role: Strike Fighter               # free-text role label shown in the UI

# === OPTIONAL ===
nickname: Grim Reapers             # default: none. Shown in quotes after the name.

livery: VF-101 Dark                # default: none. Single livery for the whole squadron.
livery_set:                        # default: []. Pool; one is picked at random per aircraft.
  - VF-101 Dark                    #   When set, takes precedence over `livery`.
  - VF-101 Low Vis

female_pilot_percentage: 6         # default: 6. Percent chance a generated pilot is female.

pilots:                            # default: []. Pre-named AI pilots.
  - Pete Mitchell
  - Nick Bradshaw
players:                           # default: []. Pre-named human-player pilots.
  - Tom Kazansky

bases:                             # default: derived from the aircraft type. Overrides basing.
  shore: true                      #   may operate from land airfields
  carrier: true                    #   may operate from carriers (CV/CVN)
  lha: false                       #   may operate from LHAs
                                   #   Partial override is allowed; omitted sub-keys keep the
                                   #   aircraft-type default.

radio_presets:                     # default: {}. Player-flight radio presets, frequencies in MHz.
  intra_flight:                    #   reserved key: flight-internal frequencies
    - 31.00
    - 31.10
  inter_flight:                    #   reserved key: flight-to-flight frequencies
    - 251.00
  3:                               #   a bare number = preset channels for that radio
    - 33.10
    - 33.20
```

> **Note:** older squadron files carried a `mission_types:` list. The loader no longer reads it — a squadron's assignable missions come from its aircraft's capabilities, narrowed by the campaign slot's `primary`/`secondary` (see [Campaign configuration](#Campaign-configuration)). The key is silently ignored and should be removed from new files.
---
## Campaign configuration

Campaigns live in the [`resources/campaigns`](https://github.com/dcs-retribution/dcs-retribution/tree/main/resources/campaigns) folder. The `squadrons:` block maps each starting control point (by name or numeric id) to a list of squadron slots. Each slot accepts these keys:

```yaml
squadrons:
  Naval-1:                         # control-point name or numeric id
    - primary: BARCAP              # REQUIRED. A single mission (FlightType) value.
      secondary: air-to-air        # optional, default []. An alias OR a list of FlightType values.
      #   aliases: any | air-to-air | air-to-ground
      #   list form: [SEAD Sweep, SEAD Escort]   (exact FlightType values; aliases are not expanded in a list)
      aircraft:                    # optional, default []. Ordered preference: a squadron-def name
        - VF-101                   #   is tried first, then an aircraft type name.
      aircraft_type: F-14B Tomcat  # optional. Aircraft type to use when `aircraft` entries are squadron names.
      size: 12                     # optional, default 12. Maximum pilot slots in the squadron.
      name: VF-101                 # optional. Override the matched squadron's name.
      nickname: Grim Reapers       # optional. Override the matched squadron's nickname.
      female_pilot_percentage: 6   # optional. Override the matched squadron's value.
```

Accepted mission (`FlightType`) values for `primary` and `secondary` lists: `TARCAP`, `BARCAP`, `CAS`, `Intercept`, `Strike`, `Anti-ship`, `SEAD`, `DEAD`, `Escort`, `BAI`, `Fighter sweep`, `OCA/Runway`, `OCA/Aircraft`, `AEW&C`, `Transport`, `SEAD Escort`, `Refueling`, `Ferry`, `Air Assault`, `SEAD Sweep`, `Cargo Transport`, `Armed Recon`, `Recovery`.

The full campaign below shows these slots in context (this particular campaign is no longer shipped; the syntax is current):

Clash_over_Cyprus.yaml:
```
---
name: Syria - Clash over Cyprus
theater: Syria
authors: Maxl
description: <p>Syria invades Cyprus, forcing NATO to act. The United States 6th fleet is the first to respond in the Mediterranean sea.</p>
version: "9.1"
recommended_player_faction: US Navy 1985
recommended_enemy_faction: Syria 1982
miz: Clash_over_Cyprus.miz
performance: 1
recommended_start_date: 1986-05-12
squadrons:
  #BLUFOR CVN
  Naval-1:
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - VF-101
    - primary: BARCAP
      secondary: air-to-air  # can be "any", "air-to-air" or "air-to-ground"
      aircraft:
        - VF-102
    - primary: SEAD
      secondary: [SEAD Sweep, SEAD Escort]  # can be a list of flight-types
      aircraft:
        - A-4E Skyhawk
    - primary: Strike
      secondary:  # alternative way of defining a list of flight-types
        - OCA/Runway
        - OCA/Aircraft
      aircraft:
        - A-4E Skyhawk
    - primary: AEW&C
      aircraft:
        - VAW-125
    - primary: Refueling
      aircraft:
        - VS-35 (Tanker)
    - primary: Anti-ship
      secondary: air-to-ground
      aircraft:
        - VS-35
  # Gazipasa
  41:
    - primary: AEW&C
      aircraft:
        - E-3A
    - primary: Refueling
      aircraft:
        - KC-135 Stratotanker
    - primary: Transport
      aircraft:
        - C-130
  # FOB Bozdogan
  FOB Bozdogan:
    - primary: Transport
      aircraft:
        - HSM-40
        - UH-1H Iroquois
  # FOB Latchi
  FOB Latchi:
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - AH-1W SuperCobra
    - primary: Transport
      secondary: air-to-ground
      aircraft:
        - UH-1H Iroquois
  # Paphos
  46:
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-21bis Fishbed-N
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-23MLD Flogger-K
    - primary: SEAD
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Strike
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Anti-ship
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
  # Akrotiri
  44:
    - primary: AEW&C
      aircraft:
        - A-50
    - primary: Refueling
      aircraft:
        - IL-78M
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-21bis Fishbed-N
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-23MLD Flogger-K
    - primary: SEAD
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Strike
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Anti-ship
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
  # FOB Morphou
  FOB Morphou:
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: CAS
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: Transport
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
  # FOB Mari
  FOB Mari:
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: CAS
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: Transport
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
  # Pinarbashi
  51:
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: Transport
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
  # Ercan
  49:
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-29S Fulcrum-C
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-21bis Fishbed-N
    - primary: SEAD
      secondary: air-to-ground
      aircraft:
        - Su-24M Fencer-D
    - primary: Strike
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
  # Larnaca
  47:
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-21bis Fishbed-N
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-23MLD Flogger-K
    - primary: SEAD
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Strike
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Anti-ship
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
  # Bassel Al-Assad
  21:
    - primary: AEW&C
      aircraft:
        - A-50
    - primary: Refueling
      aircraft:
        - IL-78M
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-21bis Fishbed-N
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-23MLD Flogger-K
    - primary: Anti-ship
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Transport
      aircraft:
        - Mi-8MTV2 Hip
  # FOB Latakia
  FOB Latakia:
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: CAS
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: Transport
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
```


_Pro tip: for more information on the structure and format of the shown examples, go to:_
- [custom campaigns](Custom-campaigns)
- [custom factions](Custom-Factions)
- [custom squadrons & pilots](Squadrons-and-pilots)