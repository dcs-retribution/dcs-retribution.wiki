Now that you have started a new campaign, let's go through the UI to get an understanding of what the various elements & buttons do.

# UI Elements
## Overview

<img width="1741" height="925" alt="main-screen" src="https://github.com/user-attachments/assets/cce65204-8b60-4b6d-b2ec-750198e92b1d" />

*use browser zoom function to see all details on the picture above*

---
### 1 - Toolbar

<img width="429" height="70" alt="toolbar" src="https://github.com/user-attachments/assets/208cac6b-aa83-4ebe-bbee-dc8f1d84ba24" />

Buttons from left to right
- *New Game* - starts the process of a new campaign as described in the [Getting Started](Getting-Started) guide.
- *Open* - Load a previously saved campaign file `*.retribution`
- *Save* - Save the currently active campaign (a *Save As* option is also available from the File menu)
- *Discord Server* - Link to the DCS Retribution Discord server
- *Github Repo* - Link to the DCS Retribution Github repository (code & wiki)
- *Ukraine* - Link in support of Ukraine
- *DCS: Pretense* - Link to the DCS: Pretense Discord server
- *Generate a Pretense Campaign from the running campaign* - exports the current campaign as a DCS: Pretense mission
- *Settings* - opens current campaign settings dialogue
- *Stats* - opens current campaign statistics dialogue
- *Notes* - opens the campaign notes

---
### 2 - Info section

