# Troubleshooting Guide

This guide covers common issues and solutions for the NinjinsPvPPvE mod.

---

## Zone Visibility Issues

### Hide Zone Labels (Force Invisible)

To hide labels regardless of client settings, set the following in your zone configuration:

```json
"ZoneLabelColor": 1
```

This overrides client preferences and makes the label invisible.

#### Optional: Hide Static Zone Name on Map

If you're using a static zone and want to remove the name shown on the map, set:

```json
"displayName": " "
```

(A single space character.)

> You have to use either the expansion marker/icon system or my label system. Expansion does deliver Label + Icon.
> My label just places the displayname at the center coordinates of the zone, no icon function is delivered with my labels.

This suppresses map label rendering.

> **Note:** You can apply these settings directly in your `zones.json` file or using the Admin Menu → Zone Editor. Dynamic Zones need to be changed manually in zones.json! Dynamic Zones do not have `displayName` so you need to use the `ZoneLabelColor` method.

---

### Hide Entire Zones (Force Hidden)

To completely hide a zone on the map and prevent it from rendering for players:

#### Set in `zones.json` or use the Admin Zone Editor:

```json
"Hide": 1
```

This disables the zone from being displayed entirely.

#### Optional: Change the transparency to 0

```json
"zoneAlpha": 0
```

This makes sure the zone overlay is fully transparent.

> **Note:** You can apply these settings directly in your `zones.json` file or using the Admin Menu → Zone Editor. Dynamic Zones need to be changed manually in zones.json!

---

## Zone Configuration Issues

### My Zones Do Not Change Settings

> **Important:** Everything that is not inside `"Zones": []` is a **Dynamic Zone**!

These zones only use new changed settings after reload if the zone gets freshly created!

**Existing zones won't be affected by these changes until:**
- A server restart, OR
- The zone gets deleted and re-created

---

### Exit Countdown Notification is Stuck

Make sure each zone has a **unique name**:

✅ **Correct:**
```json
"name": "[PVP] - Krasnostav"
```
```json
"name": "[PVP] - Krasnostav 2"
```

❌ **Incorrect:**
```json
"name": "[PVP] - Krasnostav"
```
```json
"name": "[PVP] - Krasnostav"  // Same name!
```

**Never use the same name twice** - this will cause internal issues and is not intended to work that way!

---

### My Zones Do Not Overlap Correctly

This is always related to the **priority system**. You can assign a priority value between **1 and 15**. Any zone with a higher priority value takes precedence over zones with lower values.

#### Priority Rules:

- **Same Priority**: If two zones have the same priority, their drawn circles will be **combined**
- **Higher Priority**: If one has a higher priority, it will **take over** the overlapping area and be drawn on top
- **Mixed Shapes**: Overlapping between polygons and circles is **not supported** in the mod

#### Example:

- **Airdrop**: PvP Zone with priority **10**
- **PvE Zone**: Zone with priority **9**

If the airdrop lands inside the PvE zone, the Airdrop PvP zone takes over within its radius because it has the higher priority. Think of it like layers in Photoshop - the higher-priority zone appears on top.

If any zone is **fully inside** another zone with the **same priority**, the nested zone will not be drawn separately. They will be merged.

