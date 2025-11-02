Now that you're on turn 1, you should see some messages about reinforcements and mission planning in the info panel at the bottom of the screen: 

![Info panel](https://user-images.githubusercontent.com/315852/102669213-d741e900-4142-11eb-83d3-858e62643fec.png)

## War on the ground 

The goal of the campaign is to capture all the enemy control points. To do so, you will need to: 

* Help your ground units progress to the enemy bases.
* Destroy enemy aircraft.
* Destroy enemy buildings (they provide the enemy with income).
* Destroy enemy air defenses.

On the map, you can see that the frontline between Gudauta and Sochi Adler is active.

![Gudata/Sochi front line](https://user-images.githubusercontent.com/315852/102669351-3273db80-4143-11eb-9181-b6e7c21f8828.png)

Ground units purchased at Gudauta will be positioned along this front line. By default your ground units will adopt a defensive stance and wait for the enemy. To push toward Sochi, set their stance in the Ground Forces HQ (discussed in the previous tutorial)

![Front line stance selection](https://user-images.githubusercontent.com/315852/102669440-6c44e200-4143-11eb-9c11-c6cc73acb7f0.png)

See the [Front line stances guide](Frontline-Strategies-Stances) for a description of each stance.

# Adding player slots

Planning your own missions is covered in the next tutorial, but you still need to choose a flight to play as. This is done by adding "client slots" to a flight.

To add a client slot, choose a package in the Air Tasking Order (ATO) panel on the left, and then double click the group you want to fly. In this example I've selected a BARCAP flight protecting Gudauta.

![ATO panel](https://user-images.githubusercontent.com/315852/102671854-90ed8980-4144-11eb-8c4c-5f36dd0d0a00.png)

Click the up arrow next to the client slot count to add a slot for a player.

![Add a client slot](https://user-images.githubusercontent.com/315852/102672124-dc079c80-4144-11eb-8f9c-80efb06393da.png)

After closing this window, the UI will update to account for the player slot. Because players cannot start most aircraft in under a minute like the AI does, adding cold start client slots may cause the flight's mission start time to change, possibly to a time before the start of the game, as seen below.

![negative start time](https://user-images.githubusercontent.com/315852/102672165-f2155d00-4144-11eb-93c9-c38450050bb2.png)

You can either automatically resolve this when launching the mission, or double click the package in the panel above the flight and adjust the package's time-over-target (TOT). This is discussed further in the next tutorial. For now, just click the "ASAP" button so we can take off as soon as possible.

![ASAP TOT](https://user-images.githubusercontent.com/315852/102672380-7962d080-4145-11eb-8a5f-f7173df001fd.png)

## Generating the mission

Click on take off to start the mission:

![take off](https://user-images.githubusercontent.com/315852/102672417-95ff0880-4145-11eb-86b5-1674b44b9b84.png)

It may take some time to generate the mission. When complete, a window will appear with more instructions:

![image](https://user-images.githubusercontent.com/315852/102672475-bd55d580-4145-11eb-956a-0e0df23be126.png)

**Do not close this Window until your mission is complete. Generated missions are only valid for as long as this window is open.** If you need to make changes to your plan, close the window, make your changes, and then press take off again. **You will need to load the newly generated mission.**

If the window does not appear, check the command prompt window that opened with Retribution and look for error messages in the log. You will likely need to [file a bug](https://github.com/dcs-retribution/dcs-retribution/issues).

## Launching the mission

Launch DCS World, open the mission editor, and open the mission `retribution_nextturn.miz` that should have been generated in the default mission folder. We suggest always clicking save, even if you don't make any changes to the generated mission file. This avoids certain issues with file format.

![Mission browser](https://imgur.com/HrcFa7V.png)

Start the mission.

![Start mission menu](https://imgur.com/EfgYWL3.png)

The mission briefing will contain information about your flight.

![Briefing](https://imgur.com/5jUvoeX.png)

If you are prompted to choose a slot, pick the one you setup for you. If there is only one slot available (and no Combined Arms mission commander) it will be chosen automatically.

![Player slot selection](https://imgur.com/WVZuIrz.png)

Play the mission. Most of the information you will need to complete your mission is present in the kneeboard (right shift K by default, use `[`] and `]` to change pages).

![Kneeboard](https://user-images.githubusercontent.com/315852/102672968-3a357f00-4147-11eb-808a-d78d5bfb039f.png)

This was a BARCAP mission, so follow your flight plan to the mission location and then orbit between the two race track points (waypoints 1 and 2 in this case) until the departure time (17:51:53 local). Once complete, RTB and close the mission.

## Submitting mission results

**Note:** This section was written for an older version of DCS Retribution. The text is accurate, but the screenshots are out of date.

Once you exit the mission in DCS World, in DCS Retribution a mission result window will appear, click on Accept results and then OK to proceed to next turn. If DCS hasn't updated the state.json to signify the mission has ended (which does happen occasionally), Retribution won't know to show the Accept Results button. However, this isn't really a problem as you can click on the Manually Submit button, then select the state.json file (it should be within the Retribution folder by default).

![Mission complete window](https://user-images.githubusercontent.com/315852/102678870-1468a400-4160-11eb-8d3d-1c5fa4a150e3.png)

Then click on Okay

![Debriefing window](https://user-images.githubusercontent.com/315852/102678875-24808380-4160-11eb-98e7-b4bc498c0129.png)

Depending on your results, the frontline will progress in your favor or not. Here since we destroyed way more units than the enemy while on the offensive, we made progress toward Sochi!

![Map view for the next turn](https://user-images.githubusercontent.com/315852/102678899-4aa62380-4160-11eb-9336-d319eca93b5d.png)

Now repeat until the end of the war! Have fun playing DCS Retribution!