# 4206 FRC Worlds Houston – OBS Overlay & Remote

Two separate tools, both hosted free on **GitHub Pages**.

---

## 📁 File Overview

| File | Purpose |
|---|---|
| `index.html` | The OBS overlay (5 tabs, one URL) |
| `remote.html` | Remote control to switch OBS scenes from anywhere |

---

## 🚀 Setup: GitHub Pages

1. Create a **new GitHub repo** (e.g. `4206-worlds-overlay`)
2. Upload both HTML files to the repo root
3. Go to **Settings → Pages → Branch: main → Save**
4. Your URLs will be:
   - Overlay: `https://YOUR-USERNAME.github.io/4206-worlds-overlay/`
   - Remote: `https://YOUR-USERNAME.github.io/4206-worlds-overlay/remote.html`

---

## 📺 OBS Setup: The Overlay (`index.html`)

### Add Browser Source
1. In OBS, add a **Browser Source** to each scene
2. URL: `https://YOUR-USERNAME.github.io/4206-worlds-overlay/?tab=current`
3. Width: `1920`, Height: `1080`
4. Check **"Shutdown source when not visible"** if you want per-scene tabs

### Tab URLs (one per OBS scene)
```
?tab=current   → Current Match
?tab=record    → Record & RP
?tab=bumper    → Bumper Color
?tab=schedule  → Next 3 Matches
?tab=bracket   → Elim Bracket
```

### Cropping the Menu Button
- The ☰ menu button is in the **top-right corner (36×36px at 10px from edge)**
- In OBS, add a **Crop/Pad filter** to the browser source:
  - Right crop: `56px` to cut it out of your stream

> You can still use the menu in the actual browser window to switch tabs while testing.

---

## 🎮 Remote Scene Switcher (`remote.html`)

This lets you switch OBS scenes from **any device, anywhere**, without being on the same WiFi.

### Step 1: Enable OBS WebSocket
In OBS: **Tools → WebSocket Server Settings**
- ✅ Enable WebSocket server
- Port: `4455`
- Set a password (optional but recommended)

### Step 2: Allow Remote Access (pick one)

#### Option A: Tailscale (EASIEST — no port forwarding)
1. Install [Tailscale](https://tailscale.com) on the OBS PC and your phone/laptop
2. Sign in with same account on both
3. Get the Tailscale IP of OBS PC (looks like `100.x.x.x`)
4. In remote.html: URL = `ws://100.x.x.x:4455`

#### Option B: Port Forwarding
1. In your router, forward **TCP port 4455** to OBS PC's local IP
2. Find your public IP at [whatismyip.com](https://whatismyip.com)
3. In remote.html: URL = `ws://YOUR.PUBLIC.IP:4455`

### Step 3: Name Your OBS Scenes
The remote expects these **exact scene names** in OBS:
```
Current Match
Record RP
Bumper Color
Schedule
Bracket
```

Rename your OBS scenes to match these exactly.

### Step 4: Use It
- Open `remote.html` on your phone/tablet (it's on GitHub Pages, works anywhere)
- Enter your OBS WebSocket URL
- Hit **CONNECT**
- Tap the scene buttons to switch!

---

## 🔧 Customization

### Change the Event
In `index.html`, find this line near the top of the `<script>`:
```js
const EVENT = '2025txhou';
```
Update with the correct TBA event key (check [thebluealliance.com](https://thebluealliance.com)).

### Auto-Refresh
Data refreshes every **30 seconds** automatically. No action needed.

---

## ❓ Troubleshooting

| Problem | Fix |
|---|---|
| "No current match data" | Event key may be wrong, or quals haven't started |
| Remote won't connect | Check OBS WebSocket is enabled; check firewall |
| Scenes won't switch | Make sure OBS scene names match exactly |
| TBA data is empty | Verify API key is valid at thebluealliance.com |
