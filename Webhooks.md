# Webhook Configuration Settings Documentation

This document provides comprehensive documentation for all webhook configuration settings available in the Webhooks.json file with JSON examples.
Maybe can be outdated sometimes!

## File Location

The webhook configuration file is located at:
```
$profile:NinjinsPvPPvE\Config\Webhooks.json
```

On a dedicated server, this typically resolves to:
```
<ServerProfilePath>\NinjinsPvPPvE\Config\Webhooks.json
```

**Note:** If the file doesn't exist, it will be automatically created with default settings when the server starts.

## Endpoint Settings

### `WebhookURL`
**Type:** `String`  
**Default:** `""`  
The full Discord webhook URL for sending notifications.

- Format: `https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN`
- How to get:
  1. Go to your Discord server settings
  2. Navigate to Integrations → Webhooks
  3. Create a new webhook or select an existing one
  4. Copy the webhook URL

```json
"WebhookURL": "https://discord.com/api/webhooks/123456789/abcdefghijklmnop"
```

---

### `Enabled`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Whether this endpoint is active and will send notifications.

- `0` = Disabled (endpoint will not send notifications)
- `1` = Enabled (endpoint is active)

```json
"Enabled": 1
```

---

### `HidePlayerNames`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Hide player names in webhook messages.

- `0` = Disabled (player names are shown)
- `1` = Enabled (player names are replaced with `<hidden>`)

> Enable for public channels to protect player privacy.

```json
"HidePlayerNames": 0
```

---

### `HideCoordinates`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Hide coordinate/position information in webhook messages.

- `0` = Disabled (coordinates are shown)
- `1` = Enabled (coordinates are replaced with `<hidden>`)

> Enable for public channels to prevent griefing.

```json
"HideCoordinates": 0
```

---

### `HideZoneName`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Hide zone names in webhook messages.

- `0` = Disabled (zone names are shown)
- `1` = Enabled (zone names are replaced with `<hidden>`)

> Enable if you want to keep zone locations private.

```json
"HideZoneName": 0
```

---

### `ZoneName`
**Type:** `Array of String`  
**Default:** `[]`  
Filter events to only specific zones.

- Empty array (`[]`) = Receives events from all zones
- Populated array = Only receives events from zones listed in the array
- Zone names must match exactly (case-sensitive) with the zone name as defined in your Zones.json

```json
"ZoneName": []
```

**Example with zone filtering:**
```json
"ZoneName": ["Military Base", "Airfield", "Tisy"]
```

---

## Event Settings

All event settings are boolean values (`0` or `1`) that control whether notifications are sent for that specific event type.

### `ZoneEnter`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Notify when a player enters any zone.

- `0` = Disabled
- `1` = Enabled

Triggers on any zone entry (PvP, PvE, SafeZone, Raid, etc.).

```json
"ZoneEnter": 1
```

---

### `ZoneExit`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Notify when a player exits any zone.

- `0` = Disabled
- `1` = Enabled

Triggers on any zone exit.

```json
"ZoneExit": 1
```

---

### `PlayerStateChanged`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when a player's zone state changes.

- `0` = Disabled
- `1` = Enabled

Triggers on general state changes between zone types.

```json
"PlayerStateChanged": 0
```

---

### `PlayerEnteredPvP`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when a player enters a PvP zone.

- `0` = Disabled
- `1` = Enabled

Triggers on entry into PvP zones specifically.

```json
"PlayerEnteredPvP": 0
```

---

### `PlayerEnteredPvE`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when a player enters a PvE zone.

- `0` = Disabled
- `1` = Enabled

Triggers on entry into PvE zones specifically.

```json
"PlayerEnteredPvE": 0
```

---

### `PlayerEnteredSafeZone`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when a player enters a SafeZone.

- `0` = Disabled
- `1` = Enabled

Triggers on entry into SafeZones.

```json
"PlayerEnteredSafeZone": 0
```

---

### `PlayerEnteredRaidZone`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when a player enters a Raid zone.

- `0` = Disabled
- `1` = Enabled

Triggers on entry into Raid zones.

```json
"PlayerEnteredRaidZone": 0
```

---

### `PlayerExitedPvP`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when a player exits a PvP zone.

- `0` = Disabled
- `1` = Enabled

Triggers on exit from PvP zones.

```json
"PlayerExitedPvP": 0
```

---

### `PlayerExitedPvE`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when a player exits a PvE zone.

