<p align="center">
  <img src="https://raw.githubusercontent.com/AHS12/click-guardian/refs/heads/main/assets/icon-modern-shield.svg" alt="Click Guardian Logo" width="128" height="128">
</p>

<h1 align="center">Click Guardian</h1>

<p align="center">
  <strong>An application that prevents accidental double-clicks by introducing a customizable delay between mouse clicks - currently available on Windows.</strong>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/AHS12/click-guardian/refs/heads/main/image1.png" alt="Click Guardian Screenshot" width="320">
</p>

## Features

- 🎯 **Strict Double-Click Blocking**: Ensures no double-clicks are allowed under any circumstances
- ⚙️ **Customizable Delay**: Set delay from 5ms to 500ms (default: 50ms)
- � **Adaptive Protection**: Automatically increases delay when faulty mouse hardware is detected (never decreases below user setting)
- �📊 **Real-time Logging**: Detailed logs for allowed and blocked clicks, including reasons and timestamps
- 🖥️ **Modern GUI**: Clean and intuitive Fyne-based interface
- 🚀 **Lightweight**: Minimal resource usage
- 🛡️ **Safe**: Only monitors clicks, doesn't interfere with other mouse operations

## How It Works

The application installs a low-level mouse hook that monitors left and right mouse button clicks. When a click is detected:

1. **First Click**: Always allowed and logged
2. **Subsequent Clicks**: Strictly blocked if they occur within the specified delay period for that specific button
3. **Independent Timers**: Left and right mouse buttons have separate timers - switching between buttons doesn't reset the protection
4. **Adaptive Protection**: Automatically detects faulty mouse hardware patterns (like low-pressure clicks) and increases the protection delay accordingly - never reduces below your selected setting

The adaptive system ensures maximum protection against problematic mice while maintaining your chosen baseline delay for normal operation.

## Quick Start

1. **Set Delay**: Enter your desired delay in milliseconds (5-500ms)
2. **Start Protection**: Click "Start Protection" to begin monitoring clicks
3. **Monitor Activity**: Watch the real-time log showing allowed/blocked clicks
4. **Stop Protection**: Click "Stop Protection" when finished

### Auto-Start Features

- **Start with Windows**: Enable "Start with Windows and auto-enable protection" to automatically launch when Windows boots
- **Seamless Protection**: When enabled, the app starts minimized to system tray and automatically begins protection with your configured delay
- **Perfect for Always-On Protection**: One checkbox for complete hands-off protection that starts automatically with Windows

_Tip: Start with the default 50ms delay - it works well for most users._
