
- Can be outdated or not including loaded extra mods like Ninjin-Vehciles / Animals!

### Mainconfig.json:
***
```json
{
    "StartingDayOfTheWeek": 0,
    "AdminCanSeeAllInactiveZones": 0,
    "EnablePvPEverywhere": 0,
    "EnablePvEEverywhere": 1,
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
    ],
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
    ],
    "StrikeLineSpacingMeters": 20.0,
    "StrikeLineTransparency": 0.30000001192092898,
    "DisableAiZoneScanning": 1,
    "EVRStormSZNoShock": 1,
    "AllowNoRelogOnServerCrash": 0,
    "ThirdPersonOnlyDriver": 1,
    "NoVehicleZoneExitBlockDelayMS": 1000,
    "EnableReflectDamage": 1,
    "DisableRaidingDialogActionOnFlagPole": 0,
    "AllowAnyPlayerInRaidZone": 0,
    "DisableArmExplosivePvE": 0,
    "DisableFallDamage": 0,
    "DisableFallDamageSZ": 0,
    "DisableFallDamagePvE": 0,
    "PvPExitCountdown": 10.0,
    "RaidExitCountdown": 10.0,
    "PvEExitCountdown": 10.0,
    "DisableActionBlockForAdmins": 0,
    "SafeZoneExitCountdown": 10.0,
    "KillZombiesInSafeZone": 1,
    "KillAnimalsInSafeZone": 1,
    "DeleteItemsInSafeZone": 1,
    "SZItemCleanUpInterval": 10.0,
    "EnableItemSpawnZoneCreation": 0,
    "AllowSameZoneTypeEnterNotifications": 0,
    "BlockItemDamageStateorZones": 0,
    "EnableKOTHZoneCreation": 0,
    "EnableTKKOTHZoneCreation": 0,
    "ZombieandAnimalSZKillScanInterval": 1.0,
    "PvPtoPvEBlockedNotification": 1,
    "DrawNamesOnZones": 1,
    "LB_AdminMapZones": 1,
    "LB_DrawMiniMapZones": 0,
    "LB_MiniMapDrawNames": 0,
    "DrawZonesOnCOT": 1,
    "DrawCOTAdminZoneLabels": 1,
    "DrawZonesOnVPPAdmin": 1,
    "DrawVPPAdminZoneLabels": 1,
    "EnableAFKKick": 1,
    "AFKKickTimeout": 600,
    "EnableCfToolsLogs": 0,
    "CircleDrawingWidth": 2,
    "drawStrikeLinesForNB": 0,
    "DrawNoBuildRadius": 1,
    "noBuildZoneColor": -16711936,
    "DisableToxicExposureInPvE": 1,
    "EnableContaminatedZoneCreation": 1,
    "EnableMi8ZoneCreation": 1,
    "EnableUH1YZoneCreation": 1,
    "EnableAirdropZoneCreation": 1,
    "EnableAIMissionZoneCreation": 1,
    "AllowRestrainTargetinPvE": 1,
    "AllowRestrainTargetinPvP": 1,
    "AllowRestrainTargetinRaid": 1,
    "DisableGiveBloodTargetPvE": 0,
    "DisableForceFeedPvE": 0,
    "DisableForceDrinkPvE": 0,
    "ForceFirstPersonGlobalPvP": 1,
    "ForceFirstPersonGlobalPvE": 0,
    "BlockChemGasGrenadeOutsidePvP": 1,
    "NoVehicleZoneKillOrDestroyDelay": 15.0,
    "NoVehicleKillPlayerOrDestroyVehicle": 0,
    "DestroyVehicleParts": [
        "Engine"
    ],
    "RemoveVehicleAttachments": [
        "CarBattery",
        "SparkPlug"
    ],
    "DestroyVehicleCargo": [],
    "NoVehicleWarningText": "Warning: Half time over, exit the Zone with Vehicle in {countdown} seconds!",
    "NoVehicleWarningEffect": "blur",
    "NoVehicleWarningEffectIntensity": 0.5,
    "PvEImagePath": "NinjinsPvPPvE/gui/shield.edds",
    "PvPImagePath": "NinjinsPvPPvE/gui/pvpman.edds",
    "RaidImagePath": "NinjinsPvPPvE/gui/alarm.edds",
    "SafeZoneImagePath": "NinjinsPvPPvE/gui/siren.edds",
    "IconPositionX": 0.49399998784065249,
    "IconPositionY": 0.8489999771118164,
    "IconWidth": 48.0,
    "IconHeight": 48.0,
    "PvPIconColor": -65536,
    "PvEIconColor": -16711936,
    "RaidIconColor": -65281,
    "SafeZoneIconColor": -16744448,
    "RemoveDynamicZoneOnlyifNoPlayerInside": 0,
    "DynamicZoneRemovalRetrySeconds": 30,
    "ExitZoneNotification": 1,
    "ExitNotificationText": "Exiting {zonetype} in {seconds}!",
    "ExitNotificationPanelPositionX": 0.0,
    "ExitNotificationPanelPositionY": 0.10000000149011612,
    "NotificationPanelWidth": 1.0,
    "NotificationPanelHeight": 1.0,
    "LoggingLevel": 5,
    "ExpansionReputationPenealtyPveEsPvE": 0,
    "EnableExpansionReputationPenaltyPvEvsPvE": 0,
    "AllowedRaidingPlayers": [
        "Survivor:cTr87v-C8DaLAV0gjF_zSKXRHBCjb4Qq94CK8DGw_R8="
    ],
    "OnlyAllowLockPickInPvP": 0,
    "EnableLockpickingZoneCreation": 1,
    "LockPickZoneDeletionTime": 20.0,
    "LockpickingZoneRadius": 100.0,
    "EnableLockpickingNotification": 1,
    "LockpickNotificationBroadcastRadius": 500.0,
    "LockpickNotificationIconPath": "NinjinsPvPPvE/gui/police.edds",
    "LockpickNotificationTitle": "Lockpicking",
    "LockpickNotificationMessage": " is currently lockpicking a vehicle!",
    "LockpickNotificationColor": -65536,
    "LB_ATMRobberyOnlyInPvP": 0,
    "LB_ATMRobberyEnableZoneCreation": 0,
    "ExpansionGroupsFriendlyFireDisabled": 1,
    "AiToPlayerDamageEverywhere": 1,
    "PlayerToAiDamageEverywhere": 1,
    "OnlyAllowAIToDoDamageIfPlayerIsPvP": 0,
    "OnlyAllowDamageToAIOnlyIfPlayerHasPvPStatus": 0,
    "OnlyAllowAIToDoDamageIfPlayerIsPvE": 0,
    "OnlyAllowDamageToAIIfPlayerHasPvEStatus": 0,
    "OnlyAllowAIToDamageInRaidMode": 0,
    "OnlyAllowPlayersToDamageAIInRaidMode": 0,
    "EnableTerritoryFlagZones": 1,
    "TerritoryFlagZoneCreateMode": 1,
    "TerritoryFlagPvPZoneCheckInterval": 1000.0,
    "MessageCannotDeployInSafeZone": "You cannot deploy items in SafeZone.",
    "NoBuildMessage": "Building is not allowed here.",
    "MessageBlockedItemDeployInPvE": "Deploying {item} is blocked in PvE zone.",
    "MessageBlockedItemDeployInPvP": "Deploying {item} is blocked in PvP zone.",
    "MessageBlockedItemDeployInRaid": "Deploying {item} is blocked in Raid mode.",
    "MessageItemRulesNotInitialized": "Item rules are not initialized.",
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
    ],
    "mapLegendTitle": "Zone Legend"
}
```


