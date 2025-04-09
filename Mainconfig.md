# Main Configuration – PvP / PvE / Raid Zones  
---

## `"StartingDayOfTheWeek"`  
**Type: Integer (0 or 1)**  
Defines which day your server week starts on.

- `0`: Week starts on Monday.  
- `1`: Week starts on Sunday.  

---

## `"EnableReflectDamage"`  
**Type: Boolean (0 or 1)**  
Enables or disables reflected damage when a player attacks another.

- `0`: Disable reflecting damage.  
- `1`: Enable reflecting damage.  

> If enabled, players can kill themselves with grenades, landmines, etc.

---

## `"DrawNamesOnZones"`  
**Type: Boolean (0 or 1)**  
Controls whether zone names are shown on the player's map.

- `0`: Do not draw zone names.  
- `1`: Draw zone names.  

---

## `"DrawZonesOnVPPAdmin"`  
**Type: Boolean (0 or 1)**  
Shows or hides zones on the VPP Admin Map.

- `0`: Do not draw zones.  
- `1`: Draw zones.  

---

## `"DrawVPPAdminZoneLabels"`  
**Type: Boolean (0 or 1)**  
Controls zone label visibility on the VPP Admin Map.

- `0`: Do not draw labels.  
- `1`: Draw labels.  

---

## `"DrawZonesOnCOT"`  
**Type: Boolean (0 or 1)**  
Controls whether zones are shown on the CoT admin map.

- `0`: Do not draw zones.  
- `1`: Draw zones.  

---

## `"DrawCOTAdminZoneLabels"`  
**Type: Boolean (0 or 1)**  
Toggles the display of zone names on the CoT Admin Map.

- `0`: Do not show labels.  
- `1`: Show labels.  

---

## `"LB_DrawMiniMapZones"`  
**Type: Boolean (0 or 1)**  
Controls drawing of zones on the LB Master Minimap.

- `0`: Do not draw zones.  
- `1`: Draw zones.  

---

## `"LB_MiniMapDrawNames"`  
**Type: Boolean (0 or 1)**  
Toggles display of zone names on the LB Master Minimap.

- `0`: Do not draw zone names.  
- `1`: Draw zone names.  

---

## `"FallDamage"`  
**Type: Boolean (0 or 1)**  
Enables or disables global fall damage.

- `0`: No fall damage.  
- `1`: Fall damage enabled.  

---

## `"DisableArmExplosivePvE"`  
**Type: Boolean (0 or 1)**  
Disables explosive interaction (arming/disarming) in PvE zones.

- `0`: Allow explosives.  
- `1`: Block explosives in PvE.  

---

## `"PvPtoPvEBlockedNotification"`  
**Type: Boolean (0 or 1)**  
Shows notification if a PvP player attacks a PvE player.

- Only shown once every 30 seconds, for 10 seconds.

---

## `"SafeZoneExitCountdown"`  
**Type: Float**  
Sets the countdown in seconds before a player is removed from SafeZone status.

---

## `"KillZombiesInSafeZone"`  
**Type: Boolean (0 or 1)**  
Enables automatic killing and cleanup of zombies in Safe Zones.

- `0`: Do not kill.  
- `1`: Kill zombies and delete their corpses.

---

## `"ZombieSZKillScanInterval"`  
**Type: Float**  
Sets how often (in seconds) to scan and remove zombies in Safe Zones.

---

## `"PvPExitCountdown"`  
**Type: Float**  
How long a player remains in PvP state after leaving a PvP zone.

---

## `"RaidExitCountdown"`  
**Type: Float**  
How long a player remains in Raid status after leaving a Raid zone.

---

## `"ThirdPersonOnlyDriver"`  
**Type: Boolean (0 or 1)**  
Allows third-person camera only while driving.

- `0`: Driver forced into first person.  
- `1`: Third person allowed while driving.

---

## `"EnablePvPEverywhere"`  
**Type: Boolean (0 or 1)**  
Turns on PvP globally (zones still have higher priority).

- `0`: PvP only in designated zones.  
- `1`: PvP is active everywhere.

---

## `"EnablePvEEverywhere"`  
**Type: Boolean (0 or 1)**  
Turns on PvE globally (zones still override this setting).

---

## `"EnableMi8ZoneCreation"`  
**Type: Boolean (0 or 1)**  
Toggles zone creation when Mi8 helicopter appears.

---

## `"EnableUH1YZoneCreation"`  
**Type: Boolean (0 or 1)**  
Toggles zone creation when UH1Y helicopter appears.

---

## `"EnableAirdropZoneCreation"`  
**Type: Boolean (0 or 1)**  
Toggles automatic zone creation during airdrops.

---

## `"ForceFirstPersonGlobalPvP"`  
**Type: Boolean (0 or 1)**  
Forces players into first-person in PvP globally (zones override).

---

## `"ForceFirstPersonGlobalPvE"`  
**Type: Boolean (0 or 1)**  
Forces players into first-person in PvE globally (zones override).

---

## `"BlockChemGasGrenadeOutsidePvP"`  
**Type: Boolean (0 or 1)**  
Removes chem gas grenades if thrown outside PvP.

