## `StartingDayOfTheWeek`  
**Type: Integer (0 or 1)**  
Defines which day your server week starts on.

- `0`: Week starts on Monday.  
- `1`: Week starts on Sunday.  

---

## `EnableReflectDamage`  
**Type: Boolean (0 or 1)**  
Enables or disables reflected damage when a player attacks another.

- `0`: Disable reflecting damage.  
- `1`: Enable reflecting damage.  

> If enabled, players can kill themselves with grenades, landmines, etc.

---

## `DrawNamesOnZones`  
**Type: Boolean (0 or 1)**  
Controls whether zone names are shown on the player's map.

- `0`: Do not draw zone names.  
- `1`: Draw zone names.  

---

## `DrawZonesOnVPPAdmin`  
**Type: Boolean (0 or 1)**  
Shows or hides zones on the VPP Admin Map.

- `0`: Do not draw zones.  
- `1`: Draw zones.  

---

## `DrawVPPAdminZoneLabels`  
**Type: Boolean (0 or 1)**  
Controls zone label visibility on the VPP Admin Map.

- `0`: Do not draw labels.  
- `1`: Draw labels.  

---

## `DrawZonesOnCOT`  
**Type: Boolean (0 or 1)**  
Controls whether zones are shown on the CoT admin map.

- `0`: Do not draw zones.  
- `1`: Draw zones.  

---

## `DrawCOTAdminZoneLabels`  
**Type: Boolean (0 or 1)**  
Toggles the display of zone names on the CoT Admin Map.

- `0`: Do not show labels.  
- `1`: Show labels.  

---

## `LB_DrawMiniMapZones`  
**Type: Boolean (0 or 1)**  
Controls drawing of zones on the LB Master Minimap.

- `0`: Do not draw zones.  
- `1`: Draw zones.  

---

## `LB_MiniMapDrawNames`  
**Type: Boolean (0 or 1)**  
Toggles display of zone names on the LB Master Minimap.

- `0`: Do not draw zone names.  
- `1`: Draw zone names.  

---

## `FallDamage`  
**Type: Boolean (0 or 1)**  
Enables or disables global fall damage.

- `0`: No fall damage.  
- `1`: Fall damage enabled.  

---

## `DisableArmExplosivePvE`  
**Type: Boolean (0 or 1)**  
Disables explosive interaction (arming/disarming) in PvE zones.

- `0`: Allow explosives.  
- `1`: Block explosives in PvE.  

---

## `EnableKOTHZoneCreation`  
**Type: Boolean (0 or 1)**  
Enable Zone creation for MZ King of the Hill.

- `0`: Block creation of Zones.  
- `1`: Allow creation of Zones.  

---

## `EnableAIMissionZoneCreation`  
**Type: Boolean (0 or 1)**  
Enable Zone creation for AI Dynamic Missions Mod

- `0`: Block creation of Zones.  
- `1`: Allow creation of Zones.  

---

## `AllowSameZoneTypeEnterNotifications`  
**Type: Boolean (0 or 1)**  
If Enabled if nested zones or zones close on enter exit will display notification if disabled no Notification will be displayed.

- `0`: Disabled.  
- `1`: Enabled.  

---


## `EnableItemSpawnZoneCreation`  
**Type: Boolean (0 or 1)**  
Enables Zone creation for Items choosen inside Itemrules.

- `0`: Disabled.  
- `1`: Enabled.  

---


## `PvPtoPvEBlockedNotification`  
**Type: Boolean (0 or 1)**  
Shows notification if a PvP player attacks a PvE player.

- Only shown once every 30 seconds, for 10 seconds.

---

## `SafeZoneExitCountdown`  
**Type: Float**  
Sets the countdown in seconds before a player is removed from SafeZone status.

---

## `KillZombiesInSafeZone`  
**Type: Boolean (0 or 1)**  
Enables automatic killing and cleanup of zombies in Safe Zones.

