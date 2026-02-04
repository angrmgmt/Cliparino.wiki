# Cliparino

Welcome to the Cliparino wiki! Cliparino is a standalone Twitch clip player for streamers that integrates with OBS Studio to display clips directly on your stream.

## Features

- **Chat Commands**: Let viewers play clips with `!watch`, `!replay`, and `!stop`
- **Shoutouts**: Automatic clip playback during `!so` shoutouts
- **Clip Search**: Fuzzy search clips by title with `!watch @broadcaster search terms`
- **OBS Integration**: Automatic scene and source management via obs-websocket
- **Self-Healing**: Automatic reconnection and repair for OBS and Twitch connections
- **System Tray**: Minimal UI that runs quietly in your system tray

## Quick Start

1. **Download** the latest installer from [Releases](https://github.com/angrmgmt/Cliparino/releases)
2. **Install** Cliparino using the setup wizard
3. **Configure** your Twitch Client ID in settings
4. **Authenticate** with Twitch via the login prompt
5. **Connect** to OBS Studio (must have obs-websocket enabled)
6. **Use** `!watch <clip-url>` in chat to play clips

## Documentation

| Page | Description |
|------|-------------|
| [Installation](Installation) | System requirements, installer guide, first run |
| [Chat Commands](Chat-Commands) | All available commands with examples |
| [Configuration](Configuration) | Settings and appsettings.json reference |
| [OBS Setup](OBS-Setup) | Scene and source configuration |
| [HTTP API](HTTP-API) | REST API endpoints for integration |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |
| [Architecture](Architecture) | System design and component overview |
| [Development](Development) | Building from source and contributing |

## Support

- [GitHub Issues](https://github.com/angrmgmt/Cliparino/issues) - Bug reports and feature requests
- [Releases](https://github.com/angrmgmt/Cliparino/releases) - Download latest version

## License

Cliparino is licensed under the [GNU Lesser General Public License v2.1](https://github.com/angrmgmt/Cliparino/blob/main/LICENSE).
