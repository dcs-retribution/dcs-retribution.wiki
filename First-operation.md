This tutorial picks up where the [Turn Zero](Turn-Zero) setup guide leaves off: you've generated your campaign and advanced to turn 1, the first turn on which you fly. Now that you're on turn 1, you should see some messages about reinforcements and mission planning in the info panel at the bottom of the screen:

<img width="703" height="130" alt="info-panel" src="https://github.com/user-attachments/assets/11fb32e7-efc7-4938-8e85-44dd60925ef7" />

## War on the ground

The goal of the campaign is to capture all the enemy control points. To do so, you will need to:

* Help your ground units progress to and capture the enemy bases.
* Destroy enemy aircraft.
* Destroy enemy buildings (they provide the enemy with income).
* Destroy enemy air defenses.
* Airlift ground units to assault unprotected control points.


On the map, you can see that the frontline between Ghazni Heliport and FOB Langman is active.

<img width="550" height="506" alt="front-line" src="https://github.com/user-attachments/assets/e88cc4b6-707e-4dc0-a206-ca0b3ce3447c" />

Ground units purchased at Ghazni will be positioned along this front line. By default, front-line stances are managed automatically by the AI (the "Automatically manage front line stances" HQ automation setting is on by default), so your units will advance or hold based on the balance of forces without any input from you. If you want to drive stances yourself — for example, to deliberately push toward FOB Langman — disable that setting and set the stance manually in the Ground Forces HQ (discussed in the previous tutorial).

<img width="994" height="554" alt="ghazni ground forces" src="https://github.com/user-attachments/assets/2e79e6ca-a95c-4f85-a2b5-738519cff78b" />

See the [Front line stances guide](Frontline-Strategies-Stances) for a description of each stance.

# Adding player slots

Planning your own missions is covered in the next tutorial, but you still need to choose a flight to play as. This is done by adding "client slots" to a flight.

To add a client slot, choose a package in the Air Tasking Order (ATO) panel on the left, and then double click the flight you want to fly. In this example I've selected a BARCAP flight protecting Ghazni.

<img width="652" height="58" alt="ghazni-player-flight" src="https://github.com/user-attachments/assets/0248b44c-4b8b-4a1e-be0f-389e12da5ac0" />

In the flight's roster, each pilot slot has a **"Player"** checkbox next to it. Tick the checkbox for the slot you want to fly as, which converts that pilot into a player-controlled slot.

<img width="652" height="58" alt="ghazni-player-flight" src="https://github.com/user-attachments/assets/d426f037-0d9b-4074-8b28-eb5b38eb7f41" />

After closing this window, the UI will update to account for the player slot. Because players cannot start most aircraft in under a minute like the AI does, adding cold start client slots may cause the flight's mission start time to change, possibly to a time before the start of the game, as seen below.

![negative start time](https://user-images.githubusercontent.com/315852/102672165-f2155d00-4144-11eb-93c9-c38450050bb2.png)

You can either automatically resolve this when launching the mission, or double click the package in the panel above the flight and adjust the package's time-over-target (TOT). This is discussed further in the next tutorial. For now, just tick the "ASAP" checkbox in the package dialog so we can take off as soon as possible.

<img width="990" height="126" alt="tot-asap" src="https://github.com/user-attachments/assets/382b3d12-d232-40aa-bc08-33669fe6c93d" />

## Generating the mission

Click on take off to start the mission:

![take off](https://user-images.githubusercontent.com/315852/102672417-95ff0880-4145-11eb-86b5-1674b44b9b84.png)

It may take some time to generate the mission. When complete, a window will appear with more instructions:

<img width="679" height="602" alt="waiting-completion" src="https://github.com/user-attachments/assets/0f9b36fc-f948-44c3-8f0f-ec58349d0e03" />

**Do not close this Window until your mission is complete. Generated missions are only valid for as long as this window is open.** If you need to make changes to your plan, close the window, make your changes, and then press take off again. **You will need to load the newly generated mission.**

If the window does not appear, check the log for error messages. If you launched Retribution from a console you'll see them in that command prompt window; otherwise open the log file at `logs\retribution.log` inside your Retribution install directory. You will likely need to [file a bug](https://github.com/dcs-retribution/dcs-retribution/issues).

## Launching the mission

Launch DCS World, load the mission via the Mission interface, or Mission Editor. Select the `retribution_nextturn.miz` file that should have been generated in the default mission folder.

<img width="1309" height="812" alt="mission-picker" src="https://github.com/user-attachments/assets/ccb4b713-0fb5-49f8-8642-e3bb01c0b108" />

The mission briefing will contain information about your flight.

<img width="1307" height="791" alt="briefing-page" src="https://github.com/user-attachments/assets/711ce71e-be1c-4a9f-8ac8-528a7b60caa4" />

Choose your coalition, if prompted.

<img width="339" height="446" alt="coalition-choice" src="https://github.com/user-attachments/assets/9a876986-8be4-4656-8610-f6d9489d234c" />

If you are prompted to choose a slot, pick the one you setup for you. If there is only one slot available (and no Combined Arms mission commander) it will be chosen automatically.

<img width="1010" height="603" alt="slot-picker" src="https://github.com/user-attachments/assets/d8370f71-bbfb-4f57-b746-a9ca2b2b5033" />

Play the mission. Most of the information you will need to complete your mission is present in the kneeboard (right shift K by default, use `[`] and `]` to change pages).

<img width="707" height="1062" alt="kneeboard" src="https://github.com/user-attachments/assets/6733faa0-79f2-4dfc-b0d6-ac6165faf400" />

This was a BARCAP mission, so follow your flight plan to the mission location and then orbit between the two race track points (waypoints 1 and 2 in this case) until the departure time. Once complete, RTB and close the mission.

## Submitting mission results

Once you exit the mission in DCS World, in DCS Retribution a mission result window will appear, click on Accept results and then OK to proceed to next turn. If DCS is still running, you may need to Alt-Tab back to the Retribution window to see this dialog. If DCS hasn't updated the state.json to signify the mission has ended (which does happen occasionally), Retribution won't know to show the Accept Results button. However, this isn't really a problem as you can click on the "Manually Submit [Advanced users]" button, then select the state.json file (it should be within the Retribution folder by default).

<img width="679" height="602" alt="mission-completion" src="https://github.com/user-attachments/assets/737b6c8d-baec-4826-b71a-fa5859b36574" />

Then click on Okay

<img width="679" height="508" alt="debriefing" src="https://github.com/user-attachments/assets/e43ddfb4-c859-4046-8a4c-3ed5d01bd244" />

Depending on your results, the frontline will progress in your favor or not.

Now repeat until the end of the war! Have fun playing DCS Retribution!