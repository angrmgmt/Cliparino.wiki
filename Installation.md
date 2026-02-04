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

## First Run Setup

### 1. Twitch Application Setup

Before using Cliparino, you need a Twitch application:

1. Go to [Twitch Developer Console](https://dev.twitch.tv/console/apps)
2. Click **Register Your Application**
3. Fill in:
   - **Name**: Cliparino (or any unique name)
   - **OAuth Redirect URLs**: `https://localhost:5290/auth/callback`
   - **Category**: Application Integration
4. Click **Create**
5. Copy the **Client ID**

### 2. Configure Cliparino

1. Right-click the Cliparino tray icon
2. Select **Settings**
3. Open `appsettings.json`
4. Replace `YOUR_CLIENT_ID_HERE` with your **Twitch Client ID**
5. Save and restart Cliparino

### 3. Authenticate with Twitch

1. Right-click the tray icon
2. Select **Login to Twitch**
3. A browser window opens
4. Authorize Cliparino to access your account
5. You'll be redirected back to Cliparino

### 4. Connect to OBS

1. Open OBS Studio
2. Go to **Tools > WebSocket Server Settings**
3. Enable the WebSocket server
4. Note the port (default: 4455) and password
5. In Cliparino settings, enter:
   - **OBS Host**: localhost
   - **OBS Port**: 4455
   - **OBS Password**: (if set)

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

## Portable Installation

For a portable installation without running the installer:

1. Download the source or build manually
2. Run `dotnet publish -c Release -r win-x64 --self-contained`
3. Copy the `publish` folder to your desired location
4. Create `appsettings.json` with your configuration

See [Development](Development) for build instructions.

---

**Next**: [Chat Commands](Chat-Commands) | [Configuration](Configuration)
