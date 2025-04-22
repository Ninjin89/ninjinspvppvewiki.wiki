### Added new Item-Rules Editor:

***

![grafik](https://github.com/user-attachments/assets/5a374de8-ece1-4f27-aa68-600e8a79d044)


### Added Mainconfig.json:

***
- `EnableCfToolsLogs` > Does log Zone enter and exit to CfTools logs.
![grafik](https://github.com/user-attachments/assets/6c297df2-fd0b-4ca2-bdeb-87d3be913b6c)

- `LB_AdminMapZones` > Does Draw Zones on LB Masters Admin Tool Map.
- `PvEExitCountdown `> Exit Countdown when player does leave PvE Zone keep PvE state for xx seconds. This avoids PvE Zone camping.
Just be sure your PvP‑exit timer isn’t excessively long, if it’s set to something like a full minute, then when Player A moves from global PvP into a PvE zone, Player B (still in PvP) can keep shooting them inside the PvE zone until that countdown from Player A expires. Since these timers persist even if a player disconnects, you don’t need a high exit timer, use like 10-30 seconds.

If you’re running global PvE 24/7 and only use static PvP/PvE zones, you won’t have to worry about this at all. All it does is protecting now players exiting PvE, from PVE camping by PvP players.

--- 
### Added ItemRules.json:
- `BlockDeployIfPlayerInPvEState` > Does block deploying of specific item if player has PvE state.
- `BlockDeployIfPlayerInPvPState` > Does block deploying of specific item if player has PvP state.
- `BlockDeployIfPlayerInRaidState` > Does block deploying of specific item if player has Raid state.

> This does not block deploying actions if a mod does use custom actions like breaching-charge mod. Breaching charge Mod however is added also already to be supported, but not other mods.


EXAMPLE:
```json
    "BlockDeployIfPlayerInPvEState": [
        "TerritoryFlagKit",
        "LandMineTrap"
    ],
    "BlockDeployIfPlayerInPvPState": [
        "TerritoryFlagKit",
        "LandMineTrap"
    ],
    "BlockDeployIfPlayerInRaidState": [
        "TerritoryFlagKit",
        "LandMineTrap"
    ],
```

--- 

### Zone Changes Dynamic and Static (NEW)

- `OnlyAllowExpansion2DMarker`> Does allow only 2D Markers **if** `EnableExpansion3DMarker` is 0 but `OnlyAllowExpansion2DMarker` is 1.

--- 

### Admin-Menu

- Added all new settings

--- 


### Fixes 
- Reloading Buttons do now correctly show what config got reloaded.
- Zone-List in Admin-Menu Zone Editor, does not get refreshed anymore on Zones to Client Syncs. This avoids deselcting the Zone your are currently editing , but data is still up2date.
- If server has Global PvP and a Player runs into PvE Zone, the Player now has an Exit PvP Zone Countdown timer to avoid exploiting zone edge cases.
- Fixed traderplus lockpick
- drawStrikeZones for dynamic zones fixed
- Color field "Blue" corrected postion of it in Zone-Editor so its displayed again.
EXAMPLE:
Player A is in the PvE zone, Player B is in the global PvP zone.
Player A steps out, shoots, and immediately returns to the PvE zone.
Player B cannot properly retaliate against Player A because the PvE zone protects them instantly without a timer.


--- 
### Changes
- If no Zone selected in Admin-Menu Zone-Editor, all settings will be hidden now until a Zone is selected.
- ContaminatedZoneDefaults: Radius can now be set like you want, and does no longer use the Vanilla 120m radius
- Start and End hour was removed from Mainconfig.json for GlobalPvP and PvE, you can only use now Days and it will be from 0-24.

![grafik](https://github.com/user-attachments/assets/4580039e-374a-4ae9-afeb-6b6473877d6b)

--- 
### Removed
- Hotkeys for reloading Configs, reload only works now with use of Admin-Menu!