- `0`: Do not kill.  
- `1`: Kill zombies and delete their corpses.

---

## `ZombieSZKillScanInterval`  
**Type: Float**  
Sets how often (in seconds) to scan and remove zombies in Safe Zones.

---

## `PvPExitCountdown`  
**Type: Float**  
How long a player remains in PvP state after leaving a PvP zone.

---

## `RaidExitCountdown`  
**Type: Float**  
How long a player remains in Raid status after leaving a Raid zone.

---

## `ThirdPersonOnlyDriver`  
**Type: Boolean (0 or 1)**  
Allows third-person camera only while driving.

- `0`: Driver forced into first person.  
- `1`: Third person allowed while driving.

---

## `EnablePvPEverywhere`  
**Type: Boolean (0 or 1)**  
Turns on PvP globally (zones still have higher priority).

- `0`: PvP only in designated zones.  
- `1`: PvP is active everywhere.

---

## `EnablePvEEverywhere`  
**Type: Boolean (0 or 1)**  
Turns on PvE globally (zones still override this setting).

---

## `EnableMi8ZoneCreation`  
**Type: Boolean (0 or 1)**  
Toggles zone creation when Mi8 helicopter appears.

---

## `EnableUH1YZoneCreation`  
**Type: Boolean (0 or 1)**  
Toggles zone creation when UH1Y helicopter appears.

---

## `EnableAirdropZoneCreation`  
**Type: Boolean (0 or 1)**  
Toggles automatic zone creation during airdrops.

---

## `ForceFirstPersonGlobalPvP`  
**Type: Boolean (0 or 1)**  
Forces players into first-person in PvP globally (zones override).

---

## `ForceFirstPersonGlobalPvE`  
**Type: Boolean (0 or 1)**  
Forces players into first-person in PvE globally (zones override).

---

## `BlockChemGasGrenadeOutsidePvP`  
**Type: Boolean (0 or 1)**  
Removes chem gas grenades if thrown outside PvP.

- PvP → PvP: Explodes normally  
- PvP → PvE: Deleted  
- PvE → PvP: Deleted  
- PvE → PvE: Deleted  

---

## `DisableToxicExposureInPvE`  
**Type: Boolean (0 or 1)**  
Disables damage from toxic zones in PvE areas.

---

## `DisableGiveBloodTargetPvE`  
**Type: Boolean (0 or 1)**  
Disables giving blood to other players in PvE.

---

## `DisableForceFeedPvE`  
**Type: Boolean (0 or 1)**  
Disables force-feeding in PvE zones.

---

## `DisableForceDrinkPvE`  
**Type: Boolean (0 or 1)**  
Disables force-drinking in PvE zones.

---

## `AllowRestrainTargetinPvE`  
**Type: Boolean (0 or 1)**  
Controls if players can restrain others in PvE.

---

## `AllowRestrainTargetinPvP`  
**Type: Boolean (0 or 1)**  
Controls if players can restrain others in PvP.

---

## `AllowRestrainTargetinRaid`  
**Type: Boolean (0 or 1)**  
Controls if players can restrain others in Raid Zones.

---

## `NoVehicleZoneKillOrDetroyDelay`  
**Type: Float**  
Countdown in seconds before a vehicle is destroyed or player is killed after entering a restricted zone.

---

## `NoVehicleKillPlayerOrDestroyVehicle`  
**Type: Integer (0 or 1)**  
Defines what happens when the countdown expires:

- `0`: Kill the player.  
- `1`: Destroy the vehicle.

---

## `DestroyVehicleParts`  
**Type: Array of Strings**  
Vehicle parts to be destroyed inside No Vehicle Zones.

Example: `[Engine]`

---

## `RemoveVehicleAttachments`  
**Type: Array of Strings**  
Attachments to be removed (not destroyed) in No Vehicle Zones.

Example: `[HatchbackWheel, HeadlightH7]`

---

## `DestroyVehicleCargo`  
**Type: Array of Strings**  
Items in vehicle cargo that will be destroyed.