![Info](https://user-images.githubusercontent.com/67376231/141201004-5f4c5c90-d99e-448e-b54b-42db4258a3fd.png)

Displays information about ...
- selected factions
- current turn number including date and time
- weather forecast

*pro tip: If you mouse hover over the weather forecast, you will get information about the cloud base altitude*

The active campaign's name is shown in the Retribution window title bar. The map zoom level is retained when switching between campaigns.

---
### 3 - Actions panel

![Actions panel](https://user-images.githubusercontent.com/67376231/141201409-f76ff449-125a-41ce-ad23-ea6ce1125544.png)

Provides access to ...
- *Budget* - opens finances dialogue, showing income sources and amounts
- *Intel* - opens intelligence dialogue, showing details on the air & ground forces numbers (can also show enemies data)
- *Misc* - contains two buttons:
  - *Air Wing* - opens the air wing dialogue, showing details about squadrons and the inventory
  - *Transfers* - opens the pending transfers dialogue, showing ground/air unit transfers in progress

---
### 4 - Turn panel

![Turn panel](https://user-images.githubusercontent.com/67376231/141202526-65f53aaa-acd9-4bc5-bf0e-ca711d7ab986.png)

Lets you ...
- check the number of available human player slots, as set up via the [planning panel](#5---planning-panel)
- *Pass turn* - skip turn
- *Take off* - opens the mission dialogue

#### Mission dialogue

<img width="679" height="602" alt="waiting-completion" src="https://github.com/user-attachments/assets/acf71583-d1d0-4aeb-9d71-59ec06cd9fe6" />

*Read the information given in this dialogue carefully!*

---
### 5 - Planning panel

Here you can edit/remove packages and flights of various types. With a package selected in the Packages list, pressing the `Delete` key cancels it.

![Packages planning](https://user-images.githubusercontent.com/67376231/141204682-51a70759-5f19-48ec-b833-40f2d94d4e70.png)

![Flights planning](https://user-images.githubusercontent.com/67376231/141204631-dcdd581f-21c9-445b-b19f-c0bfbc98ba01.png)

*Check out the details on available [task types](Mission-planning#task-types)*

---
### 6 - Map & Overlays

<img width="1023" height="593" alt="map-screen" src="https://github.com/user-attachments/assets/3b095f2a-ed1f-409c-9245-9bf0c38906c9" />

Here you can see the campaign map with the following elements
- A - *Ruler* - measure distances, similar to the DCS F10 map feature
- B - *Overlays* - enable/disable various overlays as shown below
- C - *Display filters* - enable/disable various filters

**Map interactions:**
- Hovering a SAM threat or detection ring highlights its emitter, and hovering an emitter highlights its ring.
- Hovering a friendly flight's route line highlights it in yellow; clicking the line selects that package in the ATO sidebar.
- This highlighting behaviour can be toggled from the map layer control.
- **Right-clicking a non–control-point icon** (a SAM, vehicle group, etc.) shows details about that group's composition.
- **Naval control points** (aircraft and helicopter carriers) can be repositioned: right-click and drag the ship's icon. A semi-transparent icon connected by a line shows the future station, which takes effect next turn. During a mission carriers steam into the wind and relocate to the designated position between missions.

#### Overlays

<img width="231" height="562" alt="view-filter" src="https://github.com/user-attachments/assets/ab759c01-517d-47b1-af31-7226cb9a5b94" />

---
### 7 - Info panel
Showing system output
![Info panel](https://user-images.githubusercontent.com/67376231/141206373-6b81e49e-d111-4323-bbfc-63b4f634c8d5.png)


---
## Map Icons
### Major point of interests
- [Control points](#control-points)
- [Air defences](#sam-sites)
- [Objective locations](#objective-locations)
- [Frontlines](#frontlines)

General information
- You can hover the mouse over a point of interests to get details
- Every point of interest will get a name assigned, e.g. CATFISH, ROACH, SILKWORM, for easy identification and reference

## Control points
### Airbases
**Friendly airbase**

![tut10_friendly_airbase](https://user-images.githubusercontent.com/67376231/141207051-847b8e7e-2e35-49b1-9f94-4148d9b8ab2f.png)

You can **left** click on a friendly airbase to open airfield management dialogue
- buy/sell aircraft
- buy/sell ground units (HQ static defences)
- initiate unit transfers

You can **right** click on a friendly airbase to open the mission planning dialogue
- setup BARCAP missions

**Enemy airbase**

![tut10_enemy_airbase](https://user-images.githubusercontent.com/67376231/141206992-a8bd78d2-9663-477a-92a6-91ceccf9229f.png)

You can **left** click on an enemy airbase to open the airfield dialogue
- *Intel* - Attack airfield
- *Departing convoys* - show departing convoys and order an attack on them

### FOB

FOB = Forward operation base

![tut10_friendly_fob](https://user-images.githubusercontent.com/67376231/141210185-50c2f32f-ab5f-41e6-beb0-55224971c54f.png)

FOBs host FARPs that can be used for rotorwing operations.

You can **left** click on a friendly FOB to open FOB management dialogue
- buy/sell ground units (HQ static defences)
- buy/sell rotorwing aircraft (Heliport)
- initiate unit transfers
- set the [frontline ground units stance](Frontline-Strategies-Stances) via the **Ground Forces HQ** tab, e.g. defining their speed of advancement. This tab is present on every FOB (and on any airbase that can deploy ground units), with a separate stance selector for each connected enemy control point

Lines to and from a FOB:
- red line indicates route to the frontline
- white line indicates friendly convoy/supply route

---

#### **Objective locations**
[Objective locations](Custom-campaigns#objective-locations) are structures of various types.

Those structures yield income for the player/enemy, depending on ownership.

**Right** clicking an enemy objective location will open the strike mission planning dialogue.

Enemy buildings are automatically captured when the nearby airbase or FOB has been captured. They can't be repaired after capturing them, so be smart about strikes.

#### **SAM sites**

Friendly SAM sites

![tut11_friendly_sam](https://user-images.githubusercontent.com/67376231/141209187-00b3d285-3fb3-4ae6-acf8-e4c593e46bb6.png)


Enemy SAM sites

![tut11_enemy_sam](https://user-images.githubusercontent.com/67376231/141209401-5d5ab7c4-97d7-439b-a09a-ced586983645.png)

Damaged SAM sites will show a "health bar" underneath the icon.

---

#### Frontlines

![tut12_frontline](https://user-images.githubusercontent.com/67376231/141211061-ef8ce09f-c5ca-43ec-8499-d6418f400baa.png)

In the example above, you can see the friendly FOB in dark blue, surrounded by SAM sites and static defences. A red line leading up to the front (orange bar), going further to the right, leading to the next enemy control point.

The orange bar indicates a frontline. A campaign can have multiple frontlines, depending on the campaign setup.

You can **right** click on a frontline to open the mission planning dialogue.

**Campaign axis colours.** A thick line — the *campaign axis* — connects all the control points of the campaign, both yours and the enemy's, and shows where the fighting advances or retreats. Its segments are colour-coded:

- **Dark red** — a segment under enemy control.
- **Salmon** — the segment currently being fought over (the active front).
- **Orange bar** — the front line itself, the current FEBA.

As your missions succeed the front line advances down the axis toward the next enemy control point; capture it and that segment turns blue while the next one down turns salmon. If the enemy prevails, the front line retreats back up the axis instead.