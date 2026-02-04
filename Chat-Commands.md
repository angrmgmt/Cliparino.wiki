# Chat Commands

Cliparino responds to chat commands in your Twitch channel. All commands are case-insensitive.

## Command Reference

### !watch

Play a Twitch clip by URL, ID, or search.

**Syntax:**
```
!watch <clip-url>
!watch <clip-id>
!watch @broadcaster <search terms>
```

**Examples:**
```
!watch https://clips.twitch.tv/FunnyClipSlug123
!watch https://www.twitch.tv/streamer/clip/FunnyClipSlug123
!watch FunnyClipSlug123
!watch @ninja best play ever
```

**Behavior:**
- Clips are added to a queue and play in order
- The clip player shows in OBS via the Cliparino browser source
- Clip metadata (title, creator, game) is fetched from Twitch API

**Search Mode (`!watch @broadcaster`):**
- Searches clips from the specified broadcaster's channel
- Uses fuzzy matching on clip titles
- Requires moderator approval for non-privileged users (configurable)
- Approval timeout is 30 seconds by default

### !stop

Stop the currently playing clip and advance to the next in queue.

**Syntax:**
```
!stop
```

**Behavior:**
- Immediately stops playback
- If clips are queued, the next clip starts
- If queue is empty, returns to idle state

### !replay

Replay the most recently played clip.

**Syntax:**
```
!replay
```

**Behavior:**
- Re-queues the last played clip
- Clip plays again from the beginning
- Does nothing if no clip has been played yet

### !so / !shoutout

Give a shoutout to another streamer with automatic clip playback.

**Syntax:**
```
!so @username
!shoutout @username
!so username
```

**Examples:**
```
!so @ninja
!shoutout DrDisrespect
```

**Behavior:**
1. Sends Twitch's native shoutout (if enabled in config)
2. Posts a customizable shoutout message in chat
3. Fetches a random clip from the target channel
4. Plays the clip automatically

**Clip Selection:**
- Prioritizes featured clips (if `UseFeaturedClipsFirst` is true)
- Filters by maximum duration (`MaxClipLengthSeconds`)
- Filters by maximum age (`MaxClipAgeDays`)

## Permissions

### Default Behavior

| Command | Who Can Use |
|---------|-------------|
| !watch (URL/ID) | Anyone |
| !watch (search) | Anyone (requires approval) |
| !stop | Anyone |
| !replay | Anyone |
| !so | Anyone |

### Approval Workflow

When `ClipSearch:RequireApproval` is enabled (default), clip search commands from non-privileged users require approval:

1. User types `!watch @broadcaster search terms`
2. Cliparino finds matching clips
3. Bot posts: "Found clip 'Title'. @moderator approve or deny?"
4. Moderator or broadcaster replies with `approve` or `deny`
5. If approved within timeout, clip plays

**Exempt Roles** (no approval needed):
- Broadcaster
- Moderators
- Configurable via `ClipSearch:ExemptRoles`

## URL Formats

Cliparino accepts these Twitch clip URL formats:

```
https://clips.twitch.tv/ClipSlugHere
https://www.clips.twitch.tv/ClipSlugHere
https://twitch.tv/broadcaster/clip/ClipSlugHere
https://www.twitch.tv/broadcaster/clip/ClipSlugHere
ClipSlugHere (just the ID)
```

## Queue Behavior

- Clips are processed first-in, first-out (FIFO)
- There is no queue limit
- Use `!stop` to skip the current clip
- Queue persists until clips finish or are stopped

## Configuration

Command behavior can be customized in `appsettings.json`:

```json
{
  "ClipSearch": {
    "SearchWindowDays": 90,
    "FuzzyMatchThreshold": 0.4,
    "RequireApproval": true,
    "ApprovalTimeoutSeconds": 30,
    "ExemptRoles": ["broadcaster", "moderator"]
  },
  "Shoutout": {
    "Message": "Check out {channel}! They were last seen playing {game}: https://twitch.tv/{channel}",
    "UseFeaturedClipsFirst": true,
    "MaxClipLengthSeconds": 60,
    "MaxClipAgeDays": 365,
    "SendTwitchShoutout": true
  }
}
```

See [Configuration](Configuration) for full details.

---

**Next**: [Configuration](Configuration) | [OBS Setup](OBS-Setup)
