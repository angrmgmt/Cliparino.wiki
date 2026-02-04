# Installation

## System Requirements

- **Operating System**: Windows 10 or later (64-bit)
- **OBS Studio**: Version 28+ with obs-websocket 5.x enabled
- **Twitch Account**: Required for authentication and clip playback
- **Network**: Internet connection for Twitch API access

## Download

Download the latest installer from the [Releases page](https://github.com/angrmgmt/Cliparino/releases).

The installer file is named `Cliparino-X.Y.Z-Setup.exe` where X.Y.Z is the version number.

## Installation Steps

1. **Run the Installer**
   - Double-click `Cliparino-X.Y.Z-Setup.exe`
   - Accept the license agreement (LGPL 2.1)

2. **Choose Installation Options**
   - **Installation Directory**: Default is `C:\Program Files\Cliparino`
   - **Desktop Shortcut**: Optional, unchecked by default
   - **Start with Windows**: Optional, launches Cliparino on login

3. **Complete Installation**
   - Click Install to copy files
   - Optionally launch Cliparino when finished

## Verification

After setup, verify everything works:

1. **Tray Icon**: Should show connected status
2. **OBS Scene**: A "Cliparino" scene should be created
3. **Test Command**: Type `!watch` followed by a clip URL in your chat

## Uninstallation

1. Open **Windows Settings > Apps > Installed Apps**
2. Find **Cliparino** and click **Uninstall**
3. The uninstaller will ask if you want to keep your configuration

To remove all data including settings:
- Delete `%APPDATA%\Cliparino` (if present)
- Delete the installation directory

## Upgrading

To upgrade Cliparino:

1. Download the new installer
2. Run the installer - it will detect the existing installation
3. Your settings (appsettings.json) will be preserved

---

**Next**: [Chat Commands](Chat-Commands) | [Configuration](Configuration)
