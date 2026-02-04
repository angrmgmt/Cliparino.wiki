# HTTP API

Cliparino exposes a REST API at `http://localhost:5290` for integration and automation.

## Base URL

```
http://localhost:5290
```

## Endpoints

### Player API

#### GET /api/status

Get the current playback state and queue information.

**Response:**
```json
{
  "state": "Idle",
  "currentClip": null,
  "queueSize": 0
}
```

```json
{
  "state": "Playing",
  "currentClip": {
    "id": "AwkwardHelplessSalamanderSwiftRage",
    "url": "https://clips.twitch.tv/AwkwardHelplessSalamanderSwiftRage",
    "title": "Amazing play!",
    "creatorName": "ClipCreator",
    "broadcasterName": "Streamer",
    "broadcasterId": "12345678",
    "gameName": "Fortnite",
    "durationSeconds": 30,
    "createdAt": "2024-01-15T10:30:00Z",
    "viewCount": 1500,
    "isFeatured": false
  },
  "queueSize": 2
}
```

**State Values:**
- `Idle` - No clip playing
- `Loading` - Preparing clip for playback
- `Playing` - Clip is currently playing
- `Cooldown` - Brief pause between clips
- `Stopped` - Playback was manually stopped

---

#### POST /api/play

Enqueue a clip for playback.

**Request Body:**
```json
{
  "clipId": "AwkwardHelplessSalamanderSwiftRage",
  "title": "Optional fallback title",
  "creatorName": "Optional creator",
  "broadcasterName": "Optional broadcaster",
  "gameName": "Optional game",
  "durationSeconds": 30
}
```

| Field | Required | Description |
|-------|----------|-------------|
| clipId | Yes | Clip ID or full URL |
| title | No | Fallback title if API lookup fails |
| creatorName | No | Fallback creator name |
| broadcasterName | No | Fallback broadcaster name |
| gameName | No | Fallback game name |
| durationSeconds | No | Fallback duration (default: 30) |

**Response:**
```json
{
  "message": "Clip enqueued successfully",
  "clipData": {
    "id": "AwkwardHelplessSalamanderSwiftRage",
    "title": "Amazing play!",
    ...
  }
}
```

**Error Response:**
```json
{
  "message": "Clip not found"
}
```

---

#### POST /api/replay

Replay the most recently played clip.

**Request Body:** None

**Response:**
```json
{
  "message": "Replaying last clip"
}
```

**Error Response:**
```json
{
  "message": "No clip to replay"
}
```

---

#### POST /api/stop

Stop the current clip and advance to the next in queue.

**Request Body:** None

**Response:**
```json
{
  "message": "Playback stopped"
}
```

---

#### POST /api/content-warning

Log a content warning for safety workflows.

**Request Body:**
```json
{
  "reason": "Explicit content"
}
```

**Response:**
```json
{
  "obsAutomation": true
}
```

---

### Authentication API

#### GET /auth/login

Get the Twitch OAuth authorization URL.

**Response:**
```json
{
  "authUrl": "https://id.twitch.tv/oauth2/authorize?client_id=..."
}
```

---

#### GET /auth/callback

OAuth redirect handler. Called by Twitch after user authorization.

**Query Parameters:**
- `code` - Authorization code from Twitch

**Response:** HTML page confirming authentication

---

#### GET /auth/status

Check if the user is authenticated.

**Response:**
```json
{
  "isAuthenticated": true
}
```

---

#### POST /auth/logout

Clear authentication and log out.

**Response:**
```json
{
  "message": "Logged out successfully"
}
```

---

### Health API

#### GET /api/health

Get application health status and component diagnostics.

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:00Z",
  "components": {
    "TwitchConnection": {
      "status": "healthy",
      "lastChecked": "2024-01-15T10:30:00Z",
      "lastError": null,
      "repairActions": []
    },
    "ObsConnection": {
      "status": "healthy",
      "lastChecked": "2024-01-15T10:30:00Z",
      "lastError": null,
      "repairActions": []
    },
    "PlaybackEngine": {
      "status": "healthy",
      "lastChecked": "2024-01-15T10:30:00Z",
      "lastError": null,
      "repairActions": []
    }
  }
}
```

**Status Values:**
- `healthy` - All components operational
- `degraded` - Some components have issues
- `unhealthy` - Critical components failing

---

### Update API

#### GET /api/update/check

Check for available updates.

**Response:**
```json
{
  "currentVersion": "2.0.0",
  "latestVersion": "2.1.0",
  "updateAvailable": true,
  "releaseUrl": "https://github.com/angrmgmt/Cliparino/releases/tag/v2.1.0",
  "publishedAt": "2024-02-01T12:00:00Z",
  "description": "Bug fixes and improvements"
}
```

---

#### GET /api/update/current

Get the current application version.

**Response:**
```json
{
  "version": "2.0.0"
}
```

---

### Diagnostics API

#### GET /api/diagnostics/export

Export diagnostics as plain text.

**Response:** `text/plain`
```
Cliparino Diagnostics Report
============================
Version: 2.0.0
Timestamp: 2024-01-15T10:30:00Z

Components:
- Twitch: Connected
- OBS: Connected
- Playback: Idle

Recent Logs:
...
```

---

#### GET /api/diagnostics/export/zip

Export diagnostics as a ZIP archive.

**Response:** `application/zip`

Filename: `cliparino-diagnostics-20240115-103000.zip`

Contents:
- `diagnostics.txt` - Summary report
- `logs/` - Recent log files
- `config.json` - Sanitized configuration

---

## Web Player

The root URL serves the web player interface:

#### GET /

Returns the clip player HTML page. This is what OBS browser source loads.

**Response:** `text/html`

The player automatically:
- Connects via SignalR for real-time updates
- Displays clip embeds when playing
- Shows nothing when idle (transparent background)

---

## Error Handling

All API endpoints return standard HTTP status codes:

| Code | Meaning |
|------|---------|
| 200 | Success |
| 400 | Bad request (invalid parameters) |
| 401 | Unauthorized (not authenticated) |
| 404 | Not found |
| 500 | Server error |

Error responses include a message:
```json
{
  "message": "Error description"
}
```

---

## Integration Examples

### cURL

```bash
# Check status
curl http://localhost:5290/api/status

# Play a clip
curl -X POST http://localhost:5290/api/play \
  -H "Content-Type: application/json" \
  -d '{"clipId": "AwkwardHelplessSalamanderSwiftRage"}'

# Stop playback
curl -X POST http://localhost:5290/api/stop

# Replay last clip
curl -X POST http://localhost:5290/api/replay
```

### PowerShell

```powershell
# Check status
Invoke-RestMethod http://localhost:5290/api/status

# Play a clip
$body = @{ clipId = "AwkwardHelplessSalamanderSwiftRage" } | ConvertTo-Json
Invoke-RestMethod http://localhost:5290/api/play -Method POST -Body $body -ContentType "application/json"
```

### Python

```python
import requests

# Check status
status = requests.get("http://localhost:5290/api/status").json()
print(f"State: {status['state']}, Queue: {status['queueSize']}")

# Play a clip
requests.post("http://localhost:5290/api/play", json={
    "clipId": "AwkwardHelplessSalamanderSwiftRage"
})
```

---

**Next**: [Troubleshooting](Troubleshooting) | [Architecture](Architecture)
