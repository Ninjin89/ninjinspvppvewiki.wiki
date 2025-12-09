# MainConfig Settings Documentation

This document provides comprehensive documentation for all configuration settings available in the MainConfig.c file with JSON examples.
Maybe can be outdated sometimes!

## General Settings

### `StartingDayOfTheWeek`
**Type:** `Integer`  
**Default:** `0`  
Sets the starting day of the week for the server.

- `0` = Monday
- `1` = Sunday

```json
"StartingDayOfTheWeek": 0
```

---

### `AdminCanSeeAllInactiveZones`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Allows administrators to see all inactive zones on the map.

- `0` = Disabled (admins cannot see inactive zones)
- `1` = Enabled (admins can see all inactive zones)

```json
"AdminCanSeeAllInactiveZones": 0
```

---

### `EnablePvPEverywhere`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Enables PvP mode globally across the entire map when active.

- `0` = Disabled (PvP only in designated zones)
- `1` = Enabled (PvP everywhere on the map)

```json
"EnablePvPEverywhere": 0
```

---

### `EnablePvEEverywhere`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Enables PvE mode globally across the entire map when active.

- `0` = Disabled (PvE only in designated zones)
- `1` = Enabled (PvE everywhere on the map)

```json
"EnablePvEEverywhere": 1
```

---

### `GlobalPvPZoneDays`
**Type:** `Array of DayConfig`  
**Default:** All days 0-24 hours  
Defines the time schedule for global PvP zones for each day of the week.

```json
"GlobalPvPZoneDays": [
    {
        "dayName": "Monday",
        "startHour": 0,
        "endHour": 24
    },
    {
        "dayName": "Tuesday",
        "startHour": 0,
        "endHour": 24
    },
    {
        "dayName": "Wednesday",
        "startHour": 0,
        "endHour": 24
    },
    {
        "dayName": "Thursday",
        "startHour": 0,
        "endHour": 24
    },
    {
        "dayName": "Friday",
        "startHour": 0,
        "endHour": 24
    },
    {
        "dayName": "Saturday",
        "startHour": 0,
        "endHour": 24
    },
    {
        "dayName": "Sunday",
        "startHour": 0,
        "endHour": 24
    }
]
```

---

### `GlobalPvEZoneDays`
**Type:** `Array of DayConfig`  
**Default:** All days 0-24 hours  
Defines the time schedule for global PvE zones for each day of the week.

```json
"GlobalPvEZoneDays": [
    {
        "dayName": "Monday",
        "startHour": 0,
        "endHour": 24
    },
    {
        "dayName": "Tuesday",
        "startHour": 0,
        "endHour": 24
    },
    {
        "dayName": "Wednesday",
        "startHour": 0,
        "endHour": 24
    },
    {
        "dayName": "Thursday",
        "startHour": 0,
        "endHour": 24
    },
    {
        "dayName": "Friday",
        "startHour": 0,
        "endHour": 24
    },
    {
        "dayName": "Saturday",
        "startHour": 0,
        "endHour": 24
    },
    {
        "dayName": "Sunday",
        "startHour": 0,
        "endHour": 24
    }
]
```

---

## Visual and UI Settings

### `StrikeLineSpacingMeters`
**Type:** `Float`  
**Default:** `20.0`  
Controls the spacing between strike lines on the map in meters.

```json
"StrikeLineSpacingMeters": 20.0
```

---

### `StrikeLineTransparency`
**Type:** `Float`  
**Default:** `0.3`  
Sets the transparency level for strike lines on the map.

```json
"StrikeLineTransparency": 0.30000001192092898
```

---

### `DrawNamesOnZones`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Enables drawing zone names on the map.

```json
"DrawNamesOnZones": 1
```

---

### `LB_AdminMapZones`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Enables zone display on admin map.

- `0` = Disabled
- `1` = Enabled

