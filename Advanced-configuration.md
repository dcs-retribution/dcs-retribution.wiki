# Advanced configuration

This page covers power-user configuration that lives in files on disk rather than in the Retribution settings dialog. For the in-dialog options see [Settings](Settings).

---

## forced_options.lua

### What it is

`forced_options.lua` lets you override any DCS mission *Forced Options* value for every mission Retribution generates. Forced Options are the server-level switches in DCS (labels, external views, easy communication, etc.) that prevent players from changing certain settings on their own client.

Retribution already exposes the most common forced options through its [Settings](Settings) dialog. This file lets you set options that are not exposed there, or override values that Retribution normally sets based on your campaign settings.

### Where it goes

```
<DCS Saved Games>\Retribution\forced_options.lua
```

The file does not exist by default. Create it if you want to use it. The path is determined by `forced_options_path()` in `game/persistency.py`, which resolves to the `Retribution` subfolder inside your DCS Saved Games folder.

### How it works

During mission generation, `ForcedOptionsGenerator.load_forced_options()` checks whether the file exists. If it does, the file is read, parsed as Lua, and the table stored under the `forcedOptions` key is extracted. That table is loaded into the mission's forced options before Retribution applies its own campaign-level settings on top of it. Settings applied by Retribution (such as coalition visibility and labels) will therefore take precedence over values in this file if they conflict — this file is applied first, not last.

### File format

The file must be valid Lua that returns nothing but must define a table under the key `forcedOptions`. The keys inside that table are DCS forced-option names exactly as DCS uses them internally.

Minimal example — disable all cockpit removals and force padlock off:

```lua
forcedOptions = {
    cockpitVisualRM = false,
    padlock = false,
}
```

A more complete example showing several options together:

```lua
forcedOptions = {
    -- Disable padlock view
    padlock = false,

    -- Disable cockpit visual removal
    cockpitVisualRM = false,

    -- Force F10 map to show all aircraft positions
    optionsView = "optview_all",
}
```

Valid key names correspond to the `forcedOptions` table in a DCS `.miz` file. You can find the full list by unpacking an existing mission and inspecting `options/forcedOptions`.

---

## Custom kneeboard injection

### What it is

You can inject your own PNG images into the kneeboard that Retribution generates for each mission. This lets you add squadron SOPs, threat reference cards, or any other reference material that pilots can flip to in the DCS kneeboard overlay.

### Where the images go

The base directory for custom kneeboard images is determined by `kneeboards_dir()` in `game/persistency.py`:

```
<DCS Saved Games>\Retribution\Kneeboards\
```

There are two placement options:

**Airframe-specific images** — place PNG files inside a subfolder named after the airframe's DCS unit type ID:

```
<DCS Saved Games>\Retribution\Kneeboards\<airframe-type-id>\your-card.png
```

Images here are appended to the kneeboard only for that airframe type. The subfolder name must match the DCS internal type ID (for example `FA-18C_hornet`, `F-16C_50`, `A-10C_2`).

**Generic images (all aircraft)** — place PNG files directly in the `Kneeboards` root with no subfolder:

```
<DCS Saved Games>\Retribution\Kneeboards\your-card.png
```

Images here are added as generic kneeboard pages that appear for all aircraft in the mission.

### How it works

During mission generation, `KneeboardGenerator.generate()` in `game/missiongenerator/kneeboard.py` iterates over everything in `kneeboards_dir()`. Entries that are directories are treated as airframe-specific: every file inside is appended to `mission.custom_kneeboards[<directory-name>]`. Entries that are plain files at the root level are appended to `mission.custom_kneeboards[""]`, which DCS treats as generic pages available to all aircraft.

### Image format

DCS expects kneeboard images to be PNG files. A 1:1 aspect ratio or portrait orientation works best given the in-cockpit kneeboard display. Retribution's own generated pages are 960x1080 pixels — matching that size keeps visual consistency.

### Finding the airframe type ID

The subfolder name must be the DCS unit type ID, not the display name. The easiest way to find it is to generate a mission with the desired aircraft, then look inside the generated `.miz` file (it is a ZIP archive) at the `KneeboardFiles/<type-id>/` path, or check the DCS unit type reference for that aircraft.