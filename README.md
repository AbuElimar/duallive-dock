# DualLive Dock — by Abu Elimar

An OBS dock for streamers on **TikTok LIVE** (and Twitch): big-font merged chat, gifts / follows / subs / bits / donations, live counters, top supporters, pinned message overlay and a summary for every stream.

**Arabic guide:** see `اقرأني.txt` inside the zip.

## Install
1. Download `DualLive-Dock.zip` from **Releases** and extract it (e.g. `C:\DualLive Dock`).
2. OBS → **Tools → Scripts → +** → `duallive-dock-autostart.lua` (starts/stops the app with OBS).
3. OBS → **Docks → Custom Browser Docks**:
   - `LIVE Activity` → `file:///C:/DualLive%20Dock/dock.html?stats`
   - `LIVE Chat` → `file:///C:/DualLive%20Dock/dock.html?chat`
4. Click **⚙** in the dock, enter your TikTok username (and Twitch channel / StreamElements or Streamlabs token if you use them), Save.

## Features
- TikTok LIVE: chat, gifts (with combos), follows, shares, likes, viewers, diamonds — no login needed
- Twitch: chat with emotes (BTTV / FFZ / 7TV) and badges, bits, subs, raids, channel points, watch streaks; delete / timeout / ban from the dock
- Alerts from **StreamElements** or **Streamlabs** (follows, tips, subs…)
- All-time top supporters, per-stream summary, Discord go-live message
- Auto-updates from this repository's releases

Made by **Abu Elimar** — https://twitch.tv/abuelimar
