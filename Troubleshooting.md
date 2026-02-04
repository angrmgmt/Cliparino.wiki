# Troubleshooting

Common issues and solutions for Cliparino.

## Connection Issues

### "Cannot connect to OBS"

**Symptoms:**
- Tray icon shows disconnected status
- Clips don't appear in OBS

**Solutions:**
1. Verify OBS is running
2. Check WebSocket server is enabled: **Tools > WebSocket Server Settings**
3. Verify port matches (default: 4455)
4. Verify password matches (if set)
5. Check firewall isn't blocking the connection
6. Restart OBS and Cliparino

### "Cannot connect to Twitch"

**Symptoms:**
- Authentication fails
- Chat commands don't respond

**Solutions:**
1. Check internet connection
2. Verify Twitch Client ID is correct
3. Re-authenticate: Right-click tray > **Login to Twitch**
4. Verify redirect URI matches: `https://localhost:5290/auth/callback`
5. Check Twitch service status: [status.twitch.tv](https://status.twitch.tv)

### "EventSub connection failed, falling back to IRC"

**Symptoms:**
- Warning in logs about EventSub
- Commands still work but via IRC

**Explanation:**
This is normal failover behavior. Cliparino automatically uses IRC when EventSub WebSocket isn't available. Commands will work, but some features may be limited.

---

## Playback Issues

### "Clips don't play"

**Solutions:**
1. Check Cliparino is authenticated (tray menu > check status)
2. Verify OBS connection is active
3. Check browser source URL: `http://localhost:5290`
4. Open `http://localhost:5290` in a browser to test player
5. Check logs for errors

### "Clip shows black screen"

**Solutions:**
1. Refresh OBS browser source: right-click source > **Refresh**
2. Check Twitch embed isn't blocked by ad blockers
3. Verify clip still exists on Twitch
4. Check browser source hardware acceleration settings

### "Clips are queued but not playing"

**Solutions:**
1. Check current state: `http://localhost:5290/api/status`
2. Use `!stop` to skip stuck clip
3. Check for errors in logs
4. Restart Cliparino

### "Audio doesn't play"

**Solutions:**
1. Check OBS browser source audio settings
2. Verify "Control audio via OBS" is configured
3. Check audio monitoring in OBS Advanced Audio Properties
4. Verify Twitch clip has audio

---

## Chat Command Issues

### "Commands not recognized"

**Solutions:**
1. Verify Cliparino is connected to your channel
2. Check the exact command syntax (case-insensitive)
3. Ensure you're typing in your own chat
4. Re-authenticate with Twitch

### "!watch doesn't find the clip"

**Solutions:**
1. Verify the clip URL or ID is correct
2. Check the clip hasn't been deleted
3. Try the full URL instead of just the ID
4. Check logs for API errors

### "Clip search returns no results"

**Solutions:**
1. Verify broadcaster name is correct (with @)
2. Try different search terms
3. Check broadcaster has clips available
4. Adjust `FuzzyMatchThreshold` in config (lower = more matches)

### "Approval times out before moderator responds"

**Solutions:**
1. Increase `ApprovalTimeoutSeconds` in config
2. Add more roles to `ExemptRoles`
3. Disable approval: set `RequireApproval` to false

---

## Authentication Issues

### "OAuth redirect fails"

**Solutions:**
1. Verify redirect URI in Twitch app: `https://localhost:5290/auth/callback`
2. Check Cliparino is running during OAuth
3. Clear browser cache and cookies
4. Try a different browser

### "Token expired"

**Solutions:**
1. Re-authenticate: Right-click tray > **Login to Twitch**
2. Cliparino should auto-refresh tokens, but manual re-auth fixes most issues

---

## Performance Issues

### "High CPU usage"

**Solutions:**
1. Check for runaway processes in Task Manager
2. Reduce logging level to `Warning` in config
3. Check OBS browser source isn't rendering unnecessarily

### "Memory usage grows over time"

**Solutions:**
1. Restart Cliparino periodically
2. Clear clip queue if very large
3. Check logs for repeated errors

---

## Logging and Diagnostics

### Enable Debug Logging

Edit `appsettings.json`:
```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Debug"
    }
  }
}
```

Restart Cliparino after changing.

### Log File Location

Logs are stored in the installation directory:
```
C:\Program Files\Cliparino\logs\cliparino-YYYYMMDD.log
```

Or relative to where Cliparino runs:
```
.\logs\cliparino-YYYYMMDD.log
```

### Export Diagnostics

1. **Via API:**
   ```
   http://localhost:5290/api/diagnostics/export
   http://localhost:5290/api/diagnostics/export/zip
   ```

2. **Via tray menu:**
   Right-click > Export Diagnostics (if available)

### Check Health Status

```
http://localhost:5290/api/health
```

Returns component status and any repair actions taken.

---

## Common Error Messages

### "Clip not found"

The clip ID or URL doesn't match any Twitch clip. The clip may have been deleted or the ID is incorrect.

### "Rate limited by Twitch"

Too many API requests. Cliparino implements automatic backoff. Wait a few minutes before retrying.

### "Failed to create OBS scene"

OBS WebSocket permission issue. Check OBS WebSocket settings and restart both applications.

### "Quarantined clip"

A clip failed to play 3 or more times and was quarantined. Try a different clip or restart Cliparino to clear quarantine.

---

## Getting Help

If you can't resolve your issue:

1. **Check Logs**: Review `logs/cliparino-*.log` for error details
2. **Export Diagnostics**: Use `/api/diagnostics/export/zip`
3. **GitHub Issues**: Report at [github.com/angrmgmt/Cliparino/issues](https://github.com/angrmgmt/Cliparino/issues)

When reporting issues, include:
- Cliparino version
- Windows version
- OBS Studio version
- Relevant log excerpts
- Steps to reproduce

---

**Next**: [Architecture](Architecture) | [Development](Development)