Example: `[CarBattery, AmmoBox]`

---

## `NoVehicleWarningText`  
**Type: String**  
Text displayed to player during the countdown in No Vehicle Zones.

---

## `NoVehicleWarningEffect`  
**Type: String**  
Screen effect triggered during the countdown (e.g., `shock`, `blur`, `blood`, etc.)

---

## `NoVehicleWarningEffectIntensity`  
**Type: Float**  
Visual intensity of the warning effect.

---

## `PvEImagePath`, `PvPImagePath`, `RaidImagePath`, `SafeZoneImagePath`  
**Type: String**  
Icon file path for each zone type.

Example: `NinjinsPvPPvE/gui/shield.edds`

---

## `IconPositionX` / `IconPositionY`  
**Type: Float**  
Position of the zone indicator icon on the HUD.

---

## `IconWidth` / `IconHeight`  
**Type: Float**  
Size of the HUD icon for zone display.

---

## `ExitZoneNotification`  
**Type: Boolean (0 or 1)**  
Toggles message display when leaving a PvP or Raid zone.

---

## `ExitNotificationText`  
**Type: String**  
Message shown when exiting a zone. Supports `{seconds}` and `{zonetype}` placeholders.

---

## `ExitNotificationPanelPositionX/Y`  
**Type: Float**  
Position of the exit notification panel on screen.

---

## `NotificationPanelWidth/Height`  
**Type: Float**  
Width and height of the zone exit panel.

---

## `LoggingLevel`  
**Type: Integer**  
Sets debug level of logging.  

