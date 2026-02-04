# Configuration

Cliparino is configured via `appsettings.json` in the installation directory and through the Settings form.

## Settings Form

Right-click the system tray icon and select **Settings** to open the configuration form.

The form provides a GUI for common settings:
- Twitch Client ID
- OBS connection settings
- Scene and source names

## appsettings.json Reference

The full configuration file with all options:

```json
{
  "Twitch": {
    "ClientId": "YOUR_CLIENT_ID_HERE",
    "RedirectUri": "https://localhost:5290/auth/callback"
  },
  "OBS": {
    "Host": "localhost",
    "Port": "4455",
    "Password": "",
    "SceneName": "Cliparino",
    "SourceName": "CliparinoPlayer",
    "Width": "1920",
    "Height": "1080"
  },
  "Player": {
    "Url": "http://localhost:5290"
  },
  "Shoutout": {
    "Message": "Check out {channel}! They were last seen playing {game}: https://twitch.tv/{channel}",
    "UseFeaturedClipsFirst": true,
    "MaxClipLengthSeconds": 60,
    "MaxClipAgeDays": 365,
    "SendTwitchShoutout": true
  },
  "ClipSearch": {
    "SearchWindowDays": 90,
    "FuzzyMatchThreshold": 0.4,
    "RequireApproval": true,
    "ApprovalTimeoutSeconds": 30,
    "ExemptRoles": ["broadcaster", "moderator"]
  },
  "Update": {
    "GitHubRepo": "angrmgmt/Cliparino",
    "CheckOnStartup": true,
    "CheckIntervalHours": 24
  },
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft.AspNetCore": "Warning",
        "System.Net.Http": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {SourceContext}: {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/cliparino-.log",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 7
        }
      }
    ]
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

## Configuration Sections

### Twitch

| Key | Type | Description |
|-----|------|-------------|
| `ClientId` | string | Your Twitch application Client ID |
| `RedirectUri` | string | OAuth redirect URL (must match Twitch app settings) |

**Getting a Client ID:**
1. Go to [Twitch Developer Console](https://dev.twitch.tv/console/apps)
2. Create a new application
3. Set OAuth Redirect URL to `https://localhost:5290/auth/callback`
4. Copy the Client ID

### OBS

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `Host` | string | localhost | OBS WebSocket server hostname |
| `Port` | string | 4455 | OBS WebSocket server port |
| `Password` | string | (empty) | OBS WebSocket password (if set) |
| `SceneName` | string | Cliparino | Name of the scene to create/use |
| `SourceName` | string | CliparinoPlayer | Name of the browser source |
| `Width` | string | 1920 | Browser source width in pixels |
| `Height` | string | 1080 | Browser source height in pixels |

### Player

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `Url` | string | http://localhost:5290 | URL of the Cliparino web player |

This is used by OBS browser source to load the clip player.

### Shoutout

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `Message` | string | (see below) | Chat message template for shoutouts |
| `UseFeaturedClipsFirst` | bool | true | Prioritize featured clips |
| `MaxClipLengthSeconds` | int | 60 | Maximum clip duration to play |
| `MaxClipAgeDays` | int | 365 | Maximum clip age in days |
| `SendTwitchShoutout` | bool | true | Send Twitch's native /shoutout |

**Message Template Variables:**
- `{channel}` - Target broadcaster's username
- `{game}` - Last game the target was playing

Default message:
```
Check out {channel}! They were last seen playing {game}: https://twitch.tv/{channel}
```

### ClipSearch

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `SearchWindowDays` | int | 90 | How far back to search for clips |
| `FuzzyMatchThreshold` | float | 0.4 | Minimum match score (0.0-1.0) |
| `RequireApproval` | bool | true | Require mod approval for searches |
| `ApprovalTimeoutSeconds` | int | 30 | Seconds to wait for approval |
| `ExemptRoles` | array | ["broadcaster", "moderator"] | Roles that skip approval |

### Update

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `GitHubRepo` | string | angrmgmt/Cliparino | GitHub repository for updates |
| `CheckOnStartup` | bool | true | Check for updates on launch |
| `CheckIntervalHours` | int | 24 | Hours between update checks |

### Serilog (Logging)

Cliparino uses Serilog for logging. Key settings:

| Key | Description |
|-----|-------------|
| `MinimumLevel:Default` | Default log level (Verbose, Debug, Information, Warning, Error, Fatal) |
| `MinimumLevel:Override` | Per-namespace log level overrides |
| `WriteTo` | Output destinations (Console, File) |

**Log file location:** `logs/cliparino-YYYYMMDD.log` in the installation directory.

## Environment-Specific Configuration

You can create environment-specific config files:
- `appsettings.Development.json` - Development overrides
- `appsettings.Production.json` - Production overrides

Environment-specific files override values in the base `appsettings.json`.

## Sensitive Data

Cliparino stores OAuth tokens separately from `appsettings.json` using Windows Data Protection API (DPAPI) for security.

**Never commit your appsettings.json with a real Client ID to a public repository.**

---

**Next**: [OBS Setup](OBS-Setup) | [HTTP API](HTTP-API)
