# Logging Behavior Documentation

This document explains the logging behavior of the NinjinsPvPPvE mod based on different log levels.

## Log Level Overview

The logging system uses **7 different levels (0-6)** to control what gets logged. Each level includes all lower levels plus its specific level.

### Log File Location

Log files are automatically created and stored in the following directory structure:

```
[Server Profile]/NinjinsPvPPvE/Logging/Logs/
```

**Common profile locations:**
- `profiles/NinjinsPvPPvE/Logging/Logs/`
- `config/NinjinsPvPPvE/Logging/Logs/`
- `configs/NinjinsPvPPvE/Logging/Logs/`
- `profile/NinjinsPvPPvE/Logging/Logs/`

> **Note:** The exact path depends on your server's profile configuration. This is where all mod settings and logs are stored.

| Log Level | Name | Description | Logged Levels |
|-----------|------|-------------|---------------|
| **0** | Nothing | No logs generated, no logfile created | None |
| **1** | Critical | Only critical errors requiring immediate attention | 1 |
| **2** | Warning | Critical errors + warnings | 1, 2 |
| **3** | Info | Critical + warnings + general information | 1, 2, 3 |
| **4** | Debug | Critical + warnings + info + debug messages | 1, 2, 3, 4 |
| **5** | Kill/Damage | **Special case** - Only warnings and kill/damage events | 2, 5 |
| **6** | Everything | All log levels regardless of type | 1, 2, 3, 4, 5, 6 |

---

## Log Level Details

### Level 0 - Nothing
- **Behavior**: Completely disables logging
- **Logfile**: No logfile created
- **Use Case**: Production servers where logging is not needed

### Level 1 - Critical
- **Behavior**: Only logs critical errors that require immediate attention
- **Logfile**: Created with timestamp
- **Use Case**: Minimal logging for critical issues only

### Level 2 - Warning
- **Behavior**: Logs critical errors and warnings
- **Logfile**: Created with timestamp
- **Use Case**: Basic error monitoring

### Level 3 - Info
- **Behavior**: Logs critical, warning, and informational messages
- **Logfile**: Created with timestamp
- **Use Case**: General server monitoring

### Level 4 - Debug
- **Behavior**: Logs critical, warning, info, and debug messages
- **Logfile**: Created with timestamp
- **Use Case**: Development and troubleshooting

### Level 5 - Kill/Damage (Special Case)
- **Behavior**: **Only** logs warnings (level 2) and kill/damage events (level 5)
- **Logfile**: Created with timestamp
- **Use Case**: PvP servers focusing on combat events
- **Note**: This is a special case that does NOT follow the normal hierarchy

### Level 6 - Everything
- **Behavior**: Logs all messages regardless of level
- **Logfile**: Created with timestamp
- **Use Case**: Maximum logging for debugging

---

## Log Function Reference

| Function | Level | Description |
|----------|-------|-------------|
| `LogCritical()` | 1 | Critical errors requiring immediate attention |
| `LogWarning()` | 2 | Potentially harmful situations or warnings |
| `LogInfo()` | 3 | General informational messages about normal operations |
| `LogDebug()` | 4 | Detailed debugging messages for developers |
| `LogKillsDamage()` | 5 | Events related to kills or damage in the system |
| `LogEverything()` | 6 | Everything, regardless of level |

---

## Examples by Log Level

### Level 0 - Nothing
```
LogCritical("Critical event.")     → Not logged
LogWarning("Potential issue.")     → Not logged
LogInfo("System running.")         → Not logged
LogDebug("Debug information.")     → Not logged
LogKillsDamage("Kill event.")      → Not logged
LogEverything("All events.")       → Not logged
```

### Level 1 - Critical
```
LogCritical("Critical event.")     → ✅ Logged
LogWarning("Potential issue.")     → Not logged
LogInfo("System running.")         → Not logged
LogDebug("Debug information.")     → Not logged
LogKillsDamage("Kill event.")      → Not logged
LogEverything("All events.")       → Not logged
```

