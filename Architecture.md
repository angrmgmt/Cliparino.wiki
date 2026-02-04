# Architecture

This page describes Cliparino's system design and component architecture.

## Overview

Cliparino is a hybrid application combining:
- **ASP.NET Core Web Server** - HTTP API and clip player
- **Windows Forms UI** - System tray application
- **Background Services** - Event processing and health monitoring

```
┌─────────────────────────────────────────────────────────────────┐
│                         Cliparino                                │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  System Tray │  │  ASP.NET     │  │  Background Services │  │
│  │  UI          │  │  Web Server  │  │                      │  │
│  │  (WinForms)  │  │  (Kestrel)   │  │  - PlaybackEngine    │  │
│  │              │  │              │  │  - EventCoordinator  │  │
│  │  - Settings  │  │  - API       │  │  - HealthSupervisor  │  │
│  │  - Status    │  │  - Player    │  │  - UpdateChecker     │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
├─────────────────────────────────────────────────────────────────┤
│                        Service Layer                             │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐   │
│  │  Command   │ │  Clip      │ │  Shoutout  │ │  Approval  │   │
│  │  Router    │ │  Queue     │ │  Service   │ │  Service   │   │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                       External Integrations                      │
│  ┌────────────────────────────┐  ┌────────────────────────┐    │
│  │  Twitch                    │  │  OBS Studio            │    │
│  │  - Helix API               │  │  - obs-websocket v5    │    │
│  │  - EventSub WebSocket      │  │  - Scene management    │    │
│  │  - IRC (fallback)          │  │  - Source control      │    │
│  └────────────────────────────┘  └────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

## Core Components

### PlaybackEngine

The central state machine managing clip playback.

**States:**
```
        ┌─────┐
        │Idle │◄────────────────────┐
        └──┬──┘                     │
           │ clip queued            │
           ▼                        │
      ┌─────────┐                   │
      │ Loading │                   │
      └────┬────┘                   │
           │ metadata ready         │ cooldown
           ▼                        │ complete
      ┌─────────┐                   │
      │ Playing │──── !stop ───►┌───┴───┐
      └────┬────┘               │Stopped│
           │ clip ends          └───────┘
           ▼
      ┌──────────┐
      │ Cooldown │
      └──────────┘
```

**Responsibilities:**
- Process play commands from channel
- Manage OBS source visibility
- Track currently playing clip
- Handle quarantine for failing clips

### CommandRouter

Parses chat messages and dispatches commands.

**Flow:**
```
Chat Message
     │
     ▼
┌────────────┐    ┌───────────────────────────────┐
│  Parse     │───►│ !watch URL  → WatchClipCommand│
│  Command   │    │ !watch @... → WatchSearch...  │
└────────────┘    │ !stop       → StopCommand     │
                  │ !replay     → ReplayCommand   │
                  │ !so @...    → ShoutoutCommand │
                  └───────────────────────────────┘
                               │
                               ▼
                  ┌────────────────────────┐
                  │ Execute Command        │
                  │ (PlaybackEngine,       │
                  │  TwitchHelixClient,    │
                  │  ShoutoutService, ...) │
                  └────────────────────────┘
```

### ClipQueue

Thread-safe FIFO queue for clip playback.

**Interface:**
```csharp
interface IClipQueue
{
    void Enqueue(ClipData clip);
    ClipData? Dequeue();
    ClipData? Peek();
    int Count { get; }
    ClipData? LastPlayed { get; }
    void SetLastPlayed(ClipData clip);
    void Clear();
}
```

### TwitchEventCoordinator

Orchestrates event sources with automatic failover.

```
┌─────────────────────────────────────────┐
│         TwitchEventCoordinator          │
├─────────────────────────────────────────┤
│                                         │
│  Primary: EventSub WebSocket            │
│     │                                   │
│     │ connection failed                 │
│     ▼                                   │
│  Fallback: IRC                          │
│     │                                   │
│     │ reconnect after backoff           │
│     ▼                                   │
│  Retry Primary...                       │
│                                         │
└─────────────────────────────────────────┘
```

**Features:**
- Exponential backoff retry policy
- Automatic primary/fallback switching
- Health status reporting

### ObsController

Manages OBS Studio integration via obs-websocket.

**Desired-State Enforcement:**
```
Desired State:
- Scene "Cliparino" exists
- Source "CliparinoPlayer" exists
- Source URL = http://localhost:5290
- Source visibility matches playback state

On Connect:
1. Read current OBS state
2. Compare to desired state
3. Create/modify to match
4. Report repairs to health monitor
```

**Thread Safety:**
Uses SemaphoreSlim to serialize OBS commands.

## Data Flow

### Clip Playback Flow

```
1. User types: !watch https://clips.twitch.tv/SlugHere
                              │
2. TwitchEventSource ────────►│
                              ▼