**Mod Required:** [Admin Tools](https://lbmaster.de/product.php?id=41)

```json
"LB_AdminMapZones": 1
```

---

### `LB_DrawMiniMapZones`
**Type:** `Integer`  
**Default:** `0`  
Controls mini-map zone drawing.

- `0` = Disabled
- `1` = Enabled

**Mod Required:** [Advanced Groups](https://lbmaster.de/product.php?id=4)

```json
"LB_DrawMiniMapZones": 0
```

---

### `LB_MiniMapDrawNames`
**Type:** `Integer`  
**Default:** `0`  
Controls mini-map zone name drawing.

- `0` = Disabled
- `1` = Enabled

**Mod Required:** [Advanced Groups](https://lbmaster.de/product.php?id=4)

```json
"LB_MiniMapDrawNames": 0
```

**Mod Required:** [Community-Online-Tools](https://steamcommunity.com/sharedfiles/filedetails/?id=1564026768)

---

### `DrawZonesOnCOT`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Enables zone drawing on Community Online Tools map.

- `0` = Disabled
- `1` = Enabled

```json
"DrawZonesOnCOT": 1
```

**Mod Required:** [Community-Online-Tools](https://steamcommunity.com/sharedfiles/filedetails/?id=1564026768)

---

### `DrawCOTAdminZoneLabels`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables zone labels on Community Online Tools admin map.

```json
"DrawCOTAdminZoneLabels": 1
```

**Mod Required:** [Community-Online-Tools](https://steamcommunity.com/sharedfiles/filedetails/?id=1564026768)

---

### `DrawZonesOnVPPAdmin`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Enables zone drawing on VPP Admin map.

- `0` = Disabled
- `1` = Enabled

```json
"DrawZonesOnVPPAdmin": 1
```

**Mod Required:** [VPPAdminTools](https://steamcommunity.com/sharedfiles/filedetails/?id=1828439124)

---

### `DrawVPPAdminZoneLabels`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Enables zone labels on VPP Admin map.

- `0` = Disabled
- `1` = Enabled

```json
"DrawVPPAdminZoneLabels": 1
```

**Mod Required:** [VPPAdminTools](https://steamcommunity.com/sharedfiles/filedetails/?id=1828439124)

---

### `CircleDrawingWidth`
**Type:** `Integer`  
**Default:** `2`  
Sets the width of circles drawn for zones.

```json
"CircleDrawingWidth": 2
```

---

### `drawStrikeLinesForNB`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Enables strike lines for no-build zones.

- `0` = Disabled
- `1` = Enabled

```json
"drawStrikeLinesForNB": 0
```

---

### `DrawNoBuildRadius`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Enables drawing of no-build zone radius.

- `0` = Disabled
- `1` = Enabled

```json
"DrawNoBuildRadius": 1
```

---

### `noBuildZoneColor`
**Type:** `Integer`  
**Default:** `-16711936`  
Sets the color for no-build zones (ARGB format).

**Color Format:** ARGB (Alpha, Red, Green, Blue)  
**Default Color:** `-16711936` = Bright Green  
**Color Calculator:** https://argb-int-calculator.netlify.app/

- `0` = Disabled
- `1` = Enabled

```json
"noBuildZoneColor": -16711936
```

---

## AI and Zone Behavior

### `DisableAiZoneScanning`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Disables AI Zone scanning. *(This is a beta setting and currently does nothing except setting PvP/PvE/Raid/SZ state to AI)*

- `0` = AI Zone scanning enabled
- `1` = AI Zone scanning disabled

**Note:** This is a beta feature and currently only affects AI zone state assignment.

```json
"DisableAiZoneScanning": 1
```

---

### `KillZombiesInSafeZone`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Automatically kills zombies that enter safe zones.

> DOES NOT WORK WITH POLYGON ZONES!

```json
"KillZombiesInSafeZone": 1
```

---

### `KillAnimalsInSafeZone`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Automatically kills animals that enter safe zones.

> DOES NOT WORK WITH POLYGON ZONES!

```json
"KillAnimalsInSafeZone": 1
```

---

### `DeleteItemsInSafeZone`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Automatically deletes items that enter safe zones.

> DOES NOT WORK WITH POLYGON ZONES!

```json
"DeleteItemsInSafeZone": 1
```

---

### `SZItemCleanUpInterval`
**Type:** `Float`  
**Default:** `10.0`  
Interval in seconds for safe zone item cleanup.

```json
"SZItemCleanUpInterval": 10.0
```

---

### `ZombieandAnimalSZKillScanInterval`
**Type:** `Float`  
**Default:** `1.0`  
Interval in seconds for scanning and killing zombies/animals in safe zones.

```json
"ZombieandAnimalSZKillScanInterval": 1.0
```

---

## Camera and View Settings

### `ThirdPersonOnlyDriver`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Restricts third-person view to vehicle drivers only.

```json
"ThirdPersonOnlyDriver": 1
```

---

### `ForceFirstPersonGlobalPvP`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Forces first-person view in global PvP zones.

```json
"ForceFirstPersonGlobalPvP": 1
```

---

### `ForceFirstPersonGlobalPvE`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Forces first-person view in global PvE zones.

```json
"ForceFirstPersonGlobalPvE": 0
```

---

## Damage and Combat Settings

### `EnableReflectDamage`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables damage reflection mechanics.

```json
"EnableReflectDamage": 1
```

---

### `DisableFallDamage`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Disables fall damage globally.

```json
"DisableFallDamage": 0
```

---

### `DisableFallDamageSZ`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Disables fall damage in safe zones.

```json
"DisableFallDamageSZ": 0
```

---

### `DisableFallDamagePvE`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Disables fall damage in PvE zones.

```json
"DisableFallDamagePvE": 0
```

---

### `DisableArmExplosivePvE`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Disables arming explosives in PvE zones (deletes the item tht gets armed maybe)

```json
"DisableArmExplosivePvE": 0
```

---

### `BlockChemGasGrenadeOutsidePvP`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Blocks chemical gas grenades outside PvP zones.

```json
"BlockChemGasGrenadeOutsidePvP": 1
```

---

## Exit Countdowns and Timers

### `PvPExitCountdown`
**Type:** `Float`  
**Default:** `10.0`  
Countdown time in seconds when exiting PvP zones.

```json
"PvPExitCountdown": 10.0
```

---

### `RaidExitCountdown`
**Type:** `Float`  
**Default:** `10.0`  
Countdown time in seconds when exiting raid zones.

```json
"RaidExitCountdown": 10.0
```

---

### `PvEExitCountdown`
**Type:** `Float`  
**Default:** `10.0`  
Countdown time in seconds when exiting PvE zones.

```json
"PvEExitCountdown": 10.0
```

---

### `SafeZoneExitCountdown`
**Type:** `Float`  
**Default:** `10.0`  
Countdown time in seconds when exiting safe zones.

```json
"SafeZoneExitCountdown": 10.0
```

---

## Actions and Interactions

### `DisableActionBlockForAdmins`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Disables action blocking for administrators.

```json
"DisableActionBlockForAdmins": 0
```

---

### `AllowAnyPlayerInRaidZone`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Allows any player to enter raid zones.

```json
"AllowAnyPlayerInRaidZone": 0
```

---

### `DisableRaidingDialogActionOnFlagPole`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Disables raiding dialog action on flag poles.

```json
"DisableRaidingDialogActionOnFlagPole": 0
```

---

### `AllowRestrainTargetinPvE`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Allows restraining targets in PvE zones.

```json
"AllowRestrainTargetinPvE": 1
```

---

### `AllowRestrainTargetinPvP`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Allows restraining targets in PvP zones.

```json
"AllowRestrainTargetinPvP": 1
```

---

### `AllowRestrainTargetinRaid`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Allows restraining targets in raid zones.

```json
"AllowRestrainTargetinRaid": 1
```

---

### `DisableGiveBloodTargetPvE`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Disables giving blood to targets in PvE zones.

```json
"DisableGiveBloodTargetPvE": 0
```

---

### `DisableForceFeedPvE`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Disables force feeding in PvE zones.

```json
"DisableForceFeedPvE": 0
```

---

### `DisableForceDrinkPvE`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Disables force drinking in PvE zones.

```json
"DisableForceDrinkPvE": 0
```

---

## Zone Creation Settings

### `EnableItemSpawnZoneCreation`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Enables creation of item spawn zones.

```json
"EnableItemSpawnZoneCreation": 0
```

---

### `EnableKOTHZoneCreation`
**Type:** `Boolean (0 or 1)`   
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Enables creation of King of the Hill zones.

- `0` = Disabled
- `1` = Enabled

**Mod Required:** [mz_koth](https://steamcommunity.com/sharedfiles/filedetails/?id=3348696867)

```json
"EnableKOTHZoneCreation": 0
```

---

### `EnableTKKOTHZoneCreation`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Enables creation of TK King of the Hill zones.

- `0` = Disabled
- `1` = Enabled

**Mod Required:** [Three Kings King of the Hill](https://steamcommunity.com/sharedfiles/filedetails/?id=3347835163)

```json
"EnableTKKOTHZoneCreation": 0
```

---

### `EnableContaminatedZoneCreation`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables creation of contaminated zones.

```json
"EnableContaminatedZoneCreation": 1
```

---

### `EnableMi8ZoneCreation`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables creation of Mi8 helicopter zones.

```json
"EnableMi8ZoneCreation": 1
```

---

### `EnableUH1YZoneCreation`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables creation of UH1Y helicopter zones.

```json
"EnableUH1YZoneCreation": 1
```

---

### `    "EnableCJ187C130ZoneCreation": 1,
`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables creation of UHCJ187C130 wreck zones.

```json
"EnableCJ187C130ZoneCreation": 1,
```

---


### `EnableCJ187Mi8ZoneCreation`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables creation of CJ187 Mi8 wreck zones.

```json
"EnableCJ187Mi8ZoneCreation": 1
```

---


### `EnableCJ187UH1ZoneCreation`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables creation of CJ187 UH1 wreck zones.

```json
"EnableCJ187UH1ZoneCreation": 1
```

---

### `EnableAirdropZoneCreation`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables creation of airdrop zones.

```json
"EnableAirdropZoneCreation": 1
```

---

### `EnableAIMissionZoneCreation`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables creation of AI mission zones.

**Mod Required:** [DayZ-Expansion-AI](https://steamcommunity.com/sharedfiles/filedetails/?id=2792982069)
**Mod Required:** [Dynamic AI Missions for DayZ Expansion AI](https://steamcommunity.com/sharedfiles/filedetails/?id=3277130230)

```json
"EnableAIMissionZoneCreation": 1
```

---

### `EnableLockpickingZoneCreation`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables creation of lockpicking zones.

```json
"EnableLockpickingZoneCreation": 1
```

---

### `EnableTerritoryFlagZones`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables creation of territory flag zones.

```json
"EnableTerritoryFlagZones": 1
```

---

## Notifications and Messages

### `PvPtoPvEBlockedNotification`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Shows notification when PvP to PvE transition is blocked.

```json
"PvPtoPvEBlockedNotification": 1
```

---

### `AllowSameZoneTypeEnterNotifications`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Allows notifications when entering the same zone type.

```json
"AllowSameZoneTypeEnterNotifications": 0
```

---

### `ExitZoneNotification`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables exit zone notifications.

```json
"ExitZoneNotification": 1
```

---

### `ExitNotificationText`
**Type:** `String`  
**Default:** `"Exiting {zonetype} in {seconds}!"`  
Text template for exit notifications.

```json
"ExitNotificationText": "Exiting {zonetype} in {seconds}!"
```

---

### `ExitNotificationPanelPositionX`
**Type:** `Float`  
**Default:** `0.0`  
X position of exit notification panel.

```json
"ExitNotificationPanelPositionX": 0.0
```

---

### `ExitNotificationPanelPositionY`
**Type:** `Float`  
**Default:** `0.1`  
Y position of exit notification panel.

```json
"ExitNotificationPanelPositionY": 0.10000000149011612
```

---

### `NotificationPanelWidth`
**Type:** `Float`  
**Default:** `1.0`  
Width of notification panel.

```json
"NotificationPanelWidth": 1.0
```

---

### `NotificationPanelHeight`
**Type:** `Float`  
**Default:** `1.0`  
Height of notification panel.

```json
"NotificationPanelHeight": 1.0
```

---

## AFK and Server Settings

### `EnableAFKKick`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables automatic AFK player kicking.

```json
"EnableAFKKick": 1
```

---

### `AFKKickTimeout`
**Type:** `Integer`  
**Default:** `600`  
Timeout in seconds before kicking AFK players.

```json
"AFKKickTimeout": 600
```

---

### `AllowNoRelogOnServerCrash`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Allows players to rejoin without penalty after server crash.

```json
"AllowNoRelogOnServerCrash": 0
```

---

### `EnableCfToolsLogs`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Enables CfTools logging integration.

```json
"EnableCfToolsLogs": 0
```

---

## Environmental Settings

### `EVRStormSZNoShock`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Disables shock effects from EVR storms in safe zones.

```json
"EVRStormSZNoShock": 1
```

---

### `DisableToxicExposureInPvE`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Disables toxic exposure damage in PvE zones.

```json
"DisableToxicExposureInPvE": 1
```

---

## Vehicle Settings

### `VehicleZoneCheckInterval`
**Type:** `Float`  
**Default:** `5.0`  
Interval in seconds for checking vehicle zones (requires NinjinsPvPPvE_Vehicles).

**Mod Required:** [Ninjins-PvP-PvE-Vehicles](https://steamcommunity.com/sharedfiles/filedetails/?id=3441017188)

```json
"VehicleZoneCheckInterval": 5.0
```

---

### `AllowVehicleDamagePvE`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Allows vehicle damage from players in PvE zones.

- `0` = Disabled (vehicles cannot be damaged in PvE zones)
- `1` = Enabled (vehicles can be damaged in PvE zones)

**Mod Required:** [Ninjins-PvP-PvE-Vehicles](https://steamcommunity.com/sharedfiles/filedetails/?id=3441017188)

```json
"AllowVehicleDamagePvE": 0
```

---

### `AllowVehicleDamagePvP`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Allows vehicle damage from players in PvP zones.

- `0` = Disabled (vehicles cannot be damaged in PvP zones)
- `1` = Enabled (vehicles can be damaged in PvP zones)

**Mod Required:** [Ninjins-PvP-PvE-Vehicles](https://steamcommunity.com/sharedfiles/filedetails/?id=3441017188)

```json
"AllowVehicleDamagePvP": 1
```

---

### `AllowVehicleDamageRaid`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Allows vehicle damage from players in Raid zones.

- `0` = Disabled (vehicles cannot be damaged in Raid zones)
- `1` = Enabled (vehicles can be damaged in Raid zones)

**Mod Required:** [Ninjins-PvP-PvE-Vehicles](https://steamcommunity.com/sharedfiles/filedetails/?id=3441017188)

```json
"AllowVehicleDamageRaid": 1
```

---

### `VehicleDamageLogging`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Enables logging of vehicle damage events.

- `0` = Disabled (no vehicle damage logging)
- `1` = Enabled (logs vehicle damage events)

**Mod Required:** [Ninjins-PvP-PvE-Vehicles](https://steamcommunity.com/sharedfiles/filedetails/?id=3441017188)

```json
"VehicleDamageLogging": 1
```

---

### `NoVehicleZoneExitBlockDelayMS`
**Type:** `Integer`  
**Default:** `1000`  
Delay in milliseconds before blocking vehicle exit from zones.

```json
"NoVehicleZoneExitBlockDelayMS": 1000
```

---

### `NoVehicleZoneKillOrDestroyDelay`
**Type:** `Float`  
**Default:** `15.0`  
Delay in seconds before killing player or destroying vehicle in no-vehicle zones.

```json
"NoVehicleZoneKillOrDestroyDelay": 15.0
```

---

### `NoVehicleKillPlayerOrDestroyVehicle`
**Type:** `Integer`  
**Default:** `0`  
Action to take when vehicle is in no-vehicle zone.

- `0` = NFZA_KILL (Kill player)
- `1` = NFZA_DESTROY (Destroy vehicle)
- `2` = NFZA_BOTH (Both kill player and destroy vehicle)

```json
"NoVehicleKillPlayerOrDestroyVehicle": 0
```

---

### `DestroyVehicleParts`
**Type:** `Array of String`  
**Default:** `["Engine"]`  
List of vehicle parts to destroy in no-vehicle zones.

```json
"DestroyVehicleParts": [
    "Engine"
]
```

---

### `RemoveVehicleAttachments`
**Type:** `Array of String`  
**Default:** `["CarBattery", "SparkPlug"]`  
List of vehicle attachments to remove in no-vehicle zones.

```json
"RemoveVehicleAttachments": [
    "CarBattery",
    "SparkPlug"
]
```

---

### `DestroyVehicleCargo`
**Type:** `Array of String`  
**Default:** `[]`  
List of vehicle cargo items to destroy in no-vehicle zones.

```json
"DestroyVehicleCargo": []
```

---

### `NoVehicleWarningText`
**Type:** `String`  
**Default:** `"Warning: Half time over, exit the Zone with Vehicle in {countdown} seconds!"`  
Warning text for no-vehicle zones.

```json
"NoVehicleWarningText": "Warning: Half time over, exit the Zone with Vehicle in {countdown} seconds!"
```

> `{countdown}` will show left time (countdown), if you do not want to show it, remove this.

---

### `NoVehicleWarningEffect`
**Type:** `String`  
**Default:** `"blur"`  
Visual effect for no-vehicle zone warnings.

```json
"NoVehicleWarningEffect": "blur"
```

---

### `NoVehicleWarningEffectIntensity`
**Type:** `Float`  
**Default:** `0.5`  
Intensity of the warning effect.

```json
"NoVehicleWarningEffectIntensity": 0.5
```

---

### `AlwaysAllowEnviroDmg`
**Type:** `Boolean (0 or 1)`  

- `0` = Disabled
- `1` = Enabled

Always allows environmental vehicle damage, regardless of PvE/PvP/Raid/SZ settings.  
**Mod Required:** [Ninjins-PvP-PvE-Vehicles](https://steamcommunity.com/sharedfiles/filedetails/?id=3441017188)


---

## Icon and UI Settings

### `PvEImagePath`
**Type:** `String`  
**Default:** `"NinjinsPvPPvE/gui/shield.edds"`  
Path to PvE zone icon image.

```json
"PvEImagePath": "NinjinsPvPPvE/gui/shield.edds"
```

---

### `PvPImagePath`
**Type:** `String`  
**Default:** `"NinjinsPvPPvE/gui/pvpman.edds"`  
Path to PvP zone icon image.

```json
"PvPImagePath": "NinjinsPvPPvE/gui/pvpman.edds"
```

---

### `RaidImagePath`
**Type:** `String`  
**Default:** `"NinjinsPvPPvE/gui/alarm.edds"`  
Path to raid zone icon image.

```json
"RaidImagePath": "NinjinsPvPPvE/gui/alarm.edds"
```

---

### `SafeZoneImagePath`
**Type:** `String`  
**Default:** `"NinjinsPvPPvE/gui/siren.edds"`  
Path to safe zone icon image.

```json
"SafeZoneImagePath": "NinjinsPvPPvE/gui/siren.edds"
```

---

### `IconPositionX`
**Type:** `Float`  
**Default:** `0.494`  
X position of zone icons.

> PLAYERS CAN CHANGE THIS IN THEIR PLAYER SETTINGS (IF THEY DONT THESE SETTINGS APPLY FROM SERVER)

```json
"IconPositionX": 0.49399998784065249
```

---

### `IconPositionY`
**Type:** `Float`  
**Default:** `0.849`  
Y position of zone icons.

> PLAYERS CAN CHANGE THIS IN THEIR PLAYER SETTINGS (IF THEY DONT THESE SETTINGS APPLY FROM SERVER)

```json
"IconPositionY": 0.8489999771118164
```

---

### `IconWidth`
**Type:** `Float`  
**Default:** `48.0`  
Width of zone icons.

> PLAYERS CAN CHANGE THIS IN THEIR PLAYER SETTINGS (IF THEY DONT THESE SETTINGS APPLY FROM SERVER)

```json
"IconWidth": 48.0
```

---

### `IconHeight`
**Type:** `Float`  
**Default:** `48.0`  
Height of zone icons.

> PLAYERS CAN CHANGE THIS IN THEIR PLAYER SETTINGS (IF THEY DONT THESE SETTINGS APPLY FROM SERVER)

```json
"IconHeight": 48.0
```

---

### `PvPIconColor`
**Type:** `Integer`  
**Default:** `-65536`  
Color of PvP zone icons (ARGB format).

**Default Color:** `-65536` = Red  
**Color Calculator:** Use [Color Picker](https://argb-int-calculator.netlify.app/)

```json
"PvPIconColor": -65536
```

---

### `PvEIconColor`
**Type:** `Integer`  
**Default:** `-16711936`  
Color of PvE zone icons (ARGB format).

**Default Color:** `-16711936` = Bright Green  
**Color Calculator:** Use [Color Picker](https://argb-int-calculator.netlify.app/)

```json
"PvEIconColor": -16711936
```

---

### `RaidIconColor`
**Type:** `Integer`  
**Default:** `-65281`  
Color of raid zone icons (ARGB format).

**Default Color:** `-65281` = Magenta  
**Color Calculator:** Use [Color Picker](https://argb-int-calculator.netlify.app/)

```json
"RaidIconColor": -65281
```

---

### `SafeZoneIconColor`
**Type:** `Integer`  
**Default:** `-16744448`  
Color of safe zone icons (ARGB format).

**Default Color:** `-16744448` = Dark Blue  
**Color Calculator:** Use [Color Picker](https://argb-int-calculator.netlify.app/)

```json
"SafeZoneIconColor": -16744448
```

---

### `TerritoryImagePath`
**Type:** `String`  
**Default:** `""`  
Territories now support an image path for icons.

Path to territory icon image. If empty, no territory icon will be displayed.

```json
"TerritoryImagePath": ""
```

---

### `TerritoryImagePathEnable`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Enables the territory image path.

- `0` = Disabled (territory icon not shown)
- `1` = Enabled (territory icon shown when player is in own territory)

```json
"TerritoryImagePathEnable": 0
```

---

### `TerritoryIconOffsetX`
**Type:** `Float`  
**Default:** `0.06`  
Territory icons can be X-offset.

X position offset for territory icons.

```json
"TerritoryIconOffsetX": 0.06
```

---

### `TerritoryIconOffsetY`
**Type:** `Float`  
**Default:** `0.0`  
Territory icons can be Y-offset.

Y position offset for territory icons.

```json
"TerritoryIconOffsetY": 0.0
```

---

### `TerritoryIconWidth`
**Type:** `Float`  
**Default:** `48.0`  
Width of territory icons.

```json
"TerritoryIconWidth": 48.0
```

---

### `TerritoryIconHeight`
**Type:** `Float`  
**Default:** `48.0`  
Height of territory icons.

```json
"TerritoryIconHeight": 48.0
```

---

### `TerritoryIconColor`
**Type:** `Integer`  
**Default:** `-256`  
Color of territory icons (ARGB format).

**Default Color:** `-256` = Yellow  
**Color Calculator:** Use [Color Picker](https://argb-int-calculator.netlify.app/)

```json
"TerritoryIconColor": -256
```

---

## Dynamic Zone Settings

### `RemoveDynamicZoneOnlyifNoPlayerInside`
**Type:** `Boolean (0 or 1)` 

- `0` = Disabled
- `1` = Enabled


**Default:** `0`  
Only removes dynamic zones when no players are inside.

```json
"RemoveDynamicZoneOnlyifNoPlayerInside": 0
```

---

### `DynamicZoneRemovalRetrySeconds`
**Type:** `Integer`  
**Default:** `30`  
Retry interval in seconds for dynamic zone removal.

```json
"DynamicZoneRemovalRetrySeconds": 30
```

---

## Logging and Debug Settings

### `LoggingLevel`
**Type:** `Integer`  
**Default:** `5`  
Sets the logging level for debug output.

**Logging Levels:**
- `0` = Critical (Only critical errors)
- `1` = Error (Errors and critical)
- `2` = Warning (Warnings, errors, and critical)
- `3` = Info (Info, warnings, errors, and critical)
- `4` = Debug (Debug, info, warnings, errors, and critical)
- `5` = Trace (All log messages)

```json
"LoggingLevel": 5
```

---

## Expansion Mod Integration


### `EnableExpansionReputationPenaltyPvEvsPvE`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  
Enables reputation penalty for PvE vs PvE in Expansion mod.

- `0` = Disabled
- `1` = Enabled

**Mod Required:** [DayZ-Expansion-Hardline](https://steamcommunity.com/sharedfiles/filedetails/?id=2828487396)

```json
"EnableExpansionReputationPenaltyPvEvsPvE": 0
```

---

### `ExpansionReputationPenealtyPveEsPvE`
**Type:** `Integer`  
**Default:** `0`  
Reputation penalty for PvE vs PvE in Expansion mod.

**Amount:** How much Reputation points should be removed.

**Mod Required:** [DayZ-Expansion-Hardline](https://steamcommunity.com/sharedfiles/filedetails/?id=2828487396)

```json
"ExpansionReputationPenealtyPveEsPvE": 0
```

---


### `ExpansionGroupsFriendlyFireDisabled`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  
Disables friendly fire for Expansion mod groups.

- `0` = Friendly fire enabled
- `1` = Friendly fire disabled

**Mod Required:** [DayZ-Expansion-Groups](https://steamcommunity.com/sharedfiles/filedetails/?id=2792983364)

```json
"ExpansionGroupsFriendlyFireDisabled": 1
```

---

## Raiding Settings

### `AllowedRaidingPlayers`
**Type:** `Array of String`  
**Default:** `[]`  
List of player GUIDs allowed to raid.

```json
"AllowedRaidingPlayers": [
    "Survivor:cTr87v-C8DaLAV0gjF_zSKXRHBCjb4Qq94CK8DGw_R8="
]
```

---

## Lockpicking Settings

### `OnlyAllowLockPickInPvP`
**Type:** `Integer (0 or 1)`
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Restricts lockpicking to PvP zones only.

```json
"OnlyAllowLockPickInPvP": 0
```

---

### `LockPickZoneDeletionTime`
**Type:** `Float`  
**Default:** `20.0`  
Time in seconds before lockpicking zone is deleted.

```json
"LockPickZoneDeletionTime": 20.0
```

---

### `LockpickingZoneRadius`
**Type:** `Float`  
**Default:** `100.0`  
Radius of lockpicking zones in meters.

```json
"LockpickingZoneRadius": 100.0
```

---

### `EnableLockpickingNotification`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Enables lockpicking notifications.

```json
"EnableLockpickingNotification": 1
```

---

### `LockpickNotificationBroadcastRadius`
**Type:** `Float`  
**Default:** `500.0`  
Broadcast radius for lockpicking notifications in meters.

```json
"LockpickNotificationBroadcastRadius": 500.0
```

---

### `LockpickNotificationIconPath`
**Type:** `String`  
**Default:** `"NinjinsPvPPvE/gui/police.edds"`  
Path to lockpicking notification icon.

```json
"LockpickNotificationIconPath": "NinjinsPvPPvE/gui/police.edds"
```

---

### `LockpickNotificationTitle`
**Type:** `String`  
**Default:** `"Lockpicking"`  
Title for lockpicking notifications.

```json
"LockpickNotificationTitle": "Lockpicking"
```

---

### `LockpickNotificationMessage`
**Type:** `String`  
**Default:** `" is currently lockpicking a vehicle!"`  
Message for lockpicking notifications.

```json
"LockpickNotificationMessage": " is currently lockpicking a vehicle!"
```

---

### `LockpickNotificationColor`
**Type:** `Integer`  
**Default:** `-65536`  
Color for lockpicking notifications (ARGB format).

```json
"LockpickNotificationColor": -65536
```

---

## ATM Robbery Settings

### `LB_ATMRobberyOnlyInPvP`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled


Restricts ATM robbery to PvP zones only.

```json
"LB_ATMRobberyOnlyInPvP": 0
```

---

### `LB_ATMRobberyEnableZoneCreation`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Enables ATM robbery zone creation.

```json
"LB_ATMRobberyEnableZoneCreation": 0
```

---

## AI Damage Settings

### `AiToPlayerDamageEverywhere`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Allows AI to damage players everywhere.

```json
"AiToPlayerDamageEverywhere": 1
```

**Mod Required:** [DayZ-Expansion-AI](https://steamcommunity.com/sharedfiles/filedetails/?id=2792982069)

---

### `PlayerToAiDamageEverywhere`
**Type:** `Boolean (0 or 1)` 
**Default:** `1`  

- `0` = Disabled
- `1` = Enabled

Allows players to damage AI everywhere.

```json
"PlayerToAiDamageEverywhere": 1
```

**Mod Required:** [DayZ-Expansion-AI](https://steamcommunity.com/sharedfiles/filedetails/?id=2792982069)

---

### `OnlyAllowAIToDoDamageIfPlayerIsPvP`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Only allows AI damage if player is in PvP status.

```json
"OnlyAllowAIToDoDamageIfPlayerIsPvP": 0
```

**Mod Required:** [DayZ-Expansion-AI](https://steamcommunity.com/sharedfiles/filedetails/?id=2792982069)

---

### `OnlyAllowDamageToAIOnlyIfPlayerHasPvPStatus`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Only allows damage to AI if player has PvP status.

```json
"OnlyAllowDamageToAIOnlyIfPlayerHasPvPStatus": 0
```

**Mod Required:** [DayZ-Expansion-AI](https://steamcommunity.com/sharedfiles/filedetails/?id=2792982069)

---

### `OnlyAllowAIToDoDamageIfPlayerIsPvE`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Only allows AI damage if player is in PvE status.

```json
"OnlyAllowAIToDoDamageIfPlayerIsPvE": 0
```

**Mod Required:** [DayZ-Expansion-AI](https://steamcommunity.com/sharedfiles/filedetails/?id=2792982069)

---

### `OnlyAllowDamageToAIIfPlayerHasPvEStatus`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Only allows damage to AI if player has PvE status.

```json
"OnlyAllowDamageToAIIfPlayerHasPvEStatus": 0
```

**Mod Required:** [DayZ-Expansion-AI](https://steamcommunity.com/sharedfiles/filedetails/?id=2792982069)

---

### `OnlyAllowAIToDamageInRaidMode`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Only allows AI damage in raid mode.

```json
"OnlyAllowAIToDamageInRaidMode": 0
```

**Mod Required:** [DayZ-Expansion-AI](https://steamcommunity.com/sharedfiles/filedetails/?id=2792982069)

---

### `OnlyAllowPlayersToDamageAIInRaidMode`
**Type:** `Boolean (0 or 1)` 
**Default:** `0`  

- `0` = Disabled
- `1` = Enabled

Only allows players to damage AI in raid mode.

```json
"OnlyAllowPlayersToDamageAIInRaidMode": 0
```

**Mod Required:** [DayZ-Expansion-AI](https://steamcommunity.com/sharedfiles/filedetails/?id=2792982069)

---

## Territory Flag Settings

### `TerritoryFlagZoneCreateMode`
**Type:** `Integer`  
**Default:** `1`  
Mode for creating territory flag zones.

- `0` = Lowered
- `1` = Raised
- `2` = Always

```json
"TerritoryFlagZoneCreateMode": 1
```

---

### `TerritoryFlagPvPZoneCheckInterval`
**Type:** `Float`  
**Default:** `1000.0`  
Check interval for territory flag PvP zones.

```json
"TerritoryFlagPvPZoneCheckInterval": 1000.0
```

---

## Expansion Territory Settings

### `CheckExpansionTerritories`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Expansion territories now validate presence and status for players.

- `0` = Disabled
- `1` = Enabled

> This is a core feature for all Expansion Territory related settings. Must be enabled for other Expansion Territory features to work.

```json
"CheckExpansionTerritories": 0
```

---

### `DrawExpansionTerritories`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Expansion territories can be drawn on the map.

- `0` = Disabled
- `1` = Enabled


```json
"DrawExpansionTerritories": 0
```

---

### `DrawExpansionTerritoriesAdminsOnly`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Option to show expansion territories on the map only for admins.

- `0` = Disabled (all players see territories if DrawExpansionTerritories is enabled)
- `1` = Enabled (only admins see territories on the map)

```json
"DrawExpansionTerritoriesAdminsOnly": 0
```

---

### `ExpansionTerritoryColor`
**Type:** `Integer`  
**Default:** `-256`  
Territories can now have specified colors (ARGB format).

**Default Color:** `-256` = Yellow  
**Color Calculator:** https://argb-int-calculator.netlify.app/

```json
"ExpansionTerritoryColor": -256
```

---

### `ShowExpansionTerritoryOwnerAsAdmin`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Show the owner on the map for admins.

- `0` = Disabled
- `1` = Enabled (admins see territory owner names on the map)

```json
"ShowExpansionTerritoryOwnerAsAdmin": 0
```

---

### `ShowExpansionTerritoryMembersCountAsAdmin`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Show member count on the map for admins.

- `0` = Disabled
- `1` = Enabled (admins see territory member counts on the map)

```json
"ShowExpansionTerritoryMembersCountAsAdmin": 0
```

---

### `AllowTrapSnapInOwnTerritory`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Traps can now snap in your own territory, but only for foreign players.

- `0` = Disabled
- `1` = Enabled (traps can snap in your own territory for foreign players)

> Requires `CheckExpansionTerritories` to be enabled.

```json
"AllowTrapSnapInOwnTerritory": 0
```

---

## Item Deployment Settings

### `BlockItemDamageStateorZones`
**Type:** `Integer`  
**Default:** `0`  
Blocks item damage in certain states or zones.

```json
"BlockItemDamageStateorZones": 0
```

---

## Message Settings

### `MessageCannotDeployInSafeZone`
**Type:** `String`  
**Default:** `"You cannot deploy items in SafeZone."`  
Message when item deployment is blocked in safe zones.

```json
"MessageCannotDeployInSafeZone": "You cannot deploy items in SafeZone."
```

---

### `NoBuildMessage`
**Type:** `String`  
**Default:** `"Building is not allowed here."`  
Message when building is blocked.

```json
"NoBuildMessage": "Building is not allowed here."
```

---

### `MessageBlockedItemDeployInPvE`
**Type:** `String`  
**Default:** `"Deploying {item} is blocked in PvE zone."`  
Message when item deployment is blocked in PvE zones.

```json
"MessageBlockedItemDeployInPvE": "Deploying {item} is blocked in PvE zone."
```

> `{item}` will show the item used to deploy, remove that if you do not want to show it in the Notification.

---

### `MessageBlockedItemDeployInPvP`
**Type:** `String`  
**Default:** `"Deploying {item} is blocked in PvP zone."`  
Message when item deployment is blocked in PvP zones.

```json
"MessageBlockedItemDeployInPvP": "Deploying {item} is blocked in PvP zone."
```

> `{item}` will show the item used to deploy, remove that if you do not want to show it in the Notification.

---

### `MessageBlockedItemDeployInRaid`
**Type:** `String`  
**Default:** `"Deploying {item} is blocked in Raid mode."`  
Message when item deployment is blocked in raid mode.

```json
"MessageBlockedItemDeployInRaid": "Deploying {item} is blocked in Raid mode."
```

> `{item}` will show the item used to deploy, remove that if you do not want to show it in the Notification.

---

### `MessageItemRulesNotInitialized`
**Type:** `String`  
**Default:** `"Item rules are not initialized."`  
Message when item rules are not initialized.

```json
"MessageItemRulesNotInitialized": "Item rules are not initialized."
```

---

## Map Legend Settings

### `mapLegend`
**Type:** `Array of MapLegendEntry`  
**Default:** `[Safezone, Blackmarket]`  
Array of map legend entries with colors and names.

```json
"mapLegend": [
    {
        "name": "Safezone",
        "ColorAlpha": 255,
        "ColorRed": 255,
        "ColorGreen": 255,
        "ColorBlue": 255
    },
    {
        "name": "Blackmarket",
        "ColorAlpha": 255,
        "ColorRed": 255,
        "ColorGreen": 255,
        "ColorBlue": 255
    }
]
```

---

### `mapLegendTitle`
**Type:** `String`  
**Default:** `"Zone Legend"`  
Title for the map legend.

```json
"mapLegendTitle": "Zone Legend"
```

---

## Backup Settings

### `EnableConfigBackups`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Enables automatic backup creation for configuration files.

- `0` = Disabled (no automatic backups)
- `1` = Enabled (creates backups on each server start)

On each server start, creates a backup of all `.json` files in the config folder. Backups are stored in timestamped subfolders inside `AutomatedBackups`.

```json
"EnableConfigBackups": 1
```

---

## Item Damage Settings

### `AlwaysAllowDamageToItemsInPvE`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Always allow damage to clothing/items in PvE by other players.

- `0` = Disabled (normal PvE item damage rules apply)
- `1` = Enabled (items can always be damaged in PvE zones)

> Requested for RP servers. This setting is not available in the Admin UI yet, only in mainconfig.json.

```json
"AlwaysAllowDamageToItemsInPvE": 0
```

---

## Zone Creation Settings (Animated Dynamic Helicopters)

### `EnableAnimatedDynamicHelicoptersMI8ZoneCreation`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Enables creation of Animated Dynamic Helicopters MI8 zones.

- `0` = Disabled
- `1` = Enabled

**Mod Required:** [AnimatedDynamicHelicopters](https://steamcommunity.com/sharedfiles/filedetails/?id=YOUR_MOD_ID)

```json
"EnableAnimatedDynamicHelicoptersMI8ZoneCreation": 1
```

---

### `EnableAnimatedDynamicHelicoptersUH1ZoneCreation`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Enables creation of Animated Dynamic Helicopters UH1 zones.

- `0` = Disabled
- `1` = Enabled

**Mod Required:** [AnimatedDynamicHelicopters](https://steamcommunity.com/sharedfiles/filedetails/?id=YOUR_MOD_ID)

```json
"EnableAnimatedDynamicHelicoptersUH1ZoneCreation": 1
```

---

## Notes

- All boolean values use `0` for false and `1` for true
- Time values are typically in seconds otherwise ins MS
- Array values are initialized with default entries as shown
- Some settings require specific mod dependencies (marked in descriptions)
- Float values may have precision differences due to JSON serialization

## Helpful Resources

### Color Tools
- **HTML Color Picker:** [htmlcolorcodes.com/color-picker](https://htmlcolorcodes.com/color-picker/)
- **ARGB Converter:** https://argb-int-calculator.netlify.app/