**Video Guides:**
- [Zone Priority Explanation](https://www.youtube.com/watch?v=8LBmpoxzPxA)
- [Advanced Zone Management](https://www.youtube.com/watch?v=HzVDzzAMOQ4)

---

## Flag Zone Issues

### My Flag Zones Do Not Work

Check the following:

1. **Make sure it is enabled** in MainConfig
2. **Make sure FlagPole is fully assembled**
3. **Make sure the zone Alpha color is not transparent**

```json
"zoneAlpha": 255  // Not 0!
```

---

## No-Vehicle Zones

### How Do No-Vehicle Zones Work?

You can now configure these settings in MainConfig:

```json
"DestroyVehicleParts": [
    "Engine"
],
"RemoveVehicleAttachments": [
    "CarBattery",
    "SparkPlug",
    "SeaChest",
    "Expansion_Landrover_Wheel",
    "WoodenCrate",
    "ExpansionAircraftBattery",
    "ExpansionHelicopterBattery"
],
"DestroyVehicleCargo": [
    "CarBattery",
    "AmmoBox",
    "ExpansionHelicopterBattery"
]
```

**Video Showcase:** [No-Vehicle Zones Tutorial](https://www.youtube.com/watch?v=pIul5Ohk5o4)

---

## First Person Issues

### Forcing into First Person Does Not Work

Check the following:

1. **If using LB-Masters Admin Mod**: Make sure to disable Admin-Mode because it will block the forcing
2. **Make sure the Zone has set** `forceFirstPerson` to `1`
3. **Priority**: Zones `forceFirstPerson` always have higher priority against `ForceFirstPersonGlobalPvP` & `ForceFirstPersonGlobalPvE`

---

## Raid Zone Issues

### What Do Raid Zones Do?

Raid zones are just raid type zones like PvP, PvE, Visual, Paintball. They are not integrated with Expansion territory or any other territory mod.

### Why Do I Get Bleeding in Raid Zones?

You get bleeding because you are **not allowed to enter raid zones**. You are not listed as an AllowedRaiding player in the MainConfig.

#### Solutions:

1. **Add yourself to the raiding list** in MainConfig:
   ```json
   "AllowedRaidingPlayers": [
       "YourPlayerGUID"
   ]
   ```

2. **Or enable "Allow any Player in Raid Zones"** in the Admin Menu under `Raid` → `Allow any Player in Raid Zones`

3. **Disable raiding action on flagpoles** in Admin Menu under `Raid` → `Disable Raiding Action on Flagpoles`

> **Note:** Only admins can remove players from the raiding list.

#### Raid Zone Purpose:

Raid type zones are meant for **events**. The system was created for servers that want raiding to be possible only for allowed players. It also ensures that PvE players can play without concerns, since raiding is only allowed in raid zones and only for those who choose to raid in teams.

**PvE players and bases cannot be attacked.**

You can setup what can be damaged and what not in Item-Rules Editor and in MainConfig you can decide if it should be based on player state or position checks - all explained in the wiki.

**Discord Discussion:** [Raid Zone Explanation](https://discord.com/channels/942804740767625277/1357586856291598396)

---

## Quick Reference

### Zone Types
- **PvP Zone**: `"type": 1`
- **PvE Zone**: `"type": 2`
- **Visual Zone**: `"type": 3`
- **Raid Zone**: `"type": 4`
- **Safe Zone**: `"type": 5`

### Priority Range
- **Minimum**: `1`
- **Maximum**: `15`
- **Default**: `10`

### Common Settings
- **Hide Zone**: `"Hide": 1`
- **Force First Person**: `"forceFirstPerson": 1`
- **No Logout**: `"NoLogOut": 1`
- **Draw Shape**: `"drawShape": 1`

---

## Still Need Help?

If you're still experiencing issues:

1. **Check the logs** with appropriate log level [Logging Behavior](https://github.com/Ninjin89/ninjinspvppvewiki/wiki/LogLevels)
2. **Verify your configuration** matches the examples in the wiki
3. **Test with a fresh zone** to rule out configuration issues
4. **Join the Discord** for community support: https://discord.gg/mEPT9KNSxs

---

## Related Documentation

- [MainConfig Settings](https://github.com/Ninjin89/ninjinspvppvewiki/wiki/Mainconfig)
- [ItemRules Configuration](https://github.com/Ninjin89/ninjinspvppvewiki/wiki/Itemrules)
- [Zones Configuration](https://github.com/Ninjin89/ninjinspvppvewiki/wiki/Zones)
- [Logging Behavior](https://github.com/Ninjin89/ninjinspvppvewiki/wiki/LogLevels)