- `0` = Disabled
- `1` = Enabled

Triggers on exit from PvE zones.

```json
"PlayerExitedPvE": 0
```

---

### `PlayerExitedSafeZone`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when a player exits a SafeZone.

- `0` = Disabled
- `1` = Enabled

Triggers on exit from SafeZones.

```json
"PlayerExitedSafeZone": 0
```

---

### `PlayerExitedRaidZone`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when a player exits a Raid zone.

- `0` = Disabled
- `1` = Enabled

Triggers on exit from Raid zones.

```json
"PlayerExitedRaidZone": 0
```

---

### `ExitTimerStarted`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when an exit countdown timer starts.

- `0` = Disabled
- `1` = Enabled

Triggers when a player triggers a zone exit timer.

```json
"ExitTimerStarted": 0
```

---

### `ExitTimerExpired`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when an exit countdown timer expires.

- `0` = Disabled
- `1` = Enabled

Triggers when a zone exit timer completes.

```json
"ExitTimerExpired": 0
```

---

### `PlayerKilled`
**Type:** `Boolean (0 or 1)`  
**Default:** `1`  
Notify when a player is killed.

- `0` = Disabled
- `1` = Enabled

Triggers on player death events.

> This is one of the most commonly enabled events.

```json
"PlayerKilled": 1
```

---

### `PlayerEnteredForeignTerritory`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when a player enters another player's territory.

- `0` = Disabled
- `1` = Enabled

Triggers on entry into Expansion mod territories owned by other players.


```json
"PlayerEnteredForeignTerritory": 0
```

---

### `PlayerConnected`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when a player connects to the server.

- `0` = Disabled
- `1` = Enabled

Triggers on player login/connection events.

```json
"PlayerConnected": 0
```

---

### `PlayerDisconnected`
**Type:** `Boolean (0 or 1)`  
**Default:** `0`  
Notify when a player disconnects from the server.

- `0` = Disabled
- `1` = Enabled

Triggers on player logout/disconnection events.

```json
"PlayerDisconnected": 0
```

---

## Configuration Examples

### Example 1: Public Channel (Privacy Enabled)

This configuration is suitable for a public Discord channel where you want to hide sensitive information:

```json
{
  "Endpoints": [
    {
      "WebhookURL": "https://discord.com/api/webhooks/123456789/abcdefghijklmnop",
      "Enabled": 1,
      "HidePlayerNames": 1,
      "HideCoordinates": 1,
      "HideZoneName": 0,
      "ZoneName": [],
      "Events": {
        "ZoneEnter": 1,
        "ZoneExit": 1,
        "PlayerStateChanged": 0,
        "PlayerEnteredPvP": 0,
        "PlayerEnteredPvE": 0,
        "PlayerEnteredSafeZone": 0,
        "PlayerEnteredRaidZone": 0,
        "PlayerExitedPvP": 0,
        "PlayerExitedPvE": 0,
        "PlayerExitedSafeZone": 0,
        "PlayerExitedRaidZone": 0,
        "ExitTimerStarted": 0,
        "ExitTimerExpired": 0,
        "PlayerKilled": 1,
        "PlayerEnteredForeignTerritory": 0,
        "PlayerConnected": 0,
        "PlayerDisconnected": 0
      }
    }
  ]
}
```

---

### Example 2: Admin Channel (Full Details)

This configuration is suitable for an admin-only channel where you want full details:

```json
{
  "Endpoints": [
    {
      "WebhookURL": "https://discord.com/api/webhooks/987654321/zyxwvutsrqponmlk",
      "Enabled": 1,
      "HidePlayerNames": 0,
      "HideCoordinates": 0,
      "HideZoneName": 0,
      "ZoneName": [],
      "Events": {
        "ZoneEnter": 1,
        "ZoneExit": 1,
        "PlayerStateChanged": 1,
        "PlayerEnteredPvP": 1,
        "PlayerEnteredPvE": 1,
        "PlayerEnteredSafeZone": 1,
        "PlayerEnteredRaidZone": 1,
        "PlayerExitedPvP": 1,
        "PlayerExitedPvE": 1,
        "PlayerExitedSafeZone": 1,
        "PlayerExitedRaidZone": 1,
        "ExitTimerStarted": 1,
        "ExitTimerExpired": 1,
        "PlayerKilled": 1,
        "PlayerEnteredForeignTerritory": 1,
        "PlayerConnected": 1,
        "PlayerDisconnected": 1
      }
    }
  ]
}
```

