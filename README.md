# Last War Assistant

> Standalone Android floating companion for **Last War: Survival**: automated **Chat Helper** (Lucky Gifts, Treasure Shares, Fireworks, Chat Rallies & Alliance Help), **Zombie Hunt** with OCR Stamina Recharge, **Smart Rally Joiner** with target filtering & Home-Base (`zZ`) troop selection, **Peace Shield Alarms**, **Chat Extractor**, and **Tactical Notes**.

### 🌐 Official Website & User Guide
Visit the interactive user manual: **[https://manav148.github.io/last-war-assistant/](https://manav148.github.io/last-war-assistant/)**

---

### ⬇️ Download Latest APK
- **[Download Last War Assistant APK](https://github.com/manav148/last-war-assistant/releases/download/v1.0.0/LastWarAssistant-v1.0.0.apk)** *(Signed Release, 50 MB, Android 8.0+)*

---

### 🚀 Quick Start
1. Download and install [`LastWarAssistant-v1.0.0.apk`](https://github.com/manav148/last-war-assistant/releases/download/v1.0.0/LastWarAssistant-v1.0.0.apk) on your Android device.
2. Launch the app and enter your personal **Activation Code** provided by your administrator.
3. Grant **Display Over Other Apps** and **Accessibility Service** permissions.
4. Set your in-game language in **Last War: Survival** to **English** (Avatar &rarr; Settings ⚙️ &rarr; Language &rarr; English).
5. Tap **Start Floating Assistant** and open Last War!

---

### 📖 Core Workflows & Features

#### 1. 💬 Chat Helper Mode (6-Item Monitor Checklist)
Continuously monitors **Alliance Chat** with a single-pass OCR & pixel scanner and customizable checkboxes (all enabled by default):
- 🎁 **Lucky Gifts & Golden Eggs**: Automatically opens and claims alliance **Lucky Gifts** and **Birthday Golden Eggs**, skipping already-claimed gifts (`Claim Record` deduplication).
- 🗺️ **Treasures (`Dig Up Treasure` & `Test Flight Failure`)**: Taps shared coordinate cards in Alliance Chat, marches to active dig/drone timers on the World Map, waits (up to a 5-minute fail-safe) for the claimable **Treasure Gift Box** icon to appear, claims it, and navigates back to `Alliance -> Chat`.
- 🎆 **Fireworks & Custom Alerts**: Instant sound & vibration radar alerts when alliance fireworks celebrations, secret tasks, or gift drops appear in chat.
- 🧟 **Chat Rally Invitations**: Automatically joins Zombie Boss rally cards shared in Alliance Chat.
- 🤝 **Alliance Help**: Automatically taps the alliance help handshake button in chat.
- 🔄 **Self-Healing Navigation**: Automatically restores the `Alliance -> Chat` tab from any sub-screen using bottom-bar OCR (`HEROES` + `WORLD`/`BASE`), blue/grey `Back` button detection, and heavy scroll recovery.

#### 2. 🧟 Hunt Mode (Automated Zombie Invasion & Stamina Refill)
- Opens **Events** via top-right HUD OCR, verifies or selects the **Zombie Invasion** tab via OCR, taps **Search**, targets the orange **Swords** attack button, and dispatches marches.
- ⚡ **Automated OCR Stamina Recharge**: When out of stamina (`Get Stamina` &rarr; `REGAIN STAMINA` popup), first uses **50 Stamina** packs (tapping `Use` the configured number of times, default **`50x`**); if `50 Stamina` is empty, automatically switches to **10 Stamina** and taps `Use` the configured number of times (`50x`), closes the modal, and resumes marching.

#### 3. 🎯 Rally Mode (Smart Rally Joiner)
- ⏱️ **Clock-Verified Red Target Detection**: Scans the right-side HUD every **`2s`** (default) for the red circular rally target icon and verifies the active countdown timer (e.g. `00:00:55`) directly below it before tapping.
- ✅ **Rally Target Type Checklist**: Choose exactly which rallies to join—**`Zombie Boss`**, **`Doom Elite`**, and/or **`Doom Walker`**. Uses 2x upscaled ML Kit OCR on each rally card in `ALLIANCE WARS -> Rally Intel` to filter and skip unchecked rally types.
- ➕ **Right-to-Left (`+`) Slot Selection**: Always clicks the **last (rightmost) available green `+` sign** on a rally card first to avoid slot collisions with other players and maximize your chance of joining.
- 🏠 **Home-Base (`zZ`) Troop Selection**: Prefers idle troops at home base (detected via the teal-blue **`zZ`** badge on the 4 squad portraits at the bottom of the March screen, picking any available `zZ` troop) and falls back to the currently available troop if no `zZ` badge is present.
- 🔄 **Post-March HUD Recovery**: Automatically presses blue or grey/black `Back` buttons when the bottom message bar is hidden, or performs a heavy random scroll (with a conditional random tap only if the message bar still doesn't appear) to break camera-follow lock on marching squads.

#### 4. ⚙️ Configurable Settings & Tactical Utilities
- **In-Game Settings Panel (⚙️)**: Tune **Help Interval** (`3s`), **Hunt Interval** (`30s`), **Stamina Taps** (`50x`), **Rally Interval** (`2s`), **Chat Scan Interval** (`2s`), **Alert Cooldown** (`5s`), **Rally: Prefer Home Base Troops (`zZ`)**, **Scan Chat for Alerts**, and **Auto-Claim Gifts**.
- ⏰ **Peace Shield & Event Alarms**: High-priority countdown timers (`+15M`, `+1H`, `+4H`, `+8H 🛡️`) and exact/daily recurring alarms that fire even when your phone is locked.
- 📋 **Chat Extractor**: One-tap copy of the last `25`, `50`, `100`, or `200` alliance messages straight to your clipboard.
- 📝 **In-Game Sticky Notes**: Floating scratchpad for coordinates, war targets, and tactical reminders synced with the main dashboard.
