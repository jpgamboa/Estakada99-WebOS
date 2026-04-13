# Estakada 99 — LG WebOS TV

An LG WebOS TV app that streams the Estakada 99 live broadcast directly on your TV.

### Other platforms

- **Android TV** — [Estakada99-TV](https://github.com/jpgamboa/Estakada99-TV)
- **Samsung (Tizen)** — [Estakada99-Tizen](https://github.com/jpgamboa/Estakada99-Tizen)

## Features

- Live stream playback via HLS
- Animated gradient background matching e99.live design
- Bouncing logo animation (DVD-style)
- Now-playing display with show name and current track (updates every 30 seconds)
- Play/pause button that appears on remote interaction and auto-hides after 15 seconds
- Auto-reconnect on stream error
- Clock display
- Full-screen TV-optimized UI

## Installing the App on Your LG TV

### Option 1 — webOS Dev Manager (Recommended, GUI)

1. On your TV, install the **Developer Mode** app from the LG Content Store
2. Open Developer Mode, sign in with your LG developer account, and enable **Dev Mode** and **Key Server**
3. Note your TV's IP address shown in the Developer Mode app
4. On your computer, download [webOS Dev Manager](https://github.com/nicegist/webos-dev-manager/releases) — no SDK needed
5. Open webOS Dev Manager, add your TV by IP address
6. Click **Install**, select `Estakada99.ipk`, and it will deploy to your TV

### Option 2 — WebOS SDK CLI

1. On your TV, install the **Developer Mode** app from the LG Content Store
2. Open Developer Mode, sign in with your LG developer account, and enable **Dev Mode** and **Key Server**
3. Note your TV's IP address shown in the Developer Mode app
4. On your computer, install the [webOS TV SDK CLI](https://webostv.developer.lge.com/sdk/installation/)
5. Register your TV:
   ```bash
   ares-setup-device
   ```
6. Install the app:
   ```bash
   ares-install Estakada99.ipk
   ```

## Remote Control

| Button | Action |
|---|---|
| OK / Enter | Show play/pause button (first press), then toggle playback |
| Play | Start playback |
| Pause | Pause playback |
| Play/Pause | Toggle playback |
| Back | Exit the app |
| Any other key | Show the play/pause button |

## Building from Source

The app is a standard WebOS web app. To re-package the `.ipk`:

```bash
ares-package .
```

Or without the SDK, manually:

```bash
tar czf data.tar.gz appinfo.json index.html icon.png css js images
echo "2.0" > debian-binary
echo -e "Package: com.estakada99.tv\nVersion: 1.0.0" > control
tar czf control.tar.gz control
ar r Estakada99.ipk debian-binary control.tar.gz data.tar.gz
```

## Project Structure

```
├── appinfo.json        # WebOS app manifest
├── index.html          # Main HTML
├── icon.png            # App icon
├── css/
│   ├── style.css       # Styles, gradient, Satoshi font
│   ├── satoshi-regular.ttf
│   └── satoshi-bold.ttf
├── js/
│   └── app.js          # Player, bounce, now-playing, sky gradient
└── images/
    ├── logo.png        # Transparent logo
    └── banner.png      # TV banner
```

## Requirements

- LG TV running webOS 3.0 or higher
- Internet connection
- LG Developer Mode account (free) for sideloading
