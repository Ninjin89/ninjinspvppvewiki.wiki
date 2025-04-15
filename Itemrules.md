# ItemRules Configuration (ItemRules.json)

---

## `CantBeDamagedOnGround`
**Type:** `Array[String]`

Prevents listed items from being damaged while on the ground. Useful for items that should not be shootable or destroyed when dropped.

**Example:**
```json
"CantBeDamagedOnGround": [
  "default_item_1",
  "default_item_2"
]
```

---

## `DisallowedVehicles`
**Type:** `Array[String]`

Defines vehicle classes that are **not allowed** in zones using `UsesDisallowedVehicles`.

**Example:**
```json
"DisallowedVehicles": [
  "Transport",
  "ExpansionHelicopterScript",
  "RFFSHeli_base",
  "CarScript"
]
```

---

## `CantBeDamagedAnimalsinPvE`
**Type:** `Array[String]`

Prevents damage to listed animal classes inside PvE zones. Requires the NinjinsPvPPvE-Animal Mod.
- Does require: https://steamcommunity.com/sharedfiles/filedetails/?id=3440985685

**Example:**
```json
"CantBeDamagedAnimalsinPvE": [
  "Animal_Cat",
  "Animal_Horse",
  "Doggo"
]
```

---

## `PvEBlockedExplosivesDamage`
**Type:** `Array[String]`

Blocks explosive-type damage from the listed classnames while in PvE zones. Supports classnames and baseclasses.

**Example:**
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

## `CreateZoneWhenItemSpawned`
**Type:** `Object<String, DynamicZone>`

Creates a temporary zone around an item when it's spawned to the ground. The item must be on the ground and not inside a container.

**Example:**
```json
"CreateZoneWhenItemSpawned": {
  "Ninjin_EventItem1": {
    "type": 1,
    "priority": 10,
    "enableCustomMessages": 1,
    "customTitle": "Event ZONE",
    "customMessageEnter": "You entered an Event Zone!",
    "customMessageExit": "You exited the Event Zone!",
    "customIcon": "info",
    "notificationColor": -256,
    "days": "Monday Tuesday Wednesday Thursday Friday Saturday Sunday",
    "startHour": 0,
    "endHour": 24,
    "zoneAlpha": 255,
    "zoneRed": 0,
    "zoneGreen": 255,
    "zoneBlue": 0,
    "forceFirstPerson": 0,
    "radius": 100.0,
    "drawShape": 1
  }
}
```

---

## Notes
- Items must be on the ground to trigger zone creation via `CreateZoneWhenItemSpawned` in mainconfig set to 1.
- Use this feature carefully to avoid abuse through item persistence after server restarts.

---

