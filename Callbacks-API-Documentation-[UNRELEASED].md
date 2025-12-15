# NinjinsPvPPvE Callbacks API Documentation

A comprehensive guide to using the NinjinsPvPPvE Callbacks API for integrating your mod with zone events, player state changes, exit timers, and map drawing.

_**Currently mostly AI written because i am lazy i will adjust this as soon as i can and fix issues.**_

## Table of Contents

1. [Overview](#overview)
2. [Zone Event Callbacks](#zone-event-callbacks)
3. [Player State Change Callbacks](#player-state-change-callbacks)
4. [Exit Timer Callbacks](#exit-timer-callbacks)
5. [Zone Drawing Callbacks](#zone-drawing-callbacks)
6. [Integration Guide for Unsupported Map Mods](#integration-guide-for-unsupported-map-mods)
7. [Complete Examples](#complete-examples)

---

## Overview

The NinjinsPvPPvE mod provides a callback system that allows other mods to hook into zone-related events without modifying the core mod code. This API is designed to be:

- **Non-intrusive**: Your mod doesn't need to modify NinjinsPvPPvE files
- **Event-driven**: React to zone events as they happen
- **Per-player**: All callbacks receive the specific player instance
- **Universal**: Works with all supported map mods (and unsupported ones with integration)

### Available Callback Types

1. **ZoneEventCallback** - Fires when players enter/exit zones
2. **PlayerStateChangeCallback** - Fires when players transition between PvP/PvE/Raid/SafeZone states
3. **ExitTimerCallback** - Fires when exit timers start, update, or expire
4. **ZoneDrawingCallback** - Allows drawing custom zones on the map

### Quick Start: Registering All Callbacks

Here's an example of how to register all callback types in your mod's initialization:

```cpp
// In your mod's MissionServer.c file
modded class MissionServer
{
    override void OnInit()
    {
        super.OnInit();
        
        // Create callback instances
        // NOTE: Enforce Script doesn't support multiple inheritance, so we use separate classes
        MyZoneEventCallback zoneCallback = new MyZoneEventCallback();
        MyPlayerStateChangeCallback stateCallback = new MyPlayerStateChangeCallback();
        MyExitTimerCallback timerCallback = new MyExitTimerCallback();
        
        // Register server-side callbacks
        PlayerZoneController.RegisterZoneEventCallback(zoneCallback);
        PlayerZoneController.RegisterPlayerStateChangeCallback(stateCallback);
        PlayerZoneController.RegisterExitTimerCallback(timerCallback);
        
        Print("[MyMod] All server-side callbacks registered successfully (zone, state, timer).");
    }
}

// For client-side map drawing callbacks in MissionGameplay.c
modded class MissionGameplay
{
    override void OnInit()
    {
        super.OnInit();
        
        // Register drawing callback on client side
        MyZoneDrawingCallback drawingCallback = new MyZoneDrawingCallback();
        MapDrawer.RegisterZoneDrawingCallback(drawingCallback);
        
        Print("[MyMod] Drawing callback registered successfully.");
    }
}
```

**Important Notes:**
- **Server-side callbacks** (ZoneEvent, PlayerStateChange, ExitTimer) must be registered in `MissionServer.OnInit()` on the **server**
- **Client-side callbacks** (ZoneDrawing) must be registered on the **client** (e.g., in `MissionGameplay.c` or map menu `Init()`)
- Each callback type requires a separate class (Enforce Script doesn't support multiple inheritance)
- Callbacks are registered globally and will fire for all players/events

---

## Zone Event Callbacks

Zone event callbacks fire whenever a player enters or exits any zone, regardless of zone type.

### Interface

```cpp
class ZoneEventCallback
{
    // Called when a player enters any zone
    // @param player - The player entering the zone
    // @param zone - The zone being entered
    void OnZoneEnter(PlayerBase player, ZoneBase zone) {}
    
    // Called when a player exits any zone
    // @param player - The player exiting the zone
    // @param zone - The zone being exited
    void OnZoneExit(PlayerBase player, ZoneBase zone) {}
}
```

### Registration

**Server-side only** (zone events are server-side):

```cpp
// In your mod's MissionServer.c file
modded class MissionServer
{
    override void OnInit()
    {
        super.OnInit();
        
        // Create and register the callback
        MyZoneCallback myCallback = new MyZoneCallback();
        PlayerZoneController.RegisterZoneEventCallback(myCallback);
    }
}

// Define your callback class
class MyZoneCallback : ZoneEventCallback
{
    override void OnZoneEnter(PlayerBase player, ZoneBase zone)
    {
        if (!player || !zone)
            return;
        
        string zoneName = zone.GetName();
        string playerName = "Unknown";
        if (player.GetIdentity())
            playerName = player.GetIdentity().GetName();
        
        // Your custom logic here (e.g., play sound, send notification)
        Print("[MyMod] " + playerName + " entered zone: " + zoneName);
    }
    
    override void OnZoneExit(PlayerBase player, ZoneBase zone)
    {
        if (!player || !zone)
            return;
        
        // Your custom logic here
    }
}
```

### Unregistration

```cpp
PlayerZoneController.UnregisterZoneEventCallback(myCallback);
```

### Example Code and Output

Here's a complete example showing how to implement a zone event callback and what the output looks like:

**Code:**
```cpp
// In your mod's MissionServer.c file
modded class MissionServer
{
    override void OnInit()
    {
        super.OnInit();
        
        // Create and register the callback
        MyZoneCallback myCallback = new MyZoneCallback();
        PlayerZoneController.RegisterZoneEventCallback(myCallback);
    }
}

// Define your callback class
class MyZoneCallback : ZoneEventCallback
{
    override void OnZoneEnter(PlayerBase player, ZoneBase zone)
    {
        if (!player || !zone)
            return;
        
        string zoneName = zone.GetName();
        string playerName = "Unknown";
        if (player.GetIdentity())
            playerName = player.GetIdentity().GetName();
        
        string zoneType = "Unknown";
        switch (zone.type)
        {
            case ZONE_TYPE_PVP: zoneType = "PvP"; break;
            case ZONE_TYPE_PVE: zoneType = "PvE"; break;
            case ZONE_TYPE_RAID: zoneType = "Raid"; break;
            case ZONE_TYPE_SAFEZONE: zoneType = "SafeZone"; break;
            case ZONE_TYPE_VISUAL: zoneType = "Visual"; break;
            case ZONE_TYPE_PAINTBALL: zoneType = "Paintball"; break;
        }
        
        Print("[MyMod] ===== ZONE ENTER =====");
        Print("[MyMod] Player: " + playerName);
        Print("[MyMod] Zone Name: " + zoneName);
        Print("[MyMod] Zone Type: " + zoneType);
        Print("[MyMod] Zone Priority: " + zone.priority);
        Print("[MyMod] ======================");
    }
    
    override void OnZoneExit(PlayerBase player, ZoneBase zone)
    {
        if (!player || !zone)
            return;
        
        string zoneName = zone.GetName();
        string playerName = "Unknown";
        if (player.GetIdentity())
            playerName = player.GetIdentity().GetName();
        
        string zoneType = "Unknown";
        switch (zone.type)
        {
            case ZONE_TYPE_PVP: zoneType = "PvP"; break;
            case ZONE_TYPE_PVE: zoneType = "PvE"; break;
            case ZONE_TYPE_RAID: zoneType = "Raid"; break;
            case ZONE_TYPE_SAFEZONE: zoneType = "SafeZone"; break;
            case ZONE_TYPE_VISUAL: zoneType = "Visual"; break;
            case ZONE_TYPE_PAINTBALL: zoneType = "Paintball"; break;
        }
        
        Print("[MyMod] ===== ZONE EXIT =====");
        Print("[MyMod] Player: " + playerName);
        Print("[MyMod] Zone Name: " + zoneName);
        Print("[MyMod] Zone Type: " + zoneType);
        Print("[MyMod] Zone Priority: " + zone.priority);
        Print("[MyMod] ======================");
    }
}
```

**Output (from server log):**
```
[ZoneCallback] Calling OnZoneEnter for zone: Zone 2
[MyMod] ===== ZONE ENTER =====
[MyMod] Player: Survivor
[MyMod] Zone Name: Zone 2
[MyMod] Zone Type: PvP
[MyMod] Zone Priority: 10
[MyMod] ======================

[ZoneCallback] Calling OnZoneExit for zone: Zone 2
[MyMod] ===== ZONE EXIT =====
[MyMod] Player: Survivor
[MyMod] Zone Name: Zone 2
[MyMod] Zone Type: PvP
[MyMod] Zone Priority: 10
[MyMod] ======================
```

This example shows a player named "Survivor" entering and exiting "Zone 2", which is a PvP zone with priority 10. Your callback receives the `PlayerBase` and `ZoneBase` objects, allowing you to access all zone information dynamically.

### Use Cases

- **Sound Mods**: Play zone-specific sounds when players enter/exit
- **Notification Systems**: Send custom notifications to players
- **Statistics Tracking**: Log zone entry/exit events
- **Custom UI**: Update UI elements based on zone changes

---

## Player State Change Callbacks

Player state change callbacks fire when players transition between different zone states (PvP, PvE, Raid, SafeZone).

### Interface

```cpp
class PlayerStateChangeCallback
{
    void OnPlayerEnteredPvP(PlayerBase player) {}
    void OnPlayerExitedPvP(PlayerBase player) {}
    void OnPlayerEnteredPvE(PlayerBase player) {}
    void OnPlayerExitedPvE(PlayerBase player) {}
    void OnPlayerEnteredRaid(PlayerBase player) {}
    void OnPlayerExitedRaid(PlayerBase player) {}
    void OnPlayerEnteredSafeZone(PlayerBase player) {}
    void OnPlayerExitedSafeZone(PlayerBase player) {}
}
```

### Registration

**Server-side only**:

```cpp
// In your mod's MissionServer.c file
modded class MissionServer
{
    override void OnInit()
    {
        super.OnInit();
        
        // Create and register the callback
        MyStateCallback myCallback = new MyStateCallback();
        PlayerZoneController.RegisterPlayerStateChangeCallback(myCallback);
    }
}

// Define your callback class
class MyStateCallback : PlayerStateChangeCallback
{
    override void OnPlayerEnteredPvP(PlayerBase player)
    {
        if (!player)
            return;
        
        // Your custom logic here
        // Example: Enable PvP-specific features
        Print("[MyMod] Player entered PvP zone");
    }
    
    override void OnPlayerExitedPvP(PlayerBase player)
    {
        if (!player)
            return;
        
        // Your custom logic here
    }
    
    // Implement all other methods...
}
```

### Use Cases

- **UI Mods**: Update HUD elements based on current zone state
- **Sound Mods**: Play state-specific background music or sounds
- **Gameplay Mods**: Enable/disable features based on zone state
- **Anti-Cheat**: Monitor state transitions for suspicious behavior

---

## Exit Timer Callbacks

Exit timer callbacks fire when exit timers start, update (each tick), or expire for players leaving zones.

### Interface

```cpp
class ExitTimerCallback
{
    // Called when an exit timer starts
    // @param player - The player the timer is for
    // @param zoneType - The zone type (ZONE_TYPE_PVP, ZONE_TYPE_PVE, ZONE_TYPE_RAID, ZONE_TYPE_SAFEZONE)
    // @param duration - The duration of the timer in seconds
    void OnExitTimerStarted(PlayerBase player, int zoneType, float duration) {}
    
    // Called when an exit timer expires
    // @param player - The player the timer expired for
    // @param zoneType - The zone type
    void OnExitTimerExpired(PlayerBase player, int zoneType) {}
    
    // Called when an exit timer updates (each tick)
    // @param player - The player the timer is for
    // @param zoneType - The zone type
    // @param remainingTime - The remaining time in seconds
    void OnExitTimerUpdated(PlayerBase player, int zoneType, float remainingTime) {}
}
```

### Zone Type Constants

```cpp
ZONE_TYPE_PVP       // PvP zone
ZONE_TYPE_PVE       // PvE zone
ZONE_TYPE_RAID      // Raid zone
ZONE_TYPE_SAFEZONE  // SafeZone
```

### Registration

**Server-side only**:

```cpp
// In your mod's MissionServer.c file
modded class MissionServer
{
    override void OnInit()
    {
        super.OnInit();
        
        // Create and register the callback
        MyTimerCallback myCallback = new MyTimerCallback();
        PlayerZoneController.RegisterExitTimerCallback(myCallback);
    }
}

// Define your callback class
class MyTimerCallback : ExitTimerCallback
{
    override void OnExitTimerStarted(PlayerBase player, int zoneType, float duration)
    {
        if (!player)
            return;
        
        // Your custom logic here
        // Example: Show timer UI to player
        Print("[MyMod] Exit timer started: " + duration + " seconds");
    }
    
    override void OnExitTimerUpdated(PlayerBase player, int zoneType, float remainingTime)
    {
        if (!player)
            return;
        
        // Your custom logic here
        // Example: Update timer display
    }
    
    override void OnExitTimerExpired(PlayerBase player, int zoneType)
    {
        if (!player)
            return;
        
        // Your custom logic here
        // Example: Play sound, show notification
        Print("[MyMod] Exit timer expired!");
    }
}
```

### Use Cases

- **UI Mods**: Display custom exit timer countdown
- **Sound Mods**: Play tick sounds or warning sounds
- **Notification Systems**: Send timer updates to players
- **Gameplay Mods**: Trigger actions when timers expire

---

## Zone Drawing Callbacks

Zone drawing callbacks allow you to draw custom zones, shapes, and labels on the map. This works with all map mods that integrate with MapDrawer.

**Important**: Zone drawing callbacks are **only for drawing visual elements on the map**. They do NOT provide zone-related functionality like zone entry/exit events, player state changes, or exit timers. For those features, use the server-side callbacks (ZoneEventCallback, PlayerStateChangeCallback, ExitTimerCallback) registered in `MissionServer.OnInit()`.

### Interface

```cpp
class ZoneDrawingCallback
{
    // Called before zones are drawn - mods can draw their own zones here
    // @param mapDrawer - The MapDrawer instance providing access to drawing methods
    // @param zones - Array of all zones that will be drawn
    void OnBeforeZonesDrawn(MapDrawer mapDrawer, array<ref ZoneBase> zones) {}
    
    // Called after zones are drawn - mods can draw overlays or additional content here
    // @param mapDrawer - The MapDrawer instance providing access to drawing methods
    // @param zones - Array of all zones that were drawn
    void OnAfterZonesDrawn(MapDrawer mapDrawer, array<ref ZoneBase> zones) {}
}
```

### Drawing Methods

The `MapDrawer` instance provides the following methods:

#### DrawCircle

```cpp
void DrawCircle(
    vector pos,              // World position (center of circle)
    float radius,            // Radius in meters
    int color,              // ARGB color (e.g., ARGB(255, 255, 0, 0) for red)
    bool drawStrike = false, // Whether to draw strike lines
    bool hideWhenNested = true, // Whether to hide when nested in other zones
    int priority = 1        // Drawing priority (higher = drawn on top)
)
```

#### DrawPolygon

```cpp
void DrawPolygon(
    array<vector> vertices,  // Array of world positions forming the polygon
    int color,              // ARGB color
    bool drawStrike = false, // Whether to draw strike lines
    bool hideWhenNested = true, // Whether to hide when nested in other zones
    int priority = 1        // Drawing priority (higher = drawn on top)
)
```

#### DrawLabel

```cpp
void DrawLabel(
    vector worldPos,        // World position where to draw the label
    string label,           // Text to display
    int color,              // ARGB color
    float offsetYPixels = 0, // Vertical offset in pixels (optional)
    vector customOffsetMeters = "0 0 0" // Custom offset in meters (optional)
)
```

### Registration

**Client-side only** (map drawing happens on client):

You can register drawing callbacks in `MissionGameplay.OnInit()` or in your map menu's `Init()` method. 

**Note**: If you're integrating with a custom map menu (unsupported map mod), use the map menu example below instead of `MissionGameplay.OnInit()`. This ensures the callback is registered when your specific map menu initializes.

**Option 1: Register in MissionGameplay.OnInit()** (Recommended for supported map mods)

```cpp
// In your mod's MissionGameplay.c file
modded class MissionGameplay
{
    override void OnInit()
    {
        super.OnInit();
        
        // Register drawing callback on client side
        MyDrawingCallback myCallback = new MyDrawingCallback();
        MapDrawer.RegisterZoneDrawingCallback(myCallback);
        
        Print("[MyMod] Drawing callback registered successfully.");
    }
}

// Define your callback class
class MyDrawingCallback : ZoneDrawingCallback
{
    override void OnBeforeZonesDrawn(MapDrawer mapDrawer, array<ref ZoneBase> zones)
    {
        if (!mapDrawer || !zones)
            return;
        
        // Draw your custom zones before default zones
        // Example: Draw a custom circle
        vector customPos = "5000 0 5000";
        float radius = 300.0;
        int color = ARGB(255, 0, 255, 0); // Green
        mapDrawer.DrawCircle(customPos, radius, color, false, false, 5);
    }
    
    override void OnAfterZonesDrawn(MapDrawer mapDrawer, array<ref ZoneBase> zones)
    {
        if (!mapDrawer || !zones)
            return;
        
        // Draw overlays or additional content after default zones
        // Example: Draw a label
        vector labelPos = "5000 0 5000";
        mapDrawer.DrawLabel(labelPos, "My Custom Zone", ARGB(255, 255, 255, 255));
    }
}
```

**Option 2: Register in your map menu's Init() method** (Required for custom/unsupported map mods)

If you're integrating with a custom map menu that isn't natively supported, register the callback in your map menu's `Init()` method. This ensures the callback is available when your specific map menu is used:

```cpp
// In your map menu modded class (e.g., MapMenu, ExpansionMapMenu, MyCustomMapMenu, etc.)
modded class MyCustomMapMenu  // Replace with your map menu class name
{
    override Widget Init()  // Or OnInit(), or whatever initialization method exists
    {
        super.Init();
        
        // Register drawing callback
        MyDrawingCallback myCallback = new MyDrawingCallback();
        MapDrawer.RegisterZoneDrawingCallback(myCallback);
        
        Print("[MyMod] Drawing callback registered for custom map menu.");
        
        return layoutRoot;
    }
}
```

**When to use each option:**
- Use **Option 1** (`MissionGameplay.OnInit()`) if you want the callback to work with all supported map mods (vanilla, Expansion, VPP, LB, COT, etc.)
- Use **Option 2** (map menu `Init()`) if you're integrating with a custom/unsupported map mod and want the callback registered specifically when that map menu initializes

### Color Format

Colors use ARGB format: `ARGB(alpha, red, green, blue)`

- **Alpha**: 0-255 (transparency, 255 = fully opaque)
- **Red**: 0-255
- **Green**: 0-255
- **Blue**: 0-255

Examples:
- `ARGB(255, 255, 0, 0)` - Red
- `ARGB(255, 0, 255, 0)` - Green
- `ARGB(255, 0, 0, 255)` - Blue
- `ARGB(255, 255, 255, 0)` - Yellow
- `ARGB(255, 255, 255, 255)` - White
- `ARGB(128, 255, 0, 0)` - Semi-transparent red

### Use Cases

- **Custom Zone Visualization**: Draw additional zones not in the config
- **Event Zones**: Draw temporary zones for events
- **Admin Tools**: Draw custom markers for admins
- **Map Overlays**: Add custom information to the map

---

## Integration Guide for Unsupported Map Mods

If you're using a map mod that isn't natively supported by NinjinsPvPPvE, you can integrate it yourself to enable zone drawing and callbacks.

### Step 1: Find the Map Menu Class

Identify the class name of your map mod's menu. Common patterns:
- `*MapMenu`
- `*MapForm`
- `*MapUI`

### Step 2: Create Integration File

Create a new file in your mod (or modify the map mod if you have access):

```cpp
// Example: MyCustomMap.c
modded class MyCustomMapMenu  // Replace with your map menu class name
{
    private ref MapDrawer m_MapDrawer;
    private CanvasWidget m_DrawCanvas;
    private MapWidget m_MapWidget;
    private float m_LastZoneRequestTime = 0;
    private const float ZONE_REQUEST_COOLDOWN = 10.0;
    
    override Widget Init()  // Or OnInit(), or whatever initialization method exists
    {
        super.Init();  // Call parent initialization
        
        // Find the MapWidget - adjust widget name as needed
        m_MapWidget = MapWidget.Cast(layoutRoot.FindAnyWidget("Map"));
        // Alternative widget names to try:
        // - "Map_Widget"
        // - "map_widget"
        // - "MapWidget"
        
        if (!m_MapWidget)
        {
            NinjinsPvPPvE.LogWarning("[MyCustomMap] ERROR: MapWidget not found.");
            return layoutRoot;
        }
        
        // Clean up any existing canvas
        CanvasWidget oldCanvas = CanvasWidget.Cast(m_MapWidget.FindAnyWidget("ninjindrawCanvas"));
        if (oldCanvas)
        {
            oldCanvas.Unlink();
            oldCanvas = null;
        }
        
        // Reset any existing MapDrawer instance
        MapDrawer.ResetInstance(m_MapWidget);
        
        // Create the drawing canvas
        Widget canvasLayout = GetGame().GetWorkspace().CreateWidgets(
            "NinjinsPvPPvE/gui/layouts/NinjinsMapCanvasOnly.layout", 
            m_MapWidget
        );
        
        if (!canvasLayout)
        {
            NinjinsPvPPvE.LogWarning("[MyCustomMap] ERROR: Failed to load canvas layout.");
            return layoutRoot;
        }
        
        // Get the canvas widget
        m_DrawCanvas = CanvasWidget.Cast(canvasLayout.FindAnyWidget("ninjindrawCanvas"));
        if (!m_DrawCanvas)
        {
            NinjinsPvPPvE.LogWarning("[MyCustomMap] ERROR: drawCanvas not found in layout.");
            return layoutRoot;
        }
        
        // Initialize MapDrawer
        m_MapDrawer = MapDrawer.GetInstance(m_MapWidget, m_DrawCanvas);
        if (!m_MapDrawer)
        {
            NinjinsPvPPvE.LogWarning("[MyCustomMap] ERROR: Failed to initialize MapDrawer.");
        }
        
        return layoutRoot;
    }
    
    override void OnShow()  // Or whatever method is called when map opens
    {
        super.OnShow();
        
        // Request zones from server (with cooldown)
        float currentTime = GetGame().GetTickTime();
        float timeSinceLastRequest = currentTime - m_LastZoneRequestTime;
        if (timeSinceLastRequest > ZONE_REQUEST_COOLDOWN)
        {
            GetRPCManager().SendRPC("NinjinsPvPPvE", "RequestZones", NULL, true, null);
            m_LastZoneRequestTime = currentTime;
        }
        
        // Update zones on map
        if (!m_MapDrawer)
            return;
            
        MissionGameplay mission = MissionGameplay.Cast(GetGame().GetMission());
        if (!mission)
            return;
            
        array<ref ZoneBase> zones = mission.GetCachedZones();
        if (zones && zones.Count() > 0)
        {
            bool drawLabels = g_MainConfig && g_MainConfig.DrawNamesOnZones;
            m_MapDrawer.UpdateZones(zones, drawLabels);
        }
    }
    
    override void Update(float timeslice)  // Or OnUpdate(), etc.
    {
        super.Update(timeslice);
        
        // Trigger map updates
        if (m_MapDrawer && m_MapDrawer.HasValidWidget())
        {
            m_MapDrawer.TriggerUpdate();
        }
    }
    
    override void OnHide()  // Or OnClose(), etc.
    {
        super.OnHide();
        
        // Clean up
        MapDrawer.ResetInstance(m_MapWidget);
        m_MapDrawer = null;
        m_DrawCanvas = null;
    }
}
```

### Step 3: Key Points

1. **Widget Name**: The MapWidget name may vary. Common names:
   - `"Map"`
   - `"Map_Widget"`
   - `"map_widget"`
   - `"MapWidget"`

2. **Method Names**: The method names may differ:
   - `Init()` vs `OnInit()`
   - `OnShow()` vs `Show()`
   - `Update()` vs `OnUpdate()`
   - `OnHide()` vs `OnClose()` vs `Close()`

3. **Layout Path**: The canvas layout path is always:
   ```
   "NinjinsPvPPvE/gui/layouts/NinjinsMapCanvasOnly.layout"
   ```

4. **RPC Call**: To request zones from server:
   ```cpp
   GetRPCManager().SendRPC("NinjinsPvPPvE", "RequestZones", NULL, true, null);
   ```

### Step 4: Testing

1. Open your map mod
2. Check the RPT log for any errors
3. Zones should appear on the map
4. Your drawing callbacks should fire

### Troubleshooting

**Problem**: MapWidget not found
- **Solution**: Check the widget hierarchy in your map mod's layout file
- Use `FindAnyWidget()` with different widget names
- Check if the widget is created dynamically

**Problem**: Canvas not drawing
- **Solution**: Ensure the canvas layout is loaded correctly
- Check that `m_DrawCanvas` is not null
- Verify `UpdateZones()` is being called

**Problem**: Zones not appearing
- **Solution**: Ensure `RequestZones` RPC is being sent
- Check that `mission.GetCachedZones()` returns zones
- Verify `UpdateZones()` is called after zones are received

---

## Complete Examples

### Example: Registering All Callback Types

Here's a complete example showing how to register all callback types in your mod's initialization:

```cpp
// In your mod's MissionServer.c file
modded class MissionServer
{
    override void OnInit()
    {
        super.OnInit();
        
        // Register callbacks for zone events (for testing/debugging or production use)
        // NOTE: Enforce Script doesn't support multiple inheritance, so we use separate classes
        MyZoneEventCallback zoneCallback = new MyZoneEventCallback();
        MyPlayerStateChangeCallback stateCallback = new MyPlayerStateChangeCallback();
        MyExitTimerCallback timerCallback = new MyExitTimerCallback();
        
        // Register server-side callbacks
        PlayerZoneController.RegisterZoneEventCallback(zoneCallback);
        PlayerZoneController.RegisterPlayerStateChangeCallback(stateCallback);
        PlayerZoneController.RegisterExitTimerCallback(timerCallback);
        
        Print("[MyMod] All server-side callbacks registered successfully (zone, state, timer).");
    }
}

// For client-side map drawing in MissionGameplay.c
modded class MissionGameplay
{
    override void OnInit()
    {
        super.OnInit();
        
        // Register drawing callback on client side
        MyZoneDrawingCallback drawingCallback = new MyZoneDrawingCallback();
        MapDrawer.RegisterZoneDrawingCallback(drawingCallback);
        
        Print("[MyMod] Drawing callback registered successfully.");
    }
}
```

### Example 1: Sound Mod Integration

This example shows how to play a sound when a player enters/exits a specific zone. This is a complete, working implementation based on the NinjinsSoundMod test mod.

**Important**: DayZ requires `CfgSoundShaders` and `CfgSoundSets` (not `CfgSounds`) for `SEffectManager.PlaySound()` to work correctly. The sound name must end with `_SoundSet`.

#### Step 1: Configure Sounds in config.cpp

**File**: `MySoundMod/config.cpp`

```cpp
class CfgSoundShaders
{
	class MySoundMod_SoundShader_ZoneEnter
	{
		samples[] = { {"MySoundMod\sounds\zone_enter.ogg", 1} };
		range = 30;        // Sound radius in meters
		volume = 1.0;      // Volume level (0.0 to 1.0)
		rangeCurve[] = {
			{0, 1},        // At 0m: 100% volume
			{15, 0.5},     // At 15m: 50% volume
			{30, 0.1}      // At 30m: 10% volume
		};
	};
	
	class MySoundMod_SoundShader_ZoneExit
	{
		samples[] = { {"MySoundMod\sounds\zone_exit.ogg", 1} };
		range = 30;
		volume = 1.0;
		rangeCurve[] = {
			{0, 1},
			{15, 0.5},
			{30, 0.1}
		};
	};
};

class CfgSoundSets
{
	class MySoundMod_SoundZoneEnter_SoundSet
	{
		soundShaders[] = {"MySoundMod_SoundShader_ZoneEnter"};
	};
	
	class MySoundMod_SoundZoneExit_SoundSet
	{
		soundShaders[] = {"MySoundMod_SoundShader_ZoneExit"};
	};
};
```

**Note**: 
- Place your `.ogg` sound files in `MySoundMod\sounds\` directory
- The path in `samples[]` should use backslashes: `"MySoundMod\sounds\zone_enter.ogg"`
- SoundSet names must end with `_SoundSet` suffix

#### Step 2: Create Zone Callback (Server-side)

**File**: `MySoundMod/scripts/5_Mission/ZoneSoundCallback.c`

```cpp
class ZoneSoundCallback : ZoneEventCallback
{
    override void OnZoneEnter(PlayerBase player, ZoneBase zone)
    {
        if (!player || !zone)
            return;
        
        string zoneName = zone.GetName();
        
        // Only play sound for specific zone name
        if (zoneName != "SoundZone")
            return;
        
        string playerName = "Unknown";
        if (player.GetIdentity())
            playerName = player.GetIdentity().GetName();
        
        Print("[ZoneSoundCallback] Player " + playerName + " entered zone: " + zoneName);
        
        // Send RPC to client to play enter sound
        PlayerIdentity playerIdentity = player.GetIdentity();
        if (playerIdentity)
        {
            GetRPCManager().SendRPC("MySoundMod", "PlayZoneEnterSound", new Param1<string>(zoneName), true, playerIdentity);
        }
    }
    
    override void OnZoneExit(PlayerBase player, ZoneBase zone)
    {
        if (!player || !zone)
            return;
        
        string zoneName = zone.GetName();
        
        // Only play sound for specific zone name
        if (zoneName != "SoundZone")
            return;
        
        string playerName = "Unknown";
        if (player.GetIdentity())
            playerName = player.GetIdentity().GetName();
        
        Print("[ZoneSoundCallback] Player " + playerName + " exited zone: " + zoneName);
        
        // Send RPC to client to play exit sound
        PlayerIdentity playerIdentity = player.GetIdentity();
        if (playerIdentity)
        {
            GetRPCManager().SendRPC("MySoundMod", "PlayZoneExitSound", new Param1<string>(zoneName), true, playerIdentity);
        }
    }
}
```

#### Step 3: Register Callback in MissionServer.c (Server-side)

**File**: `MySoundMod/scripts/5_Mission/MissionServer.c`

```cpp
modded class MissionServer extends MissionBase
{
	private ref ZoneSoundCallback m_ZoneSoundCallback;
	
	override void OnInit()
	{
		super.OnInit();
		
		// Register zone event callback for sound playback
		m_ZoneSoundCallback = new ZoneSoundCallback();
		PlayerZoneController.RegisterZoneEventCallback(m_ZoneSoundCallback);
		
		Print("[MySoundMod] Zone sound callback registered successfully.");
	}
}
```

#### Step 4: Handle RPCs and Play Sounds (Client-side)

**File**: `MySoundMod/scripts/5_Mission/missionGameplay.c`

```cpp
modded class MissionGameplay extends MissionBase
{
	override void OnInit()
	{
		super.OnInit();
		
		// Register RPCs for sound playback
		GetRPCManager().AddRPC("MySoundMod", "PlayZoneEnterSound", this, SingleplayerExecutionType.Client);
		GetRPCManager().AddRPC("MySoundMod", "PlayZoneExitSound", this, SingleplayerExecutionType.Client);
		
		Print("[MySoundMod] RPC handlers registered successfully.");
	}
	
	// RPC handler for zone enter sound
	void PlayZoneEnterSound(CallType type, ParamsReadContext ctx, PlayerIdentity sender, Object target)
	{
		Param1<string> data;
		if (!ctx.Read(data))
			return;
		
		string zoneName = data.param1;
		
		// Get the local player (use safe casting)
		PlayerBase player = PlayerBase.Cast(GetGame().GetPlayer());
		if (!player)
			return;
		
		// Play sound at player's position
		// IMPORTANT: Use the SoundSet name (ends with _SoundSet), not the file path
		string soundPath = "MySoundMod_SoundZoneEnter_SoundSet";
		vector playerPos = player.GetPosition();
		
		// Play 3D sound at player position
		SEffectManager.PlaySound(soundPath, playerPos);
		
		Print("[MySoundMod] Playing enter sound for zone: " + zoneName);
	}
	
	// RPC handler for zone exit sound
	void PlayZoneExitSound(CallType type, ParamsReadContext ctx, PlayerIdentity sender, Object target)
	{
		Param1<string> data;
		if (!ctx.Read(data))
			return;
		
		string zoneName = data.param1;
		
		// Get the local player (use safe casting)
		PlayerBase player = PlayerBase.Cast(GetGame().GetPlayer());
		if (!player)
			return;
		
		// Play sound at player's position
		string soundPath = "MySoundMod_SoundZoneExit_SoundSet";
		vector playerPos = player.GetPosition();
		
		// Play 3D sound at player position
		SEffectManager.PlaySound(soundPath, playerPos);
		
		Print("[MySoundMod] Playing exit sound for zone: " + zoneName);
	}
}
```

#### Complete File Structure

```
MySoundMod/
├── config.cpp                              (Contains CfgSoundShaders and CfgSoundSets)
├── sounds/
│   ├── zone_enter.ogg                      (Your sound file)
│   └── zone_exit.ogg                      (Your sound file)
└── scripts/
    └── 5_Mission/
        ├── MissionServer.c                 (Server-side: Register callback)
        ├── missionGameplay.c               (Client-side: RPC handlers)
        └── ZoneSoundCallback.c             (Server-side: Callback implementation)
```

**File Locations Summary:**
- `config.cpp` - Root of mod directory
- `sounds/zone_enter.ogg` - Sound files directory
- `sounds/zone_exit.ogg` - Sound files directory
- `scripts/5_Mission/MissionServer.c` - Server-side initialization
- `scripts/5_Mission/missionGameplay.c` - Client-side RPC handlers
- `scripts/5_Mission/ZoneSoundCallback.c` - Server-side callback class

#### Key Points

1. **Sound Configuration**: Use `CfgSoundShaders` and `CfgSoundSets`, not `CfgSounds`
2. **SoundSet Naming**: SoundSet names must end with `_SoundSet` suffix
3. **Sound Path**: Use the SoundSet name (e.g., `"MySoundMod_SoundZoneEnter_SoundSet"`), not the file path
4. **Safe Casting**: Always use `PlayerBase.Cast()` when getting the player
5. **Ref Keyword**: Use `ref` for callback member variables in MissionServer
6. **Zone Filtering**: Check zone name in the callback if you only want sounds for specific zones

This implementation has been tested and works correctly with NinjinsPvPPvE.

### Example 2: Custom Map Drawing

```cpp
// CustomMapOverlay.c
class CustomMapOverlayCallback : ZoneDrawingCallback
{
    override void OnAfterZonesDrawn(MapDrawer mapDrawer, array<ref ZoneBase> zones)
    {
        if (!mapDrawer || !zones)
            return;
        
        // Draw a custom event zone
        vector eventCenter = "6000 0 6000";
        float eventRadius = 500.0;
        int eventColor = ARGB(200, 255, 165, 0); // Orange, semi-transparent
        
        mapDrawer.DrawCircle(eventCenter, eventRadius, eventColor, true, false, 10);
        mapDrawer.DrawLabel(eventCenter, "Event Zone", ARGB(255, 255, 255, 255));
        
        // Draw a custom polygon
        array<vector> polygonVertices = {
            "5500 0 5500",
            "5500 0 6500",
            "6500 0 6500",
            "6500 0 5500"
        };
        int polyColor = ARGB(180, 0, 255, 255); // Cyan, more transparent
        mapDrawer.DrawPolygon(polygonVertices, polyColor, false, false, 8);
    }
}

// In MissionGameplay.c or map menu Init
void CustomMapOverlayInit()
{
    CustomMapOverlayCallback callback = new CustomMapOverlayCallback();
    MapDrawer.RegisterZoneDrawingCallback(callback);
}
```

### Example 3: UI Mod with State Changes

```cpp
// UIMod.c
class UIModStateCallback : PlayerStateChangeCallback
{
    override void OnPlayerEnteredPvP(PlayerBase player)
    {
        if (!player || player != GetGame().GetPlayer())
            return;
        
        // Update UI to show PvP mode
        // Your UI update code here
        Print("[UIMod] PvP mode activated!");
    }
    
    override void OnPlayerExitedPvP(PlayerBase player)
    {
        if (!player || player != GetGame().GetPlayer())
            return;
        
        // Update UI to show normal mode
        Print("[UIMod] PvP mode deactivated!");
    }
    
    // Implement other methods...
}

// In MissionServer.c
void UIModInit()
{
    UIModStateCallback callback = new UIModStateCallback();
    PlayerZoneController.RegisterPlayerStateChangeCallback(callback);
}
```

### Example 4: No Vehicle Zone

Teleport Players out of zone to Green Mountain while in disallowed vehicleType.

This example shows how to detect when players enter a specific zone and teleport them (and their vehicle) to a safe location if they're in a disallowed vehicle type. Players on foot or in allowed vehicles are not teleported.

**File**: `NinjinsCallBackTestMod/scripts/5_Mission/NinjinsCallBackTest.c`

```cpp
// Handles zone enter/exit events and teleports the player to Green Mountain

class NinjinsCallBackTest : ZoneEventCallback
{
    override void OnZoneEnter(PlayerBase player, ZoneBase zone)
    {
        if (!player || !zone)
            return;
        
        string zoneName = zone.GetName();
        
        // Only teleport player for specific zone name
        if (zoneName != "SoundZone")
            return;
        
        string playerName = "Unknown";
        if (player.GetIdentity())
            playerName = player.GetIdentity().GetName();
        
        Print("[NinjinsCallBackTest] Player " + playerName + " entered zone: " + zoneName);
        
        // Teleport player to Green Mountain
        vector greenMountainPos = "3710.86 402 5998.8";
        
        // List of disallowed vehicles, players in these vehicles WILL be teleported out
        array<string> disallowedVehicles = {
            "Boat_01_Orange",
            "OffroadHatchback",
            "CivilianSedan",
            "Truck_01_Covered"
        };
        
        // Handle vehicle teleportation, teleport OUT if player is IN a disallowed vehicle
        HumanCommandVehicle hcv;
        Transport transport;
        bool isDisallowed = false;
        string vehicleType = "";
        
        if (player.IsInTransport())
        {
            hcv = player.GetCommand_Vehicle();
            if (hcv)
            {
                transport = hcv.GetTransport();
                if (transport)
                {
                    vehicleType = transport.GetType();
                    
                    // Check if vehicle is in the disallowed list
                    for (int i = 0; i < disallowedVehicles.Count(); i++)
                    {
                        if (vehicleType == disallowedVehicles[i])
                        {
                            isDisallowed = true;
                            break;
                        }
                    }
                    
                    if (isDisallowed)
                    {
                        // Player is in a disallowed vehicle, teleport them out (teleport the vehicle with player)
                        Print("[NinjinsCallBackTest] Player " + playerName + " is in disallowed vehicle (" + vehicleType + ") - TELEPORTING OUT to Green Mountain");
                        transport.SetPosition(greenMountainPos);
                    }
                    else
                    {
                        // Player is in a vehicle but not a disallowed one, don't teleport
                        Print("[NinjinsCallBackTest] Player " + playerName + " is in vehicle (" + vehicleType + ") but it's not disallowed - NOT teleporting");
                    }
                }
            }
        }
        else
        {
            // Player is not in a vehicle, don't teleport
            Print("[NinjinsCallBackTest] Player " + playerName + " is not in a vehicle - NOT teleporting");
        }
    }
}
```

**File**: `NinjinsCallBackTestMod/scripts/5_Mission/MissionServer.c`

```cpp
modded class MissionServer extends MissionBase
{
	private ref NinjinsCallBackTest m_NinjinsCallBackTest;
	
	void ~MissionServer() {
	}

	void MissionServer()
	{
		Print("NinjinsCallBackTestMod mod has started !");
	}
	
	override void OnInit()
	{
		super.OnInit();
		
		// Register zone event callback for teleportation
		m_NinjinsCallBackTest = new NinjinsCallBackTest();
		PlayerZoneController.RegisterZoneEventCallback(m_NinjinsCallBackTest);
		
		Print("[NinjinsCallBackTestMod] Zone callback registered successfully.");
	}
};
```

**Key Points:**

1. **Vehicle Detection**: Uses `player.IsInTransport()` to check if player is in a vehicle
2. **Vehicle Type Checking**: Compares vehicle type against a disallowed list
3. **Teleportation**: Teleports the entire vehicle (with player inside) using `transport.SetPosition()`
4. **Zone Filtering**: Only processes events for the specific zone name "SoundZone"
5. **Safe Teleportation**: Players on foot or in allowed vehicles are not affected

---

## Best Practices

1. **Always Check for Null**: Validate `player`, `zone`, and `mapDrawer` parameters before use

2. **Server vs Client**: 
   - Zone events, state changes, and timers are **server-side**
   - Map drawing is **client-side**

3. **Performance**: 
   - Don't perform heavy operations in callbacks
   - Use timers or queues for expensive operations
   - Cache frequently accessed data

4. **Error Handling**: 
   - Log errors for debugging

5. **Unregistration**: 
   - Unregister callbacks when your mod unloads to prevent memory leaks

6. **Thread Safety**: 
   - Callbacks are called from the main game thread
   - No special synchronization needed

---

## Support

For issues or questions:
- Check the mod's main documentation
- Review the example implementations in the mod's source code
- Check the RPT logs for error messages

---

## Version Information

This API is available in NinjinsPvPPvE version 4.10 and later.

Last updated: 2025-12-15

