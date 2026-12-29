# Apex Ultra — Open-Source No-Root Gaming Utility (Shizuku)

## Build the APK on Your Phone (No PC Required)
1. Create a new repository on **GitHub** (e.g. `apex-gaming-tool`).
2. Extract `Apex-Ultra-GitHub-Ready.zip` and upload all files/folders to the root of your repo.
3. Open the **Actions** tab → click **Build Apex APK** → tap **Run workflow**.
4. Wait ~2–4 minutes for the green checkmark, then download **`Apex-Ultra-Debug-APK`** (`app-debug.apk`) and install it on Android.

## Architecture (100% No-Root)
- **`DeviceSpecAutoConfig.kt`** — auto-detects RAM, CPU cores, screen ratio, and max Hz on launch and configures a stability-first tier (`BUDGET` / `MID` / `FLAGSHIP` / `TABLET`).
- **`ShizukuHelper.kt`** — executes non-root shell commands (`dev mode`, `wireless ADB`, `flight mode`, `cmd game mode`, `downscale`, `view_touch_slop`, `long_press_timeout`, `pm trim-caches`, `sm fstrim`, `pm art cleanup`).
- **`VolumeGestureHandler.kt`** — 4 simultaneous independent slots (`Vol + Tap`, `Vol + Hold`, `Vol − Tap`, `Vol − Hold`), exact hold duration, Rapid Fire CPS + even/odd stop parity, and visual `A → B` Custom Drag.
- **`OverlayService.kt`** — foreground service & lifetime heatmap storage (separate from saved Gallery JPGs).
- **`app/src/main/assets/index.html`** — complete 13-section **Apex Ultra** UI with freehand draggable popups, dedicated **WASD 8-Way Movement Stick Editor**, deep KBM/Controller editors, and device-ratio heatmap.