---

### Example 3: Multiple Endpoints (Zone-Specific)

This example shows how to configure multiple endpoints, with one endpoint filtering for specific zones:

```json
{
  "Endpoints": [
    {
      "WebhookURL": "https://discord.com/api/webhooks/111111111/aaaaaaaaaaaa",
      "Enabled": 1,
      "HidePlayerNames": 0,
      "HideCoordinates": 0,
      "HideZoneName": 0,
      "ZoneName": ["Military Base", "Airfield"],
      "Events": {
        "ZoneEnter": 1,
        "ZoneExit": 1,
        "PlayerStateChanged": 0,
        "PlayerEnteredPvP": 1,
        "PlayerEnteredPvE": 0,
        "PlayerEnteredSafeZone": 0,
        "PlayerEnteredRaidZone": 0,
        "PlayerExitedPvP": 1,
        "PlayerExitedPvE": 0,
        "PlayerExitedSafeZone": 0,
        "PlayerExitedRaidZone": 0,
        "ExitTimerStarted": 0,
        "ExitTimerExpired": 0,
        "PlayerKilled": 1,
        "PlayerEnteredForeignTerritory": 0,
        "PlayerConnected": 0,
        "PlayerDisconnected": 0
      }
    },
    {
      "WebhookURL": "https://discord.com/api/webhooks/222222222/bbbbbbbbbbbb",
      "Enabled": 1,
      "HidePlayerNames": 1,
      "HideCoordinates": 1,
      "HideZoneName": 0,
      "ZoneName": [],
      "Events": {
        "ZoneEnter": 0,
        "ZoneExit": 0,
        "PlayerStateChanged": 0,
        "PlayerEnteredPvP": 0,
        "PlayerEnteredPvE": 0,
        "PlayerEnteredSafeZone": 0,
        "PlayerEnteredRaidZone": 0,
        "PlayerExitedPvP": 0,
        "PlayerExitedPvE": 0,
        "PlayerExitedSafeZone": 0,
        "PlayerExitedRaidZone": 0,
        "ExitTimerStarted": 0,
        "ExitTimerExpired": 0,
        "PlayerKilled": 1,
        "PlayerEnteredForeignTerritory": 0,
        "PlayerConnected": 1,
        "PlayerDisconnected": 1
      }
    }
  ]
}
```

---

## Getting Your Discord Webhook URL

1. Open your Discord server
2. Go to **Server Settings** → **Integrations** → **Webhooks**
3. Click **New Webhook** or select an existing webhook
4. Configure the webhook:
   - Set a name (e.g., "DayZ Server Logs")
   - Select the channel where messages should appear
   - Optionally set an avatar
5. Click **Copy Webhook URL**
6. Paste the URL into your `Webhooks.json` file

---

## Troubleshooting

### Webhooks Not Sending

1. **Check if endpoint is enabled:**
   - Verify `"Enabled": 1` in your configuration

2. **Verify webhook URL:**
   - Ensure the URL is complete and correct
   - Format: `https://discord.com/api/webhooks/ID/TOKEN`

3. **Check event settings:**
   - Make sure at least one event is set to `1` for the endpoint

4. **Verify zone filtering:**
   - If `ZoneName` is populated, ensure zone names match exactly
   - Use empty array `[]` to test if filtering is the issue

5. **Check server logs:**
   - Look for webhook-related errors in your server logs
   - Common errors include invalid URLs or connection timeouts

### Webhook Messages Not Appearing

1. **Check Discord channel permissions:**
   - Ensure the webhook has permission to post in the channel
   - Verify the channel is visible to the webhook

2. **Test webhook manually:**
   - Use a tool like Postman or curl to test the webhook URL
   - This helps determine if the issue is with Discord or the mod

3. **Verify JSON syntax:**
   - Use a JSON validator to ensure your configuration file is valid
   - Common issues: missing commas, trailing commas, incorrect quotes

---

## Notes

- All boolean values use `0` for false and `1` for true
- The configuration file is automatically created with default settings if it doesn't exist
- Multiple endpoints can be configured in a single file
- Each endpoint operates independently with its own settings
- Zone filtering works in combination with event settings (both must match for a notification to be sent)
- Privacy settings apply to all fields containing the relevant information (player names, coordinates, zone names)
- Discord has rate limits; if you enable many events, you may hit limits
- Never share your webhook URLs publicly; anyone with the URL can post to your channel
