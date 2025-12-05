# Zone Configuration Documentation

This document provides comprehensive documentation for all zone settings available in the Zones.json file with JSON examples.

### _**CAN BE OUTDATED SOMETIMES**_

## Overview

The Zones.json file controls all zone-related configurations in the NinjinsPvPPvE mod. It includes both static zones (defined in the `Zones` array) and dynamic zone defaults for various events and features.

---

## Zone Structure

### Main Zones Array
The `Zones` array contains all active zones on the server. Each zone can be either a Circle or Polygon shape with various configuration options.


### Dynamic Zone Defaults
The file also includes default configurations for dynamic zones that are created automatically for events like airdrops, helicopter crashes, contaminated areas, and more.
Everything that is not inside `Zones` array and is on its own is a Dynamic Zone: [Dynamic Zones Discord Guide](https://discord.com/channels/942804740767625277/1368960355111538819)

---

## Basic Zone Properties

### `name`
**Type:** `String`  
**Required:** Yes  
Unique name used internally for identifying the zone.

> **Make sure it is unique! Otherwise, things like exit/enter notifications may break, look at:**
[FAQ](https://github.com/Ninjin89/ninjinspvppvewiki/wiki/FAQ#exit-countdown-notification-is-stuck)

```json
"name": "PVE AREA"
```

---

### `displayName`
**Type:** `String`  
**Required:** No  
This value appears on maps or UIs where zone names are shown. If not set, the `name` is used as a fallback.

**To hide the label even if players have them set to show, use an empty space:**
```json
"displayName": " "
```

---

### `type`
**Type:** `Integer`  
**Required:** Yes  
Defines the zone type and behavior:

- `1`: PvP Zone (Player vs Player combat allowed)
- `2`: PvE Zone (Player vs Environment, no PvP)
- `3`: Visual Only (No interaction changes, display only)
- `4`: Raid Zone (Special raiding mechanics)
- `5`: Safe Zone (No damage, safe area)

```json
"type": 1
```

---

### `priority`
**Type:** `Integer`   
**Lowest Value:** `1`
**Highest Value:** `15` 
**Default:** `10`  

Defines precedence when zones overlap. Higher number wins. Use higher value for the zone that should overlap, if you want to merge use same priority level. **Make sure** it is not set to `0` otherwise it wont work.

[Video Guide: Zone Priority](https://www.youtube.com/watch?v=8LBmpoxzPxA)

```json
"priority": 10
```

---

## Zone Shape and Positioning

### `shape`
**Type:** `Integer`  
**Required:** Yes  
Defines the zone shape:

- `0`: Circle Zone (use `center` and `radius`)
- `1`: Polygon Zone (use `vertices` array) the `center` is than used to define the position of the label or 2D Marker.

```json
"shape": 0
```

---

### `center`
**Type:** `Array [X, Y, Z]`  
**Required:** For Circle zones  
Central coordinates of the circle zone. Y is optional and unused.

```json
"center": [7411.85, 190.256, 4594.04]
```

---

### `radius`
**Type:** `Float`  
**Required:** For Circle zones  
Radius of the zone in meters. Only applies to circle shapes.

```json
"radius": 300.0
```

---

### `vertices`
**Type:** `Array of Vectors [X, Y, Z]`  
**Required:** For Polygon zones  
Defines the polygon points for custom shaped zones.

```json
"vertices": [
    [4000.0, 0.0, 4000.0],
    [4200.0, 0.0, 4000.0],
    [4200.0, 0.0, 4200.0],
    [4000.0, 0.0, 4200.0]
]
```

---

## Height Settings

### `zoneMinHeight`
**Type:** `Float`  
**Default:** `0.0`  
Minimum height in meters where the zone should start (use 0 for ground).

```json
"zoneMinHeight": 0.0
```

---

### `zoneMaxHeight`
**Type:** `Float`  
**Default:** `0.0`  
Maximum height in meters for the upper limit of the zone.

```json
"zoneMaxHeight": 0.0
```

---

### `ignoreHeightCheck`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Ignore height checks and make the zone apply infinitely in the Y-axis.

```json
"ignoreHeightCheck": 0
```

---

## Visual and Display Settings

### `drawShape`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
If `1`, the zone shape will be drawn on admin/player maps.

```json
"drawShape": 1
```

---

### `drawStrikeZone`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
- `1` = Draw strike lines
- `0` = Do not draw strike lines

![Strike Zone Example](https://github.com/user-attachments/assets/34eb9b76-370d-43ca-b2dd-d936a6e3453f)

```json
"drawStrikeZone": 0
```

---

### `zoneAlpha`, `zoneRed`, `zoneGreen`, `zoneBlue`
**Type:** `Integer`  
**Default:** `255, 255, 0, 0` (Red)  
Color + transparency for the zone shape on map.

- `zoneAlpha`: 0 (invisible) to 255 (opaque)
- RGB values: 0-255

```json
"zoneAlpha": 255,
"zoneRed": 255,
"zoneGreen": 0,
"zoneBlue": 0
```

---

## No-Build Zone Settings

### `noBuildRadius`
**Type:** `Float`  
**Default:** `-1.0`  
Draw a radius around an existing zone for a NoBuild zone.

- If set to `-1` = not a NoBuild zone
- If set above `0` (like `1`) zone becomes NoBuild zone + value in meters on top of zone radius
- Must have at least value of 1 to cover full zone as no build!
- **Does NOT work with Polygon Zones!**

Players inside will get `nobuild` state (blocks deploy action).

[Video Guide: NoBuild Zones](https://www.youtube.com/watch?v=ulFQdnTbN74)

![NoBuild Zone Example](https://github.com/user-attachments/assets/2234e207-b7f5-4553-90a2-56c4d44a2c6d)

```json
"noBuildRadius": 400.0
```

---

### `DrawNoBuildShape`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Draw the no-build zone shape on maps.

```json
"DrawNoBuildShape": 1
```

---

## Player Behavior Settings

### `forceFirstPerson`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Forces player into first-person while inside the zone.
IMPORTANT NOTE: LB Masters Admin Tools - Admin Mode, will avoid forcing into First-Person!

```json
"forceFirstPerson": 0
```

---

### `NoLogOut`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Sets player state to `NoLogOut` (logging out in the zone will port the player to set position inside `NoLogOutTeleportPos`).

```json
"NoLogOut": 0
```

---

### `NoLogOutTeleportPos`
**Type:** `Array [X, Y, Z]`  
**Default:** `[0.0, 0.0, 0.0]`  
Teleport position for players logging out inside this zone.

```json
"NoLogOutTeleportPos": [4500.0, 0.0, 3000.0]
```

---

## Vehicle Restrictions

### `UsesDisallowedVehicles`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
If `1`, vehicles from `DisallowedVehicles` in `ItemRules.json` are blocked from entering the zone.

```json
"UsesDisallowedVehicles": 1
```

---

## Weapon Restrictions

### `allowedWeapons`
**Type:** `Strings Array`  

Only allow the weapons listed here in the zone you have set up. You can use the exact classname, base class, or—if there are color variants like M4A1_Green, just using "M4A1" will allow all variants.

```json
"allowedWeapons": 
[
"M4A1"
],
```

---

### `blacklistedWeapons`
**Type:** `Strings Array`  

Will blacklist only a classname or base class, similar to allowedWeapons, but in reverse (it blocks only the specified ones and allows all others).

```json
"blacklistedWeapons": 
[
"M4A1",
],
```

---

## Notification Settings

### `enableCustomMessages`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Toggles entry/exit notifications for this zone.

```json
"enableCustomMessages": 1
```

---

### `customTitle`
**Type:** `String`  
**Default:** `"New Zone"`  
Notification title when entering or leaving this zone.

```json
"customTitle": "[PVP] - Myshikno Zone!"
```

---

### `customMessageEnter` / `customMessageExit`
**Type:** `String`  
**Default:** `"You entered the New Zone!"` / `"You exited the New Zone!"`  
Custom text displayed when a player enters or exits the zone.

```json
"customMessageEnter": "This Zone is a No-Vehicle Zone!",
"customMessageExit": "You exited the Zone!"
```

---

### `customIcon`
**Type:** `String`  
**Default:** `"NinjinsPvPPvE/gui/guns.edds"`  
Path to the icon shown in the notification. Must reference a valid `.edds` inside an active mod.

```json
"customIcon": "NinjinsPvPPvE/gui/guns.edds"
```

---

### `notificationColor`
**Type:** `Integer`  
**Default:** `-16711936` (Green)  
Color in ARGB format for notifications.

**Color Calculator:** https://argb-int-calculator.netlify.app/

```json
"notificationColor": -16711936
```

---

## Zone Label Settings

### `ZonelabelOffsetX_Meters`
**Type:** `Float`  
**Default:** `0.0`  
X offset for zone label in meters.

```json
"ZonelabelOffsetX_Meters": 0.0
```

---

### `ZonelabelOffsetZ_Meters`
**Type:** `Float`  
**Default:** `0.0`  
Z offset for zone label in meters.

```json
"ZonelabelOffsetZ_Meters": 0.0
```

---

### `ZoneLabelColor`
**Type:** `Integer`  
**Default:** `-65536` (Red)  
Color of the zone label (ARGB format).

```json
"ZoneLabelColor": -65536
```

---

## Visibility Settings

### `Hide`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Hide zone from display on maps.

```json
"Hide": 0
```

---

### `HideWhenNested`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Hide zone when nested inside other zones.

```json
"HideWhenNested": 0
```
> THIS IS NO LONGER WORKING !!!
---

## Expansion Mod Integration

### `EnableExpansion3DMarker`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Enable 3D Expansion Marker.

```json
"EnableExpansion3DMarker": 0
```

**Mod Required:** [DayZ-Expansion-Navigation](https://steamcommunity.com/sharedfiles/filedetails/?id=2792984722)

---

### `OnlyAllowExpansion2DMarker`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Restrict to 2D Expansion Map marker only.

```json
"OnlyAllowExpansion2DMarker": 0
```

**Mod Required:** [DayZ-Expansion-Navigation](https://steamcommunity.com/sharedfiles/filedetails/?id=2792984722)

---

### `ExpansionMarkerName`
**Type:** `String`  
**Default:** `"DefaultZone"`  
Name of the Marker to show in Server Marker List.

> This setting can be set for each Zone.

```json
"ExpansionMarkerName": "Airdrop Zone"
```

**Mod Required:** [DayZ-Expansion-Navigation](https://steamcommunity.com/sharedfiles/filedetails/?id=2792984722)

---

### `Expansion3DIcon`
**Type:** `String`  
**Default:** `"Ambush"`  
Icon that should be used to show in Server Marker List (only allows Expansion Icons).

**Mod Required:** [DayZ-Expansion-Navigation](https://steamcommunity.com/sharedfiles/filedetails/?id=2792984722)

[Expansion Icon List](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-List-of-default-icon-names)

> This setting can be set for each Zone.

```json
"Expansion3DIcon": "Airdrop"
```

---

## Time and Schedule Settings

### `dayConfigs`
**Type:** `Array of DayConfig`  
**Default:** All days 0-24 hours  
Defines the time schedule for the zone for each day of the week.

Make sure Global PvP/PvE is correctly set in `Mainconfig.json `to fill the gaps between missing hours!

```json
"dayConfigs": [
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

## Dynamic Zone Spawn Settings

### `offsetMinMultiplier`
**Type:** `Float`  
**Default:** `0.0`  
Minimum multiplier for randomizing spawn location within a zone.

```json
"offsetMinMultiplier": 0.4
```

---

### `offsetMaxMultiplier`
**Type:** `Float`  
**Default:** `0.0`  
Maximum multiplier for randomizing spawn location within a zone.

```json
"offsetMaxMultiplier": 0.9
```

**How it works:**
These settings randomize the spawn location within a zone based on its radius, using percentages (where 1.0 means 100%).

For example, if a zone has a radius of 200 meters:
- 200 × 0.4 = 80 meters
- 200 × 0.9 = 180 meters

This means the center position of the zone will be randomly placed between 80 meters and 180 meters away from the item, wreck, event, or airdrop that spawned, closer to the edges of the zone rather than directly in the center.

This is especially useful for larger zones, making it harder for players to simply run straight to the middle to find the objective. Instead, they'll need to search around a bit more.

**Important:** `offsetMinMultiplier` should never be above `offsetMaxMultiplier`

---

## Dynamic Zone Defaults

The Zones.json file includes several default configurations for dynamic zones:

### `OldVanillaMi8`
Default settings for Old Vanilla Mi8 Carshsite zones.
```json
 "OldVanillaMi8": {
        "zoneMinHeight": 0.0,
        "zoneMaxHeight": 0.0,
        "ignoreHeightCheck": 0,
        "ZonelabelOffsetX_Meters": 0.0,
        "ZonelabelOffsetZ_Meters": 0.0,
        "ZoneLabelColor": -65536,
        "type": 1,
        "priority": 10,
        "NoLogOut": 0,
        "NoLogOutTeleportPos": [
            0.0,
            0.0,
            0.0
        ],
        "Hide": 0,
        "HideWhenNested": 0,
        "DrawNoBuildShape": 0,
        "enableCustomMessages": 1,
        "customTitle": "Old Mi8 Crash Zone",
        "customMessageEnter": "You entered the Old Mi8 crash zone!",
        "customMessageExit": "You exited the Old Mi8 crash zone!",
        "customIcon": "NinjinsPvPPvE/gui/helicopter.edds",
        "notificationColor": -6946561,
        "dayConfigs": [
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
        ],
        "zoneAlpha": 255,
        "zoneRed": 150,
        "zoneGreen": 0,
        "zoneBlue": 255,
        "forceFirstPerson": 1,
        "radius": 100.0,
        "offsetMinMultiplier": 0.0,
        "offsetMaxMultiplier": 0.0,
        "EnableExpansion3DMarker": 0,
        "OnlyAllowExpansion2DMarker": 0,
        "ExpansionMarkerName": "Custom Zone",
        "Expansion3DIcon": "Compass",
        "drawShape": 1,
        "drawStrikeZone": 0,
        "UsesDisallowedVehicles": 0
    },
```       
### `AirdropDefaults`
Default settings for airdrop zones.
```json
    "AirdropDefaults": {
        "zoneMinHeight": 0.0,
        "zoneMaxHeight": 0.0,
        "ignoreHeightCheck": 0,
        "ZonelabelOffsetX_Meters": 0.0,
        "ZonelabelOffsetZ_Meters": 0.0,
        "ZoneLabelColor": -65536,
        "type": 1,
        "priority": 10,
        "NoLogOut": 0,
        "NoLogOutTeleportPos": [
            0.0,
            0.0,
            0.0
        ],
        "Hide": 0,
        "HideWhenNested": 0,
        "DrawNoBuildShape": 0,
        "enableCustomMessages": 1,
        "customTitle": "Airdrop Zone",
        "customMessageEnter": "Entered Airdrop Zone",
        "customMessageExit": "Exited Airdrop Zone",
        "customIcon": "NinjinsPvPPvE/gui/airdrop.edds",
        "notificationColor": -65281,
        "dayConfigs": [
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
        ],
        "zoneAlpha": 255,
        "zoneRed": 255,
        "zoneGreen": 0,
        "zoneBlue": 255,
        "forceFirstPerson": 1,
        "radius": 100.0,
        "offsetMinMultiplier": 0.0,
        "offsetMaxMultiplier": 0.0,
        "EnableExpansion3DMarker": 0,
        "OnlyAllowExpansion2DMarker": 0,
        "ExpansionMarkerName": "Airdrop Zone",
        "Expansion3DIcon": "Airdrop",
        "drawShape": 1,
        "drawStrikeZone": 0,
        "UsesDisallowedVehicles": 0
    },
```

### `VanillaMi8Wreck`
Default settings for Mi8 helicopter wreck zones.
```json
    "VanillaMi8Wreck": {
        "zoneMinHeight": 0.0,
        "zoneMaxHeight": 0.0,
        "ignoreHeightCheck": 0,
        "ZonelabelOffsetX_Meters": 0.0,
        "ZonelabelOffsetZ_Meters": 0.0,
        "ZoneLabelColor": -65536,
        "type": 1,
        "priority": 10,
        "NoLogOut": 0,
        "NoLogOutTeleportPos": [
            0.0,
            0.0,
            0.0
        ],
        "Hide": 0,
        "HideWhenNested": 0,
        "DrawNoBuildShape": 0,
        "enableCustomMessages": 1,
        "customTitle": "Mi8 Crash Zone",
        "customMessageEnter": "You entered the Mi8 crash zone!",
        "customMessageExit": "You exited the Mi8 crash zone!",
        "customIcon": "NinjinsPvPPvE/gui/helicopter.edds",
        "notificationColor": -65536,
        "dayConfigs": [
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
        ],
        "zoneAlpha": 255,
        "zoneRed": 255,
        "zoneGreen": 0,
        "zoneBlue": 0,
        "forceFirstPerson": 1,
        "radius": 100.0,
        "offsetMinMultiplier": 0.0,
        "offsetMaxMultiplier": 0.0,
        "EnableExpansion3DMarker": 0,
        "OnlyAllowExpansion2DMarker": 0,
        "ExpansionMarkerName": "Mi8 Zone",
        "Expansion3DIcon": "Helicopter",
        "drawShape": 1,
        "drawStrikeZone": 0,
        "UsesDisallowedVehicles": 0
    },
```

### `VanillaUH1YWreck`
Default settings for UH1Y helicopter wreck zones.
```json
    "VanillaUH1YWreck": {
        "zoneMinHeight": 0.0,
        "zoneMaxHeight": 0.0,
        "ignoreHeightCheck": 0,
        "ZonelabelOffsetX_Meters": 0.0,
        "ZonelabelOffsetZ_Meters": 0.0,
        "ZoneLabelColor": -65536,
        "type": 1,
        "priority": 10,
        "NoLogOut": 0,
        "NoLogOutTeleportPos": [
            0.0,
            0.0,
            0.0
        ],
        "Hide": 0,
        "HideWhenNested": 0,
        "DrawNoBuildShape": 0,
        "enableCustomMessages": 1,
        "customTitle": "UH1Y Crash Zone",
        "customMessageEnter": "You entered the UH1Y crash zone!",
        "customMessageExit": "You exited the UH1Y crash zone!",
        "customIcon": "NinjinsPvPPvE/gui/helicopter.edds",
        "notificationColor": -16711936,
        "dayConfigs": [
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
        ],
        "zoneAlpha": 255,
        "zoneRed": 0,
        "zoneGreen": 255,
        "zoneBlue": 0,
        "forceFirstPerson": 1,
        "radius": 100.0,
        "offsetMinMultiplier": 0.0,
        "offsetMaxMultiplier": 0.0,
        "EnableExpansion3DMarker": 0,
        "OnlyAllowExpansion2DMarker": 0,
        "ExpansionMarkerName": "UH1Y Zone",
        "Expansion3DIcon": "Helicopter",
        "drawShape": 1,
        "drawStrikeZone": 0,
        "UsesDisallowedVehicles": 0
    },
```

### `ContaminatedZoneDefaults`
Default settings for contaminated area zones.
```json
    "ContaminatedZoneDefaults": {
        "zoneMinHeight": 0.0,
        "zoneMaxHeight": 0.0,
        "ignoreHeightCheck": 0,
        "ZonelabelOffsetX_Meters": 0.0,
        "ZonelabelOffsetZ_Meters": 0.0,
        "ZoneLabelColor": -65536,
        "type": 1,
        "priority": 10,
        "NoLogOut": 0,
        "NoLogOutTeleportPos": [
            0.0,
            0.0,
            0.0
        ],
        "Hide": 0,
        "HideWhenNested": 0,
        "DrawNoBuildShape": 0,
        "enableCustomMessages": 1,
        "customTitle": "Contaminated Zone",
        "customMessageEnter": "You have entered a contaminated PvP zone!",
        "customMessageExit": "You have exited the contaminated PvP zone!",
        "customIcon": "NinjinsPvPPvE/gui/gas.edds",
        "notificationColor": -12517568,
        "dayConfigs": [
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
        ],
        "zoneAlpha": 255,
        "zoneRed": 64,
        "zoneGreen": 255,
        "zoneBlue": 64,
        "forceFirstPerson": 1,
        "radius": 120.0,
        "offsetMinMultiplier": 0.0,
        "offsetMaxMultiplier": 0.0,
        "EnableExpansion3DMarker": 0,
        "OnlyAllowExpansion2DMarker": 0,
        "ExpansionMarkerName": "Contaminated Area",
        "Expansion3DIcon": "Gas Mask",
        "drawShape": 1,
        "drawStrikeZone": 0,
        "UsesDisallowedVehicles": 0
    },
```

### `FlagZoneDefaults`
Default settings for territory flag zones.
```json
    "FlagZoneDefaults": {
        "zoneMinHeight": 0.0,
        "zoneMaxHeight": 0.0,
        "ignoreHeightCheck": 0,
        "ZonelabelOffsetX_Meters": 0.0,
        "ZonelabelOffsetZ_Meters": 0.0,
        "ZoneLabelColor": -65536,
        "type": 4,
        "priority": 10,
        "NoLogOut": 0,
        "NoLogOutTeleportPos": [
            0.0,
            0.0,
            0.0
        ],
        "Hide": 1,
        "HideWhenNested": 0,
        "DrawNoBuildShape": 0,
        "enableCustomMessages": 0,
        "customTitle": "Territory Flag Zone",
        "customMessageEnter": "You have entered a territory flag RAID zone!",
        "customMessageExit": "You have left the territory flag RAID zone!",
        "customIcon": "NinjinsPvPPvE/gui/flag.edds",
        "notificationColor": -23296,
        "dayConfigs": [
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
        ],
        "zoneAlpha": 255,
        "zoneRed": 255,
        "zoneGreen": 165,
        "zoneBlue": 0,
        "forceFirstPerson": 1,
        "radius": 100.0,
        "offsetMinMultiplier": 0.0,
        "offsetMaxMultiplier": 0.0,
        "EnableExpansion3DMarker": 0,
        "OnlyAllowExpansion2DMarker": 0,
        "ExpansionMarkerName": "Territory Flag Zone",
        "Expansion3DIcon": "Flag",
        "drawShape": 1,
        "drawStrikeZone": 0,
        "UsesDisallowedVehicles": 0
    }
```

---

### `AnimatedDynamicHelicoptersMI8`
Default settings for AnimatedDynamicHelicopters zones.
```json
      "AnimatedDynamicHelicoptersMI8": {
        "zoneMinHeight": 0.0,
        "zoneMaxHeight": 0.0,
        "ignoreHeightCheck": 0,
        "ZonelabelOffsetX_Meters": 0.0,
        "ZonelabelOffsetZ_Meters": 0.0,
        "ZoneLabelColor": -65536,
        "type": 1,
        "priority": 10,
        "NoLogOut": 0,
        "NoLogOutTeleportPos": [
            0.0,
            0.0,
            0.0
        ],
        "Hide": 0,
        "HideWhenNested": 0,
        "DrawNoBuildShape": 0,
        "enableCustomMessages": 1,
        "customTitle": "Animated MI8 Crash Zone",
        "customMessageEnter": "You entered the Animated MI8 crash zone!",
        "customMessageExit": "You exited the Animated MI8 crash zone!",
        "customIcon": "NinjinsPvPPvE/gui/helicopter.edds",
        "notificationColor": -39886,
        "dayConfigs": [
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
        ],
        "zoneAlpha": 255,
        "zoneRed": 255,
        "zoneGreen": 100,
        "zoneBlue": 50,
        "forceFirstPerson": 1,
        "radius": 100.0,
        "offsetMinMultiplier": 0.0,
        "offsetMaxMultiplier": 0.0,
        "EnableExpansion3DMarker": 0,
        "OnlyAllowExpansion2DMarker": 0,
        "ExpansionMarkerName": "Animated MI8 Zone",
        "Expansion3DIcon": "Helicopter",
        "drawShape": 1,
        "drawStrikeZone": 0,
        "UsesDisallowedVehicles": 0,
        "allowedWeapons": [],
        "blacklistedWeapons": []
    },
```

---

### `AnimatedDynamicHelicoptersUH1`
Default settings for AnimatedDynamicHelicopters zones.
```json
    "AnimatedDynamicHelicoptersUH1": {
        "zoneMinHeight": 0.0,
        "zoneMaxHeight": 0.0,
        "ignoreHeightCheck": 0,
        "ZonelabelOffsetX_Meters": 0.0,
        "ZonelabelOffsetZ_Meters": 0.0,
        "ZoneLabelColor": -65536,
        "type": 1,
        "priority": 10,
        "NoLogOut": 0,
        "NoLogOutTeleportPos": [
            0.0,
            0.0,
            0.0
        ],
        "Hide": 0,
        "HideWhenNested": 0,
        "DrawNoBuildShape": 0,
        "enableCustomMessages": 1,
        "customTitle": "Animated UH1 Crash Zone",
        "customMessageEnter": "You entered the Animated UH1 crash zone!",
        "customMessageExit": "You exited the Animated UH1 crash zone!",
        "customIcon": "NinjinsPvPPvE/gui/helicopter.edds",
        "notificationColor": -10158286,
        "dayConfigs": [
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
        ],
        "zoneAlpha": 255,
        "zoneRed": 100,
        "zoneGreen": 255,
        "zoneBlue": 50,
        "forceFirstPerson": 1,
        "radius": 100.0,
        "offsetMinMultiplier": 0.0,
        "offsetMaxMultiplier": 0.0,
        "EnableExpansion3DMarker": 0,
        "OnlyAllowExpansion2DMarker": 0,
        "ExpansionMarkerName": "Animated UH1 Zone",
        "Expansion3DIcon": "Helicopter",
        "drawShape": 1,
        "drawStrikeZone": 0,
        "UsesDisallowedVehicles": 0,
        "allowedWeapons": [],
        "blacklistedWeapons": []
    }
```

---

## Complete Zone Examples

### Circle Zone Example
```json
{
    "name": "[PVP] - Myshikno",
    "displayName": " ",
    "ZonelabelOffsetX_Meters": 0.0,
    "ZonelabelOffsetZ_Meters": 0.0,
    "ZoneLabelColor": -65536,
    "type": 1,
    "priority": 10,
    "NoLogOut": 0,
    "NoLogOutTeleportPos": [0.0, 0.0, 0.0],
    "Hide": 0,
    "HideWhenNested": 0,
    "enableCustomMessages": 1,
    "customTitle": "[PVP] - Myshikno Zone!",
    "customMessageEnter": "This Zone is a No-Vehicle Zone!",
    "customMessageExit": "You exited the Zone!",
    "customIcon": "NinjinsPvPPvE/gui/guns.edds",
    "notificationColor": -16711936,
    "dayConfigs": [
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
    ],
    "zoneAlpha": 255,
    "zoneRed": 255,
    "zoneGreen": 0,
    "zoneBlue": 0,
    "forceFirstPerson": 0,
    "UsesDisallowedVehicles": 1,
    "shape": 0,
    "drawShape": 1,
    "drawStrikeZone": 0,
    "radius": 200.0,
    "noBuildRadius": 400.0,
    "DrawNoBuildShape": 1,
    "EnableExpansion3DMarker": 0,
    "OnlyAllowExpansion2DMarker": 0,
    "ExpansionMarkerName": "DefaultZone",
    "Expansion3DIcon": "Ambush",
    "center": [1166.96, 185.34, 7235.36],
    "ignoreHeightCheck": 0,
    "zoneMinHeight": 0.0,
    "zoneMaxHeight": 0.0,
    "vertices": []
}
```

---

### Polygon Zone Example
```json
{
    "name": "[PVP] - VisualPolygon1",
    "displayName": " ",
    "ZonelabelOffsetX_Meters": 0.0,
    "ZonelabelOffsetZ_Meters": 0.0,
    "ZoneLabelColor": -65536,
    "type": 1,
    "priority": 10,
    "NoLogOut": 1,
    "NoLogOutTeleportPos": [0.0, 0.0, 0.0],
    "Hide": 0,
    "HideWhenNested": 0,
    "enableCustomMessages": 1,
    "customTitle": "[PVP] - VisualPolygon1 Zone!",
    "customMessageEnter": "This Zone is a No-Vehicle Zone!",
    "customMessageExit": "You exited the Zone!",
    "customIcon": "NinjinsPvPPvE/gui/guns.edds",
    "notificationColor": -16711936,
    "dayConfigs": [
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
    ],
    "zoneAlpha": 255,
    "zoneRed": 255,
    "zoneGreen": 0,
    "zoneBlue": 0,
    "forceFirstPerson": 1,
    "UsesDisallowedVehicles": 0,
    "shape": 1,
    "drawShape": 1,
    "drawStrikeZone": 0,
    "radius": 0.0,
    "noBuildRadius": 0.0,
    "DrawNoBuildShape": 1,
    "EnableExpansion3DMarker": 0,
    "OnlyAllowExpansion2DMarker": 0,
    "ExpansionMarkerName": "DefaultZone",
    "Expansion3DIcon": "Ambush",
    "center": [0.0, 0.0, 0.0],
    "ignoreHeightCheck": 0,
    "zoneMinHeight": 0.0,
    "zoneMaxHeight": 0.0,
    "vertices": [
        [4000.0, 0.0, 4000.0],
        [4200.0, 0.0, 4000.0],
        [4200.0, 0.0, 4200.0],
        [4000.0, 0.0, 4200.0]
    ]
}
```

---

## Notes

- **NoBuild Zones**: Only work with Circle zones, not Polygon zones
- **Zone Priority**: Higher numbers override lower numbers when zones overlap
- **Height Checks**: Use `ignoreHeightCheck` to make zones apply at all heights
- **Dynamic Zones**: Automatically created for events like airdrops and helicopter crashes
- **Discord Guide for Dynamic Zones how they work and update settings**: https://discord.com/channels/942804740767625277/1368960355111538819
- **Time Zones**: All zones use server time, not local player time

---

## Helpful Resources

### Color Tools
- **ARGB Color Calculator**: https://argb-int-calculator.netlify.app/
- **HTML Color Picker**: https://htmlcolorcodes.com/color-picker/

### Video Guides
- **Zone Priority**: https://youtu.be/HzVDzzAMOQ4 (old but still same)
- **NoBuild Zones**: https://youtu.be/ulFQdnTbN74

### Expansion Mod
- **Icon List**: https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-List-of-default-icon-names

### Zone Types
- **PvP Zones**: `type: 1` - Full combat allowed
- **PvE Zones**: `type: 2` - No player damage
- **Safe Zones**: `type: 5` - No damage, safe area
- **Raid Zones**: `type: 4` - Special raiding mechanics
- **Visual Zones**: `type: 3` - Display only, no effects

#### Zone Not Visible
- Check `Hide` is set to `0`
- Verify `drawShape` is set to `1`
- Check zone color values are valid (0-255) and not transparent

#### Custom Messages Not Showing
- Set `enableCustomMessages` to `1`
- Verify message text is not empty

#### Zone Behavior Issues
- Verify `type` parameter matches desired zone behavior
- Check `priority` is appropriate for your use case
- Ensure `radius` is reasonable for the area
- Ensure `name` is unique, see [FAQ](https://github.com/Ninjin89/ninjinspvppvewiki/wiki/FAQ#exit-countdown-notification-is-stuck)

### Debug Steps

1. **Check Server Logs** - Look for zone creation messages
2. **Verify Configuration** - Double-check JSON syntax

---