See: [Logging Reference](https://github.com/Ninjin89/emm)

---

## `AllowedRaidingPlayers`  
**Type: Array of Strings**  
List of GUIDs allowed to raid.

---

## `OnlyAllowLockPickInPvP`  
**Type: Boolean (0 or 1)**  
Locks picking is only allowed in PvP zones if set to `1`.

---

## `EnableLockpickingZoneCreation`  
**Type: Boolean (0 or 1)**  
Creates a PvP zone temporarily while a player is lockpicking.

---

## `LockPickZoneDeletionTime`  
**Type: Float**  
Time in seconds after which the temporary PvP zone vanishes if lockpicking stops.

---

## `EnableLockpickingNotification`  
**Type: Boolean (0 or 1)**  
Sends a broadcast when someone is lockpicking.

---

## `LockpickNotificationBroadcastRadius`  
**Type: Float**  
Radius in meters for the lockpick broadcast.

---

## `LockpickNotificationIconPath`  
**Type: String**  
Icon shown on lockpick broadcast.

---

## `LockpickNotificationTitle` / `LockpickNotificationMessage`  
**Type: String**  
Notification title and message shown when lockpicking starts.

---

## `LockpickNotificationColor`  
**Type: Integer**  
Color for lockpicking message (ARGB integer).  
Use: [ARGB Color Tool](https://argb-int-calculator.netlify.app/)

---

---

# Territory Flag Zone Settings  
---

## `EnableTerritoryFlagZones`  
**Type: Boolean (0 or 1)**  
Enables or disables zone creation based on territory flag states.

- `0`: Disabled — territory flags will not create zones.  
- `1`: Enabled — flags can create PvP, PvE, or Raid zones.

---

## `TerritoryFlagZoneCreateMode`  
**Type: Integer**  
Controls when the flag-based zone is active:

- `0`: Zone active only when flag is lowered.  
- `1`: Zone active only when flag is raised.  
- `2`: Zone is always active, regardless of flag state.

---

## `TerritoryFlagPvPZoneCheckInterval`  
**Type: Float**  
Sets how often (in seconds) the flag's state is checked to create/remove zones.

---

## `TerritoryFlagZoneRadius`  
**Type: Float**  
The radius in meters around the flag that the zone covers.

---

## `TerritoryFlagZoneType`  
**Type: Integer**  
Defines the type of zone created:

- `1`: PvP  
- `2`: PvE  
- `3`: Visual (no PvP/PvE interaction)  
- `4`: Raid  

---

## `TerritoryFlagZonePriority`  
**Type: Integer (1-10)**  
Determines which zone has precedence when overlapping.  
Higher number = higher priority.

---

## `TerritoryFlagZoneForceFirstPerson`  
**Type: Boolean (0 or 1)**  
Forces players into first-person when inside a territory zone.

---

## `TerritoryFlagZoneEnableCustomMessages`  
**Type: Boolean (0 or 1)**  
Displays custom messages when entering or exiting a flag zone.

---

## `TerritoryFlagNotificationTitle`  
**Type: String**  
Title shown in the flag zone notification.

---

## `TerritoryFlagEnterMessage`  
**Type: String**  
Message displayed when entering a flag zone.

---

## `TerritoryFlagExitMessage`  
**Type: String**  
Message displayed when exiting a flag zone.

---

## `TerritoryFlagNotificationColor`  
**Type: Integer**  
ARGB color for the flag zone notifications.  
Use: [ARGB Calculator](https://argb-int-calculator.netlify.app/)

---

## `TerritoryFlagZoneIcon`  
**Type: String**  
Path to the icon shown in the territory notification.  
Example: `NinjinsPvPPvE/gui/swords.edds`

---

## `TerritoryFlagZoneDays`  
**Type: String**  
Days of the week the flag zone is active.  
Format: `Monday Tuesday Wednesday`

---

## `TerritoryFlagZoneStartHour`  
**Type: Integer (0–23)**  
Hour the flag zone starts.

---

## `TerritoryFlagZoneEndHour`  
**Type: Integer (0–23)**  
Hour the flag zone ends.

---

## `TerritoryFlagZoneDrawCircle`  
**Type: Boolean (0 or 1)**  
Toggles visibility of the zone circle on the map.

---

## `TerritoryFlagZoneAlpha`  
**Type: Integer (0–255)**  
Transparency of the circle (0 = invisible, 255 = opaque).

---

## `TerritoryFlagZoneRed`  
**Type: Integer (0–255)**  
Red color value for the zone circle.

---

## `TerritoryFlagZoneGreen`  
**Type: Integer (0–255)**  
Green color value for the zone circle.

---

## `TerritoryFlagZoneBlue`  
**Type: Integer (0–255)**  
Blue color value for the zone circle.

---

## `CircleDrawingWidth`  
**Type: Integer**  
Sets how thick the drawn zone circles appear on the map.

---

## `DisableRaidingDialogActionOnFlagPole`  
**Type: Boolean (0 or 1)**  
Disables the right-click context menu option “Add me as Raiding Player” on flagpoles.

---

## `AllowAnyPlayerInRaidZone`  
**Type: Boolean (0 or 1)**  
Allows any player to enter a Raid Zone without needing to be on the allowed list.

- If `1`, no GUID check is performed, and bleeding is disabled in the zone.

---

# AI Damage Settings  
---

## `ExpansionGroupsFriendlyFireDisabled`  
**Type: Boolean (0 or 1)**  
Controls if friendly fire is disabled for Expansion Groups.

- `0`: Friendly fire allowed.  
- `1`: Friendly fire is blocked between group members.

> Requires DayZ Expansion Groups to be active.

---

## `AiToPlayerDamageEverywhere`  
**Type: Boolean (0 or 1)**  
Determines whether AI can damage players globally.

- `0`: AI cannot damage players.  
- `1`: AI can damage players anywhere.

---

## `PlayerToAiDamageEverywhere`  
**Type: Boolean (0 or 1)**  
Controls whether players can damage AI globally.

---

## `OnlyAllowAIToDoDamageIfPlayerIsPvP`  
**Type: Boolean (0 or 1)**  
AI only damages players if the player is currently in PvP state.

---

## `OnlyAllowDamageToAIOnlyIfPlayerHasPvPStatus`  
**Type: Boolean (0 or 1)**  
Players can only damage AI if their PvP status is active.

---

## `OnlyAllowAIToDoDamageIfPlayerIsPvE`  
**Type: Boolean (0 or 1)**  
AI can only deal damage to players in PvE state.

---

## `OnlyAllowDamageToAIIfPlayerHasPvEStatus`  
**Type: Boolean (0 or 1)**  
Players can only damage AI if in PvE state.

---

## `OnlyAllowAIToDamageInRaidMode`  
**Type: Boolean (0 or 1)**  
AI can only deal damage to players during a raid event.

---

## `OnlyAllowPlayersToDamageAIInRaidMode`  
**Type: Boolean (0 or 1)**  
Players can only damage AI if they are inside a Raid Zone.

---

## `IgnoreDamageProtectionForAIOwnedItems`  
**Type: Boolean (0 or 1)**  
If enabled, items owned by AI will no longer have damage protection.

---

---

# Vehicle Damage & NoVehicleZone Settings  
---

## `VehicleZoneCheckInterval`  
**Type: Float**  
How often (in seconds) vehicles with running engines are checked for zone status.

- If the engine is **off**, no checks are done until restart.  
- Does require: https://steamcommunity.com/sharedfiles/filedetails/?id=3441017188

---

## `AllowVehicleDamagePvE`  
**Type: Boolean (0 or 1)**  
Controls if vehicles can be damaged in PvE Zones.
- Does require: https://steamcommunity.com/sharedfiles/filedetails/?id=3441017188

---

## `AllowVehicleDamagePvP`  
**Type: Boolean (0 or 1)**  
Controls if vehicles can be damaged in PvP Zones.
- Does require: https://steamcommunity.com/sharedfiles/filedetails/?id=3441017188
---

## `AllowVehicleDamageRaid`  
**Type: Boolean (0 or 1)**  
Controls if vehicles can be damaged in Raid Zones.
- Does require: https://steamcommunity.com/sharedfiles/filedetails/?id=3441017188
---

## `VehicleDamageLogging`  
**Type: Boolean (0 or 1)**  
Enables logging of vehicle damage caused by players.
- Does require: https://steamcommunity.com/sharedfiles/filedetails/?id=3441017188
---

## `NoVehicleZoneKillOrDestroyDelay`  
**Type: Float**  
Time (in seconds) before action is taken against a player/vehicle in a No Vehicle Zone.

---

## `NoVehicleKillPlayerOrDestroyVehicle`  
**Type: Integer (0 or 1)**  
Defines the punishment when time runs out:

- `0`: Kill the player.  
- `1`: Destroy the vehicle.

---

## `DestroyVehicleParts`  
**Type: Array of Strings**  
Vehicle parts to destroy in No Vehicle Zones.

Example:  
`[Engine, TailRotor]`

---

## `RemoveVehicleAttachments`  
**Type: Array of Strings**  
Vehicle attachments to remove (not destroy) in No Vehicle Zones.

Example:  
`[SparkPlug, Battery]`

---

## `DestroyVehicleCargo`  
**Type: Array of Strings**  
Items to destroy inside vehicle cargo when in a restricted zone.

Example:  
`[CarBattery, AmmoBox]`

---

## `NoVehicleWarningText`  
**Type: String**  
Notification shown to the player when the No Vehicle timer reaches halfway.

---

## `NoVehicleWarningEffect`  
**Type: String**  
Screen effect applied during the warning.  
Available: `shock`, `blur`, `blood`, `redscreen`, `blackscreen`

---

## `NoVehicleWarningEffectIntensity`  
**Type: Float**  
Sets how strong the screen effect is (0.1 - 1.0 recommended).

---

# Icon & HUD Display Settings  
---

## `PvEImagePath`, `PvPImagePath`, `RaidImagePath`, `SafeZoneImagePath`  
**Type: String**  
Icon paths for each type of zone. You can use any `.edds` image from a loaded mod.

Example:  
`NinjinsPvPPvE/gui/shield.edds`

---

## `IconPositionX` / `IconPositionY`  
**Type: Float**  
Where the icon will be drawn on the HUD.

Common positions:  
- Center: `0.0 / 0.5`  
- Top Right: `0.44 / 0.92`  
- Bottom Left: `-0.44 / 0.12`

---

## `IconWidth` / `IconHeight`  
**Type: Float**  
Controls the size of the zone indicator icons (default: 48.0).

---

# Exit Notifications  
---

## `ExitZoneNotification`  
**Type: Boolean (0 or 1)**  
Enables or disables notification when exiting PvP/Raid Zones.

---

## `ExitNotificationText`  
**Type: String**  
Message shown when a player exits a PvP or Raid zone.

Supports:
- `{zonetype}` → Replaced with the type of zone exited.  
- `{seconds}` → Replaced with the countdown time remaining.

Example:  
`Exiting {zonetype} in {seconds}!`

---

## `ExitNotificationPanelPositionX` / `ExitNotificationPanelPositionY`  
**Type: Float**  
Controls where the exit notification appears on screen.

---

## `NotificationPanelWidth` / `NotificationPanelHeight`  
**Type: Float**  
Sets the size of the notification box.

---

# Logging & Debug Settings  
---

## `LoggingLevel`  
**Type: Integer (1–6)**  
Sets the amount of debug logging written to the log file.

- `1`: Minimal  
- `6`: Verbose

See full docs: [https://github.com/Ninjin89/emm](https://github.com/Ninjin89/emm)

---

# Lockpicking Settings  
---
- Does require: Expansion Vehicles or TraderPlus

## `OnlyAllowLockPickInPvP`  
**Type: Boolean (0 or 1)**  
Restricts lockpicking to PvP zones only.

---

## `EnableLockpickingZoneCreation`  
**Type: Boolean (0 or 1)**  
Creates a temporary PvP zone around a player when they start lockpicking.

---

## `LockPickZoneDeletionTime`  
**Type: Float**  
Time (in seconds) the PvP zone remains after lockpicking ends or is interrupted.

---

## `EnableLockpickingNotification`  
**Type: Boolean (0 or 1)**  
Broadcasts a server-wide message when a player is lockpicking.

---

## `LockpickNotificationBroadcastRadius`  
**Type: Float**  
Players within this radius will receive the lockpicking alert.

---

## `LockpickNotificationIconPath`  
**Type: String**  
Icon path shown during lockpick notifications.

Example: `NinjinsPvPPvE/gui/police.edds`

---

## `LockpickNotificationTitle`  
**Type: String**  
The title shown in the lockpick alert.

---

## `LockpickNotificationMessage`  
**Type: String**  
The message shown after the player's name.

Example: ` is currently lockpicking a vehicle!`  
Result: `JohnDoe is currently lockpicking a vehicle!`

---

## `LockpickNotificationColor`  
**Type: Integer**  
ARGB color for the lockpick broadcast message.

Use: [ARGB Color Tool](https://argb-int-calculator.netlify.app/)

---


# 🔧 Example Configuration (MainConfig.json)
---
```json
{
    "StartingDayOfTheWeek": 1,
    "EnablePvPEverywhere": 0,
    "EnablePvEEverywhere": 1,
    "PvPExitCountdown": 10.0,
    "RaidExitCountdown": 15.0,
    "SafeZoneExitCountdown": 30.0,
    "EnableReflectDamage": 1,
    "ThirdPersonOnlyDriver": 1,
    "ForceFirstPersonGlobalPvP": 1,
    "ForceFirstPersonGlobalPvE": 0,
    "DisableToxicExposureInPvE": 1,
    "BlockChemGasGrenadeOutsidePvP": 1,
    "DrawNamesOnZones": 1,
    "DrawZonesOnVPPAdmin": 1,
    "DrawVPPAdminZoneLabels": 1,
    "DrawZonesOnCOT": 1,
    "DrawCOTAdminZoneLabels": 1,
    "LB_DrawMiniMapZones": 1,
    "LB_MiniMapDrawNames": 1,
    "KillZombiesInSafeZone": 1,
    "ZombieSZKillScanInterval": 20.0,
    "NoVehicleZoneKillOrDestroyDelay": 10.0,
    "NoVehicleKillPlayerOrDestroyVehicle": 1,
    "DestroyVehicleParts": ["Engine"],
    "RemoveVehicleAttachments": ["HatchbackWheel", "HeadlightH7"],
    "DestroyVehicleCargo": ["CarBattery", "AmmoBox"],
    "NoVehicleWarningText": "Warning: Half time over, exit the Zone with Vehicle!",
    "NoVehicleWarningEffect": "blood",
    "NoVehicleWarningEffectIntensity": 1.0,
    "PvEImagePath": "NinjinsPvPPvE/gui/shield.edds",
    "PvPImagePath": "NinjinsPvPPvE/gui/pvpman.edds",
    "RaidImagePath": "NinjinsPvPPvE/gui/alarm.edds",
    "SafeZoneImagePath": "NinjinsPvPPvE/gui/siren.edds",
    "IconPositionX": 0,
    "IconPositionY": -0.11,
    "IconWidth": 48,
    "IconHeight": 48,
    "ExitZoneNotification": 1,
    "ExitNotificationText": "Exiting {zonetype} in {seconds}!",
    "ExitNotificationPanelPositionX": 0.0,
    "ExitNotificationPanelPositionY": 0.1,
    "NotificationPanelWidth": 1.0,
    "NotificationPanelHeight": 1.0,
    "LoggingLevel": 6,
    "OnlyAllowLockPickInPvP": 1,
    "EnableLockpickingZoneCreation": 1,
    "LockPickZoneDeletionTime": 20.0,
    "EnableLockpickingNotification": 1,
    "LockpickNotificationBroadcastRadius": 500.0,
    "LockpickNotificationIconPath": "NinjinsPvPPvE/gui/police.edds",
    "LockpickNotificationTitle": "Lockpicking",
    "LockpickNotificationMessage": " is currently lockpicking a vehicle!",
    "LockpickNotificationColor": -65536,
    "AiToPlayerDamageEverywhere": 0,
    "PlayerToAiDamageEverywhere": 0,
    "OnlyAllowAIToDoDamageIfPlayerIsPvP": 1,
    "OnlyAllowDamageToAIOnlyIfPlayerHasPvPStatus": 0,
    "EnableTerritoryFlagZones": 1,
    "TerritoryFlagZoneCreateMode": 2,
    "TerritoryFlagPvPZoneCheckInterval": 5,
    "TerritoryFlagZoneRadius": 100,
    "TerritoryFlagZoneType": 1,
    "TerritoryFlagZonePriority": 10,
    "TerritoryFlagZoneForceFirstPerson": 1,
    "TerritoryFlagZoneEnableCustomMessages": 1,
    "TerritoryFlagNotificationTitle": "Flag Zone",
    "TerritoryFlagEnterMessage": "Test Flag Zone!",
    "TerritoryFlagExitMessage": "Test Flag Zone Exit!",
    "TerritoryFlagNotificationColor": -167761,
    "TerritoryFlagZoneIcon": "NinjinsPvPPvE/gui/swords.edds",
    "TerritoryFlagZoneDays": "Monday Tuesday Wednesday Thursday Friday Saturday Sunday",
    "TerritoryFlagZoneStartHour": 0,
    "TerritoryFlagZoneEndHour": 24,
    "TerritoryFlagZoneDrawCircle": 1,
    "TerritoryFlagZoneAlpha": 255,
    "TerritoryFlagZoneRed": 255,
    "TerritoryFlagZoneGreen": 255,
    "TerritoryFlagZoneBlue": 0,
    "CircleDrawingWidth": 2
}
