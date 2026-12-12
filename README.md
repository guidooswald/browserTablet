# browserTablet

Turn a **Lenovo Yoga Tablet 2 1051F** into a fast, touch-only fullscreen browser and streaming appliance—with no mouse or physical keyboard needed after initial setup.

![Lenovo Yoga Tablet 2 1051F running browserTablet](assets/running-tablet.jpg)

## Goal

Boot directly into a distraction-free browser with an oversized touch control bar, on-screen keyboard toggle, and a large-button local start page giving one-tap access to:

- **Live TV & Streaming:** Zattoo, Sunrise TV, Prime Video, Apple TV, Disney+, YouTube, ARD Mediathek, ZDF Mediathek, Play SRF
- **Music & AI:** Amazon Music, Google Gemini

## Target Hardware

- **Device:** Lenovo Yoga Tablet 2 1051F (`LENOVO 60073`)
- **CPU:** Intel Atom Z3745 (Bay Trail-T, 64-bit capable)
- **Firmware:** 32-bit UEFI (`IA32` — requires `bootia32.efi` / `grub-efi-ia32`)
- **Memory & Storage:** 2 GB soldered LPDDR3 RAM, 32 GB eMMC
- **Display:** 10.1" IPS 1920×1200
- **Audio:** Wolfson WM5102 over SPI + Intel SST (`bytcr-wm5102`) + Crystal Cove PMIC GPIO (`INT33FD:00`)

## Software Stack

- **OS:** Debian 13 (Trixie) minimal `amd64` (64-bit is required for Widevine DRM) + `zram` compressed swap (`systemd-zram-generator`)
- **Audio Modules:** Out-of-tree `6.12.121+deb13-amd64` modules for `gpio-crystalcove`, `arizona`/`wm5102`, and `snd-soc-sst-bytcr-wm5102` (see [SETUP.md](SETUP.md#step-8-built-in-speakers-wm5102--gpio-crystalcove-on-debian-13))
- **Wayland Compositor:** `labwc` (1.5× display scaling, borderless maximized browser, `tty1` auto-login)
- **Touch Bar & Virtual Keyboard:** `waybar` (oversized 52 px top touch buttons for Home, Back, Reload, Fullscreen, Keyboard, CPU/Logs, Bluetooth, Volume, Brightness, Wi-Fi, Battery, Off) + `wvkbd`
- **Browser & Video Decode:** Firefox ESR (or Google Chrome fallback) with Widevine DRM enabled, `enhanced-h264ify`, and Intel Gen 7 hardware H.264 decoding via `i965-va-driver` (`LIBVA_DRIVER_NAME=i965`)

## Repository Layout

- [SETUP.md](SETUP.md) — Step-by-step installation, 32-bit UEFI USB creation, system tuning, Wayland/browser configuration, built-in speaker (`wm5102`) module setup, auto-boot, and 1051F troubleshooting guide.
- [startpage/index.html](startpage/index.html) — Local, offline-ready HTML start page with large touch-friendly tiles.

## Syncing on the Tablet

Clone this repository on the tablet as user `tablet`:

```bash
git clone https://github.com/guidooswald/browserTablet.git ~/browserTablet
```

To pull future updates to the start page:

```bash
cd ~/browserTablet && git pull
```
