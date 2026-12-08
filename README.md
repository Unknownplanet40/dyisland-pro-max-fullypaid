# DyIsland

A Dynamic Island experience for Windows 10 & 11 with a companion Android app for encrypted LAN sync, live notifications, media control, file transfer, and PC remote.

---

## Included Release Files

| File | Description |
|---|---|
| `DyIsland.msix` | Windows 10 / 11 installer package (`x64`) |
| `DyIsland.cer` | Signing certificate required before installing the MSIX |
| `DyIslandCompanion.apk` | Android companion app for Phone Sync |

---

## Installation

### 1. Windows App (`DyIsland.msix`)
1. Double-click **`DyIsland.cer`** → **Install Certificate...** → **Local Machine** → **Place all certificates in the following store** → **Trusted People**.
   - Verify SHA-1 thumbprint before trusting: `B17D9B58EB2702647826B1010C628752BE61F7C7`
2. Double-click **`DyIsland.msix`** and click **Install**.
3. Launch **DyIsland** from the Start Menu.

> [!TIP]
> **Prevent Duplicate Notifications:** Turn on **Do Not Disturb (DND)** in Windows Notification Settings. DyIsland still receives and displays your notifications in the notch, so enabling Windows DND stops native Windows toast popups from appearing alongside DyIsland.

### 2. Android Companion (`DyIslandCompanion.apk`)
1. Transfer and install **`DyIslandCompanion.apk`** on your Android phone.
2. Open **DyIsland** on Windows → **Settings** → **Phone** → turn **Phone Sync (LAN)** **On**.
3. Scan the QR code (click the QR to enlarge it if needed) from **DyIsland Companion** on your phone.

---

## Features & Screenshots

### Idle Notch, Live Lyrics & Toasts
- **Adaptive Idle Notch**: Displays active media, live synced lyrics, clock, phone battery indicator, and unread notification badge.
- **Real-Time Toasts**: Mirrors Windows notifications, Bluetooth connections, hardware status, and screenshot alerts directly in the notch.

![Idle Notch over Spotify](screenshots/01-idle-spotify.jpg)
![Idle Notch with Winter Snow and Unread Badge](screenshots/16-idle-winter-snow.png)
![Clean Idle Notch with Clock and Phone Battery](screenshots/17-idle-clean.png)
![Idle Notch with Synced Lyrics and Phone Battery](screenshots/03-idle-lyrics-battery.png)
![Live Notification Toast](screenshots/02-notification-toast.png)

### File Shelf & Clipboard History
- **Files**: Drag & drop or click to stage files, or toggle **Phone Drop** to receive files over local Wi-Fi.
- **Clipboard**: Searchable clipboard history with instant click-to-copy.

![Shelf and Clipboard](screenshots/04-shelf.png)

### Media & Synced Lyrics
- Control active playback, scrub the timeline, and follow real-time synced lyrics side-by-side.

![Media and Synced Lyrics](screenshots/05-media-lyrics.png)

### Volume Mixer
- Adjust master volume, screen brightness, switch audio output devices, and control per-app volume levels.

![Volume Mixer](screenshots/06-volume-mixer.png)

### System Monitor & Quick Actions
- Live **CPU**, **RAM**, **Disk**, network throughput, and connected phone battery gauges.
- One-click **Shot** (screenshot), **Pick** (screen color picker), **DND**, **Mic** mute, **OCR** (shot-to-text), and **Lock**.

![Monitor and Quick Actions](screenshots/07-monitor-actions.png)

### Focus Timer, Reminders & Agenda
- Built-in **Timer**, **Pomodoro**, **Stopwatch**, **Stats**, quick **Reminders**, and **ICS Calendar Agenda**.

![Focus Timer and Reminders](screenshots/08-focus-timer.png)

### Quick Launcher
- One-click launch tiles for pinned desktop apps, tools, and web shortcuts.

![Quick Launcher](screenshots/09-launcher.png)

### Notifications Inbox
- Grouped notification inbox with per-item dismiss and **Clear All**.

![Notifications Inbox](screenshots/10-notifications.png)

### Phone Companion Hub
- **Devices**, **Notifs** (mirroring, OTP auto-copy, keyword filters, inline reply), **Media**, **Transfer** (drag/click push to phone + screenshot/photo sync), plus **Remote** (60 Hz touchpad & slide controls) and **Logs** inside the **More** menu.

![Phone Companion Notifications](screenshots/11-phone-notifs.png)

### Settings
- **General**: Notch position, monitor selection, clock format, idle view, theme, Winter Snow mode, **Start with Windows** (native MSIX StartupTask), **Idle Live Lyrics**, **Keep Awake**, and opacity.
- **Rules**: Keyword mute filters and per-app notification toggles.
- **Pin Apps**: Keep the notch visible over maximized apps with per-app position overrides.
- **Phone**: LAN TLS pairing QR code, idle battery indicator, and low/max battery alerts.

![Settings General](screenshots/12-settings-general.png)
![Settings Rules](screenshots/13-settings-rules.png)
![Settings Pin Apps](screenshots/14-settings-pin-apps.png)
![Settings Phone Sync](screenshots/15-settings-phone.png)