3. CommandRouter.Parse() → WatchClipCommand
                              │
4. TwitchHelixClient ─────────┤ Fetch clip metadata
                              │
5. ClipQueue.Enqueue() ◄──────┘
                              │
6. PlaybackEngine ◄───────────┤ Dequeue clip
                              │
7. ObsController ─────────────┤ Set source URL, show source
                              │
8. OBS Browser Source ◄───────┤ Loads http://localhost:5290
                              │
9. Web Player ────────────────┤ Renders Twitch embed
                              │
10. Clip plays ◄──────────────┘
```

### Shoutout Flow

```
1. User types: !so @ninja
        │
2. CommandRouter → ShoutoutCommand
        │
3. ShoutoutService
   ├─► TwitchHelixClient.GetBroadcasterIdByName("ninja")
   ├─► TwitchHelixClient.GetClipsByBroadcaster(id)
   ├─► SelectRandomClip() (apply filters)
   ├─► TwitchHelixClient.SendShoutout() (if enabled)
   └─► TwitchHelixClient.SendChatMessage() (shoutout message)
        │
4. ClipQueue.Enqueue(selectedClip)
        │
5. PlaybackEngine processes clip...
```

## Service Lifetimes

| Service | Lifetime | Notes |
|---------|----------|-------|
| PlaybackEngine | Singleton, BackgroundService | Runs entire app lifetime |
| ClipQueue | Singleton | Shared state |
| CommandRouter | Singleton | Stateless dispatcher |
| TwitchHelixClient | Singleton | Reuses HTTP client |
| TwitchEventCoordinator | Singleton, BackgroundService | Event loop |
| ObsController | Singleton | Connection state |
| ObsHealthSupervisor | Singleton, BackgroundService | Health monitoring |
| HealthReporter | Singleton | Aggregates health |
| ApprovalService | Singleton | Approval state |
| TwitchAuthStore | Singleton | Token storage |

## Health Monitoring

Self-healing architecture with health reporting:

```
┌────────────────────────────────────────┐
│            HealthReporter              │
├────────────────────────────────────────┤
│  Components:                           │
│  ┌──────────────┬──────────────────┐  │
│  │ Twitch       │ healthy/degraded │  │
│  │ OBS          │ healthy/degraded │  │
│  │ Playback     │ healthy/degraded │  │
│  └──────────────┴──────────────────┘  │
│                                        │
│  Reports:                              │
│  - Current status                      │
│  - Last error                          │
│  - Repair actions taken                │
└────────────────────────────────────────┘
```

**Health Checks:**
- OBS connection alive
- Twitch token valid
- Event source connected
- Playback engine responsive

**Repair Actions:**
- Auto-reconnect to OBS
- Refresh Twitch token
- Failover event source
- Reset stuck state

## Data Models

### ClipData

Immutable record for clip information:

```csharp
record ClipData(
    string Id,
    string Url,
    string Title,
    string CreatorName,
    string BroadcasterName,
    string BroadcasterId,
    string GameName,
    int DurationSeconds,
    DateTime CreatedAt,
    int ViewCount,
    bool IsFeatured
);
```

### ChatMessage

Immutable record for chat events:

```csharp
record ChatMessage(
    string Username,
    string DisplayName,
    string Channel,
    string UserId,
    string ChannelId,
    string Message,
    bool IsModerator,
    bool IsVip,
    bool IsBroadcaster,
    bool IsSubscriber
);
```

### ChatCommand Hierarchy

```
ChatCommand (abstract)
├── WatchClipCommand(Source, ClipIdentifier)
├── WatchSearchCommand(Source, BroadcasterName, SearchTerms)
├── StopCommand(Source)
├── ReplayCommand(Source)
└── ShoutoutCommand(Source, TargetUsername)
```

## File Structure

```
src/Cliparino.Core/
├── Controllers/         # HTTP API endpoints
│   ├── AuthController.cs
│   ├── DiagnosticsController.cs
│   ├── HealthController.cs
│   ├── PlayerController.cs
│   └── UpdateController.cs
├── Models/              # Data models
│   ├── ChatCommand.cs
│   ├── ChatMessage.cs
│   ├── ClipData.cs
│   └── ...
├── Services/            # Business logic
│   ├── PlaybackEngine.cs
│   ├── ClipQueue.cs
│   ├── CommandRouter.cs
│   ├── TwitchHelixClient.cs
│   ├── ObsController.cs
│   └── ...
├── UI/                  # Windows Forms
│   ├── TrayApplicationContext.cs
│   └── SettingsForm.cs
├── wwwroot/             # Web player assets
│   ├── index.html
│   ├── index.css
│   └── player.js
├── Program.cs           # Entry point
└── appsettings.json     # Configuration
```

---

**Next**: [Development](Development) | [Home](Home)
