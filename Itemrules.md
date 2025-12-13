# ItemRules Configuration Documentation

This document provides comprehensive documentation for all ItemRules settings available in the ItemRules.c file with JSON examples.

## Overview

ItemRules.json controls various item-related behaviors, restrictions, and zone interactions in the NinjinsPvPPvE mod. This configuration file allows fine-tuning of item damage, deployment restrictions, vehicle usage, and dynamic zone creation.

---

## Item Damage Settings

### `CantBeDamagedOnGround`
**Type:** `Array of String`  
**Default:** `[]`  
Prevents listed items from being damaged while on the ground. Useful for items that should not be shootable or destroyed when dropped.

```json
"CantBeDamagedOnGround": []
```

---

### `CantBeDamagedInPvE`
**Type:** `Array of String`  
**Default:** `[]`  
List of items that cannot be damaged in PvE zones or by players with PvE status.

**Configurable via:**
- `BlockItemDamageStateorZones` in MainConfig to make checks on player state or zone and item position
- Admin Menu > General

```json
"CantBeDamagedInPvE": []
```

---

### `CantBeDamagedInPvP`
**Type:** `Array of String`  
**Default:** `[]`  
List of items that cannot be damaged in PvP zones or by players with PvP status.

**Configurable via:**
- `BlockItemDamageStateorZones` in MainConfig
- Admin Menu > General

```json
"CantBeDamagedInPvP": []
```

---

## Zone-Specific Item Lists

### `SZItemWhiteList`
**Type:** `Array of String`  
**Default:** `[]`  
List of item classnames allowed to be deployed inside Safe Zones.

```json
"SZItemWhiteList": []
```

---

### `NBItemWhiteList`
**Type:** `Array of String`  
**Default:** `[]`  
List of item classnames allowed to be deployed inside NoBuild zones.

```json
"NBItemWhiteList": []
```

---

## Vehicle Restrictions

### `DisallowedVehicles`
**Type:** `Array of String`  
**Default:** `["Transport", "ExpansionHelicopterScript", "RFFSHeli_base", "CarScript"]`  
Defines vehicle classes that are **not allowed** in zones using `UsesDisallowedVehicles` in ItemRules.

```json
"DisallowedVehicles": [
    "Transport",
    "ExpansionHelicopterScript",
    "RFFSHeli_base",
    "CarScript"
]
```

---

## Grenade and Explosive Settings

### `BypassZoneChecksGrenades`
**Type:** `Array of String`  
**Default:** `["DLT_Paintball_Grenade_Ammo", "DLT_Paintball_Grenade_Ammo_Small", "DLT_Paintball_Grenade_Pink", "DLT_Paintball_Grenade_Green", "DLT_Paintball_Grenade_Orange", "DLT_Paintball_Grenade_Blue", "DLT_Paintball_GrenadeSmall_Pink", "DLT_Paintball_GrenadeSmall_Blue", "DLT_Paintball_GrenadeSmall_Orange", "DLT_Paintball_GrenadeSmall_Green"]`  
Grenades listed here **bypass PvP/PvE/Raid zone restrictions**, allowing usage regardless of zone rules.

```json
"BypassZoneChecksGrenades": [
    "DLT_Paintball_Grenade_Ammo",
    "DLT_Paintball_Grenade_Ammo_Small",
    "DLT_Paintball_Grenade_Pink",
    "DLT_Paintball_Grenade_Green",
    "DLT_Paintball_Grenade_Orange",
    "DLT_Paintball_Grenade_Blue",
    "DLT_Paintball_GrenadeSmall_Pink",
    "DLT_Paintball_GrenadeSmall_Blue",
    "DLT_Paintball_GrenadeSmall_Orange",
    "DLT_Paintball_GrenadeSmall_Green"
]
```

---

