# Event Items Guide

> **Create dynamic zones using invisible, non-interactive items for events and special areas**

**[VIDEO GUIDE](https://www.youtube.com/watch?v=SB7hTppCs3Y)**

---

## Table of Contents

- [Overview](#overview)
- [Event Item Properties](#event-item-properties)
- [Configuration](#configuration)
- [Setup Instructions](#setup-instructions)
- [Examples](#examples)
- [Troubleshooting](#troubleshooting)

---

## Overview

Event Items are special invisible items (`Ninjin_EventItem1` through `Ninjin_EventItem10`) that can be used to create dynamic zones when spawned. These items are perfect for creating temporary event areas, special zones, or any area that needs to be defined by an item's location.

### Key Features

- **Invisible** - Players cannot see the items
- **Non-interactive** - Cannot be picked up, attached, or destroyed
- **Zone Creation** - Automatically creates zones when spawned
- **Configurable** - Full control over zone properties and behavior

---

## Event Item Properties

| Property | Value | Description |
|----------|-------|-------------|
| **Visibility** | Invisible | Items are completely invisible to players |
| **Interaction** | Disabled | Cannot be picked up, attached, or destroyed |
| **Zone Creation** | Automatic | Creates zones when `EnableItemSpawnZoneCreation` is enabled |
| **Available Items** | 10 variants | `Ninjin_EventItem1` through `Ninjin_EventItem10` |

---

## Configuration

### MainConfig.json Settings

```json
{
    "EnableItemSpawnZoneCreation": 1
}
```

> **⚠️ Important:** Items must be on the ground to trigger zone creation. Set `EnableItemSpawnZoneCreation` to `1` in MainConfig.json.

### ItemRules.json Configuration

Add your event item configuration to the `CreateZoneWhenItemSpawned` section:

```json
{
    "CreateZoneWhenItemSpawned": {
        "Ninjin_EventItem1": {
            "zoneMinHeight": 0.0,
            "zoneMaxHeight": 0.0,
            "ignoreHeightCheck": 0,
            "ZonelabelOffsetX_Meters": 0.0,
            "ZonelabelOffsetZ_Meters": 0.0,
            "ZoneLabelColor": -256,
            "type": 1,
            "priority": 5,
            "NoLogOut": 0,
            "NoLogOutTeleportPos": [0.0, 0.0, 0.0],
            "Hide": 0,
            "HideWhenNested": 1,
            "DrawNoBuildShape": 0,
            "enableCustomMessages": 0,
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
            "ExpansionMarkerName": "",
            "Expansion3DIcon": "",
            "drawShape": 1,
            "drawStrikeZone": 1,
            "UsesDisallowedVehicles": 0
        }
    }
}
```

---

## 🚀 Setup Instructions

### Step 1: Enable Item Spawn Zone Creation

1. Open `MainConfig.json`
2. Set `"EnableItemSpawnZoneCreation": 1`

### Step 2: Configure Event Items

1. Open `ItemRules.json`
2. Add your event item configuration to `CreateZoneWhenItemSpawned`
3. Use the provided template above as a starting point

### Step 3: Add Items to cfgeventgroups.xml

```xml
<child type="Ninjin_EventItem1" deloot="0" lootmax="3" lootmin="1" x="-6.915" z="-10.795" a="36.096" y="-150.265"/>
```

### Step 4: Test Your Configuration

1. Restart your server
2. Check that the zone is created when the item spawns
3. Verify zone properties work as expected

---

## 📝 Examples

### Example 1: Basic Event Zone

```json
"Ninjin_EventItem1": {
    "zoneMinHeight": 0.0,
    "zoneMaxHeight": 0.0,
    "ignoreHeightCheck": 0,
    "ZonelabelOffsetX_Meters": 0.0,
    "ZonelabelOffsetZ_Meters": 0.0,
    "ZoneLabelColor": -256,
    "type": 1,
    "priority": 5,
    "NoLogOut": 0,
    "NoLogOutTeleportPos": [0.0, 0.0, 0.0],
    "Hide": 0,
    "HideWhenNested": 1,
    "DrawNoBuildShape": 0,
    "enableCustomMessages": 1,
    "customTitle": "Event Zone",
    "customMessageEnter": "Welcome to the Event Zone!",
    "customMessageExit": "Thanks for participating!",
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
    "radius": 100.0,
    "offsetMinMultiplier": 0.0,
    "offsetMaxMultiplier": 0.0,
    "EnableExpansion3DMarker": 1,
    "OnlyAllowExpansion2DMarker": 0,
    "ExpansionMarkerName": "",
    "Expansion3DIcon": "",
    "drawShape": 1,
    "drawStrikeZone": 1,
    "UsesDisallowedVehicles": 0
}
```

### Example 2: PvP Event Zone

```json
"Ninjin_EventItem2": {
    "zoneMinHeight": 0.0,
    "zoneMaxHeight": 0.0,
    "ignoreHeightCheck": 0,
    "ZonelabelOffsetX_Meters": 0.0,
    "ZonelabelOffsetZ_Meters": 0.0,
    "ZoneLabelColor": -65536,
    "type": 2,
    "priority": 10,
    "NoLogOut": 0,
    "NoLogOutTeleportPos": [0.0, 0.0, 0.0],
    "Hide": 0,
    "HideWhenNested": 1,
    "DrawNoBuildShape": 0,
    "enableCustomMessages": 1,
    "customTitle": "PvP Event Zone",
    "customMessageEnter": "PvP Event Active! Fight!",
    "customMessageExit": "Event ended, PvP disabled",
    "customIcon": "Skull",
    "notificationColor": -65536,
    "dayConfigs": [
        {
            "dayName": "Saturday",
            "startHour": 18,
            "endHour": 22
        },
        {
            "dayName": "Sunday",
            "startHour": 18,
            "endHour": 22
        }
    ],
    "zoneAlpha": 200,
    "zoneRed": 255,
    "zoneGreen": 0,
    "zoneBlue": 0,
    "forceFirstPerson": 1,
    "radius": 150.0,
    "offsetMinMultiplier": 0.0,
    "offsetMaxMultiplier": 0.0,
    "EnableExpansion3DMarker": 1,
    "OnlyAllowExpansion2DMarker": 0,
    "ExpansionMarkerName": "PvP Event",
    "Expansion3DIcon": "Skull",
    "drawShape": 1,
    "drawStrikeZone": 1,
    "UsesDisallowedVehicles": 0
}
```

### Example 3: Safe Zone Event

```json
"Ninjin_EventItem3": {
    "zoneMinHeight": 0.0,
    "zoneMaxHeight": 0.0,
    "ignoreHeightCheck": 0,
    "ZonelabelOffsetX_Meters": 0.0,
    "ZonelabelOffsetZ_Meters": 0.0,
    "ZoneLabelColor": -16711936,
    "type": 3,
    "priority": 1,
    "NoLogOut": 0,
    "NoLogOutTeleportPos": [0.0, 0.0, 0.0],
    "Hide": 0,
    "HideWhenNested": 1,
    "DrawNoBuildShape": 1,
    "enableCustomMessages": 1,
    "customTitle": "Safe Zone Event",
    "customMessageEnter": "Safe Zone Event Area - No PvP!",
    "customMessageExit": "Leaving safe zone",
    "customIcon": "Shield",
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
    "zoneAlpha": 150,
    "zoneRed": 0,
    "zoneGreen": 255,
    "zoneBlue": 0,
    "forceFirstPerson": 0,
    "radius": 200.0,
    "offsetMinMultiplier": 0.0,
    "offsetMaxMultiplier": 0.0,
    "EnableExpansion3DMarker": 1,
    "OnlyAllowExpansion2DMarker": 0,
    "ExpansionMarkerName": "Safe Zone",
    "Expansion3DIcon": "Shield",
    "drawShape": 1,
    "drawStrikeZone": 0,
    "UsesDisallowedVehicles": 0
}
```

### Example 4: Time-Limited Event Zone

```json
"Ninjin_EventItem4": {
    "zoneMinHeight": 0.0,
    "zoneMaxHeight": 0.0,
    "ignoreHeightCheck": 0,
    "ZonelabelOffsetX_Meters": 0.0,
    "ZonelabelOffsetZ_Meters": 0.0,
    "ZoneLabelColor": -256,
    "type": 1,
    "priority": 8,
    "NoLogOut": 1,
    "NoLogOutTeleportPos": [0.0, 0.0, 0.0],
    "Hide": 0,
    "HideWhenNested": 1,
    "DrawNoBuildShape": 0,
    "enableCustomMessages": 1,
    "customTitle": "Limited Time Event",
    "customMessageEnter": "Special Event Active! No logout allowed!",
    "customMessageExit": "Event ended",
    "customIcon": "Clock",
    "notificationColor": -256,
    "dayConfigs": [
        {
            "dayName": "Friday",
            "startHour": 20,
            "endHour": 23
        },
        {
            "dayName": "Saturday",
            "startHour": 20,
            "endHour": 23
        }
    ],
    "zoneAlpha": 255,
    "zoneRed": 255,
    "zoneGreen": 165,
    "zoneBlue": 0,
    "forceFirstPerson": 1,
    "radius": 75.0,
    "offsetMinMultiplier": 0.0,
    "offsetMaxMultiplier": 0.0,
    "EnableExpansion3DMarker": 1,
    "OnlyAllowExpansion2DMarker": 0,
    "ExpansionMarkerName": "Special Event",
    "Expansion3DIcon": "Clock",
    "drawShape": 1,
    "drawStrikeZone": 1,
    "UsesDisallowedVehicles": 0
}
```

### Example 6: Vehicle Restricted Zone

```json
"Ninjin_EventItem6": {
    "zoneMinHeight": 0.0,
    "zoneMaxHeight": 0.0,
    "ignoreHeightCheck": 0,
    "ZonelabelOffsetX_Meters": 0.0,
    "ZonelabelOffsetZ_Meters": 0.0,
    "ZoneLabelColor": -256,
    "type": 1,
    "priority": 7,
    "NoLogOut": 0,
    "NoLogOutTeleportPos": [0.0, 0.0, 0.0],
    "Hide": 0,
    "HideWhenNested": 0,
    "DrawNoBuildShape": 0,
    "enableCustomMessages": 1,
    "customTitle": "No Vehicle Zone",
    "customMessageEnter": "No vehicles allowed in this area!",
    "customMessageExit": "Vehicle restrictions lifted",
    "customIcon": "Car",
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
    "zoneGreen": 255,
    "zoneBlue": 0,
    "forceFirstPerson": 0,
    "radius": 300.0,
    "offsetMinMultiplier": 0.0,
    "offsetMaxMultiplier": 0.0,
    "EnableExpansion3DMarker": 1,
    "OnlyAllowExpansion2DMarker": 0,
    "ExpansionMarkerName": "No Vehicles",
    "Expansion3DIcon": "Car",
    "drawShape": 1,
    "drawStrikeZone": 1,
    "UsesDisallowedVehicles": 1
}
```

### Example 7: Height-Restricted Zone

```json
"Ninjin_EventItem7": {
    "zoneMinHeight": 50.0,
    "zoneMaxHeight": 200.0,
    "ignoreHeightCheck": 0,
    "ZonelabelOffsetX_Meters": 0.0,
    "ZonelabelOffsetZ_Meters": 0.0,
    "ZoneLabelColor": -256,
    "type": 1,
    "priority": 6,
    "NoLogOut": 0,
    "NoLogOutTeleportPos": [0.0, 0.0, 0.0],
    "Hide": 0,
    "HideWhenNested": 1,
    "DrawNoBuildShape": 0,
    "enableCustomMessages": 1,
    "customTitle": "Sky Event Zone",
    "customMessageEnter": "Welcome to the sky event!",
    "customMessageExit": "Leaving sky zone",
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
    "zoneAlpha": 180,
    "zoneRed": 0,
    "zoneGreen": 255,
    "zoneBlue": 255,
    "forceFirstPerson": 0,
    "radius": 100.0,
    "offsetMinMultiplier": 0.0,
    "offsetMaxMultiplier": 0.0,
    "EnableExpansion3DMarker": 1,
    "OnlyAllowExpansion2DMarker": 0,
    "ExpansionMarkerName": "Sky Zone",
    "Expansion3DIcon": "Helicopter",
    "drawShape": 1,
    "drawStrikeZone": 1,
    "UsesDisallowedVehicles": 0
}
```

---

## Advanced Examples and Tips

### Example 8: Multi-Day Event with Different Times

```json
"Ninjin_EventItem8": {
    "zoneMinHeight": 0.0,
    "zoneMaxHeight": 0.0,
    "ignoreHeightCheck": 0,
    "ZonelabelOffsetX_Meters": 0.0,
    "ZonelabelOffsetZ_Meters": 0.0,
    "ZoneLabelColor": -256,
    "type": 1,
    "priority": 8,
    "NoLogOut": 0,
    "NoLogOutTeleportPos": [0.0, 0.0, 0.0],
    "Hide": 0,
    "HideWhenNested": 1,
    "DrawNoBuildShape": 0,
    "enableCustomMessages": 1,
    "customTitle": "Weekend Event",
    "customMessageEnter": "Weekend Event Active!",
    "customMessageExit": "Weekend Event Ended",
    "customIcon": "Calendar",
    "notificationColor": -256,
    "dayConfigs": [
        {
            "dayName": "Friday",
            "startHour": 18,
            "endHour": 24
        },
        {
            "dayName": "Saturday",
            "startHour": 12,
            "endHour": 24
        },
        {
            "dayName": "Sunday",
            "startHour": 12,
            "endHour": 20
        }
    ],
    "zoneAlpha": 255,
    "zoneRed": 255,
    "zoneGreen": 20,
    "zoneBlue": 147,
    "forceFirstPerson": 0,
    "radius": 200.0,
    "offsetMinMultiplier": 0.0,
    "offsetMaxMultiplier": 0.0,
    "EnableExpansion3DMarker": 1,
    "OnlyAllowExpansion2DMarker": 0,
    "ExpansionMarkerName": "Weekend Event",
    "Expansion3DIcon": "Calendar",
    "drawShape": 1,
    "drawStrikeZone": 1,
    "UsesDisallowedVehicles": 0
}
```





### 💡 Pro Tips

#### 1. **Zone Priority Management**
- Use higher priority numbers (10-15) for critical zones
- Lower priority zones (1-5) for general areas
- Admin zones should have highest priority (15)

#### 2. **Color Coding System**
- **Red zones**: PvP areas, danger zones
- **Green zones**: Safe areas, PvE zones
- **Blue zones**: Admin areas, special zones
- **Yellow zones**: Warning areas, restricted zones
- **Purple zones**: Event areas, special events

#### 3. **Time-Based Events**
- Use `dayConfigs` for scheduled events
- Set specific hours for peak times
- Create different schedules for weekdays vs weekends
- Make sure the global PvP/PvE times are correctly set with proper intervals in between!

#### 4. **Height Restrictions**
- Use `zoneMinHeight` and `zoneMaxHeight` for sky events
- Set `ignoreHeightCheck` to 1 for ground-only zones

#### 5. **Random Zone Placement**
- Use `offsetMinMultiplier` and `offsetMaxMultiplier` for random center placement

## 🛠️ Troubleshooting

### Common Issues

#### Zone Not Creating
- Check `EnableItemSpawnZoneCreation` is set to `1` in MainConfig.json
- Verify item is placed on the ground
- Ensure item class name matches exactly in ItemRules.json

#### Zone Not Visible
- Check `Hide` is set to `0`
- Verify `drawShape` is set to `1`
- Check zone color values are valid (0-255) and not transparent

#### Custom Messages Not Showing
- Set `enableCustomMessages` to `1`
- Verify message text is not empty
- Check notification color value

#### Zone Behavior Issues
- Verify `type` parameter matches desired zone behavior
- Check `priority` is appropriate for your use case
- Ensure `radius` is reasonable for the area
- Ensure `name` is unique.

### Debug Steps

1. **Check Server Logs** - Look for zone creation messages
2. **Verify Configuration** - Double-check JSON syntax
3. **Test with Different Items** - Try different event item numbers
4. **Check Item Placement** - Ensure items are properly positioned

---

### Available Event Items
- `Ninjin_EventItemPolice`
- `Ninjin_EventItemConvoy`
- `Ninjin_EventItemTrain`
- `Ninjin_EventItemCustom`
- `Ninjin_EventItem1`
- `Ninjin_EventItem2`
- `Ninjin_EventItem3`
- `Ninjin_EventItem4`
- `Ninjin_EventItem5`
- `Ninjin_EventItem6`
- `Ninjin_EventItem7`
- `Ninjin_EventItem8`
- `Ninjin_EventItem9`
- `Ninjin_EventItem10`
- `Ninjin_EventItem11`
- `Ninjin_EventItem12`
- `Ninjin_EventItem13`
- `Ninjin_EventItem14`
- `Ninjin_EventItem15`
- `Ninjin_EventItem16`
- `Ninjin_EventItem17`
- `Ninjin_EventItem18`
- `Ninjin_EventItem19`
- `Ninjin_EventItem20`

### Required Settings
```json
// MainConfig.json
"EnableItemSpawnZoneCreation": 1

// ItemRules.json
"CreateZoneWhenItemSpawned": {
    "Ninjin_EventItem1": { /* your configuration */ }
}
```

---