***


### Zones.json:
***
```json
{
    "Zones": [
        {
            "name": "PVE",
            "displayName": "PVE AREA",
            "ZonelabelOffsetX_Meters": 0.0,
            "ZonelabelOffsetZ_Meters": 0.0,
            "ZoneLabelColor": -65536,
            "type": 2,
            "priority": 10,
            "NoLogOut": 0,
            "NoLogOutTeleportPos": [
                0.0,
                0.0,
                0.0
            ],
            "Hide": 0,
            "HideWhenNested": 0,
            "enableCustomMessages": 1,
            "customTitle": "New Zone",
            "customMessageEnter": "You entered the New Zone!",
            "customMessageExit": "You exited the New Zone!",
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
            "zoneRed": 0,
            "zoneGreen": 255,
            "zoneBlue": 0,
            "forceFirstPerson": 0,
            "UsesDisallowedVehicles": 0,
            "shape": 1,
            "drawShape": 1,
            "drawStrikeZone": 0,
            "radius": 300.0,
            "noBuildRadius": -1.0,
            "DrawNoBuildShape": 1,
            "EnableExpansion3DMarker": 0,
            "OnlyAllowExpansion2DMarker": 0,
            "ExpansionMarkerName": "DefaultZone",
            "Expansion3DIcon": "Ambush",
            "center": [
                7411.85009765625,
                190.25599670410157,
                4594.0400390625
            ],
            "ignoreHeightCheck": 0,
            "zoneMinHeight": 0.0,
            "zoneMaxHeight": 0.0,
            "vertices": [
                [
                    15.986599922180176,
                    233.03199768066407,
                    6601.43017578125
                ],
                [
                    24.000499725341798,
                    0.8609009981155396,
                    954.6680297851563
                ],
                [
                    13512.0,
                    1.0807299613952637,
                    722.666015625
                ],
                [
                    13390.7001953125,
                    0.6038900017738342,
                    6907.669921875
                ]
            ]
        },
        {
            "name": "PVP AREA",
            "displayName": "PVP AREA",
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
            "enableCustomMessages": 1,
            "customTitle": "New Zone",
            "customMessageEnter": "You entered the New Zone!",
            "customMessageExit": "You exited the New Zone!",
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
            "UsesDisallowedVehicles": 0,
            "shape": 1,
            "drawShape": 1,
            "drawStrikeZone": 0,
            "radius": 300.0,
            "noBuildRadius": -1.0,
            "DrawNoBuildShape": 1,
            "EnableExpansion3DMarker": 0,
            "OnlyAllowExpansion2DMarker": 0,
            "ExpansionMarkerName": "DefaultZone",
            "Expansion3DIcon": "Ambush",
            "center": [
                7246.41015625,
                340.03900146484377,
                10315.599609375
            ],
            "ignoreHeightCheck": 0,
            "zoneMinHeight": 0.0,
            "zoneMaxHeight": 0.0,
            "vertices": [
                [
                    15.419500350952149,
                    232.86300659179688,
                    6603.97021484375
                ],
                [
                    13391.2998046875,
                    0.24039599299430848,
                    6909.39013671875
                ],
                [
                    15328.0,
                    212.4429931640625,
                    15338.7001953125
                ],
                [
                    24.001800537109376,
                    442.3370056152344,
                    15322.7001953125
                ]
            ]
        },
        {
            "name": "RAID ZONE",
            "displayName": "RAID ZONE",
            "ZonelabelOffsetX_Meters": 0.0,
            "ZonelabelOffsetZ_Meters": 0.0,
            "ZoneLabelColor": -65536,
            "type": 4,
            "priority": 11,
            "NoLogOut": 0,
            "NoLogOutTeleportPos": [
                0.0,
                0.0,
                0.0
            ],
            "Hide": 0,
            "HideWhenNested": 0,
            "enableCustomMessages": 1,
            "customTitle": "New Zone",
            "customMessageEnter": "You entered the New Zone!",
            "customMessageExit": "You exited the New Zone!",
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
            "zoneGreen": 255,
            "zoneBlue": 0,
            "forceFirstPerson": 0,
            "UsesDisallowedVehicles": 0,
            "shape": 0,
            "drawShape": 1,
            "drawStrikeZone": 0,
            "radius": 300.0,
            "noBuildRadius": -1.0,
            "DrawNoBuildShape": 1,
            "EnableExpansion3DMarker": 0,
            "OnlyAllowExpansion2DMarker": 0,
            "ExpansionMarkerName": "DefaultZone",
            "Expansion3DIcon": "Ambush",
            "center": [
                3000.0,
                0.0,
                3000.0
            ],
            "ignoreHeightCheck": 0,
            "zoneMinHeight": 0.0,
            "zoneMaxHeight": 0.0,
            "vertices": []
        }
    ],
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
}
```


***

### ItemRues.json:
***
```json
{
    "CantBeDamagedOnGround": [],
    "CantBeDamagedInPvE": [],
    "CantBeDamagedInPvP": [],
    "SZItemWhiteList": [],
    "NBItemWhiteList": [],
    "DisallowedVehicles": [
        "Transport",
        "ExpansionHelicopterScript",
        "RFFSHeli_base",
        "CarScript"
    ],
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
    ],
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
    ],
    "BlockDeployIfPlayerInPvEState": [
        "TerritoryFlagKit"
    ],
    "BlockDeployIfPlayerInPvPState": [
        "TerritoryFlagKit"
    ],
    "BlockDeployIfPlayerInRaidState": [],
    "AllowedAmmoInPvEState": [],
    "AllowedAmmoInPaintBallState": [
        "DLT_Bullet_Paintball_Orange",
        "DLT_Bullet_Paintball_Blue",
        "DLT_Bullet_Paintball_Green",
        "DLT_Bullet_Paintball_Pink"
    ],
    "CreateZoneWhenItemSpawned": {}
}
```