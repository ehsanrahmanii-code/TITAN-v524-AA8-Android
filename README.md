# TITAN 5.2.4 AA8 — Android APK

TITAN **5.2.4 AA8** as a **self-contained Android APK**.

- Full modular Flask engine via **Chaquopy**
- Data locked to **Internal Storage / AA8** only
- Server port **11291** (no conflict with previous Titan APKs)
- Completely new app icon & logo
- Path locks neutralized at build time

## Build APK

1. Upload `TITAN524_AA8_ROOT.zip` to the **root** of this repository
2. Go to **Actions** → **Build Titan 5.2.4 AA8 APK** → **Run workflow**
3. Wait ~15–25 min
4. Download the APK from **Artifacts** or the **Release**

## Install

1. Install the APK
2. Grant **All files access** (Android 11+)
3. Wait 30–90 seconds for the engine to boot
4. Data & logs: `/storage/emulated/0/AA8/`