### Level 2 - Warning
```
LogCritical("Critical event.")     → ✅ Logged
LogWarning("Potential issue.")     → ✅ Logged
LogInfo("System running.")         → Not logged
LogDebug("Debug information.")     → Not logged
LogKillsDamage("Kill event.")      → Not logged
LogEverything("All events.")       → Not logged
```

### Level 3 - Info
```
LogCritical("Critical event.")     → ✅ Logged
LogWarning("Potential issue.")     → ✅ Logged
LogInfo("System running.")         → ✅ Logged
LogDebug("Debug information.")     → Not logged
LogKillsDamage("Kill event.")      → Not logged
LogEverything("All events.")       → Not logged
```

### Level 4 - Debug
```
LogCritical("Critical event.")     → ✅ Logged
LogWarning("Potential issue.")     → ✅ Logged
LogInfo("System running.")         → ✅ Logged
LogDebug("Debug information.")     → ✅ Logged
LogKillsDamage("Kill event.")      → Not logged
LogEverything("All events.")       → Not logged
```

### Level 5 - Kill/Damage (Special Case)
```
LogCritical("Critical event.")     → Not logged
LogWarning("Potential issue.")     → ✅ Logged
LogInfo("System running.")         → Not logged
LogDebug("Debug information.")     → Not logged
LogKillsDamage("Kill event.")      → ✅ Logged
LogEverything("All events.")       → Not logged
```

### Level 6 - Everything
```
LogCritical("Critical event.")     → ✅ Logged
LogWarning("Potential issue.")     → ✅ Logged
LogInfo("System running.")         → ✅ Logged
LogDebug("Debug information.")     → ✅ Logged
LogKillsDamage("Kill event.")      → ✅ Logged
LogEverything("All events.")       → ✅ Logged
```

---

## Configuration

The log level is controlled by the `LoggingLevel` setting in `MainConfig.json`:

```json
{
    "LoggingLevel": 5
}
```

## Log File Details

### File Naming Convention

Log files are created with the following naming pattern:
```
[timestamp].log
```

**Timestamp format:** `YYYY-MM-DD_HH-MM-SS`

**Example:** `2024-01-15_14-30-25.log`

## Important Notes

### Special Behavior

- **Level 5 is special**: It only logs warnings and kill/damage events, not critical errors
- **Level 0**: Completely disables logging and no logfile is created
- **Level 6**: Logs everything regardless of the specific log function used

### File Management

- **Log files**: Created with timestamps and rotated per session
- **Automatic cleanup**: Old log files are not automatically deleted
- **Storage**: Logs accumulate over time, monitor disk space usage

### Performance Considerations

- **Higher log levels**: May impact server performance due to increased I/O operations
- **Level 0**: Best performance, no logging overhead
- **Level 6**: Maximum logging, highest performance impact

---

## Recommended Settings

| Server Type | Recommended Level | Reason |
|-------------|-------------------|---------|
| **Production PvP** | 2-3 | Basic error monitoring without performance impact |
| **Production PvE** | 1-2 | Minimal logging for stability |
| **Development** | 4-5 | Full debugging information |
| **PvP Focus** | 5 | Focus on combat events and warnings |
| **Troubleshooting** | 6 | Maximum information for problem solving |

---

## Quick Start Guide

### For New Servers
1. **Start with Level 3** for general monitoring
2. **Monitor performance** and adjust as needed
3. **Check log files** regularly for issues
4. **Increase level** only when troubleshooting

### For Existing Servers
1. **Check current level** in MainConfig.json
2. **Review log files** for any issues
3. **Adjust level** based on your needs
4. **Monitor performance** after changes

---

## Troubleshooting

### Common Issues

**Logs not appearing:**
- Check if `LoggingLevel` is set to 0
- Verify log file directory exists
- Check file permissions

**Performance issues:**
- Lower the log level
- Check disk space
- Monitor I/O usage

**Missing log files:**
- Verify server profile path
- Check directory permissions
- Ensure mod is properly loaded