### `PvEBlockedExplosivesDamage`
**Type:** `Array of String`  
**Default:** `["ExplosivesBase", "Ammo_40mm_Base", "Expansion_C4_Explosion", "Expansion_RPG_Explosion", "Expansion_LAW_Explosion", "Land_FuelStation_Feed", "Land_FuelStation_Feed_Enoch", "Expansion_M203", "LargeGasCanister", "M67Grenade"]`  
Blocks explosive-type damage from the listed classnames while in PvE zones. Supports classnames and baseclasses.

```json
"PvEBlockedExplosivesDamage": [
    "ExplosivesBase",
    "Ammo_40mm_Base",
    "Expansion_C4_Explosion",
    "Expansion_RPG_Explosion",
    "Expansion_LAW_Explosion",
    "Land_FuelStation_Feed",
    "Land_FuelStation_Feed_Enoch",
    "Expansion_M203",
    "LargeGasCanister",
    "M67Grenade"
]
```

---

## Item Deployment Restrictions

### `BlockDeployIfPlayerInPvEState`
**Type:** `Array of String`  
**Default:** `[]`  
Prevents deploying listed items when the player is in a **PvE state**.

```json
"BlockDeployIfPlayerInPvEState": []
```

---

### `BlockDeployIfPlayerInPvPState`
**Type:** `Array of String`  
**Default:** `[]`  
Prevents deploying listed items when the player is in a **PvP state**.

```json
"BlockDeployIfPlayerInPvPState": []
```

---

### `BlockDeployIfPlayerInRaidState`
**Type:** `Array of String`  
**Default:** `[]`  
Prevents deploying listed items when the player is in a **Raid state**.

```json
"BlockDeployIfPlayerInRaidState": []
```

> ⚠️ **Note:** These checks are based on **player state**, not zone location. If Global PvP is active, restrictions apply globally unless zone-specific logic is added later.

---

## Animal Protection Settings

### `CantBeDamagedAnimalsinPvE`
**Type:** `Array of String`  
**Default:** `[]`  
Prevents damage to listed animal classes inside PvE zones. Requires the NinjinsPvPPvE-Animal Mod.

