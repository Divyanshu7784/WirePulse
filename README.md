# WirePulse — Dedicated Android App for Vivo 1606 (Android 6.0+)

Native Android monitor & laptop companion app built specifically for **Vivo 1606 (Android 6.0 / Funtouch OS 3.0)** over **USB Tethering** — zero Chrome required.

## What This Native App Includes
- **Automatic USB Tethering Discovery**: Uses instant UDP broadcast (`port 39300`) + live `rndis0`/`usb0` subnet scanning. Automatically reconnects every time you plug in the USB cable even when DHCP changes the IP.
- **Hardware Keep-Awake**: Uses native `FLAG_KEEP_SCREEN_ON` + `PARTIAL_WAKE_LOCK` so your Vivo 1606 never dims, sleeps, or drops the connection.
- **60fps Native Graphs**: Hardware-accelerated Canvas graphs for CPU %, Memory %, and Disk Read/Write MB/s + IOPS.
- **Left Brightness & Right Volume Sliders**: Controls your Windows laptop's screen brightness and master volume directly over USB (plus optional phone screen dimmer & mute).
- **Native Front Camera → Laptop Webcam**: Streams Vivo 1606's front camera directly to `http://localhost:3000/webcam` on your laptop.
- **Native Extended Laptop Display**: Streams your laptop screen directly to the Vivo 1606 (`pip install pillow` on laptop).

---

## Easiest Way to Get the APK (2 Minutes — No Android Studio Required!)
1. Create a free repository on [github.com/new](https://github.com/new) (e.g. `wirepulse-android`).
2. Extract this ZIP on your laptop and upload all files (including the `.github` folder) to your repo.
3. Click the **Actions** tab on GitHub — the workflow **Build WirePulse Vivo 1606 APK** runs automatically (~2 min).
4. Click the finished run → download **WirePulse-Vivo1606-APK** → copy `app-debug.apk` to your Vivo 1606 via USB cable and tap it to install (enable *Unknown sources* in Vivo Settings if prompted).

## Alternative: Build Locally in Android Studio
1. Extract this ZIP and open the folder in **Android Studio**.
2. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. Install `app/build/outputs/apk/debug/app-debug.apk` on your Vivo 1606.

## Laptop Setup (One Time)
```bash
pip install psutil pillow
python wirepulse-agent.py --install-startup
```
Then plug in your Vivo 1606, turn on **USB Tethering** (*Settings → Personal Hotspot → Other Sharing Mode → Share phone network via USB*), and open the **WirePulse** app!