- PvP → PvP: Explodes normally  
- PvP → PvE: Deleted  
- PvE → PvP: Deleted  
- PvE → PvE: Deleted  

---

## `"DisableToxicExposureInPvE"`  
**Type: Boolean (0 or 1)**  
Disables damage from toxic zones in PvE areas.

---

## `"DisableGiveBloodTargetPvE"`  
**Type: Boolean (0 or 1)**  
Disables giving blood to other players in PvE.

---

## `"DisableForceFeedPvE"`  
**Type: Boolean (0 or 1)**  
Disables force-feeding in PvE zones.

---

## `"DisableForceDrinkPvE"`  
**Type: Boolean (0 or 1)**  
Disables force-drinking in PvE zones.

---

## `"AllowRestrainTargetinPvE"`  
**Type: Boolean (0 or 1)**  
Controls if players can restrain others in PvE.

---

## `"AllowRestrainTargetinPvP"`  
**Type: Boolean (0 or 1)**  
Controls if players can restrain others in PvP.

---

## `"AllowRestrainTargetinRaid"`  
**Type: Boolean (0 or 1)**  
Controls if players can restrain others in Raid Zones.

---

## `"NoVehicleZoneKillOrDetroyDelay"`  
**Type: Float**  
Countdown in seconds before a vehicle is destroyed or player is killed after entering a restricted zone.

---

## `"NoVehicleKillPlayerOrDestroyVehicle"`  
**Type: Integer (0 or 1)**  
Defines what happens when the countdown expires:

- `0`: Kill the player.  
- `1`: Destroy the vehicle.

---

## `"DestroyVehicleParts"`  
**Type: Array of Strings**  
Vehicle parts to be destroyed inside No Vehicle Zones.

Example: `["Engine"]`

---

## `"RemoveVehicleAttachments"`  
**Type: Array of Strings**  
Attachments to be removed (not destroyed) in No Vehicle Zones.

Example: `["HatchbackWheel", "HeadlightH7"]`

---

## `"DestroyVehicleCargo"`  
**Type: Array of Strings**  
Items in vehicle cargo that will be destroyed.

Example: `["CarBattery", "AmmoBox"]`

---

## `"NoVehicleWarningText"`  
**Type: String**  
Text displayed to player during the countdown in No Vehicle Zones.

---

## `"NoVehicleWarningEffect"`  
**Type: String**  
Screen effect triggered during the countdown (e.g., `shock`, `blur`, `blood`, etc.)

---

## `"NoVehicleWarningEffectIntensity"`  
**Type: Float**  
Visual intensity of the warning effect.

---

## `"PvEImagePath"`, `"PvPImagePath"`, `"RaidImagePath"`, `"SafeZoneImagePath"`  
**Type: String**  
Icon file path for each zone type.

Example: `"NinjinsPvPPvE/gui/shield.edds"`

---

## `"IconPositionX"` / `"IconPositionY"`  
**Type: Float**  
Position of the zone indicator icon on the HUD.

---

## `"IconWidth"` / `"IconHeight"`  
**Type: Float**  
Size of the HUD icon for zone display.

---

## `"ExitZoneNotification"`  
**Type: Boolean (0 or 1)**  
Toggles message display when leaving a PvP or Raid zone.

---

## `"ExitNotificationText"`  
**Type: String**  
Message shown when exiting a zone. Supports `{seconds}` and `{zonetype}` placeholders.

---

## `"ExitNotificationPanelPositionX/Y"`  
**Type: Float**  
Position of the exit notification panel on screen.

---

## `"NotificationPanelWidth/Height"`  
**Type: Float**  
Width and height of the zone exit panel.

---

## `"LoggingLevel"`  
**Type: Integer**  
Sets debug level of logging.  

See: [Logging Reference](https://github.com/Ninjin89/emm)

---

## `"AllowedRaidingPlayers"`  
**Type: Array of Strings**  
List of GUIDs allowed to raid.

---

## `"OnlyAllowLockPickInPvP"`  
**Type: Boolean (0 or 1)**  
Locks picking is only allowed in PvP zones if set to `1`.

---

## `"EnableLockpickingZoneCreation"`  
**Type: Boolean (0 or 1)**  
Creates a PvP zone temporarily while a player is lockpicking.

---

## `"LockPickZoneDeletionTime"`  
**Type: Float**  
Time in seconds after which the temporary PvP zone vanishes if lockpicking stops.

---

## `"EnableLockpickingNotification"`  
**Type: Boolean (0 or 1)**  
Sends a broadcast when someone is lockpicking.

---

## `"LockpickNotificationBroadcastRadius"`  
**Type: Float**  
Radius in meters for the lockpick broadcast.

---

## `"LockpickNotificationIconPath"`  
**Type: String**  
Icon shown on lockpick broadcast.

---

## `"LockpickNotificationTitle"` / `"LockpickNotificationMessage"`  
**Type: String**  
Notification title and message shown when lockpicking starts.

---

## `"LockpickNotificationColor"`  
**Type: Integer**  
Color for lockpicking message (ARGB integer).  
Use: [ARGB Color Tool](https://argb-int-calculator.netlify.app/)

---