# Video Guides:


- https://www.youtube.com/watch?v=3p8h9l03qw0


# Items:
Added `Ninjin_EventItem1-10` that can be used for Item Zones that are invisible and cant be interacted with:

The item is:
* Invisible
* Cant be picked up
* Cant be attached
* Cant be destroyed


![image](https://github.com/user-attachments/assets/0769bac5-f1ea-41f7-8cb3-4c2f31655c91)
![image](https://github.com/user-attachments/assets/8c8e6c81-f9ca-45dc-9d03-056b9a815b67)

### Inside Itemrules.json:
```json
    "CreateZoneWhenItemSpawned": {
            "ItemClassNameHere": {
            "zoneMinHeight": 0.0,
            "zoneMaxHeight": 0.0,
            "ignoreHeightCheck": 0,
            "ZonelabelOffsetX_Meters": 0.0,
            "ZonelabelOffsetZ_Meters": 0.0,
            "ZoneLabelColor": -256,
            "type": 1,
            "priority": 5,
            "NoLogOut": 0,
            "NoLogOutTeleportPos": [
                0.0,
                0.0,
                0.0
            ],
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
            "ExpansionMarkerName": "Helicopter Crash",
            "Expansion3DIcon": "Helicopter",
            "drawShape": 1,
            "drawStrikeZone": 1,
            "UsesDisallowedVehicles": 0,
            "days": "Monday Tuesday Wednesday Thursday Friday Saturday Sunday",
            "startHour": 0,
            "endHour": 24
        }
    }
```


EXAMPLE for cfgeventgroups:
```xml
child type="Ninjin_EventItem1" deloot="0" lootmax="3" lootmin="1" x="-6.915" z="-10.795" a="36.096" y="-150.265"/>
```


### Items must be on the ground to trigger zone creation via `EnableItemSpawnZoneCreation` in mainconfig set to 1.