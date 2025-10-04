# Admin Configuration Documentation

This document provides comprehensive documentation for the AdminConfig settings used to manage administrator privileges within the NinjinsPvPPvE mod.
**Can be outdated sometimes!**

## Overview

The AdminConfig system manages administrator access through GUIDs (Globally Unique Identifiers). Administrators have access to special commands, zone management tools, and configuration reload capabilities.

---

## Configuration Settings

### `AdminGUIDs`
**Type:** `Array of String`  
**Default:** `["ADMIN_GUID_1_HERE_CAN_BE_FOUND_IN_ADMIN_TOOLS_OR_CF_TOOLS", "ADMIN_GUID_2_HERE_CAN_BE_FOUND_IN_ADMIN_TOOLS_OR_CF_TOOLS"]`  
Contains the list of GUIDs for administrators. Each GUID represents an admin and grants them administrator-level access to the system.

**Example:**
```json
"AdminGUIDs": [
    "L8F4XK8K0cDa9gb_j4CCRTCB7vG_V-qwSjQDrRz=H88A",
    "cTr87v-C8DaLAV0gjF_zSKXRHBCjb4Qq94CK8DGw_R8="
]
```

**Important Notes:**
- Each entry in the array is a unique string that identifies an admin
- GUIDs are used to reload config files in-game and access admin-only features
- Make sure you are not missing the equal "=" sign at the end of GUIDs

---

## Finding Player GUIDs

### Community Online Tools (COT)
1. Open the Community Online Tools web interface
2. Navigate to the players section
3. Find the player you want to make an admin
4. Copy their GUID from the player information panel

![COT GUID Location](https://github.com/user-attachments/assets/e45f8bb8-76b5-461b-b57e-802896992aad)

### VPP Admin Tools
1. Open VPP Admin Tools
2. Go to the players management section
3. Locate the target player
4. Copy their GUID from the player details

![VPP GUID Location](https://github.com/user-attachments/assets/361a0a9f-a386-402e-81e7-62ed3886cdd9)

---

## Admin Setup Process

### First Time Setup
1. **Before Server Start:**
   - Add your GUID to the `AdminGUIDs` array in `Admins.json`
   - Make sure the GUID is complete and includes the "=" sign
   - Save the configuration file
   - Start the server

2. **After Server Start:**
   - The first admin must be added before server startup
   - Once the first admin is set, additional admins can be added via the Admin Menu and the new added Admin only needs to relog.

### Adding Additional Admins
1. **Using Admin Menu:**
   - Open the Admin Menu in-game
   - Use the "Reload Admins" function
   - The new admin must re-log once and wait 5-10 seconds

2. **Manual Configuration:**
   - Add the new GUID to the `AdminGUIDs` array
   - Use the "Reload Admins" function in the Admin Menu
   - New admin must re-log to gain access

---

## Admin Menu Access

### Opening the Admin Menu
1. In-game, use the admin menu command or keybind
2. The menu will only be accessible to players whose GUIDs are in the `AdminGUIDs` array

![Admin Menu Interface](https://github.com/user-attachments/assets/9252d421-b37b-4bed-8fe6-36059c3984b8)

### Admin Menu Features
- **Reload Admins**: Refresh the admin list from configuration
- **Zone Management**: Create, modify, and delete zones
- **Configuration Reload**: Reload various configuration files

and more.

---

## Configuration Management

### File Location
- **Configuration File**: `Admins.json`
- **Location**: `NinjinsPvPPvE/Config/Admins.json`
- **Auto-creation**: File is automatically created if it doesn't exist

### Configuration Structure
```json
{
    "AdminGUIDs": [
        "ADMIN_GUID_1_HERE_CAN_BE_FOUND_IN_ADMIN_TOOLS_OR_CF_TOOLS",
        "ADMIN_GUID_2_HERE_CAN_BE_FOUND_IN_ADMIN_TOOLS_OR_CF_TOOLS"
    ]
}
```

### Automatic Initialization
When `Admins.json` is first created, the system automatically:
- Creates the file with default placeholder GUIDs
- Logs the creation process
- Sets up the directory structure if needed

---

## Security Considerations

### GUID Security
- **Keep GUIDs Secure**: Admin GUIDs provide full system access
- **Regular Audits**: Periodically review the admin list
- **Remove Inactive Admins**: Clean up GUIDs for players who no longer need access
- **Backup Configuration**: Keep secure backups of admin configurations

### Access Control
- **Unique Identifiers**: Each GUID is unique to a specific player
- **No Duplicates**: The system prevents duplicate GUID entries
- **Case Sensitive**: GUIDs are case-sensitive and must match exactly

---

## Troubleshooting

### Common Issues

**Admin Menu Not Accessible:**
- Verify GUID is correctly added to `AdminGUIDs` array
- Check that the GUID includes the "=" sign
- Ensure the player has re-logged after being added
- Try using "Reload Admins" function

**Configuration Not Loading:**
- Verify JSON syntax is correct
- Restart server if first-time setup
- Check server logs for error messages

**GUID Not Found:**
- Double-check the GUID format
- Ensure it was copied completely from the admin tool

### Debug Information
The system logs admin configuration details including:
- Number of admin GUIDs loaded
- Individual GUID entries (for debugging)
- Configuration loading status

---

## Notes

- **Server Restart Required**: First admin must be added before server startup
- **Re-log Required**: New admins must re-log after being added
- **Wait Time**: Allow 5-10 seconds after re-logging for admin privileges to activate
- **GUID Format**: Always include the "=" sign at the end of GUIDs
- **Case Sensitivity**: GUIDs are case-sensitive and must match exactly

---

## Helpful Resources

### Admin Tools
- **Community Online Tools**: [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=1564026768)
- **VPP Admin Tools**: [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=1828439124)
- **CFTools**: Alternative admin management tool

### GUID Format
- GUIDs are Base64 encoded strings
- Always end with "=" sign
- Typically 44 characters long
- Case-sensitive