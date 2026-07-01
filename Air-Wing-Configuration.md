Now that you have a basic understanding of DCS Retribution from the [Getting started guide](Getting-started) and the [UI elements](Tutorial-UI), it's time to set up the aircraft you'll fly with. This is done in the **Air Wing Configuration** dialog.

The examples below use the shipped **Persian Gulf – Battle of Abu Dhabi** campaign (Iran 2015 vs. United Arab Emirates 2015), so you can follow along with a campaign that ships with the game.

## What the Air Wing Configuration dialog is

Every coalition has an *air wing*: the collection of squadrons available to it, grouped by aircraft type. The Air Wing Configuration dialog is where you review and customize those squadrons before the campaign begins — renaming them, changing their size, retasking them, moving them between bases, and adding or removing squadrons entirely.

The dialog has one tab per coalition (**Blue** and **Red**), a list of your aircraft types on the left, and the settings for the squadrons of the selected type on the right.

<!-- SCREENSHOT → drag image here in the GitHub wiki editor. File: airwing-config-dialog.png — The full Air Wing Configuration dialog on the Blue tab for Battle of Abu Dhabi: the aircraft-type list on the left and one squadron's settings box on the right. -->
*The Air Wing Configuration dialog (Blue coalition): aircraft-type list on the left, squadron settings on the right.*

### When it appears, and how to reopen it

- **At campaign start:** the dialog opens automatically right after you click **Finish** in the New Game wizard — after the campaign generates, but before the first turn begins. Make your changes, then click **Accept Changes** (or close the window) to continue into the campaign.
- **Mid-campaign:** editing the air wing after the campaign has started is gated behind a cheat. Enable **Enable Air Wing adjustments** in [Settings › Cheat Menu](Settings#cheat-menu), then open the **Air Wing** view from the top toolbar — a button there reopens this configuration dialog.

## How this differs from the faction and campaign setup

Three separate layers decide what ends up in your air wing. It helps to keep them straight:

1. **The faction** (chosen on the faction-selection page of the New Game wizard) decides *which aircraft exist* for your side at all. If an aircraft isn't in your faction, it can never appear.
2. **The campaign's squadron configuration** decides your *starting* squadrons: which slots exist, at which bases, with which preferred aircraft and tasks. This is authored in the campaign file — see [Custom campaigns › Squadron configuration](Custom-campaigns#squadron-configuration) and [Squadrons and pilots](Squadrons-and-pilots).
3. **This dialog** is your chance to *override that starting layout* before you play — without editing any files.

So the faction sets the menu, the campaign picks a starting meal, and the Air Wing Configuration dialog lets you send items back to the kitchen. Because a squadron can only use aircraft its faction actually has, an aircraft that's listed in the campaign but missing from your faction is silently substituted for the best available alternative — which is why the squadrons you see may not match the campaign file exactly.

## Editing an existing squadron

Select an aircraft type on the left; each squadron of that type appears as a settings box on the right. Every field can be changed:

<!-- SCREENSHOT → drag image here. File: airwing-squadron-box.png — A single squadron configuration box close-up (e.g. the Blue CV F-14B squadron), showing Name, Nickname, Livery, Max size, Primary task, Base, the parking readout, the player-slots box, and the Remove / Replace buttons. -->
*A single squadron's settings box.*

- **Name / Nickname** — free text. The nickname has a re-roll button to pick a random one. Cosmetic; shown in the UI and briefings.
- **Livery** — the paint scheme applied to the squadron's aircraft.
- **Max size** — the maximum number of aircraft (and pilots) the squadron can hold. A bigger squadron absorbs losses better but consumes more parking. Watch the **parking readout** below the base selector: it shows the slots required at the base, the total slots available, and how many slots actually fit this aircraft type. Oversubscribing a base is the most common reason a squadron won't generate.
- **Primary task** — the squadron's main job (BARCAP, CAS, SEAD, Strike, …). Only tasks the aircraft is capable of are offered.
- **Auto-Assign mission types** (the checklist on the right of the box) — which missions the auto-planner is allowed to hand this squadron. Every task the aircraft can perform is listed; tick the ones you want it considered for. Untick a task to reserve the squadron for its primary role. (This replaces the old campaign-file `mission_types:` list, which is no longer read.)
- **Base** — where the squadron is stationed. Only bases that can operate the aircraft are listed (a carrier-only jet won't offer land airfields, and vice versa). Moving a squadron updates the parking readout at both bases.
- **Player slots** — for **Blue, flyable** aircraft only, list the pilot names you want to be player-controlled (one per line). Not available for OPFOR or AI-only aircraft.
- **Replace with preset** — swap this squadron for one of the game's named preset squadrons of the *same* aircraft type (real-world unit names, liveries, and pilots).
- **Remove Squadron** — delete the squadron. If it was the last squadron of that aircraft type, the type disappears from the list.

### Why you'd change these

- **Cover a gap:** retask or rebase a squadron so a base has the roles it needs (e.g. give a frontline base a CAS squadron).
- **Survive attrition:** raise **Max size** on squadrons you expect to take losses — as long as the base has parking.
- **Control the auto-planner:** tighten **Auto-Assign** so a precious squadron only flies its primary task, or widen it so a flexible airframe fills more roles.
- **Flavor:** rename squadrons, apply liveries, and set your own player callsigns.

## Adding a new squadron

Click **Add Squadron** below the aircraft-type list. A popup asks for four things:

<!-- SCREENSHOT → drag image here. File: airwing-add-squadron.png — The "Add new Squadron" popup showing the Aircraft, Primary task, Base, and Preset selectors. -->
*The Add Squadron popup.*

- **Aircraft** — any type your faction can field at one of your bases.
- **Primary task** — its main job.
- **Base** — where it's stationed (only compatible bases are listed).
- **Preset** — pick a named preset squadron for that aircraft, or leave it as **None (Random)** to generate a fresh one.

Add a squadron when you want to field an aircraft the campaign didn't seed, reinforce a base with more capacity, or cover a task no existing squadron handles.

## Saving, loading, and applying changes

- **Save Config / Load Config** — export the current air wing to a `.yaml` file, or import one you saved earlier, so you can reuse a setup across campaigns. Loading or saving a different air wing makes a later **Reset** impossible, so the game asks for confirmation first.
- **Reset Changes** — discard everything back to the generated starting air wing.
- **Accept Changes** — commit your changes and continue. Closing the window also accepts.

## See also

- [Settings › Cheat Menu](Settings#cheat-menu) — the *Enable Air Wing adjustments* option for editing mid-campaign.
- [Custom campaigns › Squadron configuration](Custom-campaigns#squadron-configuration) — how squadrons are defined in a campaign file.
- [Squadrons and pilots](Squadrons-and-pilots) — authoring standalone squadron definitions.
- [Mission planning](Mission-planning) — how the auto-planner assigns squadrons to missions.