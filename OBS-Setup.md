# OBS Setup

Cliparino integrates with OBS Studio via the obs-websocket protocol to display clips on your stream.

## Prerequisites

- **OBS Studio**: Version 28 or later (includes obs-websocket 5.x built-in)
- **obs-websocket**: Enabled in OBS settings

## Enable obs-websocket

1. Open OBS Studio
2. Go to **Tools > WebSocket Server Settings**
3. Check **Enable WebSocket server**
4. Configure:
   - **Server Port**: 4455 (default)
   - **Server Password**: Optional but recommended
5. Click **Apply**

## Configure Cliparino

In `appsettings.json` or the Settings form:

```json
{
  "OBS": {
    "Host": "localhost",
    "Port": "4455",
    "Password": "your-password-here",
    "SceneName": "Cliparino",
    "SourceName": "CliparinoPlayer",
    "Width": "1920",
    "Height": "1080"
  }
}
```

| Setting | Description |
|---------|-------------|
| Host | OBS computer hostname (localhost if same machine) |
| Port | WebSocket port (default 4455) |
| Password | WebSocket password (leave empty if none) |
| SceneName | Scene Cliparino will create/manage |
| SourceName | Browser source name for the clip player |
| Width | Browser source width |
| Height | Browser source height |

## Automatic Scene Setup

When Cliparino connects to OBS, it automatically:

1. **Creates the Scene** - If "Cliparino" scene doesn't exist, it's created
2. **Creates the Browser Source** - Adds "CliparinoPlayer" browser source
3. **Configures the Source** - Sets URL to `http://localhost:5290`, width, and height
4. **Repairs if Needed** - Fixes configuration drift automatically

## Scene Structure

After setup, your OBS should have:

```
Scenes
├── Your Main Scene
├── Cliparino           <- Created by Cliparino
│   └── CliparinoPlayer <- Browser source pointing to http://localhost:5290
└── Other Scenes
```

## Using Clips on Stream

### Option 1: Scene Switching

Switch to the "Cliparino" scene when clips play:
1. OBS automatically switches when a clip starts (if configured in your setup)
2. Switch back to your main scene when done

### Option 2: Source Nesting

Add the Cliparino source to your main scene:
1. In your main scene, click **+** to add a source
2. Select **Scene** (not Browser)
3. Choose **Cliparino**
4. Position and resize as overlay
5. Control visibility via OBS or Cliparino

### Option 3: Browser Source in Main Scene

Add the browser source directly:
1. In your main scene, add a **Browser** source
2. Set URL to `http://localhost:5290`
3. Set width/height to match your canvas
4. The source shows nothing when idle, clips when playing

## Visibility Control

Cliparino controls source visibility:
- **Clip starts**: Source becomes visible
- **Clip ends**: Source becomes hidden

This allows overlay-style playback without scene switching.

## Multi-PC Streaming Setup

If OBS runs on a different computer:

1. **Network Configuration**:
   - Ensure both computers are on the same network
   - Note the OBS computer's IP address

2. **OBS WebSocket Settings**:
   - Enable WebSocket server
   - Consider binding to `0.0.0.0` for network access

3. **Cliparino Configuration**:
   ```json
   {
     "OBS": {
       "Host": "192.168.1.100",
       "Port": "4455",
       "Password": "secure-password"
     },
     "Player": {
       "Url": "http://cliparino-pc-ip:5290"
     }
   }
   ```

4. **Firewall**: Allow port 5290 (Cliparino) and 4455 (OBS WebSocket)

## Troubleshooting

### "Cannot connect to OBS"

1. Verify OBS is running
2. Check WebSocket server is enabled in OBS
3. Verify port and password match
4. Check firewall isn't blocking the connection

### "Scene/Source not created"

1. Check Cliparino has OBS connection (tray icon status)
2. Restart Cliparino to trigger auto-setup
3. Check logs for errors: `logs/cliparino-*.log`

### "Clips don't show"

1. Verify browser source URL is `http://localhost:5290`
2. Check the source is visible in OBS
3. Open `http://localhost:5290` in a browser to test
4. Ensure Cliparino is authenticated with Twitch

### "Black screen in browser source"

1. Refresh the browser source (right-click > Refresh)
2. Check Cliparino is running (tray icon)
3. Verify no firewall blocking localhost

## Browser Source Settings

Recommended browser source settings in OBS:

| Setting | Value |
|---------|-------|
| URL | http://localhost:5290 |
| Width | 1920 (match your canvas) |
| Height | 1080 (match your canvas) |
| FPS | 30 or 60 |
| Custom CSS | (leave empty) |
| Shutdown source when not visible | Unchecked |
| Refresh browser when scene becomes active | Unchecked |

---

**Next**: [HTTP API](HTTP-API) | [Troubleshooting](Troubleshooting)