**Mod Required:** [NinjinsPvPPvE-Animal](https://steamcommunity.com/sharedfiles/filedetails/?id=3440985685)

```json
"CantBeDamagedAnimalsinPvE": []
```

**Example with common animals:**
```json
"CantBeDamagedAnimalsinPvE": [
    "Animal_Cat",
    "Animal_Horse", 
    "Doggo"
]
```

---

## Ammo Type Settings

### `AllowedAmmoInPvEState`
**Type:** `Array of String`  
**Default:** `[]`  
Defines which ammo types are allowed for use in **PvE zones**. Useful for non-lethal projectiles like paintball ammo.

```json
"AllowedAmmoInPvEState": []
```

---

### `AllowedAmmoInPaintBallState`
**Type:** `Array of String`  
**Default:** `["DLT_Bullet_Paintball_Orange", "DLT_Bullet_Paintball_Blue", "DLT_Bullet_Paintball_Green", "DLT_Bullet_Paintball_Pink"]`  
Paintball-compatible ammo types allowed if both players are in the Paintball state.

```json
"AllowedAmmoInPaintBallState": [
    "DLT_Bullet_Paintball_Orange",
    "DLT_Bullet_Paintball_Blue",
    "DLT_Bullet_Paintball_Green",
    "DLT_Bullet_Paintball_Pink"
]
```

---

## Trap Settings

### `AllowedTrapsInPvE`
**Type:** `Array of String`  
**Default:** `[]`  
Traps can now be allowed in PvE zones.

List of trap classnames that are allowed to be deployed and function in PvE zones. Traps not in this list will be blocked in PvE zones.

```json
"AllowedTrapsInPvE": []
```

**Example with common traps:**
```json
"AllowedTrapsInPvE": [
    "BearTrap",
    "TripwireTrap",
    "LandMineTrap"
]
```

---

## Dynamic Zone Creation

### `CreateZoneWhenItemSpawned`
**Type:** `Map<String, DynamicZones>`  
**Default:** `{}`  
Creates a temporary zone around an item when it's spawned to the ground. The item must be on the ground and not inside a container.

**DynamicZones Properties:**
- `zoneMinHeight` (Float): Minimum height for the zone
- `zoneMaxHeight` (Float): Maximum height for the zone
- `ignoreHeightCheck` (Integer): Whether to ignore height checks (0/1)
- `ZonelabelOffsetX_Meters` (Float): X offset for zone label in meters
- `ZonelabelOffsetZ_Meters` (Float): Z offset for zone label in meters
- `ZoneLabelColor` (Integer): Color of the zone label (ARGB format)
- `type` (Integer): Zone type (1 = PvP, 2 = PvE, 3 = Raid, 4 = Safe Zone)
- `priority` (Integer): Zone priority (higher numbers = higher priority)
- `NoLogOut` (Integer): Prevents logout in zone (0/1)
- `NoLogOutTeleportPos` (Array of Float): Teleport position when logging out
- `Hide` (Integer): Hide zone from display (0/1)
- `HideWhenNested` (Integer): Hide when nested in other zones (0/1)
- `DrawNoBuildShape` (Integer): Draw no-build shape (0/1)
- `enableCustomMessages` (Integer): Enable custom messages (0/1)
- `customTitle` (String): Custom zone title
- `customMessageEnter` (String): Message when entering zone
- `customMessageExit` (String): Message when exiting zone
- `customIcon` (String): Custom icon for the zone
- `notificationColor` (Integer): Color for notifications (ARGB format)
- `dayConfigs` (Array of DayConfig): Time schedule for the zone
- `zoneAlpha` (Integer): Zone transparency (0-255)
- `zoneRed` (Integer): Zone red color component (0-255)
- `zoneGreen` (Integer): Zone green color component (0-255)
- `zoneBlue` (Integer): Zone blue color component (0-255)
- `forceFirstPerson` (Integer): Force first-person view (0/1)
- `radius` (Float): Zone radius in meters
- `offsetMinMultiplier` (Float): Minimum offset multiplier
- `offsetMaxMultiplier` (Float): Maximum offset multiplier
- `EnableExpansion3DMarker` (Integer): Enable Expansion 3D marker (0/1)
- `OnlyAllowExpansion2DMarker` (Integer): Only allow Expansion 2D marker (0/1)
- `ExpansionMarkerName` (String): Name for Expansion marker
- `Expansion3DIcon` (String): Icon for Expansion 3D marker
- `drawShape` (Integer): Draw zone shape (0/1)
- `drawStrikeZone` (Integer): Draw strike zone (0/1)
- `UsesDisallowedVehicles` (Integer): Use disallowed vehicles list (0/1)

**Example:**
```json
   "CreateZoneWhenItemSpawned": {
        "Ninjin_EventItem1": {
            "zoneMinHeight": 0.0,
            "zoneMaxHeight": 0.0,
            "ignoreHeightCheck": 0,
            "ZonelabelOffsetX_Meters": 0.0,
            "ZonelabelOffsetZ_Meters": 0.0,
            "ZoneLabelColor": -256,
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
            "customTitle": " ",
            "customMessageEnter": "You entered an Item-based Zone!",
            "customMessageExit": "You exited the Item-based Zone!",
            "customIcon": "Helicopter",
            "notificationColor": -256,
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
            "radius": 250.0,
            "offsetMinMultiplier": 0.0,
            "offsetMaxMultiplier": 0.0,
            "EnableExpansion3DMarker": 1,
            "OnlyAllowExpansion2DMarker": 0,
            "ExpansionMarkerName": "Helicopter Crash",
            "Expansion3DIcon": "Helicopter",
            "drawShape": 1,
            "drawStrikeZone": 1,
            "UsesDisallowedVehicles": 0,
            "allowedWeapons": [],
            "blacklistedWeapons": []
        }
    }
```


### CreateZoneWhenZombieSpawned

```json
{
    "CreateZoneWhenZombieSpawned": {
        "ZombieBase": {
            "zoneMinHeight": 0.0,
            "zoneMaxHeight": 0.0,
            "ignoreHeightCheck": 0.0,
            "ZonelabelOffsetX_Meters": 0.0,
            "ZonelabelOffsetZ_Meters": 0.0,
            "ZoneLabelColor": -65536,
            "type": 1,
            "priority": 10,
            "NoLogOut": false,
            "NoLogOutTeleportPos": "0 0 0",
            "Hide": false,
            "HideWhenNested": false,
            "DrawNoBuildShape": false,
            "enableCustomMessages": true,
            "customTitle": "Zombie Zone",
            "customMessageEnter": "You entered a zombie zone!",
            "customMessageExit": "You left the zombie zone.",
            "customIcon": "NinjinsPvPPvE/gui/zombie.edds",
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
            "forceFirstPerson": true,
            "radius": 50.0,
            "offsetMinMultiplier": 0.0,
            "offsetMaxMultiplier": 0.0,
            "EnableExpansion3DMarker": false,
            "OnlyAllowExpansion2DMarker": false,
            "ExpansionMarkerName": "",
            "Expansion3DIcon": "",
            "drawShape": true,
            "drawStrikeZone": false,
            "UsesDisallowedVehicles": false,
            "allowedWeapons": [],
            "blacklistedWeapons": []
        },
        "ZombieMummy": {
            "zoneMinHeight": 0.0,
            "zoneMaxHeight": 0.0,
            "ignoreHeightCheck": 0.0,
            "ZonelabelOffsetX_Meters": 0.0,
            "ZonelabelOffsetZ_Meters": 0.0,
            "ZoneLabelColor": -65536,
            "type": 2,
            "priority": 15,
            "NoLogOut": false,
            "NoLogOutTeleportPos": [
                0.0,
                0.0,
                0.0
            ],
            "Hide": false,
            "HideWhenNested": false,
            "DrawNoBuildShape": false,
            "enableCustomMessages": true,
            "customTitle": "Mummy PvE Zone",
            "customMessageEnter": "Entered Mummy PvE Zone - Safe from PvP!",
            "customMessageExit": "Left Mummy PvE Zone",
            "customIcon": "NinjinsPvPPvE/gui/alarm.edds",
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
            "zoneAlpha": 200,
            "zoneRed": 0,
            "zoneGreen": 255,
            "zoneBlue": 0,
            "forceFirstPerson": true,
            "radius": 75.0,
            "offsetMinMultiplier": 0.0,
            "offsetMaxMultiplier": 0.0,
            "EnableExpansion3DMarker": false,
            "OnlyAllowExpansion2DMarker": false,
            "ExpansionMarkerName": "",
            "Expansion3DIcon": "",
            "drawShape": true,
            "drawStrikeZone": false,
            "UsesDisallowedVehicles": true,
            "allowedWeapons": [],
            "blacklistedWeapons": []
        }
    }
}
```

---

## Notes

- Items must be on the ground to trigger zone creation via `CreateZoneWhenItemSpawned`
- Use the dynamic zone creation feature carefully to avoid abuse through item persistence after server restarts
- All arrays are initialized as empty arrays if not present in the configuration
- The system automatically creates necessary directories if they don't exist
- Configuration changes require server restart to take effect

---

## Helpful Resources

### Mod Dependencies
- **Paintball**: **Mod Required:** [Delta Paintball](https://steamcommunity.com/sharedfiles/filedetails/?id=3447867663)
- **Animal Protection**: **Mod Required:** [NinjinsPvPPvE-Animal](https://steamcommunity.com/sharedfiles/filedetails/?id=3440985685)

### Common Item Classnames
- **Explosives**: `ExplosivesBase`, `M67Grenade`, `LargeGasCanister`
- **Vehicles**: `Transport`, `CarScript`, `ExpansionHelicopterScript`
- **Paintball**: `DLT_Bullet_Paintball_*`, `DLT_Paintball_Grenade_*`
- **Animals**: `Animal_Cat`, `Animal_Horse`, `Doggo`

### Color Values
- Use ARGB format for color values (e.g., `-256` for red)
- Color Calculator: https://argb-int-calculator.netlify.app/