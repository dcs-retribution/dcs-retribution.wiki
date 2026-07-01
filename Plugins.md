Settings › **LUA Plugins** — enable or disable the Lua scripts injected into generated missions. Options for a plugin (where it has any) are configured under [Plugin Options](Plugin-Options).

| Plugin | Description | Enabled by default | Options |
| --- | --- | --- | --- |
| Moose Autolase | MOOSE-based JTAC autolase that designates targets for laser-guided weapons | Off | [Configure](Plugin-Options#moose-autolase) |
| Moose's MarkerOps | MOOSE map-marker operations for dynamic mission interaction | Off | — |
| Moose Soundhandler | MOOSE-based sound event handler for in-mission audio cues | Off | [Configure](Plugin-Options#moose-soundhandler) |
| Moose Airboss | MOOSE carrier operations and Case I/II/III recovery management | Off | [Configure](Plugin-Options#moose-airboss) |
| Carsten's Arty Spotter | Artillery spotter script for coordinating indirect fire support | Off | [Configure](Plugin-Options#carstens-arty-spotter) |
| Mbot Call Artillery Script | Script for calling in artillery strikes via radio menu | Off | [Configure](Plugin-Options#mbot-call-artillery-script) |
| *(base)* | Core scripts injected into every mission; mandatory and always active | On | — |
| BigEye EWR | Early warning radar network that reports contacts to pilots via radio | Off | [Configure](Plugin-Options#bigeye-ewr) |
| CTLD | [Complete Troops and Logistics Deployment](https://github.com/ciribob/DCS-CTLD) for troop transport and cargo sling-loading | On | [Configure](Plugin-Options#ctld) |
| DCS Dismounts (FPS-killer) | Spawns infantry dismounts from vehicles (performance-intensive) | Off | [Configure](Plugin-Options#dcs-dismounts-fps-killer) |
| EW Jammer Scipt 2.0 | Electronic warfare jammer that suppresses enemy radar systems | Off | [Configure](Plugin-Options#ew-jammer-scipt-20) |
| EWRS | Early Warning Radar System providing GCI-style threat reporting | Off | — |
| Include C130 Cargo script (Anubis Hercules mod) | Cargo operations for the Anubis C-130 Hercules community mod | Off | — |
| LotATC Export | Exports threat-circle drawings for [LotATC](https://www.lotatc.com/) GCI clients | Off | [Configure](Plugin-Options#lotatc-export) |
| Skynet IADS | [Integrated Air Defence System](https://github.com/walder/Skynet-IADS) linking SAMs into a coordinated network | On | [Configure](Plugin-Options#skynet-iads) |
| Splash Damage 3.4.2 | Adds realistic area splash damage to unguided munitions | Off | [Configure](Plugin-Options#splash-damage-342) |

See [Lua Plugins](Lua-Plugins) for how the plugin system works, the `plugin.json` schema, and adding third-party plugins.